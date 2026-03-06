# Kubernetes Networking: Ingress, Istio & Service Mesh Deep Dive

---

## 1️⃣ KUBERNETES NETWORKING FUNDAMENTALS

### How Kubernetes Networking Works

```
Pod-to-Pod Communication (Same Cluster):
┌──────────────┐                ┌──────────────┐
│  Pod A       │                │  Pod B       │
│ 10.0.0.10    │                │ 10.0.0.20    │
└──────┬───────┘                └──────┬───────┘
       │                                │
       └────── CNI Plugin ──────────────┘
            (Calico/Flannel/Weave)
            Creates virtual network
            Manages IP assignment
            Ensures routing

Result: Pod A → 10.0.0.20 (Pod B) ✓

Pod to External World:
┌──────────────┐
│  Pod A       │
│ 10.0.0.10    │
└──────┬───────┘
       │
       ↓
    kube-proxy (iptables rules)
    Network policies (firewall)
       │
       ↓
    Node network (usually private)
       │
       ↓
    External network
```

---

### Kubernetes Network Models

```
1. POD NETWORK
   └── Unique IP per pod
   └── Pods communicate directly (by IP)
   └── Provided by CNI plugin (Calico, Flannel, etc.)

2. SERVICE NETWORK  
   └── Virtual IPs (ClusterIP)
   └── kube-proxy load balances to pods
   └── DNS resolution (CoreDNS)

3. EXTERNAL NETWORK (Ingress/LoadBalancer)
   └── External load balancer (ALB, NLB)
   └── Routes external traffic to services
   └── Provides HTTPS/TLS termination
```

---

## 2️⃣ KUBERNETES SERVICES (Internal Networking)

### Service Types

```
1. ClusterIP (Default)
   ├── Internal only (no external access)
   ├── Example: Internal database, backend API
   ├── IP: 10.96.0.5 (virtual, within cluster)
   ├── kube-proxy: Load balances to pods
   └── DNS: my-service.default.svc.cluster.local

2. NodePort
   ├── Exposes on node port (30000-32767)
   ├── Access: node-ip:nodeport
   ├── Example: kubectl port-forward, debugging
   ├── Not for production
   └── Every node gets same port number

3. LoadBalancer
   ├── Provisions external load balancer (ALB/NLB)
   ├── Access: external-dns:port
   ├── Example: Public API endpoint
   ├── Creates NodePort + external LB
   └── Each service = one LB (expensive)

4. ExternalName
   ├── Maps to external DNS (outside cluster)
   ├── Example: my-service → external.example.com
   ├── No load balancing
   └── Simple DNS CNAME
```

---

### Service Communication Flow

```yaml
# Example: Frontend pod calling backend service

apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: default
spec:
  type: ClusterIP  # Internal only
  selector:
    app: backend
  ports:
  - port: 8080      # Service port
    targetPort: 8080 # Pod port
  sessionAffinity: ClientIP

---
# Backend Pods
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: backend:v1
        ports:
        - containerPort: 8080
```

**Frontend Pod → Backend Service Flow:**

```
Frontend Pod:
  IP: 10.0.0.5
  Tries to reach: backend.default.svc.cluster.local:8080

Step 1: DNS Resolution
  ├── CoreDNS pod (running in kube-system)
  ├── Query: backend.default.svc.cluster.local?
  ├── Response: Service IP 10.96.0.1
  └── Frontend pod now knows: 10.96.0.1:8080

Step 2: Traffic Reaches Node Network
  ├── Frontend pod sends to 10.96.0.1:8080
  ├── kube-proxy intercepts (iptables rules)
  ├── Sees: 10.96.0.1 is a service
  ├── Load balances to backend pods:
  │   ├── 10.0.0.10:8080 (Pod 1)
  │   ├── 10.0.0.11:8080 (Pod 2)
  │   └── 10.0.0.12:8080 (Pod 3)
  └── Picks: 10.0.0.10 (round-robin or random)

Step 3: Pod Receives Traffic
  ├── Backend Pod 1 (10.0.0.10) receives connection
  ├── Container processes request
  ├── Sends response back
  └── Frontend pod gets response

Result: Frontend → Backend successful! ✓
```

---

### iptables Rules (What kube-proxy Creates)

