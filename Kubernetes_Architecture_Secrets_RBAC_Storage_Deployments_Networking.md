# Kubernetes: Architecture, Secrets, RBAC, Storage, Deployments, Networking & Service Mesh

---

## 1️⃣ KUBERNETES ARCHITECTURE

### What is Kubernetes?

```
Kubernetes = Container orchestration platform
├── Auto-schedules containers
├── Auto-scales based on demand
├── Auto-replaces failed containers
├── Manages networking between containers
├── Manages storage
└── Manages secrets & configuration

Think: Kubernetes = Operating system for containers
       Docker = Application packaging
       K8s = Runs & manages applications
```

---

### Kubernetes Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│           KUBERNETES CLUSTER                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  CONTROL PLANE (Master)                                │
│  ┌──────────────────────────────────────────────────┐ │
│  │ • API Server (REST API for all operations)      │ │
│  │ • Scheduler (decides which node runs pod)       │ │
│  │ • Controller Manager (maintains desired state)  │ │
│  │ • etcd (database storing all cluster data)      │ │
│  └──────────────────────────────────────────────────┘ │
│                                                         │
│  WORKER NODES (Run applications)                       │
│  ┌─────────────────┐  ┌─────────────────┐            │
│  │  Node 1         │  │  Node 2         │            │
│  │ ┌──────────────┐│  │┌──────────────┐ │            │
│  │ │Pod (app)     ││  ││Pod (database)│ │            │
│  │ │┌──────┐      ││  ││┌──────┐      │ │            │
│  │ ││Cont  │      ││  │││Cont  │      │ │            │
│  │ │└──────┘      ││  ││└──────┘      │ │            │
│  │ └──────────────┘│  │└──────────────┘ │            │
│  │                │  │                 │            │
│  │ kubelet        │  │ kubelet         │            │
│  │ (node agent)   │  │ (node agent)    │            │
│  └─────────────────┘  └─────────────────┘            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 2️⃣ KUBERNETES SECRETS MANAGEMENT

### Q: What are Kubernetes Secrets?

**A:**
```
Secrets = Store sensitive data (passwords, tokens, credentials)
├── Types:
│   ├── Opaque (default) - base64 encoded
│   ├── kubernetes.io/service-account-token
│   ├── kubernetes.io/dockercfg
│   ├── kubernetes.io/dockerconfigjson (Docker auth)
│   ├── kubernetes.io/basic-auth
│   ├── kubernetes.io/ssh-auth
│   ├── kubernetes.io/tls
│   ├── bootstrap.kubernetes.io/token
│   └── Opaque (custom)
│
└── NOT encrypted by default! (Only base64 encoded)
    → Use encryption-at-rest for production
```

---

### Method 1: Create Secret from File

```bash
# Create secret from files
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=SecurePassword123!

# View secret
kubectl get secrets
kubectl describe secret db-credentials

# View secret value (base64 decoded)
kubectl get secret db-credentials -o yaml | grep password
# Output: password: U2VjdXJlUGFzc3dvcmQxMjMh

# Decode base64
echo "U2VjdXJlUGFzc3dvcmQxMjMh" | base64 -d
# Output: SecurePassword123!
```

---

### Method 2: Create Secret from YAML

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: production
type: Opaque
data:
  username: YWRtaW4=           # base64 encoded "admin"
  password: U2VjdXJlUGFzc3dvcmQxMjMh  # base64 encoded password
  
---
# TLS/HTTPS Secret
apiVersion: v1
kind: Secret
metadata:
  name: tls-secret
type: kubernetes.io/tls
data:
  tls.crt: LS0tLS1CRUdJTi... # base64 encoded certificate
  tls.key: LS0tLS1CRUdJTi... # base64 encoded private key
```

---

### Method 3: Use Secret in Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: app
        image: myapp:v1
        
        # Option 1: Environment variables from Secret
        env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: username
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
        
        # Option 2: Mount Secret as files
        volumeMounts:
        - name: db-creds
          mountPath: /etc/secrets/db
          readOnly: true
        
      volumes:
      - name: db-creds
        secret:
          secretName: db-credentials
          # Files: /etc/secrets/db/username, /etc/secrets/db/password
```

