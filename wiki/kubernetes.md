```text
#  _  __     _                          _
# | |/ /   _| |__   ___ _ __ _ __   ___| |_ ___  ___
# | ' / | | | '_ \ / _ \ '__| '_ \ / _ \ __/ _ \/ __|
# | . \ |_| | |_) |  __/ |  | | | |  __/ ||  __/\__ \
# |_|\_\__,_|_.__/ \___|_|  |_| |_|\___|\__\___||___/
```


## Kubernetes

Kubernetes (K8s) is an open-source container orchestration system. You describe the state you want — "three replicas of this image, exposed on port 80, with 512 MiB of memory" — and a control loop works to make the cluster match. It does not build containers, and it does not run your database well; it schedules, restarts, scales, and networks containers, and gives you a declarative API for everything else.

This page covers architecture, the object model, the workload and networking APIs you will actually use, storage and configuration, scheduling, security, operations, and the ecosystem. It assumes you have a working `kubectl` and a cluster.

---

### Architecture

A cluster is a control plane plus worker nodes. Nothing on the control plane runs your application; nothing on the nodes makes scheduling decisions.

#### Control plane

| Component | Role |
|---|---|
| **kube-apiserver** | The only thing that talks to etcd. Serves the REST API, authenticates and authorises every request, runs admission plugins, watches resources for change. Stateless — run several behind a load balancer. |
| **etcd** | Distributed key-value store; the single source of truth for all cluster state. Needs a low-latency disk (SSD) and a stable clock. Losing etcd loses the cluster. |
| **kube-scheduler** | Watches for Pods with no assigned node, filters and scores nodes, and writes the binding. Does not start containers. |
| **kube-controller-manager** | Runs the built-in controllers: Deployment, ReplicaSet, Node, Job, EndpointSlice, ServiceAccount, garbage collector, and about thirty more. |
| **cloud-controller-manager** | Talks to the cloud provider for LoadBalancer services, node lifecycle, routes. Absent on bare metal unless you install one. |

etcd needs a majority to function: a 3-node control plane tolerates one failure, a 5-node plane tolerates two. Two-node control planes are a trap — they tolerate no failures and are not more available than one node.

#### Nodes

| Component | Role |
|---|---|
| **kubelet** | The node agent. Watches the API for Pods bound to this node, asks the runtime to start containers, runs probes, reports status. |
| **container runtime** | containerd or CRI-O, accessed over the CRI gRPC API. Docker itself is not a runtime (dockershim was removed in 1.24); `docker build` still works, `docker` as the runtime does not. |
| **kube-proxy** | Programs iptables/IPVS/nftables rules so Service cluster IPs and NodePorts reach Pods. Optional if a CNI (Cilium) replaces it. |
| **CNI plugin** | Calico, Cilium, Flannel, etc. Gives Pods IPs and routes, and implements NetworkPolicy if it supports it. |

#### The control loop

Every controller follows the same pattern: watch the desired state (`spec`), observe the actual state (`status`), compute a diff, act, repeat. This is why Kubernetes is declarative — you never tell it to "restart a pod"; you change the spec and let the ReplicaSet controller notice a shortfall. It is also why objects have both `spec` and `status`, and why an object can sit in a non-ready state with the reason recorded in `status.conditions` rather than as an error returned to you.

#### Namespaces, names, and scope

Namespaces partition names and most objects. They are not a security boundary by themselves — RBAC and NetworkPolicy are. Cluster-scoped objects (Node, PersistentVolume, ClusterRole, StorageClass, CustomResourceDefinition, Namespace itself) do not live in one.

A few namespaces exist by default and should be treated as read-only: `kube-system` (control plane and DNS), `kube-public`, `kube-node-lease` (node heartbeats). Create your own (`apps`, `monitoring`, `ingress`), and set ResourceQuotas on them.

---

### Getting a Cluster

#### Managed

The usual answer for production. EKS (AWS), GKE (Google Cloud), AKS (Azure), plus DigitalOcean, Civo, Scaleway, and others — the control plane is operated for you, and you pay for nodes. You get their auth integration, their load balancer and storage classes, and their upgrade tooling. You lose some control over the control plane and pay a standing control-plane fee on most providers.

#### Local and self-hosted

| Tool | Use |
|---|---|
| `kind` | Kubernetes in Docker containers. Fast to create and destroy, excellent for CI and for testing manifests. Not a production shape. |
| `k3d` / `k3s` | k3s is a single-binary, reduced-footprint Kubernetes; k3d wraps it in Docker. Good for edge and dev boxes. |
| `minikube` | Single-node cluster with drivers (docker, kvm, hyperkit). Good learning environment; addons for ingress and dashboard. |
| `kubeadm` | The reference bootstrap for real hosts. |
| Rancher RKE2, k0s, Talos | Opinionated distributions for self-managed clusters. |

#### Bootstrapping with kubeadm (sketch)

```bash
# every node
sudo swapoff -a && sudo sed -i '/swap/s/^/#/' /etc/fstab
sudo modprobe overlay br_netfilter
# sysctl: net.bridge.bridge-nf-call-iptables=1, net.ipv4.ip_forward=1, ...
# install containerd, kubelet, kubeadm, kubectl from pkgs.k8s.io, pinned versions
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --control-plane-endpoint=k8s.example.internal:6443
mkdir -p ~/.kube && sudo cp /etc/kubernetes/admin.conf ~/.kube/config && sudo chown $USER ~/.kube/config
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
sudo kubeadm token create --print-join-command   # run on each worker
```

Order matters: the cluster is `NotReady` until a CNI is installed, and `CoreDNS` stays `Pending` until then. Do not schedule workloads on the control plane (`kubectl taint nodes --all node-role.kubernetes.io/control-plane-`) unless this is a single-node lab.

#### Post-install basics

- **CNI** — required: Calico, Cilium, Flannel, Antrea. Pick a pod CIDR that does not collide with your VPC or office network.
- **CoreDNS** — the cluster DNS; comes up with the CNI. Breaks silently if the Pod CIDR overlaps.
- **metrics-server** — `kubectl top` and HPA need it. Without it HPA reports `<unknown>`.
- **Ingress/Gateway controller** — see *Networking*.
- **StorageClass** — a default one, or every PVC stays `Pending`.
- **Backups** — Velero or a scheduled etcd snapshot.

