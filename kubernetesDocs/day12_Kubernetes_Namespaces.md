# Day 12 – Kubernetes Namespaces

## 1. What are Kubernetes Namespaces?

A Namespace is a Kubernetes object that provides logical separation and organization of resources within a single Kubernetes cluster.

Imagine a company using one Kubernetes cluster for three environments:

- Development
- Testing
- Production

Instead of mixing all resources together, we can organize them into separate Namespaces.

```text
Kubernetes Cluster
│
├── development
│   ├── task-api
│   ├── mongo
│   └── services
│
├── testing
│   ├── task-api
│   ├── mongo
│   └── services
│
└── production
    ├── task-api
    ├── mongo
    └── services
```

### Why do we need Namespaces?

1. Organize resources logically.
2. Allow identical resource names in different environments.
3. Configure access permissions separately using RBAC.
4. Apply resource quotas to individual Namespaces.
5. Apply NetworkPolicies to control communication between Pods.

### Important distinction

Namespaces provide logical separation, not complete security isolation.

They do not automatically prevent Pods in different Namespaces from communicating.

---

## 2. Default Kubernetes Namespaces

Kubernetes automatically creates four standard Namespaces.

| Namespace | Purpose |
|---|---|
| `default` | Used when no Namespace is specified |
| `kube-system` | Kubernetes system components |
| `kube-public` | Publicly readable resources |
| `kube-node-lease` | Stores Node Lease objects used for heartbeats |

Our Kind cluster also contained:

| Namespace | Purpose |
|---|---|
| `local-path-storage` | Contains the local-path storage provisioner |

### Inspect Namespaces

```powershell
kubectl get namespaces
```

Alternative:

```powershell
kubectl get ns
```

Both commands provide the same result.

---

## 3. Creating and Managing Namespaces

### Create a Namespace

```powershell
kubectl create namespace development
kubectl create namespace database
```

### Verify

```powershell
kubectl get namespaces
```

### Delete a Namespace

```powershell
kubectl delete namespace development
```

Deleting a Namespace also deletes its namespaced resources, such as Pods, Services, Deployments, ConfigMaps and Secrets.

**Important:** Namespace deletion is destructive. Always inspect its resources before deleting it.

---

## 4. Namespace-scoped resource names

One of the most important properties of Namespaces is that two resources can have the same name if they belong to different Namespaces.

Example:

```text
development Namespace
    Pod: task-api

production Namespace
    Pod: task-api
```

Kubernetes allows both Pods to exist.

Conceptually, Kubernetes identifies a namespaced resource using:

```text
(namespace, resource-name)
```

Therefore:

```text
development/task-api
production/task-api
```

are two different resource identities.

### Why not simply use different names?

We could use:

```text
task-api-dev
task-api-test
task-api-prod
```

This is valid, but Namespaces provide more than naming convenience.

| Requirement | Different names | Namespaces |
|---|---|---|
| Unique names | Yes | Yes, within each Namespace |
| Logical grouping | Naming convention | Native Kubernetes organization |
| RBAC separation | Not directly | Yes |
| Resource quotas | Not directly | Yes |
| NetworkPolicies | Not directly | Yes |
| Delete an entire environment's namespaced resources | Requires resource selection or individual deletion | Delete its Namespace |

### Can the same Pod exist in multiple Namespaces?

No.

A Pod belongs to exactly one Namespace.

However, we can deploy the same container image into multiple Namespaces.

For example:

```text
development/task-api
    Image: task-api:v1

production/task-api
    Image: task-api:v1
```

These are separate Pod instances with separate identities, IP addresses, runtime states and lifecycles.

**Same application image does not mean same running Pod.**

---

## 5. kubectl Namespace selection

By default:

```powershell
kubectl get pods
```

lists Pods in the current Namespace.

### Specify a Namespace explicitly

```powershell
kubectl get pods -n development
kubectl get pods -n production
kubectl get services -n database
```

`-n` is shorthand for `--namespace`.