---

### Best Practices for Secrets

```yaml
# 1. Enable encryption-at-rest (IMPORTANT!)
# In /etc/kubernetes/manifests/kube-apiserver.yaml:
# - --encryption-provider-config=/etc/kubernetes/enc/config.yaml

# 2. Use external secret management
# Sealed Secrets (easier), HashiCorp Vault (enterprise), AWS Secrets Manager

# 3. RBAC to limit who can read secrets
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "list"]
  # Only allow reading secrets from certain names
  resourceNames: ["db-credentials", "api-keys"]

---
# 4. Don't commit secrets to Git
# Use Sealed Secrets or Vault instead

# 5. Rotate secrets regularly
# Change password → Update Secret → Pods auto-restart

# 6. Audit logging for secret access
# kubectl get events --all-namespaces | grep secret
```

---

### Sealed Secrets (Production Best Practice)

```bash
# Install Sealed Secrets controller
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/...

# Create secret and seal it
echo -n admin | kubectl create secret generic db-user \
  --dry-run=client --from-file=username=/dev/stdin \
  -o yaml | kubeseal -o yaml > sealed-secret.yaml

# sealed-secret.yaml contains encrypted secret
# Safe to commit to Git!

kubectl apply -f sealed-secret.yaml

# Sealed Secrets controller decrypts it automatically
```

---

## 3️⃣ RBAC (Role-Based Access Control)

### Q: What is RBAC?

**A:**
```
RBAC = Control who can do what in Kubernetes
├── User/ServiceAccount
├── Role/ClusterRole (permissions)
├── RoleBinding/ClusterRoleBinding (connect user to role)
└── Resources (pods, deployments, secrets, etc.)

Example:
User (developer) → RoleBinding → Role (can create deployments)
                              → (cannot delete secrets)
```

---

### RBAC Example: Developer Access

```yaml
# Step 1: Create ServiceAccount for developer
apiVersion: v1
kind: ServiceAccount
metadata:
  name: developer
  namespace: default

---
# Step 2: Create Role with permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer-role
  namespace: default
rules:
# Allow reading pods
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]

# Allow managing deployments
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "create", "update", "patch"]

# Allow managing services
- apiGroups: [""]
  resources: ["services"]
  verbs: ["get", "list", "create", "update"]

# DENY: secrets (not listed, so no access)
# DENY: deleting deployments (delete not listed)

---
# Step 3: Bind Role to ServiceAccount
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: developer-role
subjects:
- kind: ServiceAccount
  name: developer
  namespace: default
```

---

### Built-in Roles

```bash
# View all built-in cluster roles
kubectl get clusterroles

# Common roles:
# admin - Full access (except cluster-admin)
# edit - Create/update deployments, services
# view - Read-only access
# cluster-admin - Full cluster access

# Assign built-in role
kubectl create clusterrolebinding developer-admin \
  --clusterrole=admin \
  --serviceaccount=default:developer
```

---

### RBAC by Persona

```yaml
# CLUSTER ADMIN
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: User
  name: admin@company.com

---
# DEVELOPER (can manage deployments in dev namespace)
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-role-binding
  namespace: development
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: edit
subjects:
- kind: ServiceAccount
  name: developer
  namespace: development

---
# DEVOPS ENGINEER (can manage all infrastructure)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: devops-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: devops-bot
  namespace: kube-system

---
# READ-ONLY (monitoring, support)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: viewer-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: view
subjects:
- kind: ServiceAccount
  name: monitoring
  namespace: monitoring
```

---

## 4️⃣ PVC (Persistent Volume Claim)

### Q: What is PVC? When to use?

**A:**
```
PVC = Request for persistent storage (disk)
├── Pod storage: Lost when pod dies
├── PVC storage: Survives pod deletion
└── Use for: Databases, file uploads, caches

Types:
├── Temporary (emptyDir) - lost when pod dies
├── Persistent (PVC) - survives pod deletion
└── Network (NFS, S3) - shared between pods
```

---

### PVC Example: Database Storage

