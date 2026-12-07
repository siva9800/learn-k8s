# Day 08 - Services Demo (Hands-On Lab)

> **Goal:** Put Day 07 into practice - deploy an app, expose it with every Service type, and prove traffic actually reaches the Pods.

> **Pre-requisite:** Make sure you've read [Day 07 - Services Theory](../day07-services/notes.md)

## Learning Objectives
- Deploy a sample app and expose it via ClusterIP, NodePort, LoadBalancer, ExternalName, and Headless services
- Verify a Service's **endpoints** and connectivity
- Observe load balancing across Pods and cross-namespace DNS
- Troubleshoot a Service that isn't routing traffic

---

## Real-World Analogy: Setting Up the Front Desk

On Day 07 we learned *what* a front desk (Service) is. Today we actually **hire the staff (Pods), wire up the phone line (Service), and place a test call** to make sure it rings the right people. If the call fails, we trace the wiring step by step - exactly what a DevOps engineer does in real life.

In this demo, we'll create all 5 types of Kubernetes Services and test each one step by step.

---

## What We're Building

```mermaid
flowchart TD
    User([You / test client]) -->|port-forward, NodePort, or LB| SVC[Service]
    SVC -->|selector app=web| D[Deployment: web]
    D --> P1[Pod web-1]
    D --> P2[Pod web-2]
    D --> P3[Pod web-3]
```

---

## Setup - Create a Deployment First

We need pods running before we can create services for them.

```bash
# Make sure minikube is running
minikube start

# Clean up Day 06/07 leftovers first: their Pods also carry app=web,
# so every Service below would send traffic to them too
kubectl delete deployment web-deploy --ignore-not-found

# Create a deployment with 3 replicas
kubectl create deployment web --image=nginx:1.27 --replicas=3

# Verify pods are running
kubectl get pods -o wide --show-labels

# Note: all pods have the label "app=web" (auto-created by deployment)
```

---

## Demo 1: ClusterIP Service (Internal Only)

**Goal:** Create a service accessible ONLY from inside the cluster.

### Step 1: Create the ClusterIP Service

```yaml
# clusterip-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-clusterip
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f clusterip-svc.yaml
```

### Step 2: Inspect the Service

```bash
# See the service and its ClusterIP
kubectl get svc web-clusterip
# NAME             TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
# web-clusterip   ClusterIP   10.103.174.68   <none>        80/TCP    1s

# See which pods are behind this service (EndpointSlices)
kubectl get endpointslices -l kubernetes.io/service-name=web-clusterip
# NAME                  ADDRESSTYPE   PORTS   ENDPOINTS                             AGE
# web-clusterip-dlw2w   IPv4          80      10.244.0.33,10.244.0.32,10.244.0.34   1s

# Compare with pod IPs
kubectl get pods -o wide
# Notice: endpoint IPs = pod IPs!
```

### Step 3: Test from INSIDE the cluster

```bash
# Create a temporary test pod and curl the service
kubectl run test-pod --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- http://web-clusterip
# You should see the nginx HTML page!

# Test using the full DNS name
kubectl run test-pod2 --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- http://web-clusterip.default.svc.cluster.local
# Same result!
```

### Step 4: Test from OUTSIDE the cluster

```bash
# Try to access ClusterIP from your laptop - THIS WILL FAIL!
curl http://10.103.174.68    # Connection refused / timeout
# ClusterIP is ONLY accessible from inside the cluster!
```

### Step 5: Test Load Balancing

```bash
# Add unique content to each pod so we can see load balancing
# Single quotes matter: with double quotes, YOUR shell expands $(hostname) first
# and every pod would say "Response from: <your-laptop-name>"
for pod in $(kubectl get pods -l app=web -o name); do
  kubectl exec $pod -- sh -c 'echo "Response from: $(hostname)" > /usr/share/nginx/html/index.html'
done

# Hit the service multiple times - notice different pods respond!
for i in 1 2 3 4 5 6; do
  kubectl run test-$i --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- http://web-clusterip 2>/dev/null
done
# Response from: web-5974c5bb9c-z6lck
# pod "test-1" deleted from default namespace
# Response from: web-5974c5bb9c-4v9sl
# pod "test-2" deleted from default namespace
# Response from: web-5974c5bb9c-bz55s
# ...
# You'll see different hostnames = load balancing is working!
# (Each `kubectl run` is a new connection, so each one is balanced separately.
#  See Day 07: load balancing is per connection, not per request.)
```

