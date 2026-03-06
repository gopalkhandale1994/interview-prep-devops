# Kubernetes Architecture Deep Dive - Interview Guide

---

## 📋 KUBERNETES ARCHITECTURE OVERVIEW

```
┌─────────────────────────────────────────────────────────────────┐
│                   KUBERNETES CLUSTER                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────── CONTROL PLANE ──────────────────┐           │
│  │                                                  │           │
│  │  API Server      Scheduler      Controller Mgr   │           │
│  │  (REST API)      (assign pods)   (regulate state)│           │
│  │                                                  │           │
│  │            etcd (cluster database)               │           │
│  │                                                  │           │
│  └──────────────────────────────────────────────────┘           │
│                           │                                      │
│                 (sends commands to nodes)                        │
│                           │                                      │
│  ┌──────────────────────────────────────────────────┐           │
│  │           WORKER NODES (run applications)        │           │
│  │                                                  │           │
│  │  Node 1              Node 2              Node N  │           │
│  │  ┌─────────────┐  ┌─────────────┐              │           │
│  │  │  Pod 1      │  │  Pod 2      │   ...        │           │
│  │  │ ┌─────────┐ │  │ ┌─────────┐ │              │           │
│  │  │ │Container│ │  │ │Container│ │              │           │
│  │  │ └─────────┘ │  │ └─────────┘ │              │           │
│  │  └─────────────┘  └─────────────┘              │           │
│  │                                                  │           │
│  │  kubelet ✓   kube-proxy ✓  Container Runtime   │           │
│  │  (manages)   (network)     (Docker/containerd) │           │
│  │                                                  │           │
│  └──────────────────────────────────────────────────┘           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1️⃣ CONTROL PLANE COMPONENTS

### A. API SERVER (Entry Point)

**Q: What is the Kubernetes API Server?**

```
API Server = REST API endpoint for all K8s operations
├── Exposes: Kubernetes REST API (TCP 6443)
├── Handles: All create/read/update/delete operations
├── Validates: All requests (syntax, authorization, authentication)
├── Stores: Everything via etcd
├── Authentication: RBAC, certificates, tokens
└── Authorization: Decides who can do what
```

**Q: How do you interact with API Server?**

```bash
# Via kubectl (uses API Server internally)
kubectl create deployment myapp --image=myapp:v1
# → kubectl sends REST request to API Server
# → API Server validates & stores in etcd
# → Sends response back

# View API Server logs
kubectl logs -n kube-system kube-apiserver-master-node

# Direct API Server call (rare)
curl -k \
  --cert /path/to/client.crt \
  --key /path/to/client.key \
  https://api-server:6443/api/v1/namespaces/default/pods

# Check API Server health
kubectl get componentstatus
# Or:
curl https://localhost:6443/healthz -k
```

**Q: What happens when you run `kubectl get pods`?**

```
1. kubectl CLI
   ↓
2. Reads kubeconfig (API server address, credentials)
   ↓
3. Authenticates to API Server (certificate or token)
   ↓
4. Sends REST request: GET /api/v1/namespaces/default/pods
   ↓
5. API Server validates request
   - Is user authenticated? (check certificate/token)
   - Is user authorized? (check RBAC rules)
   - Is request valid? (check syntax)
   ↓
6. API Server queries etcd
   - "Give me all pods in 'default' namespace"
   ↓
7. etcd returns pod data
   ↓
8. API Server formats response (JSON)
   ↓
9. Returns to kubectl
   ↓
10. kubectl displays in table format
```

**Q: API Server goes down - what happens?**

```
API Server down:
✗ Cannot create/delete/update anything
✗ Cannot query cluster state
✗ kubectl commands fail
✗ Existing pods keep running (no cascade effect)

Why? Kubelet runs locally on each node
     If API Server down, kubelet doesn't know
     But kubelet continues managing pods

When API Server back up:
✓ Kubelet syncs with API Server
✓ Everything returns to normal
✓ No data loss (stored in etcd)
```

---

### B. ETCD (Cluster Database)

**Q: What is etcd?**

```
etcd = Key-value database storing all cluster data
├── Stores: Deployments, pods, services, secrets, configmaps
├── Format: JSON key-value
├── Distributed: Multi-node for high availability
├── Replicated: All replicas stay in sync
├── Consistent: Strong consistency (not eventual)
└── Critical: Losing etcd = losing entire cluster state
```

**Q: How to backup/restore etcd?**

```bash
# Backup etcd
ETCDCTL_API=3 etcdctl snapshot save backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify backup
ETCDCTL_API=3 etcdctl snapshot status backup.db