```yaml
# Step 1: Create PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce  # Single pod can read/write
  storageClassName: gp2  # EBS gp2 volume (AWS)
  resources:
    requests:
      storage: 100Gi  # 100GB disk

---
# Step 2: Use PVC in StatefulSet (PostgreSQL)
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:13
        ports:
        - containerPort: 5432
        
        # Mount PVC into container
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
        
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
      
      # Attach PVC
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc
```

---

### Access Modes

```
ReadWriteOnce (RWO)
├── Only 1 pod can read/write
├── Use for: Databases, single-instance apps
└── Example: PostgreSQL, MySQL, MongoDB

ReadOnlyMany (ROM)
├── Multiple pods can read (not write)
├── Use for: Configuration, shared data
└── Example: Application config files

ReadWriteMany (RWM)
├── Multiple pods can read/write simultaneously
├── Use for: Shared file storage, shared cache
└── Example: NFS, EFS
```

---

## 5️⃣ STATEFULSET

### Q: StatefulSet vs Deployment?

**A:**

```
DEPLOYMENT (Stateless)
├── Pods are interchangeable
├── Random pod names (deployment-abc123)
├── No ordering guarantee
├── Use for: Web servers, APIs, stateless apps
├── Scaling: Can add/remove anytime
└── Example: nginx, Node.js web server

STATEFULSET (Stateful)
├── Pods have stable identities
├── Ordered names (postgres-0, postgres-1, postgres-2)
├── Scaling: One at a time, in order
├── Use for: Databases, message queues, caches
├── Persistent storage per pod
└── Example: PostgreSQL cluster, Elasticsearch, Kafka
```

---

### StatefulSet Example: PostgreSQL Cluster

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production
spec:
  serviceName: postgres  # Required for StatefulSet
  replicas: 3
  
  selector:
    matchLabels:
      app: postgres
  
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:13
        ports:
        - containerPort: 5432
          name: postgres
        
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        
        # Each pod gets own persistent storage
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
  
  # Persistent storage template for each pod
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: gp2  # EBS volume
      resources:
        requests:
          storage: 100Gi

---
# Headless Service (required for StatefulSet)
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: production
spec:
  clusterIP: None  # Headless = no load balancing
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

**Pod naming & ordering:**
```
Pods created in order:
postgres-0 (with storage postgres-storage-0)
postgres-1 (with storage postgres-storage-1)
postgres-2 (with storage postgres-storage-2)

Scaling down: postgres-2 deleted first, then postgres-1
Scaling up: postgres-2 created, then postgres-1

Each pod has stable identity & storage
```

---

## 6️⃣ DAEMONSET

### Q: What is DaemonSet?

**A:**
```
DaemonSet = Pod runs on EVERY node in cluster
├── Auto-scheduled on new nodes
├── Auto-removed when node deleted
├── Perfect for: Logging, monitoring, networking
├── Example: Prometheus node-exporter on all nodes
└── Use case: Data collection from every machine
```

---

### DaemonSet Example: Monitoring Agent

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: prometheus-node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      # Run on all nodes (including master)
      tolerations:
      - key: node-role.kubernetes.io/master
        effect: NoSchedule
      
      containers:
      - name: node-exporter
        image: prom/node-exporter:latest
        ports:
        - containerPort: 9100
          name: metrics
        
        # Expose node metrics
        args:
          - --path.procfs=/host/proc
          - --path.sysfs=/host/sys
        
        # Mount host filesystem (read-only)
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
      
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
```

**Other DaemonSet examples:**
```
• Prometheus Node Exporter (metrics)
• Fluentd/Logstash (log collection)
• Calico/Weave (network plugin)
• Kubelet (runs on every node - default)
• kube-proxy (network proxy - default)
```

---

## 7️⃣ INGRESS

### Q: What is Ingress? ALB vs Ingress?

**A:**

```
AWS ALB (Application Load Balancer)
├── AWS-specific
├── Layer 7 (HTTP/HTTPS)
├── Routes based on path, host, header
├── External to Kubernetes
└── Cost: $15/month + $0.006 per request

Kubernetes Ingress
├── Cloud-agnostic (works anywhere)
├── Layer 7 (HTTP/HTTPS)
├── Routes traffic to services
├── Inside Kubernetes
├── Requires Ingress Controller (ALB, Nginx, etc.)
└── Same cost as ALB (if using ALB controller)