---

### The Object Model

Every object has the same skeleton:

```yaml
apiVersion: apps/v1          # group/version
kind: Deployment             # type
metadata:
  name: web
  namespace: default
  labels: { app: web }
  annotations: { ... }
spec:                        # your desired state
  replicas: 3
status:                      # written by controllers, never by you
  readyReplicas: 3
```

- `apiVersion: v1` is the core group; `apps/v1`, `batch/v1`, `networking.k8s.io/v1`, `rbac.authorization.k8s.io/v1` are named groups.
- `kubectl explain deployment.spec.template` is the offline API reference — faster than the docs site and always matches your cluster's version.
- `kubectl api-resources` lists every kind, its short name and whether it is namespaced; `kubectl api-versions` lists groups.

#### Labels, selectors, annotations, finalizers

- **Labels** are queried (`-l app=web,tier=frontend`) and matched by selectors (`matchLabels`, `matchExpressions`). They are the glue between controllers, Services, NetworkPolicies, and PodDisruptionBudgets. Keep the recommended labels: `app.kubernetes.io/name`, `/instance`, `/version`, `/component`, `/part-of`, `/managed-by`.
- **Annotations** hold arbitrary data that is not queried — controller config, checksum of a ConfigMap, cert-manager state. Both are limited to 256 KB total per object.
- **Finalizers** are strings in `metadata.finalizers` that block deletion until the owning controller removes them. A stuck `Terminating` object is almost always a finalizer whose controller is gone — inspect it with `kubectl get ... -o json | jq .metadata.finalizers`.
- **Owner references** make garbage collection work: deleting a Deployment cascades to its ReplicaSets and Pods through `metadata.ownerReferences`. Cross-namespace ownership is not allowed; a cluster-scoped owner can own namespaced objects.

#### Generations and revisions

Controllers track `metadata.generation` against `status.observedGeneration`, and keep revision history (ReplicaSets for Deployments, ControllerRevisions for StatefulSets). This is what `kubectl rollout status` and `kubectl rollout undo` read.

---

### Pods

A Pod is one or more containers that share a network namespace, volumes, and lifecycle. It is the smallest schedulable unit, and a Pod is never rescheduled — it is replaced.

#### The manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels: { app: web }
spec:
  restartPolicy: Always            # Always (default) | OnFailure | Never
  terminationGracePeriodSeconds: 30
  serviceAccountName: web
  securityContext:                 # pod-level
    runAsNonRoot: true
    runAsUser: 10001
    fsGroup: 10001
    seccompProfile: { type: RuntimeDefault }
  containers:
    - name: app
      image: registry.example.com/web:1.4.2
      imagePullPolicy: IfNotPresent
      ports:
        - { name: http, containerPort: 8080 }
      env:
        - { name: APP_MODE, value: production }
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef: { name: web-db, key: password }
      resources:
        requests: { cpu: 100m, memory: 128Mi }
        limits:   { cpu: 500m, memory: 256Mi }
      readinessProbe:
        httpGet: { path: /healthz, port: http }
        periodSeconds: 5
        timeoutSeconds: 1
        failureThreshold: 3
      livenessProbe:
        httpGet: { path: /livez, port: http }
        initialDelaySeconds: 10
        periodSeconds: 10
      startupProbe:
        httpGet: { path: /livez, port: http }
        failureThreshold: 30
        periodSeconds: 2
      securityContext:             # container-level, overrides pod-level
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: { drop: [ALL] }
      volumeMounts:
        - { name: tmp, mountPath: /tmp }
  volumes:
    - name: tmp
      emptyDir: {}
```

#### Lifecycle and phases

- **Phase** is `Pending` → `Running` → `Succeeded`/`Failed` (for Jobs), plus `Unknown`. It is coarse; read `status.conditions` (`PodScheduled`, `Initialized`, `ContainersReady`, `Ready`) and `containerStatuses[].state.waiting.reason` for the actual cause.
- **Container states** are `Waiting` (with a reason: `ImagePullBackOff`, `CrashLoopBackOff`), `Running`, `Terminated` (with exit code, e.g. `OOMKilled` → 137).
- **Shutdown order**: the Pod leaves Service endpoints, `preStop` hooks run, then SIGTERM, then `terminationGracePeriodSeconds` (default 30), then SIGKILL. Your app must handle SIGTERM and drain connections; `preStop: { exec: { command: ["sleep", "5"] } }` is the blunt fix for a lagging endpoint removal.
- **Restart backoff** doubles from 10s to 6 minutes; that is the `CrashLoopBackOff` timer.

#### Probes

| Probe | Question | On failure |
|---|---|---|
| `startupProbe` | Has the app finished booting? | Container is killed and restarted. While it runs, liveness and readiness are suspended. |
| `readinessProbe` | Can it serve traffic now? | Pod is removed from Service endpoints. No restart. |
| `livenessProbe` | Is it stuck? | Container is killed and restarted. |

Probe types: `httpGet`, `tcpSocket`, `exec`, `grpc`. Rules of thumb: never point liveness at a dependency (a failing database should not restart every pod), always add a `startupProbe` for slow-starting JVMs or migrations, and set `timeoutSeconds` below `periodSeconds`. A readiness endpoint should check the things that make this instance unfit to serve — not the whole dependency graph.

#### Init containers and sidecars

- **Init containers** run to completion before the app containers start, in order. They must exit 0. Use them for waiting on dependencies, migrations, or seeding a volume.
- **Sidecar containers** are init containers with `restartPolicy: Always`: they start before the app, run alongside it, and do not block startup or shutdown. This is the supported way to add a log shipper, a proxy, or a certificate refresher. (Older manifests use a plain second container, which starts and stops in parallel; the native form is now stable.)
- **Jobs and sidecars**: a runner container that never exits will stop a Job from completing unless the sidecar is defined as a native sidecar (which terminates with the Job).

#### Resource requests, limits, and QoS

- **requests** are what the scheduler reserves. Setting no requests makes a Pod a bad scheduling citizen and puts it first in line to be evicted under pressure.
- **limits** are enforced by the kernel: CPU is throttled (not killed), memory over the limit is `OOMKilled`.
- **QoS class** is derived, not chosen: `Guaranteed` (every container has requests == limits for both CPU and memory), `BestEffort` (no requests or limits anywhere), `Burstable` (anything else). Eviction order is BestEffort → Burstable-over-requests → Guaranteed.
- **LimitRange** on a namespace injects defaults and caps; **ResourceQuota** caps the namespace total. Both apply at admission — a Pod rejected by quota never reaches the scheduler.
- Avoid CPU limits unless you know why you need them: throttling hurts latency more than the noisy-neighbour problem they solve. Do set memory limits.

---

### Workload Controllers

You rarely create Pods directly. You create a controller object that creates them.

#### Deployment

Stateless, interchangeable replicas. Rolling updates with `maxUnavailable`/`maxSurge`, history via `revisionHistoryLimit`, rollback via `kubectl rollout undo`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector: { matchLabels: { app: web } }
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxUnavailable: 0, maxSurge: 1 }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: app
          image: registry.example.com/web:1.4.2
          envFrom:
            - configMapRef: { name: web-config }
          ports: [{ containerPort: 8080 }]
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels: { app: web }
```