### Cleanup

```bash
kubectl delete svc web-clusterip
```

---

## Demo 2: NodePort Service (External Access via Node Port)

**Goal:** Access your app from OUTSIDE the cluster using the Node's IP.

### Step 1: Create the NodePort Service

```yaml
# nodeport-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80            # Service port (internal)
      targetPort: 80      # Container port
      nodePort: 30080     # External port (30000-32767)
```

```bash
kubectl apply -f nodeport-svc.yaml
```

### Step 2: Inspect

```bash
kubectl get svc web-nodeport
# NAME           TYPE       CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
# web-nodeport   NodePort   10.97.56.140  <none>        80:30080/TCP   1s
#                                                        ↑     ↑
#                                                    service  node
#                                                     port    port
```

### Step 3: Access from OUTSIDE the cluster

```bash
# Get the Minikube Node IP
minikube ip
# Example output: 192.168.49.2

# Access using NodeIP:NodePort
# (works on Linux; with the Docker driver on Windows/macOS the node IP is not
#  reachable from your laptop and this times out - use the shortcut below)
curl http://$(minikube ip):30080
# You should see nginx page!

# OR use minikube's shortcut: prints a URL to open (keep this terminal open)
minikube service web-nodeport --url
# http://127.0.0.1:50441
# ! Because you are using a Docker driver on windows, the terminal needs to be open to run it.

# Drop --url to have minikube open the page in your browser for you
minikube service web-nodeport
```

### Step 4: Understand the 3 Ports

```bash
# Let's see all 3 ports in action:
kubectl describe svc web-nodeport

# Port:        <unset>  80/TCP      ← Service port (other pods use this)
# TargetPort:  80/TCP             ← Container port (where nginx listens)
# NodePort:    <unset>  30080/TCP   ← Node port (external access)
# (<unset> is the port's optional name; we did not give it one)

# Traffic flow:
# Browser → NodeIP:30080 → Service:80 → Pod:80
```

### Cleanup

```bash
kubectl delete svc web-nodeport
```

---

## Demo 3: LoadBalancer Service (Cloud Load Balancer)

**Goal:** Get an external IP from a cloud load balancer.

### Step 1: Create the LoadBalancer Service

```yaml
# loadbalancer-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f loadbalancer-svc.yaml
```

### Step 2: Check Status

```bash
kubectl get svc web-lb
# NAME     TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
# web-lb   LoadBalancer   10.96.78.90   <pending>     80:31234/TCP   10s
#                                        ↑
#                                   Pending = no cloud LB available

# On Minikube, use tunnel to simulate a cloud LB:
# Open a NEW terminal and run:
minikube tunnel

# Now check again in original terminal:
kubectl get svc web-lb
# NAME     TYPE           CLUSTER-IP    EXTERNAL-IP    PORT(S)        AGE
# web-lb   LoadBalancer   10.96.78.90   127.0.0.1      80:31234/TCP   30s
#                                        ↑
#                                   Now has an external IP!
```

### Step 3: Access

```bash
# Access via the external IP
curl http://127.0.0.1
# nginx welcome page!

# In real cloud (AWS/Azure/GCP), you'd get a real public IP or DNS name
```

### Cleanup

```bash
kubectl delete svc web-lb
# Press Ctrl+C in the minikube tunnel terminal
```

---

## Demo 4: ExternalName Service (DNS Alias)

**Goal:** Create a DNS alias pointing to an external service.

### Step 1: Create ExternalName Service

```yaml
# externalname-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-database
spec:
  type: ExternalName
  externalName: database.example.com    # Points to external DNS
```

```bash
kubectl apply -f externalname-svc.yaml
```

### Step 2: Understand What It Does