```bash
# View iptables rules
sudo iptables -L -n | grep KUBE

# Example output shows:
# KUBE-SERVICES chain
#   -A KUBE-SERVICES -d 10.96.0.1/32 -p tcp -m tcp --dport 8080 \
#     -j KUBE-SVC-ABCD1234

# Load balancing rules
#   -A KUBE-SVC-ABCD1234 -m statistic --mode random --probability 0.33333333 \
#     -j KUBE-SEP-POD1
#   -A KUBE-SVC-ABCD1234 -m statistic --mode random --probability 0.50000000 \
#     -j KUBE-SEP-POD2
#   -A KUBE-SVC-ABCD1234 \
#     -j KUBE-SEP-POD3

# Service Endpoint rules
#   -A KUBE-SEP-POD1 -p tcp -m tcp -j DNAT --to-destination 10.0.0.10:8080
#   -A KUBE-SEP-POD2 -p tcp -m tcp -j DNAT --to-destination 10.0.0.11:8080
#   -A KUBE-SEP-POD3 -p tcp -m tcp -j DNAT --to-destination 10.0.0.12:8080

# How it works:
# Traffic to 10.96.0.1:8080 →
# Load balances to 10.0.0.10/11/12:8080 →
# Container responds
```

---

## 3️⃣ INGRESS (External HTTP/HTTPS Routing)

### What is Ingress?

```
Ingress = HTTP/HTTPS routing rules
├── Layer 7 (Application layer)
├── Requires: Ingress Controller (Nginx, ALB, Traefik)
├── Features: Path-based routing, host-based routing, TLS
├── One Ingress = One ALB (in AWS)
└── Cheaper than multiple LoadBalancer services
```

---

### Ingress Architecture

```
External Users
     ↓
  Internet
     ↓
Ingress Controller (Pod running on cluster)
├── Watches Ingress objects
├── Configures load balancer
├── Terminates TLS
└── Routes based on hostname/path
     ↓
  Service 1 (my-api:8080)
  Service 2 (my-web:80)
  Service 3 (cdn:3000)
     ↓
  Pod 1  Pod 2  Pod 3
```

---

### Ingress Example: Multiple Services

```yaml
# 1. Create Ingress Controller (usually pre-installed)
# kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/...

# 2. Create Services
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: production
spec:
  type: ClusterIP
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

---
# 3. Create Ingress (Routing Rules)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx  # Or "alb" for AWS ALB
  tls:
  - hosts:
    - api.myapp.com
    - www.myapp.com
    secretName: tls-secret  # TLS certificate
  
  rules:
  # www.myapp.com/* → web-service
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
  
  # api.myapp.com/* → api-service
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
  
  # www.myapp.com/static/* → cdn-service
  - host: www.myapp.com
    http:
      paths:
      - path: /static
        pathType: Prefix
        backend:
          service:
            name: cdn-service
            port:
              number: 3000
  
  # www.myapp.com/api/* → api-service (path-based)
  - host: www.myapp.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

---

### Traffic Flow Through Ingress

```
User Request: https://api.myapp.com/users

Step 1: DNS Resolution
  └── api.myapp.com → Ingress LoadBalancer IP (e.g., 34.56.78.90)