# Restore etcd (disaster recovery)
ETCDCTL_API=3 etcdctl snapshot restore backup.db \
  --data-dir=/var/lib/etcd-backup \
  --initial-cluster=master=https://127.0.0.1:2380 \
  --initial-advertise-peer-urls=https://127.0.0.1:2380 \
  --name=master

# In production:
# 1. Always backup etcd regularly (daily)
# 2. Test restore procedure
# 3. Store backups off-cluster
# 4. Monitor etcd disk space (can fill up!)
```

**Q: etcd fills up with data - what happens?**

```
etcd at 100% disk:
✗ Can't write anything new
✗ Kubernetes API Server returns errors
✗ Can't create/update any resources
✗ Cluster becomes read-only

Solution:
1. Clean up old data (old deployments, completed jobs)
   kubectl delete deployment old-app
   kubectl delete pod old-pod
   
2. Clean up old API versions
   # Remove old API versions from storage

3. Resize etcd disk (add more space)

4. Defragment etcd
   ETCDCTL_API=3 etcdctl defrag --endpoints=...

Prevention:
- Monitor etcd disk usage
- Alert at 80% full
- Regular cleanup of old resources
- Etcd size typically: 1-5GB for clusters with 1000s of resources
```

**Q: What's stored in etcd?**

```bash
# View etcd contents
ETCDCTL_API=3 etcdctl get --prefix "/" | head -50

# Structure:
/kubernetes.io/pods/default/my-pod → Pod definition (YAML)
/kubernetes.io/services/default/my-svc → Service definition
/kubernetes.io/secrets/default/mysecret → Secret data (encrypted)
/kubernetes.io/configmaps/default/myconfig → ConfigMap data
/kubernetes.io/deployments/default/myapp → Deployment definition
/kubernetes.io/rbac/... → RBAC configurations
/events/... → Cluster events

# Don't:
❌ Never manually edit etcd
❌ Don't bypass API Server
❌ Only use etcdctl for backup/restore

# Why:
- API Server doesn't know about manual changes
- Can corrupt data
- RBAC/authorization bypassed
- Validation skipped
```

---

### C. SCHEDULER (Assign Workloads to Nodes)

**Q: What does the Scheduler do?**

```
Scheduler = Decides which node runs which pod
├── Watches: New pods pending assignment
├── Evaluates: Each node's resources
├── Scores: Nodes based on fitness
├── Assigns: Pod to best-fit node
└── Writes: Pod.spec.nodeName (tells kubelet to run it)

Timeline:
1. User creates pod (kubectl create)
   ↓
2. Pod created in etcd with no nodeName
   ↓
3. Scheduler watches for pods without nodeName
   ↓
4. Scheduler evaluates nodes:
   - Node 1: 50% CPU, 60% memory → score 7
   - Node 2: 20% CPU, 30% memory → score 9 (best!)
   - Node 3: 80% CPU, 90% memory → score 2
   ↓
5. Scheduler assigns to Node 2 (best score)
   ↓
6. Kubelet on Node 2 sees pod assignment
   ↓
7. Kubelet creates container
```

**Q: Pod stuck in "Pending" - why?**

```
Pending pod = Scheduler can't find a suitable node

Reasons:
1. Not enough resources
   → Node has 100% CPU already
   → Pod requests 500m CPU but no node has 500m free
   Solution: Add more nodes or reduce pod resource requests

2. Node affinity constraints
   → Pod wants to run on node with label: gpu=true
   → No nodes have that label
   Solution: Label nodes or change pod affinity

3. Pod anti-affinity
   → Pod wants to spread away from other instances
   → But can't find suitable node
   Solution: Add more nodes

4. Taints and tolerations mismatch
   → Node tainted (reserved for certain workloads)
   → Pod doesn't tolerate the taint
   Solution: Add toleration to pod

Debugging:
kubectl describe pod my-pod
# Look for: "Warning  FailedScheduling"
# Reason will show why pod can't be scheduled

Example output:
Warning  FailedScheduling  default  Pod-preemption: 0/3 nodes 
are available: 1 node(s) had taint {node.kubernetes.io/...}, 
2 node(s) insufficient cpu
```

**Q: Scheduler configuration**

```yaml
# In /etc/kubernetes/manifests/kube-scheduler.yaml