- The `selector` is immutable after creation, and `selector.matchLabels` must match `template.metadata.labels` — otherwise the API rejects the object.
- **Do not put a ConfigMap checksum annotation in the Pod template unless you want a roll** — the common trick is `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}` in Helm, which forces a new ReplicaSet on config change.
- `kubectl rollout restart deployment/web` bumps a template annotation to trigger a rolling restart.
- `minReadySeconds` holds a new Pod out of the "available" count for a while after it becomes ready — useful for catching flapping.

#### StatefulSet

For things with identity: databases, queues, anything where `web-0` is not `web-2`.

- Stable ordinal names, stable DNS (`web-0.web-headless.ns.svc.cluster.local`), and per-Pod PVCs via `volumeClaimTemplates`. **Deleting a StatefulSet does not delete its PVCs** — you must clean them up.
- Pods are created and deleted in order by default (`podManagementPolicy: OrderedReady`); `Parallel` is for fast-scaling quorum systems that tolerate it.
- Updates are rolling in reverse ordinal order, and they block: a StatefulSet whose last Pod is unready stops the rollout. `partition:` lets you canary the highest ordinals.
- It does not make an application clustered; you still need the database's own replication setup.

#### DaemonSet

One Pod per node (or per matching node, via `nodeSelector`/affinity). Used for node agents: CNI, log shippers, monitoring agents, CSI node plugins. DaemonSet Pods tolerate the standard node taints automatically and ignore `unschedulable`. On a rolling update, the default `maxUnavailable: 1` takes nodes one at a time.

#### Job and CronJob

```yaml
apiVersion: batch/v1
kind: Job
metadata: { name: migrate-1-5 }
spec:
  backoffLimit: 4
  completions: 1
  parallelism: 1
  activeDeadlineSeconds: 1800
  ttlSecondsAfterFinished: 86400
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: registry.example.com/web:1.5.0
          command: ["./manage.py", "migrate"]
```

- `restartPolicy` must be `Never` or `OnFailure`. `Never` makes a failed Pod stick around for inspection; `OnFailure` reuses the same Pod.
- `ttlSecondsAfterFinished` is the only built-in cleanup — without it, finished Jobs and their Pods accumulate forever.
- **CronJob** adds `schedule` (cron, evaluated in **UTC** unless `timeZone` is set), `concurrencyPolicy` (`Allow` | `Forbid` | `Replace`), `startingDeadlineSeconds`, and `suspend`. Missed schedules are skipped rather than replayed; if the controller is down longer than the deadline, runs are lost.
- A CronJob that needs "at most one at a time" needs `concurrencyPolicy: Forbid` — the default `Allow` happily starts overlapping runs, and the scheduler itself may create two in rare clock-skew cases.

#### Controller comparison

| Want | Use |
|---|---|
| Stateless HTTP service, rolling updates | Deployment |
| Named, ordered replicas with their own disks | StatefulSet |
| One Pod on every node | DaemonSet |
| Run to completion, retry on failure | Job |
| Run on a schedule | CronJob |
| A singleton that can only ever exist once | Deployment with `replicas: 1` and `strategy: Recreate` (or a Lease) |

---

### Networking

Kubernetes' networking model: every Pod gets its own IP, any Pod can reach any Pod without NAT, and nodes can reach Pods. A CNI plugin implements that; Kubernetes itself only defines the API.

#### Services

A Service is a stable virtual IP and DNS name in front of a set of Pods, chosen by label selector.

| Type | Behaviour |
|---|---|
| `ClusterIP` | Reachable only inside the cluster. The default. |
| `NodePort` | Same, plus a port on every node (default range 30000–32767). |
| `LoadBalancer` | Asks the cloud provider for an external load balancer; superset of NodePort. |
| `ExternalName` | DNS CNAME to an external host; no proxying. |
| Headless (`clusterIP: None`) | No virtual IP — DNS returns the Pod IPs directly. Required for StatefulSet identity and for clients that do their own client-side discovery. |

- Endpoints are kept in **EndpointSlice** objects (the modern replacement for Endpoints). A Service with no EndpointSlices has a selector that matches nothing — check labels first. Pods not `Ready` are excluded unless `publishNotReadyAddresses: true`.
- Selectorless Services plus manually managed EndpointSlices are how you point at an external database.
- `sessionAffinity: ClientIP` gives sticky behaviour; default is `None` (random per connection).
- `clusterIP`s are allocated from the service CIDR and cannot be changed on a live Service.
- kube-proxy modes: `iptables` (default, O(n) rules at scale), `ipvs` (better scale, needs kernel modules), `nftables` (newer, replacing iptables mode). Large clusters with many Services notice this.

#### DNS

Every Service gets `<name>.<namespace>.svc.cluster.local`; Pods get `pod-ip.<namespace>.pod.cluster.local`. Resolver config is injected in `/etc/resolv.conf` with `search` domains and `ndots:5`, which is why `http://api` resolves but `http://api.example.com` can incur extra lookups. Use FQDNs with a trailing dot in hot paths, or turn on NodeLocal DNSCache.

CoreDNS is the cluster DNS. Common failures: a Pod in a namespace with a NetworkPolicy that blocks UDP/53, an overlapping CIDR, or a ClusterIP change breaking a cached name.