Step 2: HTTPS Connection
  ├── TLS handshake with Ingress Controller
  ├── Certificate verification (Let's Encrypt)
  └── Encrypted tunnel established

Step 3: HTTP Request (inside encrypted tunnel)
  GET /users HTTP/1.1
  Host: api.myapp.com

Step 4: Ingress Controller Routing Decision
  ├── Checks hostname: api.myapp.com
  ├── Finds matching rule:
  │   "api.myapp.com/* → api-service"
  └── Forwards to api-service (Service IP: 10.96.0.5:8080)

Step 5: kube-proxy Load Balancing
  ├── Receives request for service 10.96.0.5:8080
  ├── Selects backend pod: 10.0.0.20:8080
  └── Forwards request to pod

Step 6: Container Processes Request
  ├── Pod receives HTTP request
  ├── Application handles /users endpoint
  ├── Returns JSON response
  └── Pod sends response back

Step 7: Response Path (Reverse)
  ├── kube-proxy sees response
  ├── Routes back through service
  ├── Ingress Controller sees response
  ├── Encrypts with TLS
  └── Sends to user's browser

Result: User sees response ✓
```

---

### Ingress Controller Types

```
1. NGINX Ingress Controller
   ├── Open source, cloud-agnostic
   ├── Runs as pod in cluster
   ├── Cost: Pod resources only
   ├── Configuration: Annotations
   └── Best for: Self-hosted, multi-cloud

2. AWS ALB Ingress Controller (now: AWS Load Balancer Controller)
   ├── AWS-native
   ├── Provisions actual AWS ALB
   ├── Cost: $15/month + requests
   ├── Deep AWS integration
   └── Best for: AWS-only deployments

3. GCP Cloud Load Balancer
   ├── GCP-native
   ├── Provisions GCP load balancer
   ├── Integration with GCP services
   └── Best for: GCP deployments

4. Azure Application Gateway
   ├── Azure-native
   ├── Part of Azure ecosystem
   └── Best for: Azure deployments

5. Traefik
   ├── Modern, dynamic
   ├── Auto-discovery
   ├── Built-in Let's Encrypt
   └── Best for: Dynamic environments
```

---

### Ingress with AWS ALB Controller

```yaml
# Install AWS Load Balancer Controller
# helm repo add eks https://aws.github.io/eks-charts
# helm install aws-load-balancer-controller eks/aws-load-balancer-controller

# Ingress using AWS ALB
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
  annotations:
    # AWS ALB specific annotations
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:...
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: '443'
    alb.ingress.kubernetes.io/tags: Environment=production,Team=backend
    # Health check
    alb.ingress.kubernetes.io/healthcheck-path: /health
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: '15'
    alb.ingress.kubernetes.io/healthcheck-timeout-seconds: '5'
    alb.ingress.kubernetes.io/healthy-threshold-count: '2'
    alb.ingress.kubernetes.io/unhealthy-threshold-count: '2'
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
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
```

---

## 4️⃣ ISTIO (Service Mesh)

### What is Istio?

```
Istio = Service mesh for microservices communication
├── Layer: Application layer (L7)
├── Method: Envoy sidecar proxies (one per pod)
├── Features: Traffic management, security, observability
├── Overhead: CPU/Memory (all pods get sidecar)
└── Complexity: High (steep learning curve)

When to use:
✓ 10+ microservices (complex communication)
✓ Canary deployments (gradual rollout)
✓ Advanced traffic management (circuit breaker)
✓ Distributed tracing (debugging)
✓ mTLS (encryption between services)
✓ Rate limiting per service

NOT needed:
✗ Small apps (1-5 services)
✗ Simple deployments (rolling update fine)
✗ No complex traffic patterns
→ KISS: Keep It Simple!
```

---

### Istio Architecture

```
Without Istio:
Pod A → Pod B (direct network)

With Istio:
Pod A                Pod B
(app)    →    Envoy Proxy    →    (app)
(sidecar)      (intercepts)        (sidecar)
Envoy Proxy                      Envoy Proxy
(injected)                       (injected)
    ↓                                ↑
    └────── Istio Control Plane ─────┘
           (Istiod - configs)
        │
        ├── Traffic management
        ├── Security policies
        ├── Load balancing rules
        ├── Circuit breaking
        └── Distributed tracing
```

---

### Istio Installation

```bash
# Step 1: Download Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-1.15.0

# Step 2: Install with demo profile
istioctl install --set profile=demo -y

# Step 3: Enable sidecar injection (auto-inject Envoy)
kubectl label namespace production istio-injection=enabled

# Step 4: Verify installation
kubectl get pods -n istio-system
# Shows: istiod, ingress-gateway, egress-gateway, etc.

# Step 5: Deploy application
kubectl apply -f deployment.yaml

# Envoy sidecars automatically injected into pods ✓
```

---

### Istio VirtualService (Traffic Routing)

```yaml
# VirtualService = Advanced routing rules for service
# (replaces simple Kubernetes Service routing)

apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-app-vs
  namespace: production
spec:
  hosts:
  - my-app  # Matches service name
  http:
  # Route 90% to stable, 10% to canary (canary deployment)
  - match:
    - uri:
        prefix: /
    route:
    - destination:
        host: my-app-stable
        port:
          number: 3000
      weight: 90
    - destination:
        host: my-app-canary
        port:
          number: 3000
      weight: 10
    timeout: 5s
    retries:
      attempts: 3
      perTryTimeout: 2s

---
# Traffic splitting by header (A/B testing)
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: ab-test-vs
spec:
  hosts:
  - my-app
  http:
  # If user-id=beta, route to new version
  - match:
    - headers:
        user-id:
          exact: "beta"
    route:
    - destination:
        host: my-app-v2
  # Default route to v1
  - route:
    - destination:
        host: my-app-v1
```

---

### Istio DestinationRule (Circuit Breaker)

```yaml
# DestinationRule = Load balancing + circuit breaker + connection pooling

apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: my-app-dr
  namespace: production
spec:
  host: my-app  # Apply to my-app service
  trafficPolicy:
    # Connection pool (max concurrent connections)
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 10
        http2MaxRequests: 100
        maxRequestsPerConnection: 2
    
    # Circuit breaker (fail-fast on errors)
    outlierDetection:
      consecutive5xxErrors: 5  # 5 errors → mark pod unhealthy
      interval: 30s             # Check every 30 seconds
      baseEjectionTime: 30s     # Unhealthy for 30 seconds
      minRequestVolume: 10      # At least 10 requests
      maxEjectionPercent: 50    # Don't eject >50% of pods
      splitExternalLocalOriginErrors: true

  # Subset for canary
  subsets:
  - name: stable
    labels:
      version: v1
  - name: canary
    labels:
      version: v2
```

---

### Istio Canary Deployment Example

```yaml
# Step 1: Two deployments (stable + canary)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-stable
spec:
  replicas: 5
  selector:
    matchLabels:
      app: my-app
      version: v1
  template:
    metadata:
      labels:
        app: my-app
        version: v1
    spec:
      containers:
      - name: app
        image: my-app:v1.0.0

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-canary
spec:
  replicas: 1  # Only 1 pod for canary
  selector:
    matchLabels:
      app: my-app
      version: v2
  template:
    metadata:
      labels:
        app: my-app
        version: v2
    spec:
      containers:
      - name: app
        image: my-app:v1.1.0  # New version

---
# Step 2: Service
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  selector:
    app: my-app
  ports:
  - port: 3000

---
# Step 3: DestinationRule (circuit breaker)
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: my-app-dr
spec:
  host: my-app
  subsets:
  - name: stable
    labels:
      version: v1
  - name: canary
    labels:
      version: v2
  trafficPolicy:
    outlierDetection:
      consecutive5xxErrors: 3
      interval: 30s

---
# Step 4: VirtualService (traffic split)
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-app-vs
spec:
  hosts:
  - my-app
  http:
  - route:
    - destination:
        host: my-app
        subset: stable
      weight: 90
    - destination:
        host: my-app
        subset: canary
      weight: 10
    timeout: 5s
    retries:
      attempts: 3
```

**Canary Deployment Flow:**

```
Initial (v1.0.0):
5 pods running v1

Deploy v1.1.0:
1 pod running v1.1.0 (canary)
5 pods running v1 (stable)

Traffic split:
90% to v1 (5 pods) = 9 requests/10
10% to v1.1.0 (1 pod) = 1 request/10

Monitor canary:
- Error rate: 0.2% (good!)
- Latency: Normal
- CPU: Normal

Increase to 50%:
- Scale canary to 2 pods
- Wait 30 minutes
- Still good!

Increase to 100%:
- Scale canary to 5 pods
- Scale stable to 0 pods
- v1.1.0 now in production ✓

If problems:
- Rollback instantly
- Scale canary to 0
- Users back on v1
```

---

### Istio Gateway (Ingress)

```yaml
# Gateway = Ingress from outside cluster
# (can also use with VirtualService for internal services)

apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: app-gateway
spec:
  selector:
    istio: ingressgateway  # Label on Istio ingress pod
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: tls-cert  # K8s secret with cert
    hosts:
    - "*.myapp.com"
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*.myapp.com"

---
# VirtualService ties Gateway to backend services
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: app-vs
spec:
  hosts:
  - "*.myapp.com"
  gateways:
  - app-gateway  # Use above gateway
  http:
  - match:
    - uri:
        prefix: /api
    route:
    - destination:
        host: api-service
        port:
          number: 8080
  - match:
    - uri:
        prefix: /
    route:
    - destination:
        host: web-service
        port:
          number: 3000
```

---

### Istio Distributed Tracing (Jaeger)

```yaml
# Enable tracing
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: custom-sampling
spec:
  tracing:
  - providers:
    - name: jaeger
    randomSamplingPercentage: 100  # Trace 100% of requests

---
# Install Jaeger
kubectl apply -f https://raw.githubusercontent.com/istio/istio/...jaeger.yaml

# View traces
kubectl port-forward -n istio-system svc/jaeger 16686:16686
# Access http://localhost:16686

# In Jaeger UI:
# Select service → view trace timeline
# See: frontend → api → database
# Latency breakdown by service
# Error detection
```

---

### Istio mTLS (Mutual TLS)

```yaml
# Automatic mTLS between services
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT  # All traffic must be mTLS
    # mode: PERMISSIVE (accept both mTLS and plain)

---
# Authorization policy (who can talk to whom)
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: api-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: api
  rules:
  # Only frontend can talk to API
  - from:
    - source:
        principals: ["cluster.local/ns/production/sa/frontend"]
    to:
    - operation:
        methods: ["GET", "POST"]
        paths: ["/api/*"]

---
# No pods outside of app: api can reach it
# No cross-namespace access by default
# mTLS certificates automatically managed by Istio
```

---

## 5️⃣ INGRESS vs ISTIO

```
INGRESS (Simple, Layer 7):
├── HTTP/HTTPS routing
├── Path-based routing: /api, /images
├── Host-based routing: api.com, www.com
├── Header-based routing
├── TLS termination
└── Low overhead

ISTIO (Complex, Service Mesh):
├── Everything Ingress does, plus:
├── Canary deployments (gradual rollout)
├── Circuit breaker (fail-fast)
├── Distributed tracing (debugging)
├── mTLS between services
├── Rate limiting per service
├── Service-to-service communication
├── Advanced load balancing
└── High overhead (sidecar per pod)

WHEN TO USE:
Ingress:
  - Public-facing services
  - External → Internal routing
  - Simple K8s clusters

Istio:
  - Microservices architecture
  - Complex inter-service communication
  - Canary deployments needed
  - Observability critical
  - mTLS required

TOGETHER:
  Ingress (external traffic) + Istio (internal traffic)
  Example: User → Ingress → Istio Gateway → Services
```

---

## 6️⃣ NETWORKING POLICIES (Firewall)

```yaml
# NetworkPolicy = Firewall rules for pods

# Deny all traffic by default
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
  # No rules = deny all

---
# Allow specific traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  # Allow from frontend only
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080

---
# Allow egress to database only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Egress
  egress:
  # Allow to database
  - to:
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - protocol: TCP
      port: 5432
  # Allow DNS
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
```

---

## 7️⃣ COMPLETE NETWORKING EXAMPLE

```yaml
# Full application stack with networking

# 1. Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: myapp

---
# 2. Network Policy (Firewall)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: myapp
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress

---
# 3. Web Service
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: myapp
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 3000

---
# 4. API Service
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: myapp
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
  - port: 8080
    targetPort: 8080

---
# 5. Database Service
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: myapp
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
  - port: 5432

---
# 6. Ingress (External traffic)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: myapp
spec:
  ingressClassName: nginx
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
  - host: api.myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 8080

---
# 7. Deployments
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: web:v1
        ports:
        - containerPort: 3000

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - name: api
        image: api:v1
        ports:
        - containerPort: 8080

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: myapp
spec:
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
```

---

## 🎯 INTERVIEW ANSWERS

**Q: Explain Kubernetes networking**

> Pods get unique IPs from CNI plugin (Calico). Services are virtual IPs with DNS names - kube-proxy maintains iptables rules for load balancing. Ingress for external HTTP/HTTPS routing. I use NetworkPolicy as firewall. For complex microservices, Istio adds service mesh with canary deployments, circuit breaker, distributed tracing, mTLS.

**Q: Difference between Ingress and Istio?**

> Ingress routes external traffic to services (HTTP/HTTPS). Istio manages traffic between microservices (service-to-service). Ingress for Layer 7 external routing. Istio for advanced patterns: canary (90/10 split), circuit breaker (fail-fast), observability (traces). Use both: Ingress for external, Istio for internal.

**Q: How does Ingress work?**

> Ingress Controller runs as pod, watches Ingress objects, configures load balancer (ALB/Nginx). User DNS resolves to controller IP. Controller terminates TLS, routes based on hostname/path to services. kube-proxy load balances service to pods. Example: api.myapp.com/api → api-service → pod.

**Q: What's Istio canary deployment?**

> Deploy new version (v1.1) with 1 pod. VirtualService routes 10% traffic to canary, 90% to stable. Monitor metrics (error rate, latency). If good, increase to 50%. If problems, rollback instantly. Circuit breaker fails-fast if canary errors spike. I use this for zero-downtime deployments.

**Q: Istio sidecar - what does it do?**

> Istio injects Envoy sidecar in every pod (auto-injection). Sidecar intercepts traffic, applies policies: load balancing, circuit breaking, retries, timeouts. Collects metrics for distributed tracing. Handles mTLS encryption. Kubelet doesn't know about it - transparent.

**Q: How to debug networking issues?**

> kubectl exec into pod, test DNS (nslookup service), test connectivity (wget/curl). Check NetworkPolicy rules. View iptables rules on node (sudo iptables -L). Check service endpoints (kubectl get endpoints). Istio: check VirtualService/DestinationRule, view traces in Jaeger.