spec:
  containers:
  - name: kube-scheduler
    image: k8s.gcr.io/kube-scheduler:v1.24.0
    command:
    - kube-scheduler
    - --leader-elect=true
    - --bind-address=127.0.0.1
    # Scoring plugins (how to choose nodes)
    - --scoring-plugins=NodeResourcesFit,NodeAffinity,PodTopologySpread
    # Preemption (evict lower-priority pods)
    - --disable-preemption=false
```

---

### D. CONTROLLER MANAGER (Regulate Cluster State)

**Q: What does Controller Manager do?**

```
Controller Manager = Watches cluster state & fixes issues
├── Runs: Multiple controllers (replication, deployment, service, etc.)
├── Watches: Actual state vs desired state
├── Fixes: Differences (creates pods, deletes pods, etc.)
└── Continuous: Always running, always checking

Example: Deployment Controller
Desired: 3 replicas of my-app
Actual: 2 pods running (one crashed)

Deployment Controller:
1. Detects mismatch (2 < 3)
2. Creates 1 new pod
3. Pod created, kubelet runs it
4. Actual = Desired ✓
```

**Q: What controllers run in Controller Manager?**

```bash
# View controller manager logs
kubectl logs -n kube-system deployment/kube-controller-manager

# Common controllers:
1. Replication Controller (old, use Deployment instead)
2. Deployment Controller (manage deployments)
3. StatefulSet Controller (manage statefulsets)
4. DaemonSet Controller (manage daemonsets)
5. Job Controller (manage jobs)
6. CronJob Controller (manage cronjobs)
7. Service Controller (manage services)
8. Endpoint Controller (manage service endpoints)
9. Namespace Controller (manage namespaces)
10. Node Controller (health check nodes)
11. Garbage Collector (delete orphaned objects)
12. TTL Controller (delete expired objects)

Each watches for changes and acts to maintain state
```

**Q: Example: Replication Controller in action**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-1
spec:
  containers:
  - name: app
    image: myapp:v1

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3  # Desired: 3 pods
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: myapp:v1
```

**Timeline:**
```
1. User creates Deployment (desired: 3 pods)
2. Deployment Controller watches
3. Sees 0 pods, needs 3
4. Creates 3 pod definitions
5. Pods created in etcd (pending, no nodeName)
6. Scheduler assigns pods to nodes
7. Kubelets create containers
8. Now: 3 pods running ✓

Later: User deletes a pod
1. Pod deleted
2. Actual: 2 pods (less than desired 3)
3. Deployment Controller detects mismatch
4. Creates 1 new pod
5. Now: 3 pods running again ✓

User scales deployment:
kubectl scale deployment my-app --replicas=5

1. Desired changes from 3 → 5
2. Deployment Controller sees mismatch
3. Creates 2 new pods
4. Now: 5 pods running ✓
```

---

## 2️⃣ WORKER NODE COMPONENTS

### A. KUBELET (Container Manager)

**Q: What does kubelet do?**

```
Kubelet = Node agent managing containers
├── Runs on: Every worker node
├── Watches: Pod definitions in API Server
├── Creates: Containers when pod assigned
├── Monitors: Container health
├── Reports: Node/pod status back to API Server
└── Ensures: Containers run with requested resources

Key responsibility:
"If API Server tells me to run a pod, I run it"
"If pod crashes, I restart it"
"If node healthy, I report healthy"
```

**Q: Kubelet workflow**

```
1. API Server: "Node-1, run this pod"
   → kubelet watches API Server
   ↓
2. kubelet sees: pod.spec.nodeName = Node-1
   ↓
3. kubelet: "OK, let me create it"
   ↓
4. kubelet talks to container runtime (Docker/containerd)
   → "Start container with image: myapp:v1"
   ↓
5. Container runtime: "Starting..."
   → Creates image layers
   → Creates container
   → Starts container
   ↓
6. Container runs
   ↓
7. kubelet monitors:
   - Is container still running? ✓
   - Is container using CPU/memory as expected? ✓
   - Health check: Is /health returning 200? ✓
   ↓
8. kubelet reports to API Server:
   "Pod status: Running"
   "Containers: Ready"
   "CPU: 100m, Memory: 128Mi"
   ↓
9. Continuous monitoring:
   If container crashes:
   - Container runtime restarts it
   - kubelet detects restart
   - Reports to API Server
   
   If container hangs:
   - kubelet kills it (liveness probe failed)
   - Container runtime restarts it
```

**Q: kubelet configuration**

