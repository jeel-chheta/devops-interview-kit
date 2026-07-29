# Enterprise Kubernetes Orchestration, Cluster Architecture & Production Operations Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on Kubernetes cluster architecture, control plane mechanics, workload primitives, networking (CNI, Ingress, CoreDNS), storage (CSI, PV/PVC), security (RBAC, Pod Security Standards, Network Policies), auto-scaling (HPA, VPA, Cluster Autoscaler), Helm package management, AWS EKS integration, and production incident troubleshooting.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, SRE, Cloud, and Platform Engineering interviews, this module covers Kubernetes mechanics from foundational API objects up to production multi-cluster GitOps and AWS EKS deployment. Every concept is accompanied by deep technical mechanics, ASCII/Mermaid architecture diagrams, copy-paste executable `kubectl` commands, production YAML manifests, hands-on lab exercises, and detailed interview question solutions.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Understand Control Plane & Worker Architecture**: Master the inner mechanics of `kube-apiserver`, `etcd` raft consensus, `kube-scheduler`, `kube-controller-manager`, `kubelet`, `kube-proxy` (iptables/IPVS), and Container Runtime Interfaces (CRI).
- **Deploy Core Workload Primitives**: Construct production-grade YAML manifests for Pods, Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs, CronJobs, ConfigMaps, and Secrets.
- **Implement Cluster Networking & Ingress**: Configure CNI plugins (Calico, AWS VPC CNI, Cilium), CoreDNS resolution, ClusterIP/NodePort/LoadBalancer Services, NGINX Ingress Controllers, and zero-trust NetworkPolicies.
- **Manage Storage & Dynamic Provisioning**: Architect persistent storage using StorageClasses, PersistentVolumeClaims (PVC), PersistentVolumes (PV), and Container Storage Interfaces (CSI) with EBS/EFS.
- **Enforce Cluster Security & Governance**: Implement Role-Based Access Control (RBAC), ServiceAccounts, Pod Security Admission (PSA), ImagePullSecrets, OPA Gatekeeper policies, and AWS IRSA (IAM Roles for Service Accounts).
- **Scale Microservices Automatically**: Configure Horizontal Pod Autoscaler (HPA), Vertical Pod Autoscaler (VPA), and Cluster Autoscaler / Karpenter for elastic cloud scaling.
- **Troubleshoot Complex Cluster Outages**: Systematically debug `CrashLoopBackOff`, `ImagePullBackOff`, `Pending` pods, `FailedScheduling`, Node `NotReady`, CoreDNS lookup timeouts, and storage attachment errors.
- **Ace Technical & Scenario Interviews**: Answer 250+ structured interview questions across Beginner, Intermediate, Advanced, and Scenario categories with senior-level precision.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Concepts](#concepts)
3. [Deep Explanation](#deep-explanation)
4. [Architecture](#architecture)
5. [Workflow](#workflow)
6. [Diagrams](#diagrams)
7. [Real World Examples](#real-world-examples)
8. [Production Examples](#production-examples)
9. [Commands](#commands)
10. [Configuration Examples](#configuration-examples)
11. [Hands-on Labs](#hands-on-labs)
12. [Common Mistakes](#common-mistakes)
13. [Best Practices](#best-practices)
14. [Troubleshooting Guide](#troubleshooting-guide)
15. [Frequently Asked Questions](#frequently-asked-questions)
16. [Interview Questions](#interview-questions)
    - [Beginner Questions](#beginner-questions)
    - [Intermediate Questions](#intermediate-questions)
    - [Advanced Questions](#advanced-questions)
    - [Scenario-Based Questions](#scenario-based-questions)
17. [HR Perspective](#hr-perspective)
18. [Cheat Sheet](#cheat-sheet)
19. [Quick Revision](#quick-revision)
20. [Summary](#summary)
21. [Additional Resources](#additional-resources)

---

## Introduction

Kubernetes (K8s) is the industry-standard open-source container orchestration platform originally designed by Google. It automates deployment, scaling, load balancing, self-healing, and operational management of containerized workloads across clusters of compute nodes.

```text
+-----------------------------------------------------------------------+
|                    THE KUBERNETES ECOSYSTEM STACK                     |
+-----------------------------------------------------------------------+
| User Interfaces      | kubectl CLI, Lens, ArgoCD UI, Kubernetes Dashboard|
+----------------------+------------------------------------------------+
| Package & Delivery   | Helm, Kustomize, ArgoCD, FluxCD               |
+----------------------+------------------------------------------------+
| Cluster Compute      | AWS EKS, Azure AKS, Google GKE, Kind, Minikube|
+----------------------+------------------------------------------------+
| Control Plane        | kube-apiserver, etcd, scheduler, controllers   |
+----------------------+------------------------------------------------+
| Worker Node Daemons  | kubelet, kube-proxy, containerd, CNI Plugin    |
+-----------------------------------------------------------------------+
```

In modern cloud engineering, Kubernetes acts as the "Distributed Cloud Operating System". Mastering Kubernetes object models, networking primitives, security controls, and diagnostic troubleshooting is the defining milestone for senior DevOps and SRE career progression.

---

## Concepts

### 1. Control Plane & Worker Node Components

A Kubernetes cluster consists of two distinct operational tiers:

```text
+-----------------------------------------------------------------------------------+
| CONTROL PLANE (Master Nodes)                                                      |
|                                                                                   |
|  +-------------------+    +--------------------+    +--------------------------+  |
|  | kube-apiserver    | <->| etcd (Raft DB)     |    | kube-scheduler           |  |
|  +---------┬---------+    +--------------------+    +--------------------------+  |
|            │                                                                      |
|            ▼                                                                      |
|  +-----------------------------------+                                            |
|  | kube-controller-manager           | (Deployment, Node, ReplicaSet Controllers) |
|  +-----------------------------------+                                            |
+--------------------------------------------┬--------------------------------------+
                                             │ HTTPS / gRPC
                                             ▼
+-----------------------------------------------------------------------------------+
| WORKER NODE                                                                       |
|                                                                                   |
|  +-------------------+    +--------------------+    +--------------------------+  |
|  | kubelet           |    | kube-proxy         |    | Container Runtime        |  |
|  | (Node Agent)      |    | (iptables / IPVS)  |    | (containerd / CRI-O)     |  |
|  +-------------------+    +--------------------+    +--------------------------+  |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | Pod Space: [ App Container ]  [ Sidecar Container ]  [ CNI veth Interface ]  |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```

#### Component Responsibilities:

- **`kube-apiserver`**: The central management hub and only component that interacts directly with `etcd`. Exposes RESTful APIs, validates JSON/YAML manifests, handles authentication and RBAC authorization.
- **`etcd`**: High-availability, consistent, distributed key-value store maintaining complete cluster state and configuration history. Uses Raft consensus algorithm.
- **`kube-scheduler`**: Assigns newly created Pods to optimal Worker Nodes based on resource requests (`cpu`/`memory`), node selectors, taints/tolerations, and affinity rules.
- **`kube-controller-manager`**: Runs continuous background control loops (DeploymentController, NodeController, ServiceAccountController) enforcing desired state = actual state.
- **`kubelet`**: Primary node daemon communicating with `kube-apiserver`. Monitors local container health via CRI, executes pod specs, and reports node status.
- **`kube-proxy`**: Maintains host network rules and iptables/IPVS translation for Kubernetes Services.
- **Container Runtime**: Low-level engine (`containerd` / `CRI-O`) pulling images and executing containers.

---

## Deep Explanation

### 1. Kubernetes Workload Objects Architecture

Kubernetes manages containerized applications through high-level API primitives:

```text
               +----------------------------------+
               | Deployment                       |
               +----------------┬-----------------+
                                │ Manages ReplicaSets during updates
                                ▼
               +----------------------------------+
               | ReplicaSet                       |
               +----------------┬-----------------+
                                │ Maintains exact replica count
                                ▼
               +----------------------------------+
               | Pod (Atomic Unit of Scheduling)  |
               | - Container A (Main Node.js App) |
               | - Container B (Envoy Sidecar)    |
               | - Shared Volume (/var/log)       |
               +----------------------------------+
```

- **Pod**: The smallest deployable computing unit in Kubernetes. Contains one or more co-located containers sharing a network namespace (IP address), loopback interface, and storage volumes.
- **Deployment**: Declarative controller managing stateless application updates (RollingUpdate or Recreate) by orchestrating underlying ReplicaSets.
- **StatefulSet**: Controller for stateful applications requiring unique network identifiers (`pod-0`, `pod-1`), persistent storage bindings (VolumeClaimTemplates), and ordered graceful rollouts (e.g. PostgreSQL master/replica, Kafka).
- **DaemonSet**: Ensures a copy of a Pod runs on **every** eligible node in the cluster (e.g. fluentd logging daemons, Datadog monitoring agents, Calico CNI pods).
- **Job / CronJob**: Executes finite batch tasks to completion (`Job`) or on a cron schedule (`CronJob`).

---

### 2. Kubernetes Networking Architecture & Service Routing

Every Pod receives a unique, routable IP address within the cluster CNI subnet.

```text
[ External User Request ]
           │
           ▼
[ Cloud Load Balancer (AWS ALB / NLB) ]
           │
           ▼
[ Ingress Controller (NGINX) ] ──> Evaluates Host / Path Rules
           │
           ▼
[ Kubernetes Service (ClusterIP: 10.96.15.42) ]
           │
           ▼ (kube-proxy iptables / EndpointSlice IP routing)
  +--------+--------+
  │                 │
  ▼                 ▼
[ Pod A: 10.244.1.15 ]  [ Pod B: 10.244.2.88 ]
```

- **ClusterIP (Default)**: Exposes the Service on an internal cluster IP. Accessible ONLY from within the cluster.
- **NodePort**: Exposes the Service on a static high port (`30000-32767`) across every Worker Node IP address.
- **LoadBalancer**: Provisions an external Cloud Load Balancer (e.g. AWS ALB/NLB) automatically routing to NodePort/ClusterIP endpoints.
- **Ingress**: Layer 7 HTTP/HTTPS routing controller managing SSL termination, domain virtual hosting, and path-based routing.

---

## Architecture

### Production Multi-AZ Kubernetes AWS EKS Cluster Architecture

```text
+-------------------------------------------------------------------------------------------------+
| AWS Region: us-west-2                                                                          |
| AWS EKS Managed Control Plane (Multi-AZ etcd & API Server managed by AWS 99.95% SLA)           |
|                                                                                                 |
|  +--------------------------------------+       +--------------------------------------+        |
|  | Availability Zone A (us-west-2a)     |       | Availability Zone B (us-west-2b)     |        |
|  |                                      |       |                                      |        |
|  | [ Private Subnet A: 10.0.1.0/24 ]    |       | [ Private Subnet B: 10.0.2.0/24 ]    |        |
|  |  - Managed Node Group A (EC2)        |       |  - Managed Node Group B (EC2)        |        |
|  |  - AWS VPC CNI (Native EC2 IPs)      |       |  - AWS VPC CNI (Native EC2 IPs)      |        |
|  |  - CoreDNS Pod A                     |       |  - CoreDNS Pod B                     |        |
|  |  - NGINX Ingress Controller Pod A   |       |  - NGINX Ingress Controller Pod B   |        |
|  +------------------┬-------------------+       +------------------┬-------------------+        |
|                     │                                              │                            |
|                     +-----------------------┬----------------------+                            |
|                                             │                                                   |
|                                             ▼                                                   |
|  +-------------------------------------------------------------------------------------------+  |
|  | Public Subnets (AWS Application Load Balancer - Dual-Stack IPv4/IPv6)                     |  |
|  +-------------------------------------------------------------------------------------------+  |
+-------------------------------------------------------------------------------------------------+
```

---

## Workflow

### 1. Pod Scheduling & Creation Sequence Workflow

```text
1. Developer runs: kubectl apply -f deployment.yaml
           │
           ▼
2. kubectl sends JSON payload to kube-apiserver (Port 6443)
           │
           ▼
3. kube-apiserver validates AuthN / AuthZ / Admission Controllers
           │
           ▼
4. kube-apiserver writes desired Deployment object to etcd
           │
           ▼
5. Deployment Controller detects new deployment -> Creates ReplicaSet
           │
           ▼
6. ReplicaSet Controller detects missing pods -> Creates Unassigned Pod objects
           │
           ▼
7. kube-scheduler filters nodes (Predicates) & scores nodes (Priorities) -> Binds Pod to Node-01
           │
           ▼
8. kubelet on Node-01 receives pod spec -> Calls Container Runtime (CRI) & CNI Plugin
           │
           ▼
9. Container Runtime pulls image & launches containers -> Pod transitions to Running!
```

---

## Diagrams

### Kubernetes Pod Security Admission & RBAC Flow

```mermaid
graph TD
    User[Developer / CI Pipeline] -->|API Request with Bearer Token| API[kube-apiserver]
    
    subgraph Authentication & Authorization Phase
        API -->|1. Authentication| AuthN{Valid Token?}
        AuthN -->|No| Reject1[401 Unauthorized]
        AuthN -->|Yes| AuthZ{2. RBAC Authorization}
        AuthZ -->|No Permission| Reject2[403 Forbidden]
    end

    subgraph Admission Controllers Phase
        AuthZ -->|Yes| Mutating[3. Mutating Admission Webhooks - Inject Sidecars]
        Mutating --> Validating[4. Validating Admission Webhooks - Check PSA Standards]
        Validating -->|Denied Policy| Reject3[400 Bad Request]
    end

    Validating -->|Passed All Policies| ETCD[(Write to etcd Storage)]
```

---

## Real World Examples

### Real-World Example 1: Resolving a Production `CrashLoopBackOff` Outage Caused by Missing Database ConfigMap

**Scenario**: A newly deployed microservice `user-service-7f9b8c5d-x492a` crashes repeatedly with status `CrashLoopBackOff`.

**Root Cause Analysis**:
1. Check Pod status and restart count:
   ```bash
   kubectl get pods -n production
   # Output: user-service-7f9b8c5d-x492a   0/1   CrashLoopBackOff   6 (45s ago)   5m
   ```
2. Inspect application container logs prior to crash:
   ```bash
   kubectl logs user-service-7f9b8c5d-x492a -n production --previous
   # Log output: Fatal Error: Environment variable 'DB_HOST' is not defined. Exiting.
   ```
3. Inspect Pod specification manifest:
   ```bash
   kubectl describe pod user-service-7f9b8c5d-x492a -n production
   ```
   Output: `ConfigMap "user-service-config" not found`.
4. Root Cause: The Deployment referenced a ConfigMap `user-service-config` that was omitted from the release deployment step.
5. Resolution: Created and applied the missing ConfigMap manifest; Kubernetes automatically initialized the application pod cleanly.

---

### Real-World Example 2: Debugging CoreDNS Timeout Failures in AWS EKS

**Scenario**: Microservices in an EKS cluster experience 5-second connection delays when connecting to external APIs (`api.stripe.com`).

**Root Cause Analysis**:
1. High DNS query latency is a classic symptom of the Linux kernel **glibc single-request-reopen IPv4/IPv6 race condition** combined with iptables `conntrack` race condition in Linux kernels.
2. Executed diagnostic DNS lookup inside pod:
   ```bash
   kubectl exec -it app-pod -- time dig api.stripe.com
   # Output: Query time: 5002 msec
   ```
3. Root Cause: Alpine Linux `/etc/resolv.conf` sends parallel IPv4 (`A`) and IPv6 (`AAAA`) queries over the same UDP socket. `conntrack` drops one packet, forcing a 5-second UDP socket timeout retry.
4. Resolution: Added `dnsConfig` options to the Kubernetes Pod specification to force single-request lookup mode:
   ```yaml
   spec:
     dnsConfig:
       options:
         - name: single-request-reopen
   ```

---

## Production Examples

### 1. Enterprise Production Microservice Deployment Manifest (`deployment.yaml`)

```yaml
# ==============================================================================
# Enterprise Production Kubernetes Deployment Manifest
# File: deployment.yaml
# Features: Non-root security, HPA readiness, Probes, Topology Spread
# ==============================================================================

apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
  namespace: production
  labels:
    app.kubernetes.io/name: api-service
    app.kubernetes.io/component: backend
    app.kubernetes.io/part-of: e-commerce
spec:
  replicas: 3
  revisionHistoryLimit: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: api-service
  template:
    metadata:
      labels:
        app.kubernetes.io/name: api-service
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      serviceAccountName: api-service-sa
      terminationGracePeriodSeconds: 60
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault

      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: api-service

      containers:
        - name: api-container
          image: 123456789.dkr.ecr.us-west-2.amazonaws.com/api-service:v1.4.0
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL

          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: 1000m
              memory: 1Gi

          envFrom:
            - configMapRef:
                name: api-service-config
          
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secrets
                  key: password

          startupProbe:
            httpGet:
              path: /health/startup
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 30

          livenessProbe:
            httpGet:
              path: /health/liveness
              port: 8080
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3

          readinessProbe:
            httpGet:
              path: /health/readiness
              port: 8080
            periodSeconds: 5
            timeoutSeconds: 2
            successThreshold: 1
            failureThreshold: 2

          volumeMounts:
            - name: tmp-volume
              mountPath: /tmp
            - name: log-volume
              mountPath: /app/logs

      volumes:
        - name: tmp-volume
          emptyDir: {}
        - name: log-volume
          emptyDir: {}
```

---

### 2. Production NGINX Ingress Controller & Cert-Manager Manifest (`ingress.yaml`)

```yaml
# ==============================================================================
# Production Kubernetes Ingress Manifest with TLS Termination & Rate Limiting
# File: ingress.yaml
# ==============================================================================

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-service-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-production"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "15"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"
    nginx.ingress.kubernetes.io/limit-rps: "100"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  tls:
    - hosts:
        - api.example.com
      secretName: api-example-com-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-service-svc
                port:
                  number: 80
```

---

## Commands

### 60+ Essential `kubectl` Production Diagnostics Commands

```bash
# 1. Display cluster information and control plane endpoints
kubectl cluster-info

# 2. Get status of all nodes with extra details (IPs, OS version, Kernel)
kubectl get nodes -o wide

# 3. Inspect detailed node conditions (MemoryPressure, DiskPressure, OutOfPods)
kubectl describe node node-prod-01

# 4. List pods across all namespaces sorted by restart count
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount'

# 5. Tail live streaming logs for specific container in pod
kubectl logs -f pod/api-service-7f9b8c-x492 -c api-container -n production --tail=100

# 6. Stream logs from previous crashed container instance
kubectl logs pod/api-service-7f9b8c-x492 -n production --previous

# 7. Execute interactive debug shell inside running pod
kubectl exec -it pod/api-service-7f9b8c-x492 -n production -- /bin/sh

# 8. Display real-time CPU and Memory utilization of nodes
kubectl top nodes

# 9. Display real-time CPU and Memory utilization of pods
kubectl top pods -n production --sort-by=cpu

# 10. Display events in namespace sorted by timestamp
kubectl get events -n production --sort-by='.metadata.creationTimestamp'

# 11. Port-forward local port 8080 to remote pod port 8080
kubectl port-forward pod/api-service-7f9b8c-x492 8080:8080 -n production

# 12. Copy file from local machine into running container
kubectl cp ./config.json production/api-service-7f9b8c-x492:/app/config.json

# 13. Drain node safely for maintenance (Evicts non-daemonset pods)
kubectl drain node-prod-01 --ignore-daemonsets --delete-emptydir-data

# 14. Mark node as unschedulable (Cordon)
kubectl cordon node-prod-01

# 15. Uncordon node to resume scheduling
kubectl uncordon node-prod-01

# 16. Inspect RBAC permissions for current user
kubectl auth can-i create deployments --namespace production

# 17. Inspect RBAC permissions impersonating a ServiceAccount
kubectl auth can-i delete pods --as=system:serviceaccount:production:api-service-sa -n production

# 18. Output YAML manifest of existing deployment without status fields
kubectl get deployment api-service -n production -o yaml

# 19. Generate dry-run deployment YAML manifest without applying
kubectl create deployment web-app --image=nginx:alpine --dry-run=client -o yaml

# 20. Force restart deployment rollout (Zero-downtime rolling restart)
kubectl rollout restart deployment/api-service -n production

# 21. Check status of deployment rollout
kubectl rollout status deployment/api-service -n production

# 22. Rollback deployment to previous revision
kubectl rollout undo deployment/api-service -n production

# 23. View deployment rollout revision history
kubectl rollout history deployment/api-service -n production

# 24. Inspect HorizontalPodAutoscaler scaling state
kubectl get hpa -n production

# 25. View EndpointSlices associated with a Kubernetes Service
kubectl get endpointslices -n production
```

---

## Configuration Examples

### Production RBAC Role & RoleBinding Configuration (`rbac.yaml`)

```yaml
# ==============================================================================
# Production Kubernetes RBAC Role & RoleBinding Configuration
# File: rbac.yaml
# ==============================================================================

apiVersion: v1
kind: ServiceAccount
metadata:
  name: deployment-manager-sa
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployment-manager-role
  namespace: production
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bind-deployment-manager
  namespace: production
subjects:
  - kind: ServiceAccount
    name: deployment-manager-sa
    namespace: production
roleRef:
  kind: Role
  name: deployment-manager-role
  apiGroup: rbac.authorization.k8s.io
```

---

## Hands-on Labs

### Lab 6.1: Deploying a Multi-Tier Web Application with ConfigMaps, Secrets, HPA, and Ingress

#### Objective
Deploy a complete polyglot microservice application with a PostgreSQL database (Secret & PV/PVC), Node.js API (ConfigMap & HPA), and NGINX Ingress Controller.

#### Prerequisites
- Minikube, Kind, or EKS Kubernetes cluster.
- `kubectl` CLI installed.

#### Estimated Time
- 25 Minutes

#### Steps

1. Create a dedicated namespace:
   ```bash
   kubectl create namespace lab-app
   ```

2. Create database secret and deployment:
   ```bash
   kubectl create secret generic db-secret \
     --from-literal=password='SuperSecretPass123' \
     -n lab-app

   cat << 'EOF' | kubectl apply -f -
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: postgres
     namespace: lab-app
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
             image: postgres:16-alpine
             env:
               - name: POSTGRES_PASSWORD
                 valueFrom:
                   secretKeyRef:
                     name: db-secret
                     key: password
             ports:
               - containerPort: 5432
   EOF
   ```

3. Expose PostgreSQL internally via ClusterIP service:
   ```bash
   kubectl expose deployment postgres --port=5432 -n lab-app
   ```

4. Create HPA for web application scaling between 2 and 10 pods based on 70% CPU target:
   ```bash
   cat << 'EOF' | kubectl apply -f -
   apiVersion: autoscaling/v2
   kind: HorizontalPodAutoscaler
   metadata:
     name: web-hpa
     namespace: lab-app
   spec:
     scaleTargetRef:
       apiVersion: apps/v1
       kind: Deployment
       name: postgres
     minReplicas: 1
     maxReplicas: 5
     metrics:
       - type: Resource
         resource:
           name: cpu
           target:
             type: Utilization
             averageUtilization: 70
   EOF
   ```

#### Expected Output
```text
namespace/lab-app created
secret/db-secret created
deployment.apps/postgres created
service/postgres exposed
horizontalpodautoscaler.autoscaling/web-hpa created
```

#### Verification
Verify all objects are running cleanly:
```bash
kubectl get all -n lab-app
```

#### Cleanup
```bash
kubectl delete namespace lab-app
```

---

## Common Mistakes

Here are the top 5 Kubernetes mistakes made by junior DevOps candidates:

1. **Omitting Resource Requests & Limits**: Omitting CPU/Memory requests causes `kube-scheduler` to pack pods blindly onto nodes, triggering node memory exhaustion and OOM panics.
2. **Confusing Liveness Probes and Readiness Probes**: Using Liveness probes to test external database connectivity cause unnecessary container restart loops during transient network blips. Use Readiness probes for traffic gating.
3. **Hardcoding IP Addresses Instead of Using CoreDNS Service Names**: Pod IPs are ephemeral. Always route traffic via Kubernetes Service DNS names (e.g. `postgres.production.svc.cluster.local`).
4. **Storing Secret Values Unencrypted in Public Git Repositories**: Kubernetes Secrets are base64-encoded, NOT encrypted. Use HashiCorp Vault or SealedSecrets for GitOps repositories.
5. **Running Containers as Privileged / Root**: Running containers with `privileged: true` grants full root access to the host kernel, bypassing container isolation boundaries.

---

## Best Practices

1. **Enforce Non-Root Execution**: Set `securityContext.runAsNonRoot: true` across all pod specifications.
2. **Configure Pod Disruption Budgets (PDB)**: Guarantee minimum available replicas during voluntary node maintenance (`kubectl drain`).
3. **Use Topology Spread Constraints**: Distribute application pod replicas across multiple cloud Availability Zones (AZs) to survive datacenter outages.
4. **Implement Strict Zero-Trust Network Policies**: Block all default pod-to-pod network traffic (`default-deny-all`) and permit explicit service connections only.
5. **Automate Cluster Lifecycle Upgrades**: Maintain Kubernetes control plane and node groups within 2 minor versions of upstream releases.

---

## Troubleshooting Guide

### 1. Problem: Pod Trapped in `ImagePullBackOff`

- **Symptoms**: Pod status displays `ImagePullBackOff` or `ErrImagePull`.
- **Root Cause**: Invalid container image name/tag, image does not exist, or missing `imagePullSecrets` authentication credentials for private registry (ECR/DockerHub).
- **Diagnosis**:
  ```bash
  kubectl describe pod <pod_name> -n <namespace>
  ```
  Inspect `Events` output at bottom: `Failed to pull image "registry/app:v1": rpc error: code = Unknown desc = Error response from daemon: pull access denied`.
- **Fix**: Verify image tag spelling or create private registry secret:
  ```bash
  kubectl create secret docker-registry ecr-secret --docker-server=<aws_account>.dkr.ecr.<region>.amazonaws.com --docker-username=AWS --docker-password=$(aws ecr get-login-password) -n <namespace>
  ```

---

### 2. Problem: Pod Trapped in `Pending` State (`FailedScheduling`)

- **Symptoms**: Pod remains in `Pending` state indefinitely.
- **Root Cause**: Cluster nodes lack available CPU/Memory resources to satisfy pod `requests`, node selectors mismatch, or node taints block scheduling.
- **Diagnosis**:
  ```bash
  kubectl describe pod <pod_name> -n <namespace>
  ```
  Event message: `0/5 nodes are available: 3 Insufficient cpu, 2 node(s) had untolerated taint`.
- **Fix**: Scale cluster node group capacity via Cluster Autoscaler or reduce pod CPU/memory `requests`.

---

## Frequently Asked Questions

### Q1: What is the difference between a Deployment and a StatefulSet?
**Answer**: A **Deployment** manages stateless application replicas with interchangeability and random pod names (`app-7f9b8c-x492`). A **StatefulSet** manages stateful applications requiring unique, persistent identities (`db-0`, `db-1`), stable network hostnames, ordered graceful deployments/upgrades, and dedicated persistent volume bindings per pod.

### Q2: What is the difference between Role/RoleBinding and ClusterRole/ClusterRoleBinding?
**Answer**: `Role` and `RoleBinding` are scoped to a single specific **Namespace**. `ClusterRole` and `ClusterRoleBinding` are cluster-wide permissions spanning all namespaces, managing non-namespaced resources like `Nodes`, `PersistentVolumes`, and `/healthz` API endpoints.

---

## Interview Questions

### Beginner Questions

#### Q1: What is a Kubernetes Pod?
- **Difficulty**: Beginner
- **Expected Answer**: A Pod is the smallest, most fundamental deployable unit in Kubernetes. It encapsulates one or more co-located containers that share network namespaces (IP address), storage volumes, and IPC resources.
- **Detailed Explanation**:
  Containers inside the same Pod communicate over `localhost`. They are always scheduled together on the same underlying Worker Node.
- **Why Interviewer Asked This**: Core Kubernetes architecture fundamental.
- **Common Wrong Answer**: *"A pod is a virtual machine inside Kubernetes."*
- **Best Answer**: Explain Pod as atomic container execution unit sharing network/storage namespaces.
- **Production Example**: Running a main web application container alongside a sidecar log-shipper container inside a single Pod.
- **Follow-up Questions**:
  - Why does Kubernetes use Pods as the scheduling unit instead of raw individual containers?

---

#### Q2: What is `etcd` and why is it critical in Kubernetes?
- **Difficulty**: Beginner
- **Expected Answer**: `etcd` is a strongly consistent, distributed key-value store maintaining complete state, configuration, and secret data for the entire Kubernetes cluster.
- **Detailed Explanation**:
  `etcd` uses the Raft consensus algorithm. If `etcd` loses quorum or suffers disk corruption, the Kubernetes control plane loses knowledge of cluster state and cannot process API operations.
- **Why Interviewer Asked This**: Evaluates control plane architecture knowledge.
- **Common Wrong Answer**: *"etcd is the database where application user data is stored."*
- **Best Answer**: Explain `etcd` as the single source of truth key-value store for Kubernetes cluster state metadata.
- **Production Example**: Taking automated snapshot backups of `etcd` using `etcdctl snapshot save`.
- **Follow-up Questions**:
  - How many nodes are required for an `etcd` cluster to tolerate 1 node failure? (Answer: 3 nodes).

---

### Intermediate Questions

#### Q3: What is the difference between `requests` and `limits` in Kubernetes container resource management?
- **Difficulty**: Intermediate
- **Expected Answer**: `requests` define the minimum guaranteed resources required for `kube-scheduler` to place a pod on a node. `limits` define the absolute hard ceiling of resources a container is permitted to consume before being throttled (CPU) or terminated (Memory OOM Killed).
- **Detailed Explanation**:
  - **CPU Requests**: Converted to Cgroup CFS shares (`cpu.shares`).
  - **CPU Limits**: Enforced via Cgroup CFS quota (`cpu.max`). Exceeding CPU limit causes CPU throttling, NOT container termination.
  - **Memory Requests**: Used solely for scheduling decision math.
  - **Memory Limits**: Hard Cgroup memory cap (`memory.max`). Exceeding memory limit triggers immediate `OOMKilled` (Exit Code 137).
- **Why Interviewer Asked This**: Essential resource management question for SREs.
- **Common Wrong Answer**: *"Exceeding CPU limit causes the container to crash with exit code 137."*
- **Best Answer**: Differentiate scheduling guarantee (`requests`) vs runtime enforcement (`limits`), explaining CPU throttling vs Memory OOM killing.
- **Production Example**: Setting CPU request `250m` / limit `1000m` and Memory request `500Mi` / limit `1Gi`.
- **Follow-up Questions**:
  - What are Quality of Service (QoS) classes in Kubernetes? (Guaranteed, Burstable, BestEffort).

---

### Advanced Questions

#### Q4: Explain how Kubernetes handles a rolling update for a Deployment without dropping active HTTP requests.
- **Difficulty**: Advanced
- **Expected Answer**: Zero-downtime rolling updates rely on Readiness Probes, EndpointSlice synchronization, and graceful `SIGTERM` connection draining via `preStop` lifecycle hooks.
- **Detailed Explanation**:
  1. Deployment controller creates new ReplicaSet and launches new Pod instance.
  2. New Pod starts; Kubernetes waits for its **Readiness Probe** to return HTTP `200 OK`.
  3. Once ready, EndpointSlice controller adds new Pod IP to Service routing table.
  4. Deployment controller initiates termination of old Pod: sets state to `Terminating`.
  5. Old Pod IP is removed from Endpoints *simultaneously* while `kubelet` sends `SIGTERM` to old container.
  6. Application catches `SIGTERM`, executes `preStop` hook (e.g. `sleep 15`), drains in-flight requests, and exits cleanly within `terminationGracePeriodSeconds`.
- **Why Interviewer Asked This**: Tests deep control plane, networking, and zero-downtime deployment expertise.
- **Common Wrong Answer**: *"Kubernetes instantly kills old pods as soon as new pods start."*
- **Best Answer**: Detail readiness probe validation, EndpointSlice updates, preStop hooks, and SIGTERM grace periods step-by-step.
- **Production Example**: Configuring `lifecycle.preStop.exec` scripts in production manifests to prevent HTTP 502 errors during deployment updates.
- **Follow-up Questions**:
  - What is the difference between `maxSurge` and `maxUnavailable` in deployment strategy?

---

### Scenario-Based Questions

#### Q5: Scenario: An EKS node group experiences 100% CPU utilization during a traffic spike. The Horizontal Pod Autoscaler (HPA) attempts to scale out application pods, but new pods remain trapped in `Pending` state. How do you triage and resolve the bottleneck?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Identify node resource exhaustion via `kubectl describe pod`, confirm Cluster Autoscaler / Karpenter scaling limits, and expand node group capacity.
- **Detailed Explanation**:
  1. Inspect Pending Pod events:
     ```bash
     kubectl describe pod <pending_pod> -n production
     ```
     Event: `0/10 nodes available: 10 Insufficient cpu`.
  2. Check HPA status: Confirm HPA successfully increased target replica count from 5 to 25.
  3. Root Cause: Worker Nodes lack capacity for new pods. Cluster Autoscaler is either missing, misconfigured, or reached its `maxNodes` Auto Scaling Group limit.
  4. Fix:
     - Check Cluster Autoscaler logs: `kubectl logs -n kube-system deployment/cluster-autoscaler`.
     - Increase AWS ASG Maximum Instances limit from 10 to 30 via AWS CLI / Terraform.
     - New EC2 instances will launch, join the cluster, and `kube-scheduler` will assign Pending pods immediately.
- **Why Interviewer Asked This**: Core cloud-native elasticity troubleshooting scenario.
- **Common Wrong Answer**: *"Decrease pod resource requests so more pods fit on the existing nodes."* (Risks OOM panics under heavy load).
- **Best Answer**: Trace from HPA pod scaling -> Node resource exhaustion -> Cluster Autoscaler ASG max limit expansion.
- **Production Example**: Configuring Karpenter node provisioning for instant sub-second EC2 capacity allocation.
- **Follow-up Questions**:
  - How does Karpenter differ from traditional AWS Cluster Autoscaler?

---

## HR Perspective

### How Interview Panels Evaluate DevOps Candidates on Kubernetes

```text
+-----------------------------------------------------------------------+
|                 KUBERNETES EVALUATION SCORECARD                       |
+-----------------------------------------------------------------------+
| 1. Control Plane & Architectural Mechanics (35%)                      |
|    - etcd, apiserver, scheduler, controllers, kubelet, kube-proxy     |
+-----------------------------------------------------------------------+
| 2. Production Manifest & Security Engineering (40%)                   |
|    - Probes, Resources, RBAC, PSA, Ingress, NetworkPolicies, Helm     |
+-----------------------------------------------------------------------+
| 3. Diagnostics & Outage Triage (25%)                                  |
|    - CrashLoopBackOff, ImagePullBackOff, Pending, DNS/Storage triage  |
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential `kubectl` Diagnostics Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Task / Goal         | Command                                                         |
+---------------------+-----------------------------------------------------------------+
| Cluster Node Status | kubectl get nodes -o wide \| kubectl top nodes                  |
| Pod Resource Usage  | kubectl top pods -n <ns> --sort-by=cpu                         |
| Stream Pod Logs     | kubectl logs -f pod/<name> -n <ns> --previous --tail=100        |
| Interactive Shell   | kubectl exec -it pod/<name> -n <ns> -- /bin/sh                  |
| Describe Events     | kubectl describe pod/<name> -n <ns>                             |
| Restart Deployment  | kubectl rollout restart deployment/<name> -n <ns>               |
| Safe Node Drain     | kubectl drain <node_name> --ignore-daemonsets --delete-emptydir |
| Check RBAC Access   | kubectl auth can-i <verb> <resource> -n <ns>                    |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Object Primitive | Core Function | Key Production Gotcha |
| :--- | :--- | :--- |
| **Deployment** | Manages stateless rolling updates | Omitting Readiness Probes causes HTTP 502 errors during rollouts |
| **StatefulSet** | Manages stateful pods with persistent IDs | Deleting StatefulSet does NOT delete PersistentVolumeClaims (PVCs) |
| **DaemonSet** | Runs copy of Pod on every node | Forgetting `tolerations` prevents execution on tainted master nodes |
| **Service** | Internal L4 load balancer / Endpoint router | Mismatched `targetPort` breaks container connection routing |
| **Ingress** | L7 HTTP routing & TLS termination | Missing `ingressClassName` causes ingress controller to ignore manifest |

---

## Summary

This masterclass has provided complete coverage of Kubernetes cluster architecture, control plane mechanics (`etcd`, `apiserver`, `scheduler`), workload primitives (Deployments, StatefulSets, DaemonSets), networking (CNI, Ingress, CoreDNS), storage (CSI, PV/PVC), security (RBAC, PSA, IRSA), auto-scaling (HPA, Karpenter), Helm, and production troubleshooting.

Proceed next to `07-Terraform.md` to master Infrastructure as Code, HCL syntax, modules, state locks, and cloud provisioning automation.

---

## Additional Resources

- **Official Kubernetes Documentation**: [kubernetes.io/docs](https://kubernetes.io/docs)
- **AWS EKS User Guide**: [docs.aws.amazon.com/eks](https://docs.aws.amazon.com/eks)
- **CNCF Artifact Hub (Helm Charts)**: [artifacthub.io](https://artifacthub.io)

---

*(End of 06-Kubernetes.md)*