```bash
kubectl get svc my-database
# NAME          TYPE           CLUSTER-IP   EXTERNAL-IP            PORT(S)   AGE
# my-database   ExternalName   <none>       database.example.com   <none>    10s

# No ClusterIP! It's just a DNS alias.
# When a pod resolves "my-database", it gets "database.example.com"

# Test DNS resolution
kubectl run test-dns --image=busybox:1.36 --rm -it --restart=Never -- nslookup my-database
# my-database.default.svc.cluster.local	canonical name = database.example.com
# (database.example.com does not really exist, so you also see NXDOMAIN lines.
#  The "canonical name" line is the proof that the alias works.)
```

### When to Use ExternalName

```
# Your pods reference "my-database"
# Later you migrate from external DB to in-cluster DB:
# Just change the Service from ExternalName → ClusterIP
# No code changes needed!
```

### Cleanup

```bash
kubectl delete svc my-database
```

---

## Demo 5: Headless Service (No Load Balancing)

**Goal:** Get individual pod IPs instead of one service IP. Used with StatefulSets.

### Step 1: Create Headless Service

```yaml
# headless-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None          # ← This makes it headless!
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f headless-svc.yaml
```

### Step 2: Compare with Regular Service

```bash
# Regular service gives ONE IP:
kubectl get svc web-clusterip   # (if still exists)
# CLUSTER-IP: 10.103.174.68    ← Single IP, load balances behind it

# Headless service gives NO ClusterIP:
kubectl get svc web-headless
# CLUSTER-IP: None               ← No single IP!

# DNS lookup for headless service returns ALL pod IPs:
kubectl run test-dns --image=busybox:1.36 --rm -it --restart=Never -- nslookup web-headless
# Returns:
# Name:	web-headless.default.svc.cluster.local
# Address: 10.244.0.33     ← Pod 1
# Name:	web-headless.default.svc.cluster.local
# Address: 10.244.0.32     ← Pod 2
# Name:	web-headless.default.svc.cluster.local
# Address: 10.244.0.34     ← Pod 3
# busybox also prints "** server can't find web-headless.svc.cluster.local: NXDOMAIN"
# while it tries the other DNS search domains. Those lines are harmless.
```

### When to Use Headless

- **StatefulSets** (databases) - need to connect to a SPECIFIC pod
- **Service discovery** - when your app needs to know about ALL pods
- We'll use this in the [StatefulSets Demo (Day 15)](../day15-statefulsets-demo/notes.md)

### Cleanup

```bash
kubectl delete svc web-headless
```

---

## Demo 6: Service Discovery with DNS

**Goal:** Prove that pods can find services using DNS names.

### Step 1: Create two deployments with services

```bash
# Frontend deployment
kubectl create deployment frontend --image=nginx:1.27 --replicas=2
kubectl expose deployment frontend --port=80

# Backend deployment
kubectl create deployment backend --image=httpd:2.4 --replicas=2
kubectl expose deployment backend --port=80
```

### Step 2: Test DNS from frontend to backend

```bash
# Get into a frontend pod
kubectl exec -it $(kubectl get pod -l app=frontend -o name | head -1) -- bash

# Inside the pod:
# Using short name (same namespace)
curl http://backend
#  Works! Shows Apache "It works!" page

# Using full DNS name
curl http://backend.default.svc.cluster.local
#  Same result!

# Check DNS
apt update && apt install -y dnsutils
nslookup backend
# Server: 10.96.0.10 (CoreDNS)
# Name: backend.default.svc.cluster.local
# Address: 10.96.X.X

exit
```

### Step 3: Cross-Namespace DNS

```bash
# Create a namespace and deploy a service there
kubectl create namespace other-team
kubectl create deployment api --image=httpd:2.4 --replicas=1 -n other-team
kubectl expose deployment api --port=80 -n other-team

# From default namespace, access the other namespace service
kubectl run test-cross --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- http://api.other-team
#  Shows "It works!" - cross-namespace access works!

# Short name won't work across namespaces:
kubectl run test-short --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- http://api
#  FAILS - "api" alone only works in same namespace
```

---

## Demo 7: Self-Healing with Services

**Goal:** Prove that services keep working even when pods restart.

