# Day 13 — Kubernetes RBAC (Role-Based Access Control)

## 1. What is RBAC?

RBAC stands for Role-Based Access Control.

It controls **who can perform which operations on which Kubernetes resources**.

Two important concepts:

- Authentication (AuthN): Who are you?
- Authorization (AuthZ): What are you allowed to do?

For example:
- Authentication identifies a user or ServiceAccount.
- Authorization determines whether that identity can list Pods, delete Deployments, read Secrets, etc.

## 2. Four fundamental RBAC objects

| Object | Purpose |
|---|---|
| Role | Defines permissions within a Namespace |
| RoleBinding | Grants a Role or ClusterRole within a Namespace |
| ClusterRole | Defines reusable permissions, including permissions for cluster-scoped resources |
| ClusterRoleBinding | Grants a ClusterRole at cluster scope |

### Role

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer-readonly
  namespace: development
rules:
  - apiGroups: [""]
    resources:
      - pods
      - services
    verbs:
      - get
      - list
      - watch

  - apiGroups:
      - apps
    resources:
      - deployments
    verbs:
      - get
      - list
      - watch
```

### RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-readonly-binding
  namespace: development
subjects:
  - kind: ServiceAccount
    name: developer-sa
    namespace: development
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: developer-readonly
```

Important: A RoleBinding supports exactly one `roleRef`. It can have multiple subjects, but only one Role or ClusterRole reference.

### ClusterRole

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pod-reader
rules:
  - apiGroups: [""]
    resources:
      - pods
    verbs:
      - get
      - list
      - watch
```

A ClusterRole can define permissions for namespaced and cluster-scoped resources.

### ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: pod-reader-cluster-binding
subjects:
  - kind: ServiceAccount
    name: developer-sa
    namespace: development
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: pod-reader
```

## 3. Understanding binding scope

A critical concept:

**The ClusterRole defines permissions. The binding determines where those permissions are granted.**

| Combination | Effective scope |
|---|---|
| Role + RoleBinding | One Namespace |
| ClusterRole + RoleBinding | One Namespace for namespaced resources |
| ClusterRole + ClusterRoleBinding | Cluster-wide |

A RoleBinding referencing a ClusterRole cannot grant permissions on cluster-scoped resources such as Nodes.

Example:

- ClusterRole allows listing Pods and Nodes.
- RoleBinding exists in `development`.
- Identity can list Pods in `development`.
- Identity cannot list Pods in `default`.
- Identity cannot list Nodes through that RoleBinding.

A ClusterRoleBinding referencing the same ClusterRole can grant access to Pods across Namespaces and to Nodes.

## 4. Subjects

Subjects identify who receives permissions.

Three principal subject types:

| Kind | Meaning |
|---|---|
| User | Human or external identity |
| Group | Collection of identities |
| ServiceAccount | Identity used by applications and workloads |

Example:

```yaml
subjects:
  - kind: ServiceAccount
    name: developer-sa
    namespace: development
```

Multiple subjects can be specified in one binding.

An empty or missing subjects list does not grant permissions to everyone.

ServiceAccounts have Kubernetes-provided group memberships, such as:

- `system:serviceaccounts`
- `system:serviceaccounts:development`

## 5. API groups, resources and verbs

A rule generally contains:

- `apiGroups`: API group to which the resource belongs.
- `resources`: Kubernetes resources being accessed.
- `verbs`: Allowed operations.

### Common API groups

| API group | Examples |
|---|---|
| `""` | Pods, Services, Secrets, ConfigMaps, Nodes |
| `apps` | Deployments, ReplicaSets, StatefulSets, DaemonSets |
| `batch` | Jobs, CronJobs |
| `networking.k8s.io` | Ingresses, NetworkPolicies |
| `rbac.authorization.k8s.io` | Roles, RoleBindings, ClusterRoles, ClusterRoleBindings |

The core API group is represented by an empty string.

Remember: `apiGroups` uses the group name, not the complete API version. For example, use `apps`, not `apps/v1`.

### Common verbs

| Verb | Meaning |
|---|---|
| get | Retrieve an individual resource |
| list | Retrieve a collection |
| watch | Monitor resource changes |
| create | Create resources |
| update | Replace/update an existing resource |
| patch | Partially modify a resource |
| delete | Delete a resource |
| deletecollection | Delete a collection |

## 6. Additive permissions

Kubernetes RBAC permissions are additive.

If multiple applicable bindings grant permissions, the effective permissions are combined.

There is no ordinary RBAC deny rule that overrides an allow.

For example, if one binding grants Pod read access and another grants Pod deletion, the identity receives both sets of permissions.

## 7. Built-in ClusterRoles

Kubernetes provides predefined ClusterRoles.

| Role | General purpose |
|---|---|
| view | Read-only access to most namespaced resources |
| edit | Read and modify most application resources |
| admin | Broad administrative permissions within a Namespace |
| cluster-admin | Broad administrative permissions across the cluster when granted through a ClusterRoleBinding |