#### NetworkPolicy

Default: **all Pods can reach all Pods**. NetworkPolicy is the only built-in way to change that, and only if the CNI enforces it — Flannel does not, Calico/Cilium/Antrea do.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: apps }
spec:
  podSelector: {}                 # all pods in this namespace
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-web, namespace: apps }
spec:
  podSelector: { matchLabels: { app: web } }
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: ingress } }
        - podSelector: { matchLabels: { app: proxy } }
      ports:
        - { protocol: TCP, port: 8080 }
```

Policies are additive (no deny rules; an explicit deny means "no policy allows this"). The `from:` entries are ANDed within one item and ORed across items — a classic mix-up is putting `namespaceSelector` and `podSelector` as separate list items when you meant one. DNS egress must be allowed explicitly once you add a default-deny on egress.

#### Ingress and Gateway API

**Ingress** is a frozen API for HTTP routing into the cluster: host/path rules plus TLS, with controller-specific behaviour stuffed into annotations.

**Gateway API** is the successor. Gateway, GatewayClass, and HTTPRoute reached GA at the end of October 2023; it splits the resource by role:

| Resource | Owner | Purpose |
|---|---|---|
| `GatewayClass` | Infrastructure | Which implementation (Envoy Gateway, Cilium, NGINX Gateway Fabric, Traefik, HAProxy, Istio). |
| `Gateway` | Cluster operator | The listener: addresses, ports, TLS certs, allowed namespaces. |
| `HTTPRoute` (also `GRPCRoute`, `TLSRoute`, `TCPRoute`, `UDPRoute`) | Application team | Hostnames, path/header matching, backendRefs, traffic splitting, filters (redirects, rewrites, header edits). |
| `ReferenceGrant` | Namespace owner | Permission for a route in one namespace to reference a Service or Secret in another. |

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: web, namespace: apps }
spec:
  parentRefs:
    - { name: public, namespace: ingress }
  hostnames: ["www.example.com"]
  rules:
    - matches:
        - { path: { type: PathPrefix, value: / } }
      backendRefs:
        - { name: web, port: 80 }
```

**Note on `ingress-nginx`:** the community controller in the `kubernetes/ingress-nginx` repository was retired — the Kubernetes project announced it on 11 November 2025, upstream maintenance ended in March 2026, and the repository is archived. No further releases, bug fixes, or security patches will be issued. Existing deployments keep running, and the Ingress API itself is frozen but not removed, so other controllers still serve Ingress resources. Migration options are moving to Gateway API (with `ingress2gateway` for translation, which warns on fields it cannot convert) or switching to another maintained Ingress controller. F5's NGINX Ingress Controller is a separate product with its own maintenance. New clusters should start on Gateway API.

#### Egress

Three options, in increasing order of control: a NetworkPolicy on egress (restrict who may talk out), an egress gateway (all outbound traffic through a dedicated set of Pods you can SNAT/audit — Cilium, Istio, and Calico each offer this), or a NAT gateway at the infrastructure layer. `ExternalName` Services and `ServiceEntry` (Istio) are ways to name external dependencies inside the cluster's DNS.

---

### Storage

#### Volume types you will meet

| Volume | Lifetime | Use |
|---|---|---|
| `emptyDir` | Pod's lifetime | Scratch space, sharing files between containers. `medium: Memory` for tmpfs. |
| `configMap` / `secret` | Pod's lifetime | Config files mounted from API objects. |
| `hostPath` | Node's lifetime | Node agents only. Never for application data. |
| `projected` | Pod's lifetime | Combine sources; also how ServiceAccount tokens and `downwardAPI` are mounted. |
| `persistentVolumeClaim` | Persists | Real storage. |
| `ephemeral` | Pod's lifetime, backed by a PVC template | Per-Pod scratch that is still real storage (e.g. a fast instance store). |
| `nfs` / `csi` | Persists | Direct CSI volume (rarely used directly; usually via PVC). |

#### PV, PVC, StorageClass

- **PersistentVolume (PV)** is a cluster-scoped piece of storage. You rarely create them by hand where dynamic provisioning is available.
- **PersistentVolumeClaim (PVC)** is a namespaced request. A Pod mounts a PVC; the PVC binds to a PV and the PV is effectively reserved for it.
- **StorageClass** describes how to provision a PV (driver, parameters, `reclaimPolicy`, `volumeBindingMode`). `kubectl get storageclass` — the one marked `(default)` handles PVCs with no `storageClassName`.
- **Reclaim policies**: `Delete` (the volume is destroyed with the PVC), `Retain` (the PV goes `Released` and the underlying disk is left behind — you must clean up and re-create the PV to reuse it; the right choice for databases). `Recycle` is deprecated.
- **Volume binding mode**: `Immediate` binds when the PVC is created; `WaitForFirstConsumer` waits until a Pod uses it, which is required for topology-constrained volumes (zonal disks) so the volume lands in the same zone as the Pod.
- **Access modes** are nominal: `ReadWriteOnce` (one node), `ReadOnlyMany`, `ReadWriteMany`, `ReadWriteOncePod`. Whether `ReadWriteMany` actually works depends on the driver — EBS and most block storage do not support it; NFS/EFS/CephFS do.
- **Expansion** requires `allowVolumeExpansion: true` on the class and a driver that supports it. You cannot shrink a volume. Deleting and recreating the PVC is the only way to make it smaller.

#### CSI and the ecosystem

Storage is implemented by CSI drivers deployed as a DaemonSet (node plugin) plus a Deployment (controller) with sidecars (`csi-provisioner`, `csi-attacher`, `csi-resizer`, `csi-snapshotter`). Snapshots are `VolumeSnapshot` objects, which need the driver's snapshot support and a `VolumeSnapshotClass`.

Pick the driver for your backend: `ebs.csi.aws.com`, `pd.csi.storage.gke.io`, `disk.csi.azure.com`, `csi.longhorn.io`, `rook-ceph`, `nfs.csi.k8s.io`, `local.csi`. Longhorn and Rook/Ceph are the common choices for on-prem shared storage.

#### StatefulSet volumes

`volumeClaimTemplates` gives each replica its own PVC named `<template>-<statefulset>-<ordinal>`, e.g. `data-db-0`. Scaling down leaves the PVC behind, on purpose. With `WaitForFirstConsumer` and per-zone disks, schedulers can end up unable to move an ordinal to another zone — plan the topology before you cluster the database.

