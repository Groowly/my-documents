# 🧠 Kubernetes Troubleshooting Refresher Guide

## 🧩 1. Core Concepts Recap

| Concept | Description | Quick Commands |
|----------|--------------|----------------|
| **Pod** | Smallest deployable unit, runs one or more containers sharing network & storage. | `kubectl get pods -A -o wide`<br>`kubectl describe pod <pod>` |
| **Node** | Worker machine (VM or physical), runs kubelet + container runtime. | `kubectl get nodes -o wide`<br>`kubectl describe node <node>` |
| **Namespace** | Logical isolation inside cluster. | `kubectl get ns`<br>`kubectl get all -n <ns>` |
| **Deployment** | Ensures desired number of Pods, manages ReplicaSets. | `kubectl rollout status deploy/<name>`<br>`kubectl describe deploy <name>` |
| **Service** | Stable endpoint exposing pods. | `kubectl get svc -o wide`<br>`kubectl describe svc <name>` |
| **ConfigMap / Secret** | Key-value configs (plain/encrypted). | `kubectl get cm,secrets -n <ns>` |
| **Volume / PVC / PV** | Storage binding abstraction. | `kubectl get pvc,pv`<br>`kubectl describe pvc <name>` |
| **Ingress** | HTTP routing layer (via controller). | `kubectl describe ingress <name>` |

💡 **Tip:** Start troubleshooting with `kubectl get all -A` to locate failing resources quickly.

---

## ⚙️ 2. Control Plane Components

| Component | Function | Debugging Pointers |
|------------|-----------|--------------------|
| **kube-api-server** | Cluster frontend. | `kubectl cluster-info`<br>Logs: `/var/log/kube-apiserver.log` |
| **etcd** | Cluster state key-value store. | `etcdctl get / --prefix --keys-only`<br>`etcdctl snapshot save` |
| **kube-controller-manager** | Maintains desired state. | Check logs for stuck replicas. |
| **kube-scheduler** | Assigns pods to nodes. | `kubectl describe pod` → look for scheduling errors. |
| **cloud-controller-manager** | Integrates with cloud APIs. | Inspect logs for node/volume attach failures. |

🪄 **Trick:**  
Pending Pods → check for resource limits, taints, or unbound PVCs.

---

## 🧍 3. Node Components

| Component | Description | Key Commands |
|------------|--------------|--------------|
| **kubelet** | Runs and manages pods on a node. | `journalctl -u kubelet -f` |
| **kube-proxy** | Handles Service networking. | `kubectl get ds kube-proxy -n kube-system`<br>`iptables -t nat -L | grep <svc>` |
| **Container runtime** | Runs containers (containerd, CRI-O, Docker). | `crictl ps -a`<br>`crictl logs <id>` |

💡 If pods appear *Running* but are unreachable → check kube-proxy or CNI plugin logs.

---

## 🌐 4. Networking Recap

| Layer | What to Check | Commands / Tools |
|--------|----------------|------------------|
| **Pod-to-Pod** | Same Node? Same Namespace? | `kubectl exec -it <pod> -- ping <podIP>` |
| **Pod-to-Service** | Service selectors correct? | `kubectl get endpoints <svc>` |
| **Service-to-External** | NetworkPolicy? Node routes? | `kubectl exec -it <pod> -- curl google.com` |
| **DNS** | CoreDNS healthy? | `kubectl -n kube-system get pods -l k8s-app=kube-dns`<br>`kubectl exec -it <pod> -- nslookup <svc>` |

🪄 **Trick:**  
DNS issues = often CoreDNS misconfig, UDP/53 blocked, or bad `/etc/resolv.conf`.

---

## 🗄️ 5. Workload & App Layer

| Object | Key Checks | Debug Tricks |
|---------|-------------|---------------|
| **Pod** | Crashing, pending, image errors | `kubectl describe pod <pod>`<br>`kubectl logs <pod> [-c container]` |
| **Deployment** | Rollout issues | `kubectl rollout history deploy/<name>` |
| **DaemonSet** | Missing pods | `kubectl get ds -o wide` |
| **StatefulSet** | PVC/Pod ordering | `kubectl get pvc -l app=<name>` |
| **Job/CronJob** | Failing jobs | `kubectl logs job/<name>` |

💡 `kubectl logs <pod> --previous` shows logs of last crash.

---

## 🧱 6. Security, Policies & Configs