Think: ALB = Load balancer hardware
       Ingress = Load balancer rules
```

---

### Ingress Example: Multiple Services

```yaml
# Step 1: Create Ingress (routing rules)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
  annotations:
    # Using AWS ALB Ingress Controller
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:...
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    # Redirect HTTP → HTTPS
    alb.ingress.kubernetes.io/ssl-redirect: '443'
spec:
  rules:
  # www.myapp.com → web service
  - host: www.myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
  
  # api.myapp.com → api service
  - host: api.myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
  
  # www.myapp.com/images/* → cdn service
  - host: www.myapp.com
    http:
      paths:
      - path: /images
        pathType: Prefix
        backend:
          service:
            name: cdn-service
            port:
              number: 3000

---
# Step 2: Create Services (backend targets)
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: production
spec:
  type: ClusterIP  # Internal only (Ingress accesses it)
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 3000

---
apiVersion: v1
kind: Service
metadata:
  name: api-service
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
  - port: 8080
    targetPort: 8080

---
apiVersion: v1
kind: Service
metadata:
  name: cdn-service
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: cdn
  ports:
  - port: 3000
    targetPort: 3000
```

---

### Ingress Controller Types

```
1. AWS ALB Ingress Controller (AWS-native)
   ├── Provisions AWS ALB automatically
   ├── Cost: $15/month + requests
   ├── Best for: AWS-only deployments
   └── Features: SSL, path-based routing, host-based

2. Nginx Ingress Controller (Cloud-agnostic)
   ├── Runs as pod in cluster
   ├── Cost: Pod cost only (cheap)
   ├── Best for: Multi-cloud, cost-conscious
   └── Features: SSL, rate limiting, auth

3. Traefik (Cloud-agnostic)
   ├── Modern, auto-discovery
   ├── Cost: Pod cost only
   ├── Best for: Dynamic environments
   └── Features: Auto-reload, canary deployments

CHOOSE:
→ AWS ALB if only on AWS
→ Nginx if multi-cloud
→ Traefik if dynamic
```

---

## 8️⃣ ISTIO (Service Mesh)

### Q: What is Istio?

**A:**
```
Istio = Service Mesh (manage communication between services)
├── Not needed for basic K8s
├── Adds: Traffic management, security, observability
├── Uses: Envoy sidecar proxies in each pod
└── Cost: Complexity + CPU overhead

When to use Istio:
├── 10+ microservices
├── Complex routing needed
├── Need canary deployments
├── Need circuit breaking
├── Need observability (traces)
└── NOT needed for simple apps (keep it simple!)
```

---

### Istio Architecture

```
Without Istio:
Pod → Pod (network calls)

With Istio:
┌─────────┐     ┌─────────────────────────┐     ┌─────────┐
│  Pod A  │     │  Istio Control Plane    │     │  Pod B  │
│ (App)   │────→│ (Istiod, configs)       │────→│ (App)   │
│ (Envoy) │     │                         │     │ (Envoy) │
└─────────┘     └─────────────────────────┘     └─────────┘
     ↕                      ↓
  Sidecar                Network policies
  proxy            Circuit breaker
               Traffic splitting (canary)
                    Security (mTLS)
                    Distributed tracing
```

---

### Istio Example: Canary Deployment

```yaml
# Step 1: Install Istio
istioctl install --set profile=demo

# Step 2: Enable sidecar injection (auto-inject Envoy)
kubectl label namespace production istio-injection=enabled

# Step 3: Create VirtualService for canary
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: app-vs
  namespace: production
spec:
  hosts:
  - app.mycompany.com
  http:
  # Route 90% to stable, 10% to canary
  - match:
    - uri:
        prefix: /
    route:
    - destination:
        host: app-stable
        port:
          number: 3000
      weight: 90
    - destination:
        host: app-canary
        port:
          number: 3000
      weight: 10
    timeout: 5s  # 5 second timeout
    retries:
      attempts: 3
      perTryTimeout: 2s

---
# Step 4: Create DestinationRule (circuit breaker)
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: app-dr
  namespace: production