### List resources across all Namespaces

```powershell
kubectl get pods -A
```

Equivalent:

```powershell
kubectl get pods --all-namespaces
```

### Delete a Pod in a particular Namespace

```powershell
kubectl delete pod task-api -n production
```

Without `-n`, kubectl uses the current Namespace.

### Change the default Namespace

```powershell
kubectl config set-context --current --namespace=development
```

Now:

```powershell
kubectl get pods
```

automatically looks in `development`.

Verify:

```powershell
kubectl config view --minify
```

Look for:

```yaml
contexts:
  - context:
      namespace: development
```

Switch back to default:

```powershell
kubectl config set-context --current --namespace=default
```

**Important:** Changing the default Namespace only changes kubectl's command context. It does not move existing resources or change the cluster itself.

---

## 6. Kubernetes Services

Pods are ephemeral. They can be deleted, recreated and assigned different IP addresses.

Suppose a MongoDB Pod has this IP:

```text
10.244.0.8
```

If the Pod is recreated, it might receive a different IP.

A Kubernetes Service provides a stable network endpoint for accessing a group of backend Pods.

Services discover their backends using Pod labels and selectors.

### Four primary Service types

#### 6.1 ClusterIP

The default Service type.

- Provides a stable internal virtual IP.
- Accessible within the cluster.
- Not directly exposed outside the cluster.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo
spec:
  type: ClusterIP
  selector:
    app: mongo
  ports:
    - port: 27017
      targetPort: 27017
```

Use case: Task API communicating with MongoDB.

#### 6.2 NodePort

Exposes a Service through a port on each Node.

- Uses a NodePort, normally in the range 30000–32767.
- Also receives a ClusterIP.
- Can be accessed using a Node IP and NodePort, subject to network accessibility.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: task-api-service
spec:
  type: NodePort
  selector:
    app: task-api
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 30080
```

Use case: Development access to an application.

#### 6.3 LoadBalancer

- Exposes a Service through an external load balancer.
- Commonly used in cloud environments.
- Requires a cloud-provider integration or supported load-balancer implementation.

Use case: Exposing a production application through a cloud load balancer.

#### 6.4 ExternalName

Maps a Kubernetes Service name to an external DNS name.

- Returns a DNS CNAME record.
- Does not create a normal Pod backend or proxy traffic.

Use case: Giving an externally hosted database a Kubernetes DNS name.

### Comparison

| Type | Main purpose |
|---|---|
| ClusterIP | Internal cluster communication |
| NodePort | Access through Node IP and port |
| LoadBalancer | External load-balancer access |
| ExternalName | DNS alias for an external service |

---

## 7. Understanding Service ports

Our Task API Service displayed:

```text
PORT(S): 3000:30080/TCP
```

These values represent two different ports.

| Field | Meaning |
|---|---|
| `port` | Port exposed by the Service |
| `targetPort` | Port on the destination Pod |
| `nodePort` | Port exposed on the Node |

Example:

```yaml
ports:
  - port: 3000
    targetPort: 3000
    nodePort: 30080
```

Conceptual traffic flow:

```text
External Client
      |
      v
Node IP:30080
      |
      v
NodePort
      |
      v
Service ClusterIP:3000
      |
      v
Task API Pod:3000
```

A NodePort Service also has a ClusterIP, so internal clients can use it like a normal ClusterIP Service.

**Kind note:** Configuring a NodePort does not automatically guarantee that the Windows host can reach `localhost:30080`. Kind's Docker networking and port mappings also matter.

### Why MongoDB uses ClusterIP

Our architecture:

```text
External Client
      |
      v
Task API Service (NodePort)
      |
      v
Task API Pod
      |
      v
Mongo Service (ClusterIP)
      |
      v
MongoDB Pod
```

MongoDB needs internal application access, not direct external exposure.

This follows the principle of exposing only the services that need to be exposed.

---

## 8. Service selectors and Pod labels

A Service uses selectors to identify the Pods that should receive traffic.

