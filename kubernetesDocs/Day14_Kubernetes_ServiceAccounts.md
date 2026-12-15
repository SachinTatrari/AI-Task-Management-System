# Day 14 — Kubernetes ServiceAccounts

## 1. What is a ServiceAccount?

A ServiceAccount provides an identity to a workload running inside Kubernetes.

When an application running inside a Pod needs to communicate with the Kubernetes API server, Kubernetes needs to know **who is making the request**.

A ServiceAccount provides that identity.

Think of it this way:

- ServiceAccount = Identity
- Authentication = Verifying identity
- RBAC = Permissions associated with that identity
- Token = Credential used to prove identity

**Important:** Having a ServiceAccount does not automatically grant permissions. Permissions are controlled separately through RBAC.

---

## 2. Default ServiceAccount

Every Kubernetes Namespace automatically gets a ServiceAccount named `default`.

Check ServiceAccounts:

```bash
kubectl get serviceaccounts -n development
```

You may see:

```text
NAME           SECRETS   AGE
default                  14d
developer-sa             14d
```

Each Namespace has its own `default` ServiceAccount.

For example:

- `default` in `development`
- `default` in `database`
- `default` in `kube-system`

These are separate identities.

A ServiceAccount's full username follows this format:

```text
system:serviceaccount:<namespace>:<serviceaccount-name>
```

Example:

```text
system:serviceaccount:development:default
```

---

## 3. Assigning a ServiceAccount to a Pod

We can specify which ServiceAccount a Pod should use through `serviceAccountName`.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-sa-pod
  namespace: development
spec:
  serviceAccountName: application-sa
  containers:
    - name: test-container
      image: busybox:1.36
      command: ["sleep", "3600"]
```

The important field is:

```yaml
serviceAccountName: application-sa
```

This associates the Pod with the `application-sa` identity.

If we don't specify a ServiceAccount, Kubernetes uses the Namespace's `default` ServiceAccount.

---

## 4. Creating a Custom ServiceAccount

We created a dedicated ServiceAccount using YAML.

File: `application-serviceaccount.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: application-sa
  namespace: development
automountServiceAccountToken: true
```

Apply:

```bash
kubectl apply -f application-serviceaccount.yaml
```

Verify:

```bash
kubectl get serviceaccounts -n development
```

### Why create custom ServiceAccounts?

Using dedicated ServiceAccounts allows us to follow the principle of least privilege.

Different applications can have different identities and permissions instead of sharing one identity unnecessarily.

---

## 5. ServiceAccount Tokens

A Pod can use a ServiceAccount token to authenticate with the Kubernetes API server.

Modern Kubernetes generally uses **short-lived, projected ServiceAccount tokens**, rather than relying on permanently stored Secret-based tokens.

The token is obtained through the TokenRequest API.

The token is projected into the Pod filesystem, normally at:

```text
/var/run/secrets/kubernetes.io/serviceaccount/
```

This directory normally contains:

| File | Purpose |
|---|---|
| `token` | Bearer token used for API authentication |
| `ca.crt` | CA certificate used to verify the API server's TLS certificate |
| `namespace` | Namespace associated with the Pod |

We inspected these files from inside our test Pod.

### How does token rotation work?

Projected tokens have an expiration time.

Kubernetes uses the kubelet to manage and refresh projected tokens before they expire.

The projected volume is updated using an atomic directory/symlink update mechanism.

This means applications should not assume the token remains unchanged forever.

**Best practice:** Applications should reread the token file when needed instead of caching the original token indefinitely.

---

## 6. JWT — JSON Web Token

A ServiceAccount token is generally formatted as a JWT.

A JWT has three sections separated by dots:

```text
HEADER.PAYLOAD.SIGNATURE
```

### Header

Contains information such as the token type and signing algorithm.

### Payload

Contains claims about the token, such as:

| Claim | Meaning |
|---|---|
| `iss` | Issuer |
| `sub` | Subject / identity |
| `aud` | Intended audience |
| `exp` | Expiration time |
| `iat` | Issued-at time |
| `nbf` | Not-before time |

For our ServiceAccount, the subject identifies the workload identity:

```text
system:serviceaccount:development:application-sa
```

### Signature

The signature allows the API server to verify that the token's signed contents have not been modified.

### Is a JWT encrypted?

Not necessarily.

A typical signed JWT is Base64URL-encoded, not encrypted.

This means someone who obtains a token can decode and read its payload.

However, they cannot modify the payload and create a valid replacement signature without access to the signing key.

**Important:** Never share or expose a real ServiceAccount token. It is a credential.

---

## 7. Understanding the JWT decoding command

We examined this shell pipeline:

```bash
echo "$TOKEN" | cut -d '.' -f 2 | tr '_-' '/+' | base64 -d
```

Let's understand each component.

### Step 1: echo

```bash
echo "$TOKEN"
```

Prints the token stored in the `TOKEN` variable.

### Step 2: cut

```bash
cut -d '.' -f 2
```

- `-d '.'` specifies the delimiter.
- `-f 2` extracts the second field.

Since JWT sections are separated by dots, this extracts the payload.

### Step 3: tr

```bash
tr '_-' '/+'
```

JWT uses Base64URL encoding.

This translates:

- `_` into `/`
- `-` into `+`

These characters differ from standard Base64.

### Step 4: base64

```bash
base64 -d
```

Decodes the Base64 content into readable JSON.

Note: Some JWT payloads omit Base64 padding (`=`). A decoder may require padding to be restored. This simple pipeline is useful for understanding the transformation, but it is not a complete JWT verification procedure.

**Remember:** Decoding a JWT does not verify its signature.

---

## 8. Token mounting and automountServiceAccountToken

Kubernetes normally mounts the ServiceAccount token automatically into a Pod.

We can control this behaviour using:

```yaml
automountServiceAccountToken: false
```

This can be configured at two levels:

1. ServiceAccount level.
2. Pod level.

Example at Pod level:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-pod
  namespace: development
spec:
  serviceAccountName: application-sa
  automountServiceAccountToken: false
  containers:
    - name: app
      image: nginx:latest
```