```bash
# Create a service
kubectl expose deployment web --port=80 --name=web-svc

# Note the current endpoints
kubectl get endpointslices -l kubernetes.io/service-name=web-svc

# In one terminal, continuously hit the service:
kubectl run load --image=busybox:1.36 --rm -it --restart=Never -- sh -c 'while true; do wget -qO- --timeout=1 http://web-svc 2>/dev/null && echo "OK" || echo "FAIL"; sleep 1; done'

# In another terminal, delete a pod:
kubectl delete pod $(kubectl get pod -l app=web -o name | head -1)

# Watch the first terminal - after a brief blip, traffic continues!
# The service automatically routes to the remaining pods
# And when the replacement pod starts, it joins the service too!
```

---

## Complete Cleanup

```bash
kubectl delete deployment web frontend backend
kubectl delete deployment api -n other-team
kubectl delete svc web-svc frontend backend
kubectl delete svc -n other-team api
kubectl delete namespace other-team
```

---

## Troubleshooting Flow (When a Service Won't Work)

```mermaid
flowchart TD
    A[Can't reach the app] --> B{endpoints have IPs?<br/>kubectl get endpointslices}
    B -- No --> C[Selector ≠ Pod labels<br/>fix selector and re-apply]
    B -- Yes --> D{Pods Running?<br/>kubectl get pods}
    D -- No --> E[Fix the Pod<br/>kubectl logs / describe]
    D -- Yes --> F{port vs targetPort<br/>correct?}
    F -- No --> G[Set targetPort to the<br/>container's port]
    F -- Yes --> H[Check access method:<br/>ClusterIP = internal only]
```

```bash
# The four commands that solve 90% of Service problems:
kubectl get endpointslices -l kubernetes.io/service-name=<svc>   # are Pods wired in?
kubectl get pods -l app=web      # are Pods healthy?
kubectl describe svc <svc>       # selector & ports correct?
kubectl logs <pod-name>          # is the app actually listening?
```

> Golden habit: **always check the Service's EndpointSlices first.** An empty endpoints list almost always means a selector/label mismatch. (`kubectl describe svc <svc>` also shows an `Endpoints:` line.)

> **Kubernetes 1.33+:** the old `kubectl get endpoints <svc>` still works but prints `Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice`. Use `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` instead. Why both exist, and what actually forwards the traffic, is explained in [Day 07 - Under the Hood](../day07-services/notes.md#under-the-hood-how-a-service-really-moves-packets).

---

## Common Mistakes

1. **`targetPort` doesn't match the container's port.** Here nginx listens on 80, so `targetPort: 80`. If your app listened on 8080, `targetPort` must be 8080.
2. **Trying to `curl` a ClusterIP from the host.** It only works inside the cluster - use `kubectl port-forward svc/<name> 8080:80` from your laptop.
3. **Reusing a `nodePort` that's already taken**, or one outside 30000 - 32767. The apply fails.
4. **Editing Deployment labels but not the Service selector** (or vice versa). They drift apart and endpoints go empty.
5. **Blaming the app when the Service is the problem.** Check endpoints before debugging the container.

---

## Quick Self-Check

1. Which single command tells you whether a Service is actually wired to Pods?
2. How do you reach a ClusterIP Service from your own machine?
3. What port range is valid for a `nodePort`?
4. What makes a Service "headless" (`clusterIP: None`), and when would you use one?
5. The endpoints list is empty but the Pods are Running - what's the most likely cause?

---

## Summary

You deployed a 3-replica app and exposed it via **ClusterIP**, **NodePort**, **LoadBalancer**, **ExternalName**, and **Headless** services, verifying traffic end-to-end with EndpointSlices, DNS lookups, and `curl`. The debugging golden rule: **check endpoints first**.

Next up → [Day 09 - Namespaces](../day09-namespaces/notes.md)

---

## Summary: All 5 Service Types

| Type | ClusterIP | Accessible From | Use Case |
|------|-----------|----------------|----------|
| **ClusterIP** | Auto-assigned | Inside cluster only | Internal microservice communication |
| **NodePort** | Auto-assigned | Node IP:30000-32767 | Dev/testing, direct node access |
| **LoadBalancer** | Auto-assigned | Cloud LB public IP | Production in cloud |
| **ExternalName** | None | DNS alias | Pointing to external services |
| **Headless** | None | Individual pod IPs via DNS | StatefulSets, service discovery |

---

**Previous:** [← Day 07 - Services (Theory)](../day07-services/notes.md)
**Next:** [Day 09 - Namespaces →](../day09-namespaces/notes.md)