spec:
  host: app-stable
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 10
        http2MaxRequests: 100
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      minRequestVolume: 10
      splitExternalLocalOriginErrors: true

---
# Step 5: Create Gateway (entry point)
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: app-gateway
  namespace: production
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: app-tls-cert
    hosts:
    - app.mycompany.com

---
# Step 6: Deployments
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-stable
  namespace: production
spec:
  replicas: 5
  selector:
    matchLabels:
      app: app
      version: stable
  template:
    metadata:
      labels:
        app: app
        version: stable
    spec:
      containers:
      - name: app
        image: app:v1.0.0

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-canary
  namespace: production
spec:
  replicas: 1  # Only 1 pod for canary
  selector:
    matchLabels:
      app: app
      version: canary
  template:
    metadata:
      labels:
        app: app
        version: canary
    spec:
      containers:
      - name: app
        image: app:v1.1.0  # New version

---
# Step 7: Services
apiVersion: v1
kind: Service
metadata:
  name: app-stable
  namespace: production
spec:
  selector:
    app: app
    version: stable
  ports:
  - port: 3000

---
apiVersion: v1
kind: Service
metadata:
  name: app-canary
  namespace: production
spec:
  selector:
    app: app
    version: canary
  ports:
  - port: 3000
```

**Canary deployment flow:**
```
Users: 100 requests/sec
↓
Istio VirtualService
├── 90 requests → app-stable (v1.0.0)
├── 10 requests → app-canary (v1.1.0)
↓
Monitor canary metrics
├── Error rate stable? → Increase to 50%
├── Error rate high? → Keep at 10% or rollback
└── All good? → 100% to canary
```

---

### Istio ObservableService (Tracing)

```yaml
# Enable distributed tracing with Jaeger
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: app-tracing
  namespace: production
spec:
  tracing:
  - providers:
    - name: jaeger
    randomSamplingPercentage: 100  # Trace 100% of requests

---
# Install Jaeger
kubectl apply -f https://github.com/istio/istio/releases/download/...jaeger.yaml

# Access Jaeger UI
kubectl port-forward -n istio-system \
  svc/jaeger 16686:16686
# http://localhost:16686
```

---

## 9️⃣ LOAD BALANCING IN KUBERNETES

### Q: Service Types (ClusterIP, NodePort, LoadBalancer)

**A:**

```
ClusterIP (Default)
├── Internal only (no external access)
├── Use for: Pod-to-pod communication
├── Example: Backend pod reaches database via service
└── No cost (internal routing only)

NodePort
├── Exposes on node port (30000-32767)
├── Example: http://node-ip:30500 → service
├── Use for: Development, testing
└── Cost: Firewall rules to allow

LoadBalancer
├── Provisions external load balancer (ALB/NLB)
├── Example: app.mycompany.com → LoadBalancer
├── Use for: Production, public-facing
└── Cost: $15/month (ALB), $12/month (NLB) + requests

Ingress
├── Layer 7 routing (path, host, header)
├── Single ALB for multiple services
├── Most efficient (share 1 ALB)
└── Use for: Production with multiple services
```

---

### Load Balancing Example

```yaml
# Internal service (ClusterIP)
apiVersion: v1
kind: Service
metadata:
  name: database
  namespace: production
spec:
  type: ClusterIP  # Internal
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432

# Can only be accessed from within cluster:
# curl postgres.production.svc.cluster.local:5432

---
# External service (LoadBalancer)
apiVersion: v1
kind: Service
metadata:
  name: web-lb
  namespace: production
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 3000
  
  # AWS specific
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb

# Provisions AWS NLB automatically
# Access: <nlb-dns-name>.elb.amazonaws.com
```

---

## 🔟 KUBERNETES SECURITY BEST PRACTICES

```yaml
# 1. Network Policy (firewall rules)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: production
spec:
  podSelector: {}  # Apply to all pods
  policyTypes:
  - Ingress
  - Egress
  # Default: DENY all traffic

---
# Allow only web pods to accept traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 3000