```bash
# kubelet config file
/etc/kubernetes/kubelet.conf

# Or view running kubelet
ps aux | grep kubelet
# Shows: kubelet --kubeconfig=/etc/kubernetes/kubelet.conf \
#        --container-runtime=containerd ...

# kubelet logs
journalctl -u kubelet -n 50

# Check kubelet status
systemctl status kubelet
systemctl restart kubelet  # Restart kubelet
```

**Q: kubelet can't reach API Server - what happens?**

```
Kubelet can't reach API Server:

Existing pods:
✓ Keep running (kubelet has local cache)
✓ Container restarts still work
✓ Health checks still work

New/updates:
✗ Can't get new pods from API Server
✗ Can't update status back to API Server
✗ Pod looks "Unknown" in kubectl
✗ Can't read secrets/configmaps changes

Kubelet queue:
- kubelet keeps pods running based on local cache
- Acts as standalone node briefly
- Once API Server back: syncs everything

After API Server recovers:
✓ kubelet syncs with API Server
✓ Reports all pod statuses
✓ Accepts new pods
✓ Updates secrets/configmaps
```

---

### B. KUBE-PROXY (Network Routing)

**Q: What does kube-proxy do?**

```
kube-proxy = Network rules on each node
├── Watches: Service definitions
├── Maintains: iptables rules (Linux netfilter)
├── Routes: Traffic from service IP to pod IP
├── Distributes: Load balances across pods
└── DNS: Works with CoreDNS for service discovery

Example:
Service: my-service.default.svc.cluster.local:3000
Pods: 10.0.0.1:3000, 10.0.0.2:3000, 10.0.0.3:3000

Pod tries to reach: my-service:3000
↓
kube-proxy iptables rules intercept
↓
kube-proxy load balances to one of:
- 10.0.0.1:3000 (40% of time)
- 10.0.0.2:3000 (30% of time)
- 10.0.0.3:3000 (30% of time)
↓
Routed pod responds back
```

**Q: How does DNS work in Kubernetes?**

```
Pod wants to reach: my-service
↓
Pod looks up DNS: nslookup my-service
↓
CoreDNS (running in kube-system):
"my-service in namespace default?
→ Service IP: 10.96.0.1"
↓
Pod: "Got it, now reach 10.96.0.1:80"
↓
kube-proxy iptables:
"10.96.0.1 is service, redirect to pods"
↓
Randomly pick one pod: 10.0.0.15:3000
↓
Pod responds

Fully qualified:
my-service.default.svc.cluster.local
├── my-service = service name
├── default = namespace
├── svc = service keyword
└── cluster.local = cluster domain
```

**Q: Test DNS from pod**

```bash
# Exec into pod
kubectl exec -it my-pod -- /bin/sh

# Inside pod:
nslookup my-service
# Output:
# Name: my-service.default.svc.cluster.local
# Address: 10.96.0.1

nslookup my-service.other-namespace
# Different namespace

nslookup my-service.default.svc.cluster.local
# Fully qualified

# Test connectivity
wget -O - http://my-service:80

# Check DNS config
cat /etc/resolv.conf
# Output:
# search default.svc.cluster.local svc.cluster.local cluster.local
# nameserver 10.96.0.10  (CoreDNS IP)
```

**Q: Service to pod communication flow**

```
┌──────────────────────────────────────────────────┐
│ Client Pod                                       │
│ IP: 10.0.0.1                                    │
└────────────┬─────────────────────────────────────┘
             │
             │ Tries to reach: my-service:3000
             │
             ↓
    ┌─────────────────────┐
    │  CoreDNS (pod)      │
    │  Resolves:          │
    │  my-service →       │
    │  10.96.0.1 (VIP)    │
    └────────┬────────────┘
             │
             ↓
    ┌─────────────────────────────────────┐
    │ kube-proxy (iptables on node)        │
    │ Rule: 10.96.0.1:3000 →              │
    │ Load balance to backends:            │
    │ • 10.0.0.10:3000 (Pod 1)            │
    │ • 10.0.0.11:3000 (Pod 2)            │
    │ • 10.0.0.12:3000 (Pod 3)            │
    └────────┬──────────────────────────────┘
             │
      Pick random pod (Pod 2)
             │
             ↓
    ┌──────────────────────┐
    │ Pod 2                │
    │ IP: 10.0.0.11        │
    │ Container running    │
    └──────────────────────┘
```

---

### C. CONTAINER RUNTIME (Docker, containerd)

**Q: What is Container Runtime?**