---

### Configuration

#### ConfigMap and Secret

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: web-config }
immutable: true
data:
  APP_MODE: production
  nginx.conf: |
    server { listen 8080; }
---
apiVersion: v1
kind: Secret
metadata: { name: web-db }
type: Opaque          # or kubernetes.io/tls, kubernetes.io/dockerconfigjson, ...
stringData:           # write plain, stored base64 and encrypted
  password: "correct horse battery staple"
```

- **Secrets are base64, not encrypted.** Anyone with `get` on the Secret, or read access to etcd, sees the value. Encrypt at rest in etcd (`EncryptionConfiguration` with `aescbc` or, better, a KMS v2 provider) and restrict RBAC on `secrets` hard.
- Both can be consumed as **env vars** (`valueFrom.configMapKeyRef` / `secretKeyRef`, or `envFrom`) or as **mounted files** (one key per file, updated in place within about a minute when the object changes). Env vars are frozen at container start — a rotated Secret does not reach a running process without a restart.
- Mounting a Secret creates a tmpfs by default; mounting with `defaultMode:` lets you set file permissions.
- `immutable: true` prevents edits and lets the kubelet stop watching the object — a small performance and safety win for config that changes only on deploy.
- `kubectl create secret generic db --from-literal=password=...` keeps it out of shell history less than you think. Use a secret manager or sealed-secrets / SOPS / External Secrets Operator for anything real.
- Larger config (whole trees of files) usually belongs in a dedicated ConfigMap generator (Kustomize `configMapGenerator`) rather than hand-maintained YAML.

#### Downward API

Expose Pod fields to the container without an API call: `metadata.name`, `metadata.namespace`, `metadata.uid`, `metadata.labels`, `spec.nodeName`, `serviceAccountName`, and container `limits.cpu`/`limits.memory` — via `env`/`envFrom` or `downwardAPI` volumes.

---

### Scheduling

The scheduler picks a node in two phases: **filter** (does it fit: resources, node selectors, affinity, taints, topology, PVC zone) then **score** (spread, least-requested, image locality, inter-pod affinity).

#### Placement controls

| Control | Shape |
|---|---|
| `nodeSelector` | Exact label match on the node. Simple, rigid. |
| `affinity.nodeAffinity` | `requiredDuringSchedulingIgnoredDuringExecution` (hard) or `preferred...` (soft), with `matchExpressions` (`In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`). |
| `affinity.podAffinity` / `podAntiAffinity` | Co-locate or separate Pods by label, scoped with `topologyKey`. Expensive to evaluate at scale. |
| `topologySpreadConstraints` | Spread replicas across zones/nodes with `maxSkew` and `whenUnsatisfiable: DoNotSchedule`/`ScheduleAnyway`. Usually the better tool than podAntiAffinity. |
| `taints` / `tolerations` | Node-side repulsion. `NoSchedule`, `PreferNoSchedule`, `NoExecute` (the last evicts running Pods). |
| `priorityClassName` | Higher-priority Pods may preempt lower-priority ones. |
| `PodDisruptionBudget` | Caps voluntary evictions (drains, node upgrades), not failures. |

- The taints that matter every day: `node.kubernetes.io/not-ready`, `unreachable` (tolerated for 300s by default), `node.kubernetes.io/disk-pressure`, `memory-pressure`, `unschedulable` (set by `kubectl cordon`), and `node-role.kubernetes.io/control-plane`. The `NoExecute` taints on not-ready nodes are what evict Pods after a node dies.
- Drain (`kubectl drain node --ignore-daemonsets --delete-emptydir-data`) honours PDBs; if a PDB has no budget, drain hangs. That is the PDB doing its job — fix the PDB or scale up, do not `--disable-eviction` in production.
- `kubectl describe pod` → `Events` is the scheduler's explanation ("0/3 nodes are available: 2 Insufficient cpu, 1 node(s) had untolerated taint").
- `schedulerName:` lets you run a custom scheduler (rare); `runtimeClassName:` selects a RuntimeClass (gVisor, Kata) for sandboxed Pods.

#### Autoscaling

| Mechanism | What it does |
|---|---|
| **HPA** | Scales a Deployment/StatefulSet's `replicas` from metrics (CPU/memory or custom/external). Needs metrics-server or an adapter. |
| **VPA** | Recommends (or applies, with restarts) container requests. Do not run VPA and HPA on the same CPU metric of the same workload. |
| **Cluster Autoscaler** | Adds nodes when Pods are unschedulable, removes them when underused. Node-group based. |
| **Karpenter** | Just-in-time node provisioning, picks instance types itself; cloud-specific. |
| **KEDA** | Event-driven scaling (queues, Kafka) into an HPA. |

HPA defaults that bite: a 300-second scale-down stabilisation window, and a scale-up policy capped at 100% every 15 seconds (or 4 pods). It also cannot scale to zero (KEDA can) and needs requests set on the containers, because `cpu` utilisation is measured as a percentage of the request.

---

### Security

Nothing here is optional in a multi-tenant or internet-facing cluster, and half of it is default-off.

#### Authentication and RBAC

- Requests authenticate as a user (OIDC, client certs, cloud IAM) or a ServiceAccount. **Kubernetes has no user objects** — users come from the identity provider, and a `User` is just a string in a RoleBinding.
- **RBAC** has four objects: `Role`/`ClusterRole` (permissions: verbs on resources) and `RoleBinding`/`ClusterRoleBinding` (grants). Verbs are `get, list, watch, create, update, patch, delete, deletecollection`, plus subresources like `pods/log`, `pods/exec`, `pods/portforward`, `deployments/scale`. Non-resource URLs (`/healthz`, `/metrics`) are matched with `nonResourceURLs` on a ClusterRole.
- ClusterRole aggregation lets you compose roles with `aggregationRule`. Built-in roles: `view`, `edit`, `admin`, `cluster-admin`. Avoid binding `cluster-admin`; give `edit`-like access scoped by RoleBinding in the right namespace.
- `kubectl auth can-i create pods --as=system:serviceaccount:apps:web -n apps` is the fastest way to test a grant.
- A RoleBinding can bind to a ServiceAccount (`system:serviceaccount:<ns>:<name>`), a user, or an OIDC group. Binding a ClusterRole to a RoleBinding gives its permissions inside that namespace only.

#### ServiceAccounts

- Every namespace has a `default` ServiceAccount. A Pod gets its tokens only if `automountServiceAccountToken` is true (the default for the "default" SA historically; set it false unless the Pod needs the API).
- Tokens are projected, time-limited (about an hour by default), and audience-bound. The old long-lived Secret-based token is no longer auto-created — do not go looking for one.
- Give each workload its own ServiceAccount with the minimum Role it needs. `automountServiceAccountToken: false` on Pods that never call the API.

#### Pod Security

**Pod Security Admission** replaced PodSecurityPolicy (removed in 1.25) and is built in. It labels namespaces with one of three standards:

| Standard | Meaning |
|---|---|
| `privileged` | Unrestricted. |
| `baseline` | Bans the obvious escapes: privileged containers, host networking/PID/IPC, hostPath, unsafe sysctls, most capabilities. |
| `restricted` | Everything in baseline, plus `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `seccompProfile: RuntimeDefault`, no root user. |