| Aspect | Troubleshooting Focus | Useful Commands |
|--------|------------------------|-----------------|
| **RBAC** | Permission denied errors | `kubectl auth can-i <verb> <resource>` |
| **NetworkPolicy** | Traffic blocked | `kubectl get netpol -A` |
| **PodSecurity / PSP** | Admission errors | `kubectl get events --sort-by=.metadata.creationTimestamp` |
| **ServiceAccount / Token** | Missing permissions | `kubectl describe sa <name>`<br>`kubectl get secret -n <ns>` |

---

# 🧰 7. Troubleshooting Mastery

### 🔍 A. Pods Not Starting

**Symptoms:** `Pending` or `CrashLoopBackOff`

1. `kubectl describe pod <pod>` → check Events.  
2. If Pending → `kubectl get nodes`, check taints/resources.  
3. If CrashLoop → `kubectl logs <pod> --previous`.  
4. For initContainers → `kubectl logs -c <init>`.

---

### ⚙️ B. Networking / Service Not Reachable

1. `kubectl get svc <svc> -o yaml` → check selectors.  
2. `kubectl get endpoints <svc>` → must show Pod IPs.  
3. `kubectl exec -it <pod> -- curl <svcIP>:<port>`  
4. Check NetworkPolicies, ingress, node IPs.  

🪄 Empty endpoints = label mismatch between Pods and Service.

---

### 🧩 C. Node Issues

**Node “NotReady”**

1. `kubectl describe node <node>` → review Events.  
2. On node:  
   ```bash
   systemctl status kubelet
   journalctl -u kubelet -f
   crictl ps
   ```
3. Check disk/memory pressure conditions.
4. Verify /var/lib/kubelet/config.yaml and cert expiry.

### 📦 D. Storage / PVC Problems

1. `kubectl describe pod` → “FailedAttachVolume”?

2. `kubectl get pvc,pv` → should be Bound.

3. `kubectl get sc` → correct StorageClass?

4. Inspect CSI driver logs if cloud storage.


### 🔐 E. RBAC / Access Errors

1. `kubectl auth can-i get pods --as system:serviceaccount:<ns>:<sa>`

2. `kubectl get clusterrolebindings | grep <sa>`

Check if token mounted properly.


### 🧩 F. Cluster Core Failures

Control Plane Down

1. On master: `systemctl status kube-apiserver`

2. Check `/etc/kubernetes/manifests/` static pods.

3. `docker ps` or `crictl ps` → confirm components.

4. Check etcd:

```bash
export ETCDCTL_API=3
etcdctl member list
etcdctl endpoint status --write-out=table
```


📡 G. Debug Like a Pro

| Scenario                  | Command / Tool                                             | Description           |
| ------------------------- | ---------------------------------------------------------- | --------------------- |
| Check logs of deleted Pod | `kubectl logs --previous`                                  | Previous crash        |
| Node of Pod               | `kubectl get pod <pod> -o wide`                            | Node & IP info        |
| Exec inside Pod           | `kubectl exec -it <pod> -- /bin/sh`                        | Inspect runtime       |
| Port-forward              | `kubectl port-forward <pod> 8080:80`                       | Test locally          |
| Temporary debug Pod       | `kubectl run tmp --rm -it --image=busybox -- /bin/sh`      | DNS/network test      |
| Event timeline            | `kubectl get events --sort-by=.metadata.creationTimestamp` | Chronological events  |
| List API resources        | `kubectl api-resources`                                    | Resource type help    |
| Static Pods               | `ls /etc/kubernetes/manifests/`                            | Control plane configs |


🧭 8. Expert Hints & Tricks

- ✅ Label resources (`app=myapp`) for easy filtering.

- ⚡ Aliases:

-- `k get po -A` = `kubectl get pods -A`

-- `k top pod/node` = view metrics.

- 🧩 Use `-c <container>` for multi-container pods.

- 🔄 Rollback broken deploy: `kubectl rollout undo deploy/<name>`

- 🧯 Exam tip: `kubectl explain <resource>` for schema info.

- 🧠 Component health: `kubectl get --raw='/readyz?verbose'`


🧨 9. Troubleshooting Flow Summary

1️⃣ Identify → kubectl get all -A
2️⃣ Describe → kubectl describe <resource>
3️⃣ Logs → kubectl logs [-c <container>] [--previous]
4️⃣ Events → kubectl get events --sort-by=.metadata.creationTimestamp
5️⃣ Node → kubectl describe node
6️⃣ Network → ping, curl, nslookup from debug pod
7️⃣ Rollback → kubectl rollout undo