```
Container Runtime = Software that runs containers
├── Options: Docker, containerd, CRI-O, runc
├── Manages: Container lifecycle
├── Creates: Image layers, container, filesystems
├── Executes: Processes inside containers
├── Monitors: Container health
└── Interface: kubelet talks via CRI (Container Runtime Interface)

CRI = Container Runtime Interface
├── Standardized interface
├── kubelet doesn't care about specific runtime
├── As long as it implements CRI
├── Can swap runtimes without changing kubelet
```

**Q: Docker vs containerd - which is better?**

```
Docker:
✓ Most popular (everyone knows it)
✓ Full-featured (build, compose, etc.)
✗ Heavy (includes extras not needed for K8s)
✗ Slower startup (more overhead)
✓ Good for development

containerd:
✓ Lightweight (only runtime, no build)
✓ Fast (minimal overhead)
✓ K8s native (built for K8s)
✓ Lower memory footprint
✗ Less feature-complete
✓ Industry standard (Docker, K8s recommend)

In Kubernetes:
→ Prefer: containerd (lighter, faster)
→ Still works: Docker (slightly slower)

Modern approach:
- Use Docker for local development
- Use containerd in production
```

**Q: Kubelet talks to container runtime - how?**

```
Kubelet → Container Runtime (via CRI gRPC)

kubelet (on node):
1. Watches pod spec from API Server
2. "I need to start container myapp:v1"
3. Calls container runtime via CRI
   → "Create container from image myapp:v1"
4. Container runtime:
   - Pulls image (if not local)
   - Creates container
   - Starts container
5. Kubelet monitors via CRI
   - Is container running?
   - What's its PID?
   - How much memory/CPU?
6. Reports back to API Server
   "Pod is Running"

No direct Docker commands!
Instead: kubelet ← (CRI) → container runtime
         ← standardized interface →
```

**Q: Docker isn't installed - what happens?**

```
Kubelet tries to create container:
↓
Calls container runtime (Docker/containerd)
↓
Container runtime not available:
✗ Pod creation fails
✗ Pod status: ImagePullBackOff or similar
✗ Pod stuck in pending/failed state

Error in kubelet logs:
"Failed to get container runtime:
 socket /var/run/docker.sock not found"

Fix:
1. Install Docker or containerd
2. Start the service
3. kubelet automatically reconnects
4. Pods start running
```

---

## 3️⃣ POD CREATION WORKFLOW (All Components Together)

**Q: Walk through creating a pod - what happens at each layer?**

```
Step 1: User runs kubectl
━━━━━━━━━━━━━━━━━━━━━━━━━
$ kubectl create deployment myapp --image=myapp:v1 --replicas=3

Step 2: kubectl talks to API Server
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
kubectl reads kubeconfig:
- API Server address: https://10.0.0.1:6443
- Credentials: certificate + key

Sends: POST /apis/apps/v1/namespaces/default/deployments
Body: {name: myapp, replicas: 3, image: myapp:v1}

Step 3: API Server validates & authenticates
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
API Server:
1. Authenticate: "Is this kubectl cert valid?"
2. Authorize: "Does this user have permission?"
3. Validate: "Is the YAML correct?"
4. All pass ✓

Step 4: API Server stores in etcd
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
etcd:
/kubernetes.io/deployments/default/myapp → {replicas: 3, ...}

Step 5: Deployment Controller watches
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Deployment Controller sees:
"New deployment: myapp, desired 3 replicas"

Creates: ReplicaSet
"Maintain 3 replicas of myapp"

Step 6: ReplicaSet Controller watches
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ReplicaSet sees: "Need 3 pods"
Current: 0 pods

Creates: 3 pod definitions
API Server stores in etcd:
/kubernetes.io/pods/default/myapp-xyz-1
/kubernetes.io/pods/default/myapp-xyz-2
/kubernetes.io/pods/default/myapp-xyz-3

Step 7: Scheduler watches
━━━━━━━━━━━━━━━━━━━━━━
Scheduler sees: 3 pods with no nodeName

Evaluates nodes:
- Node 1: 40% utilized → score 8
- Node 2: 30% utilized → score 9 (best)
- Node 3: 50% utilized → score 7

Assigns:
Pod 1 → Node 2
Pod 2 → Node 1
Pod 3 → Node 3

Updates etcd:
myapp-xyz-1: nodeName = node2
myapp-xyz-2: nodeName = node1
myapp-xyz-3: nodeName = node3

Step 8: Kubelet on each node watches
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
kubelet on node1:
"I have a new pod: myapp-xyz-2"

Calls container runtime:
"Start container: myapp:v1"

Container runtime:
- Pull image (docker pull myapp:v1)
- Create container
- Mount filesystem
- Start container
- Monitor health

Kubelet reports to API Server:
"Pod myapp-xyz-2: Running"
"Container ready"

Step 9: kube-proxy sets up networking
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
If service created:
myapp-service: Cluster IP: 10.96.0.5

kube-proxy on each node:
"Traffic to 10.96.0.5 load balance to pods:
10.0.0.10, 10.0.0.11, 10.0.0.12"

Creates iptables rules

Step 10: Done!
━━━━━━━━━
$ kubectl get deployment
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
myapp   3/3     3            3           5s

$ kubectl get pods
NAME                    READY   STATUS    RESTARTS   AGE
myapp-xyz-1            1/1     Running   0          5s
myapp-xyz-2            1/1     Running   0          5s
myapp-xyz-3            1/1     Running   0          5s
```