```bash
kubectl label namespace apps \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted
```

Start with `warn`/`audit` on `restricted`, read the warnings in a Deployment's rollout, then flip `enforce`. Set the cluster-level default in the API server (`--admission-control-config-file`) so new namespaces are not silently privileged.

Also in the pod: `securityContext` for user, groups, fsGroup, seccomp, AppArmor; `readOnlyRootFilesystem`; drop capabilities; `hostNetwork`/`hostPID` only for node agents.

#### Admission and policy

Admission webhooks run after authentication and authorisation, before the object is persisted: **mutating** first, then **validating**. This is where policy lives:

- **OPA Gatekeeper** and **Kyverno** — policy engines: forbid `latest` tags, require labels/limits, require signed images, deny hostPath, enforce registry prefixes.
- **ValidatingAdmissionPolicy** (CEL, built in) — write validation rules without running a webhook. Lower latency, no availability risk.
- **Pod Security Admission** — the built-in three standards above.
- Webhooks that are down block admissions if `failurePolicy: Fail`; scope them with `namespaceSelector` so a broken webhook cannot wedge the whole cluster.

#### Supply chain and runtime

- Image policy: digest pinning (`image: repo@sha256:...`), `imagePullPolicy: IfNotPresent`, `imagePullSecrets` scoped to the namespace, admission control that rejects unsigned images (cosign / Kyverno verifyImages / Ratify).
- Scan images in CI; run `trivy`, `grype`, or the registry's scanner; rebuild on CVE news rather than pinning forever.
- Network: default-deny NetworkPolicies, a mesh or Gateway for mTLS, no `hostNetwork` outside node agents.
- Audit: `--audit-policy-file` with `audit` logging to a sink, and alerts on `pods/exec`, `secrets` reads, and `cluster-admin` bindings.
- Secrets: RBAC on `secrets` is cluster-admin-equivalent; encrypt at rest with KMS; rotate.

#### Namespace tenancy checklist

ResourceQuota + LimitRange, default-deny NetworkPolicy, PSA `restricted`, RBAC bound per namespace, no cluster-scoped bindings for app ServiceAccounts, and a separate node pool for anything untrusted.

---

### kubectl Essentials

```bash
# context
kubectl config get-contexts
kubectl config use-context prod
kubectl config set-context --current --namespace=apps

# inspect
kubectl get pods -A -o wide
kubectl get pods -l app=web -w
kubectl get deploy,rs,svc,ep,pvc,cm,secret -n apps
kubectl describe pod web-7d9c-abcde          # events at the bottom
kubectl get pod web-7d9c-abcde -o yaml
kubectl get pod web-7d9c-abcde -o jsonpath='{.status.podIP}'
kubectl explain deploy.spec.strategy

# logs and exec
kubectl logs -f deploy/web --tail=100
kubectl logs web-7d9c-abcde -c app --previous    # the crashed container
kubectl exec -it deploy/web -- sh
kubectl debug -it web-7d9c-abcde --image=busybox --target=app   # ephemeral container
kubectl debug node/node-1 -it --image=busybox                    # debug a node

# apply and roll
kubectl apply -f manifest.yaml
kubectl diff -f manifest.yaml
kubectl apply -k overlays/prod
kubectl rollout status deploy/web
kubectl rollout undo deploy/web --to-revision=3
kubectl rollout restart deploy/web
kubectl scale deploy/web --replicas=5
kubectl set image deploy/web app=registry.example.com/web:1.4.3

# events, resources, nodes
kubectl get events -A --sort-by=.lastTimestamp | tail -30
kubectl top pods -A
kubectl top nodes
kubectl describe node node-1 | sed -n '/Non-terminated/,/Events/p'

# nodes and auth
kubectl cordon node-1
kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data
kubectl uncordon node-1
kubectl auth can-i list secrets -n apps
kubectl auth can-i '*' '*' --as=system:serviceaccount:apps:web
```

#### Port-forward and proxies

```bash
kubectl port-forward svc/web 8080:80 -n apps
kubectl proxy --port=8001        # then curl http://localhost:8001/api/v1/namespaces/apps/pods
```

Port-forward goes through the API server and dies when the command ends; it is a debugging tool, not an exposure path.

#### Dry runs and server-side apply

```bash
kubectl apply -f manifest.yaml --dry-run=server    # admission and validation, no persistence
kubectl apply -f manifest.yaml --server-side --field-manager=ci
```

Server-side apply moves field ownership to the server and reports conflicts instead of silently overwriting another controller's fields. If `kubectl apply` has been fighting a controller over an annotation, this is the fix.

---

### Observability and Debugging

#### What to watch

- **Events** are the first thing to read and the first thing to expire (they live about an hour by default). `kubectl get events --sort-by=.lastTimestamp`.
- **metrics-server** gives `kubectl top`. For real metrics, Prometheus + node-exporter + kube-state-metrics; the kubelet's `/metrics/cadvisor` gives container-level data. `kube-state-metrics` is what turns object state into metrics (`kube_deployment_status_replicas_unavailable`, `kube_pod_container_status_restarts_total`).
- **Logs** are per-Pod and per-container; they vanish with the Pod. Ship them (Loki, Elasticsearch, a cloud log service) or accept that you will debug a crashed Pod from `--previous` alone.
- **Traces** are the only way to see a request crossing five Services. Instrument at the app or the mesh.
- **Dashboards**: Grafana over Prometheus is the default; the kube-prometheus-stack Helm chart installs the whole set.