### view

Typically permits:
- get
- list
- watch

It deliberately excludes direct Secret access.

### edit

Allows management of most application resources.

It includes Secret read and modification permissions.

It does not generally grant Namespace administration or unrestricted RBAC management.

### admin

Includes broad application-management permissions and Namespace-level RBAC management, including Roles and RoleBindings.

It is commonly built through ClusterRole aggregation.

### cluster-admin

Typically has wildcard permissions:

```yaml
resources: ["*"]
verbs: ["*"]
```

A ClusterRoleBinding referencing cluster-admin grants broad cluster-wide administrative access.

A RoleBinding referencing cluster-admin remains Namespace-scoped for namespaced resources and does not grant cluster-scoped resources such as Nodes.

## 8. ClusterRole aggregation

Kubernetes supports automatic aggregation of ClusterRole rules.

An aggregate ClusterRole can select other ClusterRoles using labels.

For example, a ClusterRole labelled:

```yaml
metadata:
  labels:
    rbac.authorization.k8s.io/aggregate-to-admin: "true"
```

can contribute its rules to the built-in `admin` ClusterRole through its aggregation selector.

This explains why the built-in `admin` and `edit` roles can have very similar permissions.

The aggregation controller manages the combined rules.

## 9. Default system RBAC roles

Kubernetes also creates system ClusterRoles.

Examples:

- `system:discovery`
- `system:basic-user`
- `system:public-info-viewer`
- `system:kube-scheduler`
- `system:kube-controller-manager`
- `system:node-proxier`
- `system:controller:deployment-controller`

These provide permissions to Kubernetes infrastructure components and authenticated identities.

Avoid casually modifying default system roles.

Many default roles and bindings have the annotation:

```yaml
rbac.authorization.kubernetes.io/autoupdate: "true"
```

Kubernetes can restore missing default rules and subjects during API server startup. Auto-reconciliation does not necessarily remove additional permissions added by an administrator.

## 10. Workload identity and security

Workload permissions are ordinary RBAC permissions applied to workload resources such as Pods and Deployments.

A developer who can create Pods may potentially configure a Pod to use an existing ServiceAccount in the same Namespace.

Example:

```yaml
spec:
  serviceAccountName: database-sa
```

The workload can potentially use that ServiceAccount's identity to make Kubernetes API requests.

This can create an indirect privilege-escalation path even if the developer lacks direct impersonation permission.

Important security measures include:
- Least-privilege RBAC.
- Restricting which ServiceAccounts workloads may use.
- Admission controls.
- Careful control of workload creation and modification.
- Avoiding unnecessary access to Secrets.

## 11. Practical commands

### Inspect identities

```powershell
kubectl auth whoami
```

### Test permissions

```powershell
kubectl auth can-i list pods
```

```powershell
kubectl auth can-i delete pods -n development
```

### Test a ServiceAccount using impersonation

```powershell
kubectl auth can-i list pods --as=system:serviceaccount:development:developer-sa -n development
```

Remember: `--as` tests authorization through impersonation. It does not authenticate your actual terminal session as that ServiceAccount.

### List Roles

```powershell
kubectl get roles -A
```

### List ClusterRoles

```powershell
kubectl get clusterroles
```

### Inspect a RoleBinding

```powershell
kubectl describe rolebinding developer-readonly-binding -n development
```

### Inspect a ClusterRole

```powershell
kubectl describe clusterrole pod-reader
```

### Inspect built-in roles

```powershell
kubectl describe clusterrole view
kubectl describe clusterrole edit
kubectl describe clusterrole admin
kubectl describe clusterrole cluster-admin
```

### List system roles

```powershell
kubectl get clusterroles
```

### Inspect API resources

```powershell
kubectl api-resources
```

## 12. Troubleshooting checklist

When an identity receives an unexpected `no` from `kubectl auth can-i`, investigate:

1. Does the Role or ClusterRole contain the required resource and verb?
2. Does the binding reference the correct role?
3. Is the subject correct?
4. Is the subject's Namespace correct for a ServiceAccount?
5. Is the binding scope appropriate?
6. Are there other applicable bindings?
7. Is the impersonated identity string spelled correctly?

Do not immediately grant cluster-admin or restart the cluster.

## 13. Day 13 key takeaways

1. Authentication identifies an identity; authorization determines its permissions.
2. Roles define permissions; bindings grant them.
3. ClusterRoles do not automatically imply cluster-wide access.
4. RoleBindings can reference ClusterRoles while restricting namespaced-resource permissions to one Namespace.
5. ClusterRoleBindings grant ClusterRole permissions at cluster scope.
6. Permissions are additive.
7. Subjects can be Users, Groups and ServiceAccounts.
8. `view`, `edit`, `admin` and `cluster-admin` serve different administrative needs.
9. Built-in ClusterRoles can use aggregation.
10. Workload creation permissions can create indirect identity and privilege-escalation risks.
11. Always apply least privilege in production.