---

## 4️⃣ CLUSTER COMMUNICATION ARCHITECTURE

```
All cluster communication happens via API Server:

kubectl
  ↓ REST API calls
API Server (port 6443)
  ↓ stores/reads
etcd (port 2379)

Scheduler
  ↓ watches pods
API Server
  ↓ reads pod specs

Kubelet
  ↓ watches pod assignments
API Server
  ↓ reports pod status

Controller Manager
  ↓ watches deployments/statefulsets/jobs
API Server
  ↓ creates pods as needed

kube-proxy
  ↓ watches services/endpoints
API Server
  ↓ maintains network rules

Everything flows through API Server!
```

---

## 5️⃣ COMMON ISSUES & TROUBLESHOOTING

**API Server down:**
```
❌ kubectl commands fail
❌ Can't create/delete anything
✓ Existing pods keep running
✓ kubelet doesn't panic
Fix: Restart API Server
```

**etcd down:**
```
❌ Entire cluster broken
❌ API Server can't store anything
❌ Scheduler can't assign
❌ Controllers can't regulate
✓ Existing pods keep running
Fix: Restore etcd from backup (CRITICAL!)
```

**Scheduler broken:**
```
❌ New pods stuck in "Pending"
❌ No new pods can be scheduled
✓ Existing pods keep running
✓ Kubelet still manages them
Fix: Restart scheduler
```

**Kubelet down on Node-1:**
```
❌ Pods on Node-1 stop
❌ Can't start new containers
✓ API Server knows (node status NotReady)
✓ Controller manager tries to reschedule pods
Fix: Restart kubelet or node
```

**kube-proxy down:**
```
❌ Service DNS still works (CoreDNS)
❌ Load balancing breaks (traffic stuck)
✓ Service IPs exist but unreachable
Fix: Restart kube-proxy
```

**Container runtime down:**
```
❌ New pods can't start
❌ Existing containers stopped
❌ Node becomes NotReady
Fix: Restart container runtime (Docker/containerd)
```

---

## 🎯 INTERVIEW SUMMARY

**Q: Explain Kubernetes architecture**

> Control Plane manages cluster. API Server is the REST API endpoint - all operations go through it. It stores data in etcd (key-value database). Scheduler watches unassigned pods and assigns them to nodes. Controller Manager runs controllers that maintain desired state. Worker Nodes run applications. Kubelet on each node manages containers. kube-proxy maintains network rules for service routing. I've managed multi-node clusters with this architecture handling production workloads.

**Q: What happens when API Server is down?**

> kubectl commands fail - can't create/delete anything. But existing pods keep running on nodes because kubelet has cached the pod specs. When API Server comes back up, kubelet syncs and reports status. Stored in etcd, so no data loss.

**Q: Why is etcd critical?**

> etcd stores all cluster state - deployments, pods, services, secrets. Losing etcd means losing entire cluster configuration. Always backup etcd. I've done disaster recovery - restore etcd from backup, cluster comes back to normal.

**Q: How do pods get their IP addresses?**

> Scheduler assigns pod to node. kubelet creates container. Container runtime attaches to network plugin (Calico, Flannel). Network plugin assigns IP from pod CIDR range. kube-proxy sets up iptables rules for service routing.

**Q: What does kube-proxy do?**

> Maintains iptables rules on each node. When pod tries to reach service, kube-proxy intercepts and load balances to one of the pods behind service. DNS (CoreDNS) resolves service name to service IP. kube-proxy does the actual routing.