#### The debugging decision tree

1. **`kubectl get pod` shows `Pending`** → `describe`: no node fits. Insufficient CPU/memory, untolerated taint, PVC unbound, or a topology/affinity constraint. If every node is full, that is a capacity problem, not a bug.
2. **`ImagePullBackOff` / `ErrImagePull`** → wrong tag, private registry without `imagePullSecrets`, or expired credentials. The event names the exact error.
3. **`CrashLoopBackOff`** → `kubectl logs --previous` for the stack trace; `describe` for `OOMKilled` (exit 137) and probe failures. A missing ConfigMap/Secret referenced by `envFrom` makes the container fail before your code runs — the error reads `CreateContainerConfigError`.
4. **`Running` but not `Ready`** → readiness probe failing. `describe` shows the probe's recent failures; `exec` in and curl the endpoint. A probe pointed at a port the app does not listen on is common.
5. **`Terminating` forever** → a finalizer whose controller is gone, or a `preStop` that never ends. Remove the finalizer as a last resort (`kubectl patch ... -p '{"metadata":{"finalizers":null}}'`).
6. **`Evicted`/`Failed`** → node-pressure eviction. Check `describe node` conditions and the eviction message; set memory requests.
7. **Service has no endpoints** → selector doesn't match the Pod labels, Pods aren't Ready, or the namespace differs. `kubectl get endpointslices -n ns -l kubernetes.io/service-name=web`.
8. **DNS fails** → check CoreDNS Pods, the Pod's `/etc/resolv.conf`, NetworkPolicy on UDP/53, and whether the Pod CIDR collides.
9. **`kubectl` says "connection refused"** → the API server is down, your context points at the wrong cluster, or the VPN is off. `kubectl cluster-info`.
10. **`etcdserver: mvcc: database space exceeded`** → etcd is full; `etcdctl compact`, `defrag`, then raise `--quota-backend-bytes` (default 2 GiB).

#### Debug containers

`kubectl debug` attaches an ephemeral container to a running Pod (it shares the network namespace, so `curl localhost:8080` works), or starts a copy of the Pod with a different image (`--copy-to`), or must be run with `--profile=sysadmin` to get privileged tools — but note that most slim images lack `sh`, `curl`, and `ps`, which is exactly why the debug container exists.

---

### Node Operation and Upgrades

#### kubelet details worth knowing

- Static Pods are read from `/etc/kubernetes/manifests` on the node — this is how kubeadm runs the control plane. They do not appear in a Deployment and are deleted by removing the manifest file.
- The kubelet has a default of **110 Pods per node** (`--max-pods`). Node density beyond that needs a different runtime config, not a prayer.
- Eviction thresholds (memory available < 100 Mi, node disk < 10%, image disk < 15%) trigger Pod eviction before the node dies. Under disk pressure, `--image-gc` and `--eviction-hard` are the knobs.
- Certificates: `/var/lib/kubelet/pki/kubelet-client-current.pem` rotates automatically; `kubeadm certs renew` handles the control plane, whose certs expire after a year by default.

#### Upgrades

Kubernetes supports **one minor version at a time** — you cannot jump from 1.29 to 1.31. The order is: control plane, then kubelets, then (if you run it) kube-proxy and the CNI — and never let a kubelet get more than two minor versions ahead of the API server.

1. Read the release notes and the **deprecated/removed API** list for the target version.
2. Check for removed APIs with `kubectl api-resources`, `pluto detect-all-in-cluster`, or `kubent` — a removed `ingress.extensions/v1beta1` object simply stops being served and your manifest apply fails.
3. Snapshot etcd. `etcdctl snapshot save` plus `certificates` is the whole backup.
4. Upgrade the control plane (`kubeadm upgrade plan`, `apply`), drain and upgrade nodes one at a time, `uncordon`, repeat.
5. Managed clusters run steps 1–2 for you and let you pick a version — do not stay three versions behind; they retire versions on a schedule.

Release cadence is roughly three minors a year, each supported for about 14 months. Staying within two minors of current keeps you out of forced-jump territory.

---

### Extensibility

#### CRDs and controllers

A **CustomResourceDefinition** registers a new kind; the object is stored in etcd and validated by an OpenAPI structural schema. By itself a CRD is just a new bucket for YAML. What makes it useful is a **controller** that watches those objects and reconciles them — that pairing is the **operator pattern** (etcd-operator, cert-manager, Postgres operator, Prometheus operator, Argo CD).

Building one: `kubebuilder` or `operator-sdk` with Go (`controller-runtime`), `kopf` in Python, or `metacontroller`. The parts: informative printer columns, `status` subresource, short names, category `all`, and conversion webhooks if you keep more than one served version.

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata: { name: widgets.example.com }
spec:
  group: example.com
  names: { kind: Widget, plural: widgets, singular: widget, shortNames: [wdg] }
  scope: Namespaced
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                size: { type: integer, minimum: 1, default: 1 }
            status:
              type: object
              properties:
                ready: { type: boolean }
      subresources:
        status: {}
      additionalPrinterColumns:
        - { name: Size, type: integer, jsonPath: .spec.size }