Our MongoDB Service contained:

```yaml
spec:
  selector:
    app: mongo
```

Our MongoDB Pod had:

```yaml
metadata:
  labels:
    app: mongo
    pod-template-hash: 7ddb68d6b7
```

The selector matched the Pod because both contained:

```text
app=mongo
```

The additional `pod-template-hash` label was not relevant to the Service selector.

### Inspect Pod labels

```powershell
kubectl get pods -n default --show-labels
```

### Inspect Service selector

```powershell
kubectl get service mongo -n default -o jsonpath="{.spec.selector}"
```

### What if the selector doesn't match?

Suppose the Service has:

```yaml
selector:
  app: mongo
```

But the Pod has:

```yaml
labels:
  app: database
```

Then:

1. The Service continues to exist.
2. The Pod continues running.
3. The selector no longer matches.
4. The Pod is removed from the Service's eligible backend endpoints.
5. The Service has no ready backend from that Pod.

A Service can therefore exist and have a ClusterIP but still fail to route traffic because it has no matching backend.

---

## 9. Endpoints and EndpointSlices

Historically, Kubernetes used Endpoints objects to represent backend addresses for Services.

We ran:

```powershell
kubectl get endpoints mongo -n default
```

Output:

```text
NAME    ENDPOINTS
mongo   10.244.0.8:27017
```

This showed that the MongoDB Service had an endpoint at:

```text
10.244.0.8:27017
```

However, Kubernetes now recommends EndpointSlices instead of the older Endpoints API.

### Inspect EndpointSlices

```powershell
kubectl get endpointslices -n default
```

Find the EndpointSlice associated with MongoDB:

```powershell
kubectl get endpointslices -n default -l kubernetes.io/service-name=mongo
```

Inspect it:

```powershell
kubectl describe endpointslice -n default -l kubernetes.io/service-name=mongo
```

Our output showed:

```text
Name:       mongo-bwqv8
Namespace:  default

Ports:
  Port: 27017
  Protocol: TCP

Endpoints:
  Addresses: 10.244.0.8
  Conditions:
    Ready: true
  TargetRef: Pod/mongo-7ddb68d6b7-qx67k
  NodeName: devops-lab-control-plane
```

### Important EndpointSlice fields

| Field | Meaning |
|---|---|
| `AddressType` | Address type, such as IPv4 |
| `Ports` | Backend port |
| `Addresses` | Backend Pod IP |
| `Ready` | Whether the endpoint is ready |
| `TargetRef` | Associated Kubernetes Pod |
| `NodeName` | Node hosting the Pod |

### Why does EndpointSlice have a different name?

Our Service was named:

```text
mongo
```

But its EndpointSlice was:

```text
mongo-bwqv8
```

Kubernetes automatically generates EndpointSlice names.

The association is identified by:

```yaml
kubernetes.io/service-name: mongo
```

### What happens when a Pod is recreated?

Suppose MongoDB's old Pod IP is:

```text
10.244.0.8
```

A replacement Pod might receive:

```text
10.244.0.12
```

The EndpointSlice controller updates the backend information.

The Service name and ClusterIP remain stable.

The Task API does not need to track the changing Pod IP.

### Important internal distinction

- DNS resolves the Service name to its ClusterIP.
- EndpointSlices represent the backend endpoints.
- The Service networking implementation, typically kube-proxy in our cluster, programs the routing rules that direct traffic to those endpoints.

---

## 10. Kubernetes DNS

Every normal Kubernetes Service gets a DNS name.

General format:

```text
<service-name>.<namespace>.svc.cluster.local
```

Example:

```text
mongo.database.svc.cluster.local
```

Breakdown:

| Component | Meaning |
|---|---|
| `mongo` | Service name |
| `database` | Namespace |
| `svc` | Indicates a Service |
| `cluster.local` | Default cluster DNS domain in our setup |

### Three common DNS formats

Suppose a Service named `mongo` exists in Namespace `database`.