### Important precedence rule

If the Pod specifies `automountServiceAccountToken`, its setting takes precedence over the ServiceAccount's setting.

Disabling automount:

- Prevents the normal automatic ServiceAccount token projection.
- Does not delete the ServiceAccount.
- Does not remove RBAC permissions or bindings.
- Does not prevent authentication through other separately supplied credentials.

### Security best practice

If an application does not need Kubernetes API access, disable automatic token mounting.

If it does need API access, use a dedicated ServiceAccount and grant only the permissions required.

---

## 9. Connecting ServiceAccounts with RBAC

A ServiceAccount provides identity, but RBAC determines what that identity can do.

We created a Role:

File: `application-readonly-role.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: application-readonly
  namespace: development
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
```

This Role allows:

- Getting a Deployment.
- Listing Deployments.
- Watching Deployment changes.

It does not allow deleting Deployments or accessing Pods.

### RoleBinding

We connected the ServiceAccount to the Role using a RoleBinding.

File: `application-rolebinding.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: application-readonly-binding
  namespace: development
subjects:
  - kind: ServiceAccount
    name: application-sa
    namespace: development
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: application-readonly
```

The relationship is:

```text
Pod
 |
 | serviceAccountName
 v
ServiceAccount
 |
 | RoleBinding
 v
Role
 |
 v
Allowed operations
```

### Checking permissions

We used:

```bash
kubectl auth can-i list deployments \
  --as=system:serviceaccount:development:application-sa \
  -n development
```

Expected:

```text
yes
```

Checking delete permission:

```bash
kubectl auth can-i delete deployments \
  --as=system:serviceaccount:development:application-sa \
  -n development
```

Expected:

```text
no
```

Checking Pod access:

```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:development:application-sa \
  -n development
```

Expected:

```text
no
```

This demonstrated that permissions depend on the specific resource, API group, verb and Namespace.

---

## 10. Testing actual Kubernetes API authentication with curl

This was one of the most important practical exercises of Day 14.

We created a temporary Pod using the custom ServiceAccount and entered its shell:

```powershell
kubectl exec -it -n development api-test-pod -- sh
```

Inside the container:

```bash
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)

CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
```

These commands load the token and CA certificate paths into shell variables.

### Successful request: List Deployments

```bash
curl -sS \
  --cacert "$CA" \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/apis/apps/v1/namespaces/development/deployments
```

We received a successful response:

```json
{
  "kind": "DeploymentList",
  "apiVersion": "apps/v1",
  "items": []
}
```

The empty `items` array meant that there were no Deployments in the Namespace. It did not mean the request failed.

### Understanding the curl options

| Option | Purpose |
|---|---|
| `-s` | Silent mode |
| `-S` | Show errors even in silent mode |
| `--cacert` | Use the supplied CA certificate for TLS verification |
| `-H` | Add an HTTP header |

The HTTP header:

```text
Authorization: Bearer <TOKEN>
```

provides the credential for authentication.

The API server validates the token and then evaluates RBAC permissions.

### Failed authorization: List Pods

We tried:

```bash
curl -i -sS \
  --cacert "$CA" \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/development/pods
```

The API server returned:

```text
HTTP/2 403
```

And an error similar to:

```text
User "system:serviceaccount:development:application-sa"
cannot list resource "pods"
in API group ""
in the namespace "development".
```

This was expected.

Why?

Because the token successfully authenticated the ServiceAccount, but the Role did not grant permission to list Pods.

### Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Who are you? | What can you do? |
| Token validation | RBAC evaluation |
| Establishes identity | Checks permissions |

A 403 response here showed that authentication had succeeded but authorization had denied the requested operation.

### GET vs LIST in Kubernetes RBAC

An HTTP GET request does not always mean the RBAC verb is `get`.

| API request | RBAC verb |
|---|---|
| GET a collection of Deployments | `list` |
| GET one named Deployment | `get` |
| Watch changes to Deployments | `watch` |

The API request path and whether it targets a collection or a named object matter.

---

## 11. Understanding the Kubernetes API URL

We used:

```text
https://kubernetes.default.svc/apis/apps/v1/namespaces/development/deployments
```

Breakdown:

| URL section | Meaning |
|---|---|
| `https://` | HTTPS connection |
| `kubernetes` | Kubernetes API Service name |
| `default` | Namespace of the API Service |
| `svc` | Kubernetes Service DNS suffix |
| `apis` | API group endpoint |
| `apps` | API group |
| `v1` | API version |
| `namespaces/development` | Target Namespace |
| `deployments` | Requested resource collection |

For core API resources such as Pods, the path uses `/api/v1`, not `/apis/apps/v1`.

---

## 12. Token creation using kubectl

We also covered:

```bash
kubectl create token application-sa -n development
```

This requests a ServiceAccount token through the TokenRequest mechanism.

You can request a duration:

```bash
kubectl create token application-sa \
  -n development \
  --duration=10m
```

The API server controls the actual token lifetime; the requested duration is not an absolute guarantee.

You can also specify an audience:

```bash
kubectl create token application-sa \
  -n development \
  --audience=example-api
```

An audience helps restrict which service should accept a token. The receiving service must validate the audience claim.

Do not print, share or store these tokens unnecessarily.

---

## 13. ServiceAccount security — Least privilege

Consider two workloads.

### Workload A: Normal Node.js application

It:
- Serves HTTP requests.
- Connects to MongoDB.
- Does not communicate with the Kubernetes API.

Recommended configuration:

```yaml
spec:
  serviceAccountName: node-app-sa
  automountServiceAccountToken: false
```

### Workload B: Kubernetes-aware application

It:
- Reads Deployment information.
- Communicates with the Kubernetes API.
- Needs limited read permissions.

Recommended configuration:

- Dedicated ServiceAccount.
- Token mounting enabled.
- Narrowly scoped Role.
- RoleBinding connecting the identity to that Role.

### Security principle

**Never give a workload more privileges than it needs.**

Avoid granting `cluster-admin` to application workloads unless there is a genuinely justified administrative requirement.

---

## 14. Practical commands covered on Day 14

| Command | Purpose |
|---|---|
| `kubectl get serviceaccounts -n development` | List ServiceAccounts |
| `kubectl describe serviceaccount application-sa -n development` | Inspect a ServiceAccount |
| `kubectl create serviceaccount application-sa -n development` | Create a ServiceAccount |
| `kubectl create token application-sa -n development` | Request a token |
| `kubectl auth can-i list deployments --as=... -n development` | Check authorization |
| `kubectl exec -it api-test-pod -n development -- sh` | Open a shell inside a Pod |
| `cat /var/run/secrets/kubernetes.io/serviceaccount/token` | Read the mounted token (handle securely) |
| `curl -H "Authorization: Bearer $TOKEN" ...` | Make an authenticated API request |
| `kubectl delete serviceaccount application-sa -n development` | Delete a ServiceAccount |

---

## 15. Day 14 key takeaways

1. A ServiceAccount gives a workload an identity.
2. A Pod uses a ServiceAccount through `serviceAccountName`.
3. Every Namespace has its own `default` ServiceAccount.
4. Modern Kubernetes uses projected, short-lived tokens.
5. A JWT is signed, not necessarily encrypted.
6. Decoding a JWT does not verify its signature.
7. Authentication and authorization are separate.
8. RBAC determines which resources and operations an identity can access.
9. GET on a collection maps to `list`; GET on an individual object maps to `get`.
10. Disable automatic token mounting when the application does not need Kubernetes API access.
11. Use dedicated ServiceAccounts and least-privilege permissions for workloads that need API access.

---