```

Watch out for: CRDs without a structural schema (rejected since 1.16), unbounded status growth, and CRDs that grow past the etcd object size limit (about 1.5 MiB).

#### Helm and Kustomize

| Tool | Model |
|---|---|
| **Helm** | Charts: templated YAML with `values.yaml`, releases tracked in the cluster (Secrets of type `helm.sh/release.v1` by default). `helm install`, `upgrade`, `rollback`, `template`, `diff` (plugin), `pull`. Helm 3 has no Tiller. |
| **Kustomize** | No templating — base + overlays with patches, `namePrefix`, `commonLabels`, image overrides, `configMapGenerator`. Built into kubectl (`kubectl apply -k`) and into Argo CD/Flux. |

Use Helm for distributing software to other people; Kustomize for the same manifests across your own environments. Both in one pipeline works (Kustomize renders a Helm chart with `helmCharts:` in `kustomization.yaml`), but it is easier to pick one for your own apps. Neither is a GitOps controller: **Argo CD** and **Flux** are, and they reconcile a Git repository into a cluster continuously.

#### API machinery you might touch

- **Aggregated API servers** (APIService objects) extend the API with a full server rather than a CRD — used by metrics-server and custom-metrics adapters.
- **Admission webhooks** — see Security. Keep timeouts tiny (`timeoutSeconds: 5` is plenty), scope with `namespaceSelector`, and avoid webhooks on `pods` if you can; every Pod creation then depends on your service's availability.
- **Lease** objects (`coordination.k8s.io/v1`) are the primitive for leader election. Often you do not need one — a Deployment with `replicas: 1` and `Recreate` is enough — but controllers use them to fail over.

---

### Limits and Defaults Worth Knowing

| Thing | Default / limit |
|---|---|
| Max object size in etcd | ~1.5 MiB (API server caps request bodies around 3 MiB) |
| etcd quota | 2 GiB default, raise to at most 8 GiB before you have a different problem |
| Pods per node | 110 (`--max-pods`) |
| Pod termination grace period | 30 s |
| Container restart backoff | 10 s doubling to 6 min |
| Image pull policy | `IfNotPresent`, except `:latest` which becomes `Always` |
| Service NodePort range | 30000–32767 |
| DNS `ndots` | 5, with the namespace search path |
| Events retention | 1 hour |
| CronJob schedule timezone | UTC unless `timeZone` is set |
| HPA scale-down stabilisation | 300 s |
| Control-plane cert lifetime (kubeadm) | 1 year |
| Upgrade skew | one minor at a time |

---

### Common Gotchas

| Symptom | Likely cause |
|---|---|
| `0/3 nodes are available` | No node has the requested CPU/memory (requests, not actual usage), or an untolerated taint, or an unbound PVC. `describe pod` says which. |
| Pod `Pending` forever, no events | No default StorageClass, or the scheduler is not running. Check `kubectl get pod -o wide` for a node assignment. |
| `OOMKilled`, exit 137 | Memory limit too low, or the app is leaking. Raise the limit, do not remove it. |
| `CreateContainerConfigError` | A `configMapKeyRef`/`secretKeyRef` names a missing key or object. |
| `FailedMount` on a PVC | PVC `Pending`, or the volume is in the wrong zone; with `WaitForFirstConsumer`, the Pod schedules first — then re-check. |
| Deployment stuck at `1/3` | New ReplicaSet can't become ready: readiness probe, image pull, or resource requests too large. `kubectl describe rs` shows the events. |
| Old Pods keep running after `apply` | The selector or template didn't change, so no new ReplicaSet was created. `kubectl apply` is diff-based, not "restart". |
| ConfigMap change not picked up | Env vars are baked into the container; only volume mounts update, and even then the app may not re-read. Roll the Pods. |
| `kubectl diff` shows nothing but the cluster differs | Another controller owns the field. Use server-side apply, and check `metadata.managedFields`. |
| Service works by IP but not by name | DNS: CoreDNS down, or the search path/`ndots` is producing a lookup for the wrong name. |
| Ingress returns 404 | Controller class mismatch (an `IngressClass` annotation pointing at a controller that is not installed), or the path type is `Exact` and the request has a subpath. |
| 503 from Ingress | Service has no ready endpoints — same checks as "no endpoints". |
| `x509: certificate has expired` | The API server cert or kubelet client cert; kubeadm clusters need `kubeadm certs renew` after a year. |
| `etcdserver: mvcc: database space exceeded` | etcd full — compact and defrag; see the decision tree. |
| CRD apply fails with "must be structural" | Missing `schema.openAPIV3Schema` or an `x-kubernetes-*` that isn't allowed in a structural schema. |
| `Invalid value: ... field is immutable` | You changed a selector, a Service's `clusterIP`, or a PVC's storage size downward. Delete and recreate. |
| Two Helm releases fight over the same object | Both charts own it. Scope `metadata.labels`/`annotations` and use `--take-ownership`/`helm adopt` deliberately, not habitually. |

---

### Best Practices

- **Put everything in version control** — manifests, Helm values, Kustomize overlays, RBAC, CRDs — and reconcile from Git (Argo CD/Flux) rather than running `kubectl apply` from a laptop. `kubectl apply` from a laptop is how "drift" happens.
- **Set requests and memory limits on every container.** Requests are how the scheduler plans; without them, Pods land on full nodes and evict each other.
- **Set the pod `securityContext` and namespace PSA at `restricted`.** It is a handful of lines and removes whole classes of escalation.
- **Label consistently** (`app.kubernetes.io/*`) and make Services, PDBs, NetworkPolicies and spread constraints all select on the same labels.
- **Spread across zones** with `topologySpreadConstraints`, and set a `PodDisruptionBudget` on anything with more than one replica — otherwise a node drain takes the service down.
- **One namespace per team or app**, with a ResourceQuota and LimitRange. Shared namespaces make quotas and RBAC unusable.
- **Pin image tags to a digest** in production; never `:latest`. `imagePullPolicy: Always` on `:latest` is a footgun, not a fix.
- **Use `immutable: true` ConfigMaps and Secrets**, and a checksum annotation to roll the Deployment when they change.
- **Never run stateful databases on `Deployment` with a shared RWO PVC.** Use a StatefulSet, or better, a managed database / operator.
- **Keep manifests small and composable**: a base plus overlays, not five near-identical copies.
- **Back up etcd** (or rely on a managed control plane's backups) and actually test a restore once. A cluster without a restore drill has no backup.
- **Upgrade one minor at a time, on a schedule**, and read the deprecated-API list before you start.
- **Bound every rollout**: `maxUnavailable: 0` + `maxSurge: 1` for user-facing services, `minReadySeconds` to catch flapping, `timeout-minutes` on your CI step so a stuck rollout fails loudly.
- **Use Gateway API for new ingress**, and plan the migration off `ingress-nginx` if you run it — it has received no upstream patches since March 2026.
- **Do not `kubectl exec` your way to a fix.** Every change made in a running container is lost on the next Pod and invisible to everyone else.
- **Read the events.** Nine times out of ten the answer is in the last three lines of `kubectl describe`.