| DNS name | Meaning |
|---|---|
| `mongo` | Short name, searched in caller's Namespace |
| `mongo.database` | Service in the database Namespace |
| `mongo.database.svc.cluster.local` | Fully qualified Service DNS name |

### Why does the short name behave differently?

Our BusyBox client was running in:

```text
development
```

Our Nginx Service was running in:

```text
database
```

When we executed:

```sh
wget -qO- http://nginx-service
```

DNS attempted to resolve the Service within the client's Namespace first.

It did not find the Service there.

When we executed:

```sh
wget -qO- http://nginx-service.database
```

DNS could resolve the Service in the database Namespace.

The fully qualified name also worked:

```sh
wget -qO- http://nginx-service.database.svc.cluster.local
```

### Inspect DNS configuration

Inside a Pod:

```sh
cat /etc/resolv.conf
```

Example configuration:

```text
search development.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

| Entry | Purpose |
|---|---|
| `development.svc.cluster.local` | Search the caller's Namespace |
| `svc.cluster.local` | Cluster Service DNS suffix |
| `cluster.local` | Cluster DNS domain |
| `10.96.0.10` | Kubernetes DNS Service IP |
| `ndots:5` | Influences DNS search behaviour |

---

## 11. Namespace isolation versus Network isolation

This was an important conceptual distinction we explored.

### Namespace isolation

Namespaces organize resources logically.

They help with:

- Resource organization
- RBAC permissions
- Resource quotas
- NetworkPolicy scope

However, Namespaces do not automatically block network communication.

### ClusterIP does not mean Namespace-only communication

A ClusterIP is an internal virtual IP belonging to a Service.

It does not restrict access to Pods within the Service's Namespace.

A Pod in `development` can access a ClusterIP Service in `database`, assuming network connectivity is permitted.

### NetworkPolicy

NetworkPolicies control which Pods can communicate with other Pods.

For example, a policy can allow traffic to production MongoDB only from Pods in the production Namespace.

Illustrative policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: restrict-mongo-access
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: mongo
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector: {}
```

This selects MongoDB Pods in `production` and permits ingress from Pods in that same Namespace.

**Important:** NetworkPolicy enforcement requires a supporting CNI/network plugin. Creating a NetworkPolicy object alone does not guarantee enforcement.

We will study NetworkPolicies further in the Security section of our roadmap.

---

## 12. Practical Exercise – Cross-Namespace Communication

This was the main hands-on exercise of Day 12.

### Step 1: Create Namespaces

```powershell
kubectl create namespace development
kubectl create namespace database
```

### Step 2: Deploy Nginx in database

```powershell
$yaml = @'
apiVersion: v1
kind: Pod
metadata:
  name: nginx-server
  namespace: database
  labels:
    app: nginx-server
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
'@

$yaml | kubectl apply -f -
```

### Step 3: Create a ClusterIP Service

```powershell
$yaml = @'
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: database
spec:
  type: ClusterIP
  selector:
    app: nginx-server
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
'@

$yaml | kubectl apply -f -
```

### Step 4: Create BusyBox client in development

```powershell
kubectl run test-client `
  --image=busybox:1.36 `
  --restart=Never `
  --namespace=development `
  --command -- sleep 3600
```

BusyBox is a lightweight Linux image containing common utilities.

We used it as a temporary diagnostic client.

The `sleep 3600` process keeps the container alive for one hour so that we can execute commands inside it.

### Step 5: Enter the container

```powershell
kubectl exec -it test-client -n development -- sh
```

### Step 6: Test DNS resolution

Inside BusyBox:

```sh
nslookup nginx-service.database.svc.cluster.local
```

Our output:

```text
Server: 10.96.0.10
Address: 10.96.0.10:53

Name: nginx-service.database.svc.cluster.local
Address: 10.96.121.32
```

This confirmed that Kubernetes DNS resolved the Service name to its ClusterIP.

### Step 7: Test HTTP connectivity

Our first attempt contained a typo:

```sh
wget -q0-
```

We used the number zero instead of uppercase letter O.

Correct command:

```sh
wget -qO- http://nginx-service.database.svc.cluster.local
```

The command returned:

```html
<h1>Welcome to nginx!</h1>
```

This confirmed that the BusyBox Pod in `development` successfully communicated with the Nginx Pod through a Service in `database`.

### Step 8: Compare short and cross-Namespace DNS names

We tested:

```sh
wget -qO- http://nginx-service
```

This did not resolve to the intended Service because the client was in `development`.

Then:

```sh
wget -qO- http://nginx-service.database
```

This successfully reached the Nginx Service.

This demonstrated how Kubernetes DNS search domains depend on the calling Pod's Namespace.

---

## 13. Debugging and Important Observations

### Problem 1: Nginx Pod remained Pending

The Pod showed:

```text
Status: Pending

Node: <none>
PodScheduled: False
```

The event reported:

```text
0/1 nodes are available:
1 node(s) had untolerated taint(s).
```

**Root cause:** Our original Kind Node still had the experimental `workload=database:NoSchedule` taint from Day 11.

The scheduler was behaving correctly.

We removed the old experimental taint rather than adding unnecessary tolerations to the Nginx Pod.

This reinforced the importance of checking Node taints when a Pod remains Pending.

### Problem 2: BusyBox wget typo

Incorrect:

```sh
wget -q0-
```

Correct:

```sh
wget -qO-
```

`-O` is uppercase letter O and means write output to a file. Using `-` sends the response body to standard output.

### Problem 3: Old Endpoints API warning

We received:

```text
Warning: v1 Endpoints is deprecated in v1.33+
use discovery.k8s.io/v1 EndpointSlice
```

This is a deprecation warning, not an error.

For modern Kubernetes inspection, prefer:

```powershell
kubectl get endpointslices -n default
```

---

## 14. Important Commands for Revision

```powershell
# List Namespaces
kubectl get namespaces

# Create Namespaces
kubectl create namespace development
kubectl create namespace database

# Delete Namespaces
kubectl delete namespace development database

# List Pods in all Namespaces
kubectl get pods -A

# List Pods in a particular Namespace
kubectl get pods -n development

# Inspect Services
kubectl get services -A

# Inspect a Service
kubectl get service mongo -n default -o yaml

# Inspect Pod labels
kubectl get pods -n default --show-labels

# Inspect a Service selector
kubectl get service mongo -n default -o jsonpath="{.spec.selector}"

# Inspect EndpointSlices
kubectl get endpointslices -n default

# Find EndpointSlices belonging to a Service
kubectl get endpointslices -n default -l kubernetes.io/service-name=mongo

# Switch default Namespace
kubectl config set-context --current --namespace=development

# Switch back to default
kubectl config set-context --current --namespace=default

# Inspect current context
kubectl config view --minify

# Execute a command inside a Pod
kubectl exec -it test-client -n development -- sh
```

---

## 15. Day 12 – Final Takeaways

1. Namespaces logically organize Kubernetes resources.
2. Different Namespaces can contain resources with identical names.
3. A Pod belongs to exactly one Namespace.
4. Namespaces do not create separate Kubernetes clusters.
5. `kubectl get pods` uses the current Namespace unless another is specified.
6. `-n` specifies a Namespace, while `-A` lists across all Namespaces.
7. Changing the current Namespace does not move resources.
8. ClusterIP is the default internal Service type.
9. NodePort exposes a Service through a port on each Node.
10. LoadBalancer provides an external load-balancing entry point when supported.
11. ExternalName maps a Service name to an external DNS name.
12. Services use selectors to discover matching Pods.
13. EndpointSlices represent Service backend endpoints.
14. Kubernetes DNS provides stable Service names.
15. Short Service names normally resolve within the caller's Namespace.
16. Cross-Namespace communication works by default when network controls permit it.
17. NetworkPolicies can restrict Pod-to-Pod communication when supported by the CNI.