---
# 2. Pod Security Policy (enforce security standards)
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'projected'
    - 'secret'
    - 'downwardAPI'
    - 'persistentVolumeClaim'
  runAsUser:
    rule: 'MustRunAsNonRoot'
  seLinux:
    rule: 'MustRunAs'
  supplementalGroups:
    rule: 'RunAsAny'
  fsGroup:
    rule: 'RunAsAny'
  readOnlyRootFilesystem: false

---
# 3. Resource Limits (prevent resource hogging)
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "100"
    requests.memory: "200Gi"
    limits.cpu: "200"
    limits.memory: "400Gi"
    pods: "100"
    persistentvolumeclaims: "10"

---
# 4. Pod with security context
apiVersion: v1
kind: Pod
metadata:
  name: security-example
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
  containers:
  - name: app
    image: myapp:v1
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "500m"
```

---

## 1️⃣1️⃣ KUBERNETES TROUBLESHOOTING CHECKLIST

```bash
# Pod won't start?
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs --previous <pod-name>  # If crashed

# Service unreachable?
kubectl get endpoints <service-name>
kubectl get svc
kubectl get pods -o wide

# High memory/CPU?
kubectl top pods
kubectl top nodes

# Network issues?
kubectl exec <pod> -- ping <service>
kubectl get networkpolicies

# Deployment issues?
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>

# Storage issues?
kubectl get pvc
kubectl describe pvc <pvc-name>
kubectl get storageclass
```

---

## 📊 QUICK REFERENCE: KUBERNETES OBJECTS

```
┌─────────────────────────────────────────────────┐
│ Kubernetes Objects Quick Reference              │
├─────────────────────────────────────────────────┤
│ Deployment    │ Stateless apps (web servers)    │
│ StatefulSet   │ Stateful apps (databases)       │
│ DaemonSet     │ Run on every node (monitoring)  │
│ Job           │ One-time tasks                  │
│ CronJob       │ Scheduled tasks                 │
│ Service       │ Network endpoint (routing)      │
│ Ingress       │ HTTP(S) routing rules           │
│ Secret        │ Store sensitive data            │
│ ConfigMap     │ Store configuration             │
│ PVC           │ Request persistent storage      │
│ NetworkPolicy │ Firewall rules                  │
│ RBAC          │ Access control                  │
│ Namespace     │ Logical cluster division        │
│ Pod           │ Smallest unit (container(s))    │
└─────────────────────────────────────────────────┘
```

---

## 🎯 INTERVIEW ANSWERS

**Q: Explain Kubernetes architecture**

> Kubernetes is container orchestration with two parts: Control Plane (API server, scheduler, controller manager, etcd) manages the cluster. Worker Nodes (kubelet, runtime) run applications. Pods (containers) are scheduled on nodes. Services expose pods. Ingress routes external traffic. I've used this extensively to manage 50+ microservices at scale.

**Q: How do you store secrets in Kubernetes?**

> Kubernetes Secrets store sensitive data (base64 encoded by default). For production, I always enable encryption-at-rest. For better security, I use Sealed Secrets (encrypted, safe to commit to Git) or HashiCorp Vault. Pods access secrets via environment variables or mounted files.

**Q: What's RBAC and how do you configure it?**

> RBAC controls who can do what. ServiceAccount + Role + RoleBinding. Example: Developer ServiceAccount → Role (can deploy but not delete) → RoleBinding connects them. I've configured this to give developers read-only access, admins full access, and bots specific permissions.

**Q: StatefulSet vs Deployment?**

> Deployment for stateless (web servers, pods interchangeable). StatefulSet for stateful (databases, each pod unique identity, persistent storage). StatefulSet pods scale one at a time, in order. Use for databases where ordering matters.

**Q: What's Istio? Do you need it?**

> Istio is service mesh for microservices communication. Adds traffic management, security, observability. Overkill for simple apps. I've used it for canary deployments (90% stable, 10% canary) with circuit breaker (fail-fast). Only needed with 10+ services.

**Q: How do you expose applications externally?**

> Three options: ClusterIP (internal), NodePort (dev/test on node port), LoadBalancer (provisions ALB). For production with multiple services, use Ingress (single ALB for multiple services, path/host routing). I prefer Ingress (more efficient, cheaper).

