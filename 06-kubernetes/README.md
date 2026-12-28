
# Kubernetes Homelab

## 1. Overview

This project documents the deployment and operation of a self-managed Kubernetes cluster running on Proxmox VE.

The objective is to understand Kubernetes infrastructure and application operations at the node level before moving to managed Kubernetes services such as Google Kubernetes Engine (GKE).

The cluster is provisioned using Ubuntu Server virtual machines and managed through Ansible.

## 2. Cluster Architecture

### Infrastructure

| Component | VM ID | Hostname | IP address | Role |
|---|---:|---|---|---|
| Ansible controller | 100 | ubuntu-devops-01 | 192.168.8.212 | Automation |
| Kubernetes control plane | 110 | k8s-control-01 | 192.168.8.152 | Cluster management |
| Kubernetes worker 01 | 111 | k8s-worker-01 | 192.168.8.218 | Application workloads |
| Kubernetes worker 02 | 112 | k8s-worker-02 | 192.168.8.134 | Application workloads |

### Software stack

| Component | Version |
|---|---|
| Operating system | Ubuntu Server 24.04.5 |
| Kubernetes | v1.37.2 |
| Container runtime | containerd 2.2.1 |
| CNI | Calico 3.33.1 |
| Cluster provisioning | kubeadm |
| Automation | Ansible |

### Network configuration

| Network | CIDR |
|---|---|
| Homelab LAN | 192.168.8.0/24 |
| Kubernetes Pod network | 10.244.0.0/16 |
| Kubernetes Service network | 10.96.0.0/12 |

Calico provides Pod networking between cluster nodes.

## 3. Ansible Inventory

The Kubernetes nodes are managed from VM100.

The relevant inventory groups are:

```ini
[k8s_control_plane]
k8s-control-01

[k8s_workers]
k8s-worker-01
k8s-worker-02

[kubernetes:children]
k8s_control_plane
k8s_workers
```

Verify connectivity:

```bash
ansible kubernetes -i inventory.ini -m ping
```

Run Kubernetes administration commands through the control-plane group:

```bash
ansible k8s_control_plane -i inventory.ini -m command -a \
"kubectl get nodes -o wide"
```

**Important:** Run kubectl as the `devops` user, not with Ansible privilege escalation (`-b`), unless KUBECONFIG is explicitly configured for the elevated user.

## 4. Kubernetes Cluster Verification

Check cluster nodes:

```bash
kubectl get nodes -o wide
```

Check system workloads:

```bash
kubectl get pods -n kube-system -o wide
```

Check Calico components:

```bash
kubectl get pods -n calico-system
```

Check the cluster networking operator:

```bash
kubectl get tigerastatus
```

The completed cluster has three Ready nodes, with CoreDNS, kube-proxy and Calico workloads running.

## 5. First Application Deployment

### Objective

Deploy a basic NGINX application with two replicas and expose it internally through a Kubernetes ClusterIP Service.

This exercise demonstrates:

- Kubernetes Deployments.
- Replica management.
- Pod networking.
- ClusterIP Services.
- Service discovery.
- ConfigMaps.
- Volumes and volume mounts.
- Rolling updates.
- Service traffic distribution.

### Create the application namespace

```bash
kubectl create namespace web-lab
```

### Deploy NGINX

```bash
kubectl create deployment nginx-web \
  --image=nginx:1.27 \
  --replicas=2 \
  --namespace=web-lab
```

Verify:

```bash
kubectl get deployments -n web-lab
kubectl get pods -n web-lab -o wide

```

#### Declarative Deployment alternative

The original Deployment was created imperatively using `kubectl create deployment`.

To practise declarative management, an equivalent manifest was saved at:

`~/ansible-lab/nginx-deployment.yaml`

Apply the manifest using:

```bash
kubectl apply -f nginx-deployment.yaml
```

The manifest defines the same Deployment configuration:

- Deployment name: `nginx-web`
- Namespace: `web-lab`
- Replicas: 2
- Container image: `nginx:1.27`
- Container port: 80

This provides a repeatable, version-controlled approach to managing Kubernetes resources.


The Deployment maintains two NGINX replicas.

### Create the ClusterIP Service

```bash
kubectl expose deployment nginx-web \
  --name=nginx-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP \
  --namespace=web-lab
```

Verify:

```bash
kubectl get service nginx-service -n web-lab
```

Inspect the Service endpoints:

```bash
kubectl get endpointslices -n web-lab
```

The Service created during this lab had the following ClusterIP:

```text
10.99.62.120
```

The ClusterIP is a stable virtual endpoint. It is not an address assigned to a VM network interface.

The Service uses the Deployment's Pod labels to discover its backends.

### Network addressing

- Pod IP addresses belong to the Pod CIDR: `10.244.0.0/16`.
- Service IP addresses belong to the Service CIDR: `10.96.0.0/12`.

The Service provides a stable destination even when its backend Pods are replaced.

## 6. Testing Internal Service Connectivity

A temporary client Pod was created to test communication from inside the cluster.

```bash
kubectl run nginx-client \
  --image=curlimages/curl:latest \
  --image-pull-policy=IfNotPresent \
  --restart=Never \
  --namespace=web-lab \
  --command -- sleep 86400
```

Verify:

```bash
kubectl get pods -n web-lab
```

Test the Service using its DNS name:

```bash
kubectl exec nginx-client -n web-lab -- \
  curl -sS http://nginx-service
```

The request successfully returned the NGINX welcome page during the initial test.

### Kubernetes DNS

The client can reach the Service using:

```text
nginx-service
```

Kubernetes DNS resolves the Service name to its ClusterIP.

This avoids hardcoding individual Pod IP addresses into client applications.

## 7. ConfigMap-Based NGINX Configuration

### Objective

Modify the NGINX response to display the hostname of the Pod handling the request.

This makes it possible to observe which replica receives traffic through the ClusterIP Service.

### Create the ConfigMap manifest

File: `nginx-configmap.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-custom-page
  namespace: web-lab
data:
  default.conf: |
    server {
        listen 80;
        server_name _;

        location / {
            default_type text/plain;
            return 200 "Hello from Kubernetes!\nServed by: $hostname\n";
        }
    }
```

Copy the manifest to the control-plane node:

```bash
ansible k8s_control_plane -i inventory.ini -m copy -a \
"src=nginx-configmap.yaml dest=/tmp/nginx-configmap.yaml"
```

Apply it:

```bash
ansible k8s_control_plane -i inventory.ini -m command -a \
"kubectl apply -f /tmp/nginx-configmap.yaml"
```

Verify:

```bash
kubectl get configmap nginx-custom-page -n web-lab -o yaml
```

### Mount the ConfigMap into NGINX

The NGINX configuration file is located at:

```text
/etc/nginx/conf.d/default.conf
```

The ConfigMap volume must be mounted at that location.

The final Deployment volume and volumeMount configuration is:

```yaml
volumes:
  - name: nginx-config
    configMap:
      name: nginx-custom-page

containers:
  - name: nginx
    volumeMounts:
      - name: nginx-config
        mountPath: /etc/nginx/conf.d/default.conf
        subPath: default.conf
        readOnly: true
```

To apply the complete volume and mount configuration together, use:

```bash
ansible k8s_control_plane -i inventory.ini -m command -a \
"kubectl patch deployment nginx-web -n web-lab --type=json -p '[{\"op\":\"replace\",\"path\":\"/spec/template/spec/volumes\",\"value\":[{\"name\":\"nginx-config\",\"configMap\":{\"name\":\"nginx-custom-page\"}}]},{\"op\":\"replace\",\"path\":\"/spec/template/spec/containers/0/volumeMounts\",\"value\":[{\"name\":\"nginx-config\",\"mountPath\":\"/etc/nginx/conf.d/default.conf\",\"subPath\":\"default.conf\",\"readOnly\":true}]}]'"
```

This replaces the previous volume and mount lists.

### Verify the rollout

```bash
kubectl rollout status deployment/nginx-web -n web-lab
```

Expected result:

```text
deployment "nginx-web" successfully rolled out
```

### Verify the loaded NGINX configuration

```bash
kubectl exec deployment/nginx-web -n web-lab -- nginx -T
```

Expected configuration:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        default_type text/plain;
        return 200 "Hello from Kubernetes!\nServed by: $hostname\n";
    }
}
```

NGINX should also report:

```text
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

## 8. Service Load-Balancing Verification

With both replicas running, send multiple independent requests through the ClusterIP Service.

```bash
kubectl exec nginx-client -n web-lab -- sh -c \
'for i in $(seq 1 20); do curl -sS -H "Connection: close" http://nginx-service; done'
```

The successful test returned responses from both Pods:

```text
Hello from Kubernetes!
Served by: nginx-web-659f67fc6d-v2r2j

Hello from Kubernetes!
Served by: nginx-web-659f67fc6d-pz8pt
```

Both replica hostnames appeared in the returned responses.

This verified that requests through the same ClusterIP Service reached both NGINX replicas.

### Request flow

```text
nginx-client
     |
     v
nginx-service
  ClusterIP
10.99.62.120
     |
     v
Kubernetes Service routing
     |
     +----------------------+
     |                      |
     v                      v
NGINX Pod 1              NGINX Pod 2
worker 01                worker 02
```

**Important:** Kubernetes Service routing distributes connections across available endpoints. It does not guarantee perfectly equal request distribution.

## 9. Troubleshooting and Lessons Learned

### Issue 1: Image pull failure

The curl client initially encountered an image pull failure involving IPv6 connectivity.

Investigation showed that:

- The workers had IPv4 default routes.
- They did not have globally routable IPv6 addresses or an IPv6 default route.
- Direct image pulls subsequently succeeded on both workers.
- The client was recreated with `imagePullPolicy: IfNotPresent`.

The image pull was then successful.

### Issue 2: NGINX returned 403 Forbidden

The Service was reachable, but the NGINX response was:

```text
403 Forbidden
nginx/1.27.5
```

Inspection showed that NGINX was still using its original configuration.

The problem was an incorrect Deployment volume and mount configuration.

### Issue 3: Incorrect ConfigMap reference

An incorrect patch introduced a placeholder reference:

```text
<your-configmap-name>
```

The actual ConfigMap name was:

```text
nginx-custom-page
```

The placeholder had been accepted as a volume reference, but it did not point to the intended ConfigMap.

Always verify actual resource references rather than assuming a patch produced the desired configuration.

### Issue 4: Strategic merge patch errors

The first strategic merge patch attempts failed because Kubernetes uses merge keys when updating lists.

For `volumeMounts`, the merge key is `mountPath`.

A deletion entry containing only the volume name was rejected because it did not contain the required merge key.

A JSON Patch was ultimately used to replace both lists together.

### Troubleshooting commands

Inspect Deployment volumes:

```bash
kubectl get deployment nginx-web -n web-lab \
  -o jsonpath='{.spec.template.spec.volumes}'
```

Inspect container mounts:

```bash
kubectl get deployment nginx-web -n web-lab \
  -o jsonpath='{.spec.template.spec.containers[0].volumeMounts}'
```

Inspect NGINX configuration:

```bash
kubectl exec deployment/nginx-web -n web-lab -- nginx -T
```

Inspect Pod placement:

```bash
kubectl get pods -n web-lab -o wide
```

Inspect Service endpoints:

```bash
kubectl get endpointslices -n web-lab
```

Inspect rollout history:

```bash
kubectl rollout history deployment/nginx-web -n web-lab
```

## 10. Engineering Lessons

This exercise demonstrated the following:

1. A Deployment maintains the desired number of application replicas.
2. Pods are replaceable workload instances.
3. A ClusterIP Service provides a stable internal endpoint.
4. Kubernetes DNS allows applications to discover Services by name.
5. EndpointSlices represent the Service's backend endpoints.
6. ConfigMaps separate application configuration from container images.
7. Volumes and volume mounts expose configuration files inside containers.
8. Changing a Deployment Pod template triggers a rolling update.
9. NGINX can expose its hostname in responses to help identify backend instances.
10. Service routing can be tested from another Pod inside the cluster.
11. JSON Patch can replace Kubernetes resource lists precisely.
12. Troubleshooting requires inspecting the actual running configuration, not just the intended manifest.

## 11. Current Application State

The verified application milestone includes:

| Resource | Name | State |
|---|---|---|
| Namespace | web-lab | Created |
| Deployment | nginx-web | 2 replicas running |
| Service | nginx-service | ClusterIP |
| ConfigMap | nginx-custom-page | Applied |
| Client Pod | nginx-client | Running during testing |
| NGINX configuration | default.conf | Loaded and validated |

Both NGINX replicas successfully returned their hostnames through the ClusterIP Service.

## 12. Next Learning Objectives

Potential next steps:

- Scale the NGINX Deployment and observe replica changes.
- Explore Kubernetes readiness and liveness probes.
- Introduce resource requests and limits.
- Learn NodePort and Ingress traffic exposure.
- Explore persistent volumes and claims.
- Introduce Helm for application packaging.
- Deploy an application with a separate backend and database.
- Progress to managed Kubernetes using Google Kubernetes Engine (GKE).

---

**Project direction:** Build a strong understanding of self-managed Kubernetes infrastructure before moving to managed Kubernetes. The purpose is to understand what the managed platform operates on our behalf.



## 13. Declarative Kubernetes Deployment

### Objective

The initial NGINX application resources were created using imperative Kubernetes commands.

This section introduces declarative management using YAML manifests stored in Git.

The manifests are maintained in:

```text
06-kubernetes/manifests/
├── nginx-configmap.yaml
├── nginx-deployment.yaml
└── nginx-service.yaml
```

### Manifest responsibilities

| Manifest | Kubernetes resource | Purpose |
|---|---|---|
| nginx-configmap.yaml | ConfigMap | Stores custom NGINX configuration |
| nginx-deployment.yaml | Deployment | Maintains two NGINX replicas |
| nginx-service.yaml | Service | Provides stable internal access |

### Deployment prerequisites

The application namespace must exist before deploying the application resources.

Create it if it does not already exist:

```bash
kubectl create namespace web-lab
```

The Deployment references the `nginx-custom-page` ConfigMap, so the ConfigMap must also exist before its Pods can start successfully.

### Transfer manifests using Ansible

The manifests are stored on the Ansible controller, while kubectl is configured on the Kubernetes control-plane VM.

Transfer the directory:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=$HOME/proxmox-devops-homelab/06-kubernetes/manifests/ dest=/tmp/kubernetes-manifests/"
```

### Apply the manifests

Run from the Ansible controller:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/kubernetes-manifests/"
```

Kubernetes reconciles the resources against the desired configuration defined in the YAML manifests.

### Verify the deployment

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get configmap,deployment,service -n web-lab"
```

Verify the Pods:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get pods -n web-lab -o wide"
```

### Imperative versus declarative management

**Imperative management**

Commands tell Kubernetes what action to perform.

Example:

```bash
kubectl create deployment nginx-web \
  --image=nginx:1.27 \
  --replicas=2 \
  --namespace=web-lab
```

**Declarative management**

YAML manifests describe the desired state of resources.

Example:

```bash
kubectl apply -f nginx-deployment.yaml
```

Declarative management makes configuration easier to review, version-control, reproduce and integrate into GitOps workflows.

### Important operational note

The Deployment uses a ConfigMap volume mounted with `subPath`.

Changes to the ConfigMap are not automatically reflected in existing containers when using this mount method. Restart the Deployment when configuration changes need to take effect:

```bash
kubectl rollout restart deployment/nginx-web -n web-lab
```

The original imperative creation commands remain documented in Section 5. The manifests in this section provide the declarative configuration for future deployments.



## 14. Kubernetes Self-Healing and Pod Replacement

### Objective

Demonstrate how Kubernetes maintains the desired number of application replicas when an individual Pod is deleted.

### 1. Inspect the Deployment

```bash
kubectl get pods -n web-lab -o wide
```

The NGINX Deployment was running two replicas across separate worker nodes.

### 2. Delete One Pod

```bash
kubectl delete pod nginx-web-84d9c97765-gjxml -n web-lab
```

This deletes only the individual Pod, not the Deployment or Service.

### 3. Watch Kubernetes Replace the Pod

```bash
kubectl get pods -n web-lab -w
```

The replacement Pod was created automatically.

### 4. Verify the Deployment and ReplicaSet

```bash
kubectl get deployment,replicaset,pods -n web-lab
```

Verified result:

- Deployment desired replicas: 2
- Deployment available replicas: 2
- Active ReplicaSet desired replicas: 2
- Active ReplicaSet ready replicas: 2
- Replacement Pod: `nginx-web-84d9c97765-647w2`
- Existing Pod: `nginx-web-84d9c97765-ltn6k`

### 5. Understanding Kubernetes Self-Healing

The Deployment declares the desired number of replicas.

The ReplicaSet controller continuously works to maintain that number of Pods.

When a Pod is deleted:

1. The ReplicaSet detects that the actual number of Pods is below the desired count.
2. It creates a replacement Pod.
3. The scheduler assigns the new Pod to a suitable node.
4. The kubelet starts the Pod on that node.
5. The Deployment returns to its desired replica count.

### 6. Important Kubernetes Concepts

- **Pod:** The smallest deployable workload unit.
- **ReplicaSet:** Maintains the desired number of Pod replicas.
- **Deployment:** Manages ReplicaSets and provides declarative updates and rollbacks.
- **Self-healing:** Kubernetes controllers continuously reconcile actual state with desired state.

### Key Lesson

Deleting a Pod does not permanently remove an application managed by a Deployment. The ReplicaSet controller recreates it to maintain the declared desired state.



---

## 15. Kubernetes Rolling Updates and Rollbacks

### 15.1 Overview

Kubernetes Deployments support rolling updates, allowing an application to move from one container image version to another without manually deleting and recreating the application.

If an update needs to be reversed, Kubernetes also provides a rollback mechanism that restores a previously recorded Deployment revision.

In this lab, we tested both capabilities using the NGINX application in the `web-lab` namespace.

### 15.2 Inspect the Deployment Update Strategy

Before updating the application, we inspected the Deployment:

```bash
kubectl describe deployment nginx-web -n web-lab
```

The Deployment used the `RollingUpdate` strategy:

- `maxSurge: 25%`
- `maxUnavailable: 25%`

With two desired replicas:

- `maxSurge` allows Kubernetes to create up to one additional Pod above the desired replica count.
- `maxUnavailable` rounds down to zero, meaning Kubernetes aims to keep both desired replicas available during the update.

Actual rollout progress depends on Pod readiness and cluster conditions.

### 15.3 Perform a Rolling Update

The original NGINX image was:

```text
nginx:1.27
```

We updated it to:

```text
nginx:1.28
```

Command executed through Ansible:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl set image deployment/nginx-web nginx=nginx:1.28 -n web-lab"
```

Monitor the rollout:

```bash
kubectl rollout status deployment/nginx-web -n web-lab
```

Verify the Deployment:

```bash
kubectl get deployment nginx-web -n web-lab
```

Inspect ReplicaSets and Pods:

```bash
kubectl get rs,pods -n web-lab -o wide
```

**Verified result:**

- Deployment desired replicas: 2
- Deployment available replicas: 2
- Updated image: `nginx:1.28`
- Active ReplicaSet: `nginx-web-847595d668`
- Two application Pods were running across the worker nodes.

### 15.4 Test the Application After the Update

We used a temporary test client Pod to access the application through the Kubernetes Service:

```bash
kubectl exec nginx-test-client -n web-lab -- \
  curl -sS http://nginx-service
```

Successful response:

```text
Hello from Kubernetes!
Served by: nginx-web-847595d668-5hb4t
```

This confirmed that the application remained accessible through the Service after the image update.

### 15.5 Inspect Deployment Rollout History

Kubernetes maintains Deployment revisions, allowing us to inspect previous versions of the Pod template.

Command:

```bash
kubectl rollout history deployment/nginx-web -n web-lab
```

Verified revision history:

```text
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>
4         <none>
5         <none>
6         <none>
```

We inspected revision 5:

```bash
kubectl rollout history deployment/nginx-web -n web-lab --revision=5
```

Revision 5 contained:

- Image: `nginx:1.27`
- ConfigMap: `nginx-custom-page`
- Mount path: `/etc/nginx/conf.d/default.conf`
- Read-only ConfigMap mount using `subPath: default.conf`

This confirmed that revision 5 contained the earlier NGINX image and our custom application configuration.

### 15.6 Roll Back to Revision 5

We explicitly restored revision 5:

```bash
kubectl rollout undo deployment/nginx-web -n web-lab --to-revision=5
```

Ansible command:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl rollout undo deployment/nginx-web -n web-lab --to-revision=5"
```

Monitor the rollback:

```bash
kubectl rollout status deployment/nginx-web -n web-lab
```

Verify the Deployment:

```bash
kubectl get deployment nginx-web -n web-lab
```

Inspect ReplicaSets and Pods:

```bash
kubectl get rs,pods -n web-lab -o wide
```

**Verified result:**

- Deployment image returned to `nginx:1.27`.
- Desired replicas: 2.
- Available replicas: 2.
- The Deployment returned to the revision 5 configuration.

### 15.7 Test the Application After Rollback

We tested the application again through the Service:

```bash
kubectl exec nginx-test-client -n web-lab -- \
  curl -sS http://nginx-service
```

The custom response remained available:

```text
Hello from Kubernetes!
Served by: <nginx-pod-name>
```

This confirmed that the rollback preserved the custom NGINX configuration and Service connectivity.

### 15.8 Understanding the kubectl apply Warning

During rollback, Kubernetes displayed this warning:

```text
resource deployments/nginx-web was previously managed with 'kubectl apply'.
Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation.
```

This happened because the Deployment had originally been managed using `kubectl apply`, while the image update was performed using `kubectl set image`.

The warning does not mean the rollback failed. It indicates that the live Deployment specification and the last-applied configuration annotation may no longer match.

Important distinctions:

- **Live Deployment specification:** The current configuration stored in the cluster.
- **Last-applied annotation:** The configuration last recorded by `kubectl apply`.
- **Repository manifest:** The desired configuration we maintain in Git.

For consistent declarative management, keep the repository manifest aligned with the intended application version and use `kubectl apply` for future manifest-based changes.

### 15.9 Important Kubernetes Concepts

- **Rolling update:** Gradually replaces application Pods with Pods using a new version.
- **Deployment revision:** A recorded version of a Deployment's Pod template.
- **Rollout history:** Shows the available Deployment revisions.
- **Rollback:** Restores a previous Deployment revision.
- **ReplicaSet reuse:** Kubernetes can reuse an existing ReplicaSet when restoring a previous Pod template.
- **Declarative configuration:** The repository manifest should represent the intended application state.

### Key Lesson

A Kubernetes Deployment does more than maintain the desired number of application replicas. It also manages application updates and provides a mechanism for restoring a previously recorded version.

Rolling updates and rollbacks are important capabilities for operating applications reliably in Kubernetes.




# 16. Kubernetes Persistent Storage with Local Path Provisioner

## 16.1 Objective

This lab demonstrates Kubernetes persistent storage using Rancher Local Path Provisioner on the Proxmox Kubernetes cluster.

The objectives are to understand:

- StorageClasses
- PersistentVolumes (PV)
- PersistentVolumeClaims (PVC)
- Dynamic volume provisioning
- Pod-to-volume mounting
- Data persistence beyond Pod deletion
- The relationship between Kubernetes storage abstractions and physical worker-node storage

**Scope:** This stage uses local worker-node storage. Shared NFS storage will be covered in a separate lab.

## 16.2 Storage Architecture

The storage flow is:

`Pod → PVC → StorageClass → Local Path Provisioner → PV → Worker-node directory`

The application requests storage through a PVC. Kubernetes uses the StorageClass to identify the provisioner, which dynamically creates a PV backed by a directory on a worker node.

## 16.3 Prepare Worker Nodes

Create the provisioner's base directory on both Kubernetes workers:

```bash
ansible k8s_workers -i ~/ansible-lab/inventory.ini \
  -b -m file -a \
  "path=/opt/local-path-provisioner state=directory owner=root group=root mode=0755"
```

## 16.4 Install Local Path Provisioner

Download the official Rancher Local Path Provisioner v0.0.39 manifest:

```bash
curl -fL \
  https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.39/deploy/local-path-storage.yaml \
  -o /tmp/local-path-storage.yaml
```

Copy the manifest to the control plane:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -b -m copy -a \
  "src=/tmp/local-path-storage.yaml dest=/tmp/local-path-storage.yaml owner=devops group=devops mode=0644"
```

Apply the manifest:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/local-path-storage.yaml"
```

Verify the provisioner:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get pods -n local-path-storage -o wide"
```

Verify the StorageClass:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get storageclass"
```

StorageClass configuration:

| Property | Value |
|---|---|
| Name | local-path |
| Provisioner | rancher.io/local-path |
| Reclaim policy | Delete |
| Volume binding mode | WaitForFirstConsumer |

The provisioner Pod runs in the `local-path-storage` namespace. Its running location does not mean every volume must be stored on that same worker.

## 16.5 Create the Storage Namespace and PVC

Manifest: `06-kubernetes/manifests/storage-pvc.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: storage-lab
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
  namespace: storage-lab
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
```

Copy the manifest:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -b -m copy -a \
  "src=~/proxmox-devops-homelab/06-kubernetes/manifests/storage-pvc.yaml dest=/tmp/storage-pvc.yaml owner=devops group=devops mode=0644"
```

Apply it:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/storage-pvc.yaml"
```

Initially, the PVC remains Pending because the StorageClass uses `WaitForFirstConsumer`.

This is expected. Kubernetes waits until a Pod consumes the claim and the scheduler selects a suitable node before provisioning the volume.

## 16.6 Create the Storage Test Pod

Manifest: `06-kubernetes/manifests/storage-test-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-test
  namespace: storage-lab
spec:
  containers:
    - name: storage-test
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: app-storage
          mountPath: /data
  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: app-data
```

Copy the manifest:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -b -m copy -a \
  "src=~/proxmox-devops-homelab/06-kubernetes/manifests/storage-test-pod.yaml dest=/tmp/storage-test-pod.yaml owner=devops group=devops mode=0644"
```

Apply it:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/storage-test-pod.yaml"
```

Verify the Pod, PVC and PV:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get pods,pvc,pv -n storage-lab -o wide"
```

## 16.7 Understand the Dynamically Provisioned Volume

The provisioner created the following PV:

| Property | Verified value |
|---|---|
| PV name | pvc-4ee2ecc9-d116-4cb2-81fb-c6dece27d98a |
| Namespace and claim | storage-lab/app-data |
| Selected worker | k8s-worker-02 |
| Capacity | 1Gi |
| Access mode | ReadWriteOnce |
| StorageClass | local-path |
| Reclaim policy | Delete |
| Volume source | HostPath |

The actual directory on the selected worker is:

```text
/opt/local-path-provisioner/pvc-4ee2ecc9-d116-4cb2-81fb-c6dece27d98a_storage-lab_app-data
```

The PV has node affinity for `k8s-worker-02`. This ties the local volume to that worker.

Inspect the PV:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl describe pv pvc-4ee2ecc9-d116-4cb2-81fb-c6dece27d98a"
```

## 16.8 Write and Read Persistent Data

Write a test file inside the mounted volume:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl exec -n storage-lab storage-test -- sh -c 'echo Kubernetes persistent storage test > /data/test.txt'"
```

Read the file:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl exec -n storage-lab storage-test -- cat /data/test.txt"
```

Expected output:

```text
Kubernetes persistent storage test
```

## 16.9 Test Persistence After Pod Deletion

Delete only the test Pod:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl delete pod storage-test -n storage-lab"
```

Verify that the PVC and PV still exist:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get pvc,pv -n storage-lab"
```

Recreate the Pod using the same manifest:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/storage-test-pod.yaml"
```

Check its status:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get pod storage-test -n storage-lab -o wide"
```

Read the original file again:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl exec -n storage-lab storage-test -- cat /data/test.txt"
```

**Verified result:** The recreated Pod successfully read the original file:

```text
Kubernetes persistent storage test
```

This demonstrates that the data survived deletion and recreation of the Pod.

## 16.10 Verify the Physical Storage on the Worker

Inspect the actual file directly on `k8s-worker-02`:

```bash
ansible k8s-worker-02 -i ~/ansible-lab/inventory.ini \
  -b -m command -a \
  "cat /opt/local-path-provisioner/pvc-4ee2ecc9-d116-4cb2-81fb-c6dece27d98a_storage-lab_app-data/test.txt"
```

Expected output:

```text
Kubernetes persistent storage test
```

This confirms that the Kubernetes volume is backed by an actual directory on the worker's disk.

## 16.11 Important Storage Concepts

### PersistentVolume (PV)

A storage resource made available to Kubernetes. It represents the provisioned storage that a workload can use.

### PersistentVolumeClaim (PVC)

A workload's request for storage. The application references the PVC rather than directly managing the underlying storage directory.

### StorageClass

Defines the storage provisioner and the characteristics of storage that can be dynamically created.

### Dynamic Provisioning

The process through which Kubernetes provisions a PV automatically when a PVC requests storage and a consuming Pod triggers provisioning.

### ReadWriteOnce (RWO)

Allows a volume to be mounted read-write by one node at a time. It does not necessarily restrict the volume to a single Pod on that node.

### WaitForFirstConsumer

Delays volume provisioning until Kubernetes knows which node will run the consuming workload. This helps ensure that node-local storage is created on a suitable node.

### Reclaim Policy: Delete

With this StorageClass, deleting the PVC can result in deletion of the dynamically provisioned PV and its underlying local storage directory.

**Important:** Do not delete the PVC casually when the data needs to be retained.

## 16.12 Limitations of Local Path Storage

This lab uses local storage on a Kubernetes worker.

- The volume is tied to the worker where it was provisioned.
- It is not shared storage across all Kubernetes workers.
- It does not provide automatic data replication.
- It does not provide high availability if the selected worker fails.
- A replacement Pod cannot simply access that local directory from another worker.

Local Path Provisioner automates local directory provisioning, but it does not turn local disks into shared storage.

## 16.13 Local Storage vs Shared NFS Storage

| Feature | Local Path | NFS |
|---|---|---|
| Storage location | Worker-local disk | Shared network storage |
| Dynamic provisioning | Yes | Depends on provisioner |
| Typical access mode | RWO | RWX |
| Cross-worker access | No | Yes, when configured |
| Node dependency | Tied to selected worker | Shared backend |
| Main learning objective | Local persistent storage | Shared persistent storage |

NFS will be the next storage stage. It will demonstrate shared storage access across Kubernetes workers using an RWX-capable volume.

## 16.14 Lab Outcome

Successfully:

1. Prepared both Kubernetes worker nodes for local storage provisioning.
2. Installed Rancher Local Path Provisioner v0.0.39.
3. Created and inspected the `local-path` StorageClass.
4. Created the `storage-lab` namespace and `app-data` PVC.
5. Triggered dynamic PV provisioning by creating a consuming Pod.
6. Confirmed that the PV was provisioned on `k8s-worker-02`.
7. Mounted the PVC into the test Pod at `/data`.
8. Wrote and read persistent data.
9. Deleted the original Pod and recreated it.
10. Verified that the original data survived.
11. Inspected the physical storage directory on the worker.

**Conclusion:** Kubernetes storage abstractions allow workloads to request persistent storage without directly managing the underlying directory. The provisioner handles the local provisioning, while the PV and PVC connect that storage to the workload.

This completes the local persistent storage stage. Shared NFS storage is a separate stage.



## 16. Additional Storage Experiments: Shared PVCs and Independent PVCs

### 16.1 Objective

After successfully testing persistent storage with Local Path Provisioner, additional experiments were performed to understand:

- How multiple Pods can use the same PVC.
- Why deleting and recreating a Pod does not delete persistent data.
- How separate PVCs receive separate PVs.
- How Kubernetes maps dynamically provisioned volumes to physical directories on a worker node.
- How PVC node affinity influences Pod scheduling.

### 16.2 Multiple Pods Using the Same PVC

Two Pods were configured to reference the same PVC:

- Pod `storage-test`
- Pod `storage-test-2`
- PVC `app-data`

Both Pods mounted the claim at `/data`.

A file was written from one Pod:

```bash
kubectl exec -n storage-lab storage-test -- \
  sh -c 'echo Hello from Pod 1 > /data/puller.txt'
```

The second Pod could see the files in the same mounted directory:

```bash
kubectl exec -n storage-lab storage-test-2 -- ls /data/
```

Observed files:

```text
puller.txt
test.txt
```

**Result:** Both Pods accessed the same underlying storage because they referenced the same PVC.

This also demonstrated an important distinction about `ReadWriteOnce` (RWO):

RWO means a volume can be mounted for read-write access by one node at a time. It does not mean that only one Pod can use the volume. Multiple Pods on the same node can use an RWO volume.

### 16.3 Pod Without a PVC

A third Pod named `storage-free` was created without a PVC or volume mount.

The Pod was scheduled on `k8s-worker-01`, while the existing local PV was tied to `k8s-worker-02`.

**Result:** A Pod without a PVC has no local PV node-affinity constraint. The scheduler can place it on any suitable node.

The container still has its own writable ephemeral filesystem, but that storage is not backed by the persistent volume used in this lab.

### 16.4 Creating a Second PVC

A second claim named `app-data-2` was created.

Unlike the first claim, this PVC requested a separate volume.

The claim initially remained `Pending` because the StorageClass uses:

```yaml
volumeBindingMode: WaitForFirstConsumer
```

This delays volume provisioning and binding until a Pod actually consumes the claim.

A third test Pod named `storage-test-3` was created to use `app-data-2`.

After the Pod was scheduled, the second PVC became `Bound`.

The PV list showed two separate volumes:

| PV | PVC | Status |
|---|---|---|
| `pvc-4ee2ecc9-d116-4cb2-81fb-c6dece27d98a` | `storage-lab/app-data` | Bound |
| `pvc-e9acbbf7-51c3-44a2-9bdf-66dc0b914fc9` | `storage-lab/app-data-2` | Bound |

Both PVs were provisioned on `k8s-worker-02`.

**Important:** Two different PVs do not necessarily mean two different physical disks. In this experiment, they were separate directories on the same worker filesystem.

### 16.5 Testing Data Isolation Between PVCs

A file was written from Pod 3, which uses `app-data-2`:

```bash
kubectl exec -n storage-lab storage-test-3 -- \
  sh -c 'echo This data belongs to app-data-2 > /data/pvc2-only.txt'
```

The file was successfully read from Pod 3:

```bash
kubectl exec -n storage-lab storage-test-3 -- \
  cat /data/pvc2-only.txt
```

Output:

```text
This data belongs to app-data-2
```

Next, an attempt was made to read the same file from Pod 1, which uses the original `app-data` PVC:

```bash
kubectl exec -n storage-lab storage-test -- \
  cat /data/pvc2-only.txt
```

Expected result:

```text
cat: can't open '/data/pvc2-only.txt': No such file or directory
```

**Result:** The file was not visible from Pod 1 because the two Pods were using different PVCs and different PVs.

This demonstrated that separate PVCs provide independent storage, even when their PVs are provisioned on the same worker node.

### 16.6 Inspecting the Physical Storage Directories

The Kubernetes storage objects were then connected to the actual directories on `k8s-worker-02`.

The Local Path Provisioner base directory was:

```text
/opt/local-path-provisioner/
```

The first PV directory:

```text
pvc-4ee2ecc9-d116-4cb2-81fb-c6dece27d98a_storage-lab_app-data
```

Contents:

```text
puller.txt
test.txt
```

The second PV directory:

```text
pvc-e9acbbf7-51c3-44a2-9bdf-66dc0b914fc9_storage-lab_app-data-2
```

Contents:

```text
pvc2-only.txt
```

The directories were inspected using Ansible from the controller VM:

```bash
ansible k8s-worker-02 -i ~/ansible-lab/inventory.ini \
  -b -m command -a \
  "ls -lah /opt/local-path-provisioner/"
```

To inspect an individual volume:

```bash
ansible k8s-worker-02 -i ~/ansible-lab/inventory.ini \
  -b -m command -a \
  "ls -lah /opt/local-path-provisioner/pvc-4ee2ecc9-d116-4cb2-81fb-c6dece27d98a_storage-lab_app-data"
```

```bash
ansible k8s-worker-02 -i ~/ansible-lab/inventory.ini \
  -b -m command -a \
  "ls -lah /opt/local-path-provisioner/pvc-e9acbbf7-51c3-44a2-9bdf-66dc0b914fc9_storage-lab_app-data-2"
```

**Result:** The files written inside the Pods were physically present in the corresponding directories on the worker node.

This connected the Kubernetes abstraction (PVC and PV) to the underlying Linux filesystem.

### 16.7 Lessons Learned

These experiments established the following:

1. A PVC is a request for storage; it is not the physical storage itself.
2. A PV represents the storage allocated to satisfy a claim.
3. Multiple Pods can use the same PVC, subject to the volume's access mode and storage-driver capabilities.
4. RWO means read-write access from one node at a time, not necessarily one Pod.
5. Deleting a Pod does not automatically delete its PVC or PV.
6. A new PVC can trigger dynamic provisioning of a separate PV.
7. Separate PVCs can have independent data even when their PVs reside on the same worker.
8. Local Path Provisioner creates directories on the selected worker's filesystem.
9. Local PV node affinity influences where consuming Pods can be scheduled.
10. Local persistent storage does not provide shared storage or high availability across worker nodes.

### 16.8 Local Storage Architecture

The experiment can be represented as:

```text
Kubernetes Cluster
│
├── storage-test
│   └── PVC: app-data
│       └── PV: pvc-4ee2ecc9...
│           └── Worker 2 directory
│               ├── test.txt
│               └── puller.txt
│
├── storage-test-2
│   └── PVC: app-data
│       └── Same PV and directory
│
└── storage-test-3
    └── PVC: app-data-2
        └── PV: pvc-e9acbbf7...
            └── Worker 2 directory
                └── pvc2-only.txt
```

### 16.9 Next Learning Stage: NFS Shared Storage

The next stage will introduce NFS-backed persistent storage.

The objective is to understand how a shared storage system differs from node-local storage:

- Local Path Provisioner stores data on a particular worker.
- NFS provides shared storage that can be accessed by multiple workers.
- Kubernetes can use an NFS-backed PV to provide shared storage to workloads across nodes, subject to the NFS configuration and access modes.

This will extend the current understanding from local persistent storage to shared storage across the Kubernetes cluster.


## 17. Kubernetes Shared Storage with NFS (RWX), Persistence and Recovery

### 17.1 Lab Objective

The objective of this lab was to understand how Kubernetes provides shared persistent storage using Network File System (NFS).

The previous Local Path Provisioner experiment demonstrated persistent storage on individual worker nodes. This experiment introduced shared network storage hosted on a separate Ubuntu VM.

The lab covered:

- Setting up an NFS server on a separate Ubuntu VM.
- Configuring Kubernetes worker nodes as NFS clients.
- Testing file sharing between worker nodes.
- Creating a static Kubernetes PersistentVolume (PV).
- Binding a PersistentVolumeClaim (PVC) to the PV.
- Mounting the same PVC in multiple Pods.
- Sharing files between Pods scheduled on different worker nodes.
- Verifying persistence after Pod deletion.
- Testing the `Retain` reclaim policy.
- Recovering a released PV and binding it to a new PVC.

### 17.2 NFS Architecture

NFS (Network File System) allows one machine to export a directory over a network so other machines can mount and access it as though it were local storage.

For this experiment, Ubuntu VM `ubuntu-devops-02` acted as the NFS server.

| Component | Hostname | IP address | Role |
|---|---|---|---|
| NFS Server | ubuntu-devops-02 | 192.168.8.132 | Hosts shared directory |
| Kubernetes Worker 1 | k8s-worker-01 | 192.168.8.218 | NFS client |
| Kubernetes Worker 2 | k8s-worker-02 | 192.168.8.134 | NFS client |
| Kubernetes Control Plane | k8s-control-01 | 192.168.8.152 | Manages PV/PVC and Pods |

**NFS export directory:**

`/srv/nfs/kubernetes`

**Worker mount point:**

`/mnt/nfs-kubernetes`

Architecture:

```text
                 Kubernetes Control Plane
                    192.168.8.152
                          |
                  PV / PVC management
                          |
             +------------+------------+
             |                         |
       Kubernetes Worker 1       Kubernetes Worker 2
       192.168.8.218             192.168.8.134
             |                         |
             +------------+------------+
                          |
                     NFS over LAN
                          |
                  NFS Server VM
                   192.168.8.132
                          |
                /srv/nfs/kubernetes
                    Shared Data
```

The important architectural difference is that the storage is no longer tied to a particular Kubernetes worker's local filesystem.

Both workers can access the same storage hosted on the NFS server.

### 17.3 Installing the NFS Server

The NFS server was installed on `ubuntu-devops-02`.

```bash
sudo apt update
sudo apt install -y nfs-kernel-server
```

Created the shared directory:

```bash
sudo mkdir -p /srv/nfs/kubernetes
```

Configured directory ownership and permissions for the lab:

```bash
sudo chown nobody:nogroup /srv/nfs/kubernetes
sudo chmod 0777 /srv/nfs/kubernetes
```

The directory was made accessible for the lab experiments.

**Security note:** These permissive settings are for this isolated learning environment only. Production environments should use appropriate ownership, restrictive permissions, `root_squash`, controlled client access and firewall rules.

### 17.4 Configuring the NFS Export

Edited the exports configuration:

```bash
sudo nano /etc/exports
```

Added:

```text
/srv/nfs/kubernetes 192.168.8.218(rw,sync,no_subtree_check,no_root_squash) 192.168.8.134(rw,sync,no_subtree_check,no_root_squash)
```

Configuration explanation:

| Option | Purpose |
|---|---|
| `rw` | Allows read and write access |
| `sync` | Writes changes synchronously |
| `no_subtree_check` | Disables subtree checking |
| `no_root_squash` | Does not map remote root to an anonymous user |

Applied the export configuration:

```bash
sudo exportfs -ra
```

Verified the export:

```bash
sudo exportfs -v
```

The export was configured for both Kubernetes workers.

### 17.5 Installing NFS Clients on Kubernetes Workers

Both worker nodes require NFS client utilities.

Installed `nfs-common`:

```bash
sudo apt update
sudo apt install -y nfs-common
```

Created the mount point:

```bash
sudo mkdir -p /mnt/nfs-kubernetes
```

Mounted the NFS export:

```bash
sudo mount -t nfs4 192.168.8.132:/srv/nfs/kubernetes /mnt/nfs-kubernetes
```

Verified the mounted filesystem:

```bash
df -hT
```

Observed on both workers:

```text
Filesystem                        Type  Size  Used Avail Use% Mounted on
192.168.8.132:/srv/nfs/kubernetes nfs4   30G  2.6G   28G   9% /mnt/nfs-kubernetes
```

This confirmed that both workers could mount the same remote filesystem.

### 17.6 Testing NFS Independently of Kubernetes

Before introducing Kubernetes storage resources, NFS was tested at the Linux level.

On Worker 1:

```bash
sudo touch /mnt/nfs-kubernetes/worker1.txt
echo "Hello from Worker 1" | sudo tee /mnt/nfs-kubernetes/worker1.txt
```

On Worker 2:

```bash
cat /mnt/nfs-kubernetes/worker1.txt
```

The file created by Worker 1 was accessible from Worker 2.

This established that both worker nodes were accessing the same underlying NFS directory.

The distinction is important:

- NFS server exports the shared directory.
- NFS clients mount the exported directory.
- Both clients access the same filesystem rather than maintaining separate copies.

The manual worker mounts were used for this Linux-level test. Kubernetes Pods later accessed the NFS server directly through their PV configuration; the manually created `/mnt/nfs-kubernetes` mount point was not required by the Kubernetes PV.

### 17.7 Creating a Static PersistentVolume

Kubernetes needs a PersistentVolume to represent the available NFS storage.

Created:

`06-kubernetes/manifests/nfs-pv.yaml`

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-shared-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs-static
  mountOptions:
    - nfsvers=4.2
  nfs:
    server: 192.168.8.132
    path: /srv/nfs/kubernetes
```

Important configuration:

| Field | Meaning |
|---|---|
| `PersistentVolume` | Represents storage available to the cluster |
| `5Gi` | Declared capacity |
| `ReadWriteMany` | Allows multiple nodes to mount the volume read-write |
| `Retain` | Preserves the underlying storage when the claim is deleted |
| `nfs-static` | Storage class identifier |
| `server` | IP address of the NFS server |
| `path` | Exported directory on the NFS server |

**Important:** The `5Gi` value is declared Kubernetes PV capacity metadata. It does not impose a 5Gi filesystem quota on the underlying NFS export.

This was a static PV. It was created manually rather than dynamically provisioned by an NFS provisioner.

### 17.8 Creating the PersistentVolumeClaim

Created:

`06-kubernetes/manifests/nfs-pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-shared-pvc
  namespace: web-lab
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs-static
  resources:
    requests:
      storage: 5Gi
```

The PVC requested:

- 5Gi of storage.
- ReadWriteMany access.
- Storage class `nfs-static`.

The claim matched the previously created PV.

After applying the manifests, the observed result was:

```text
NAME            CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM
nfs-shared-pv   5Gi        RWX            Retain           Bound    web-lab/nfs-shared-pvc
```

The PVC also showed:

```text
NAME            STATUS   VOLUME          CAPACITY   ACCESS MODES
nfs-shared-pvc  Bound    nfs-shared-pv   5Gi        RWX
```

The PV and PVC were successfully bound.

### 17.9 Mounting the PVC in a Kubernetes Pod

Created:

`06-kubernetes/manifests/nfs-test-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nfs-test-pod
  namespace: web-lab
spec:
  containers:
    - name: nfs-test
      image: busybox:1.36
      command: ["sh", "-c", "sleep 36000"]
      volumeMounts:
        - name: nfs-storage
          mountPath: /data
  volumes:
    - name: nfs-storage
      persistentVolumeClaim:
        claimName: nfs-shared-pvc
```

The important relationship:

```text
Pod
 |
 +-- volumeMounts
       |
       +-- /data
             |
             +-- nfs-storage
                    |
                    +-- nfs-shared-pvc
                           |
                           +-- nfs-shared-pv
                                  |
                                  +-- NFS Server
                                         |
                                         +-- /srv/nfs/kubernetes
```

The container sees the NFS-backed storage at `/data`.

Created a test file inside the Pod:

```bash
kubectl exec -n web-lab nfs-test-pod -- \
  sh -c 'echo "Hello from Kubernetes NFS Pod" > /data/kubernetes-test.txt'
```

On the NFS server, verified:

```bash
sudo cat /srv/nfs/kubernetes/kubernetes-test.txt
```

Observed:

```text
Hello from Kubernetes NFS Pod
```

This confirmed that data written inside the Kubernetes container was stored on the external NFS server.

### 17.10 Multiple Pods Sharing the Same PVC

Created a second Pod using the same PVC:

`06-kubernetes/manifests/nfs-test-pod-2.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nfs-test-pod-2
  namespace: web-lab
spec:
  containers:
    - name: nfs-test
      image: busybox:1.36
      command: ["sh", "-c", "sleep 36000"]
      volumeMounts:
        - name: nfs-storage
          mountPath: /data
  volumes:
    - name: nfs-storage
      persistentVolumeClaim:
        claimName: nfs-shared-pvc
```

Pod 1 wrote:

```bash
kubectl exec -n web-lab nfs-test-pod -- \
  sh -c 'echo "Created by Pod 1" > /data/pod1.txt'
```

Pod 2 read the file:

```bash
kubectl exec -n web-lab nfs-test-pod-2 -- \
  cat /data/pod1.txt
```

Observed:

```text
Created by Pod 1
```

Pod 2 then created its own file:

```bash
kubectl exec -n web-lab nfs-test-pod-2 -- \
  sh -c 'echo "Created by Pod 2" > /data/pod2.txt'
```

Pod 1 read it:

```bash
kubectl exec -n web-lab nfs-test-pod -- \
  cat /data/pod2.txt
```

Observed:

```text
Created by Pod 2
```

Both Pods were accessing the same underlying NFS filesystem.

### 17.11 Verifying RWX Across Different Worker Nodes

Sharing a PVC between Pods is useful, but the important test was verifying that Pods on different Kubernetes worker nodes could access the same data.

Created:

`06-kubernetes/manifests/nfs-test-pod-3.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nfs-test-pod-3
  namespace: web-lab
spec:
  nodeSelector:
    kubernetes.io/hostname: k8s-worker-02
  containers:
    - name: nfs-test
      image: busybox:1.36
      command: ["sh", "-c", "sleep 36000"]
      volumeMounts:
        - name: nfs-storage
          mountPath: /data
  volumes:
    - name: nfs-storage
      persistentVolumeClaim:
        claimName: nfs-shared-pvc
```

The `nodeSelector` ensured that this Pod was scheduled on Worker 2.

Pod 3 was verified as Running on `k8s-worker-02`.

It then read files created by the other Pods:

```bash
kubectl exec -n web-lab nfs-test-pod-3 -- \
  sh -c 'cat /data/pod1.txt; cat /data/pod2.txt'
```

Observed:

```text
Created by Pod 1
Created by Pod 2
```

This was the key RWX demonstration.

Three Pods could use the same PVC, including a Pod scheduled on a different worker node.

**Concept learned:** ReadWriteMany means the volume can be mounted read-write by multiple nodes. It is not simply a feature that allows multiple containers inside one Pod to share a directory.

### 17.12 Verifying Persistence After Pod Deletion

The original test Pod was deleted:

```bash
kubectl delete pod nfs-test-pod -n web-lab
```

It was recreated using the same manifest and PVC.

After the replacement Pod became Running, the original file was read:

```bash
kubectl exec -n web-lab nfs-test-pod -- \
  cat /data/pod1.txt
```

Observed:

```text
Created by Pod 1
```

The data survived Pod deletion and recreation because it was stored on the NFS server, not inside the temporary container filesystem.

This demonstrates the difference between:

- Container filesystem: tied to the container lifecycle.
- Persistent volume: storage that exists independently of the Pod lifecycle.

### 17.13 Understanding the Retain Reclaim Policy

The next experiment examined what happens when a PVC is deleted.

Before deleting the original PVC, all three NFS test Pods were removed.

The original PVC was then deleted:

```bash
kubectl delete pvc nfs-shared-pvc -n web-lab
```

The PV changed from:

```text
STATUS: Bound
```

to:

```text
STATUS: Released
```

Inspection showed:

```text
Name:           nfs-shared-pv
Status:         Released
Claim:          web-lab/nfs-shared-pvc
Reclaim Policy: Retain
Access Modes:   RWX
StorageClass:   nfs-static
NFS Server:     192.168.8.132
Path:           /srv/nfs/kubernetes
```

The PV retained its old `claimRef`.

This is important because Kubernetes does not automatically make a Released PV available for another claim while the old claim reference remains.

The files were checked on the NFS server and were still present.

The original data had not been deleted.

**What Retain means:**

- The PVC can be deleted.
- The PV becomes Released.
- The old claim reference remains.
- The underlying storage is preserved.
- An administrator must inspect and manually prepare the PV before reusing it.

### 17.14 Manually Recovering the Released PV

After verifying that the NFS data was intact, the old claim reference was removed.

Executed from the Ansible controller:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl patch pv nfs-shared-pv --type=json -p='[{\"op\":\"remove\",\"path\":\"/spec/claimRef\"}]'"
```

Verified the PV:

```bash
kubectl get pv nfs-shared-pv
```

Observed:

```text
nfs-shared-pv   5Gi   RWX   Retain   Available   <empty claim>   nfs-static
```

The PV was now Available for a new claim.

This operation did not erase the NFS directory. It only removed the old Kubernetes claim reference.

**Important:** Never clear a claim reference without first confirming that the old claim is no longer in use and that the underlying data has been safeguarded.

### 17.15 Creating a New PVC for the Recovered PV

Created:

`06-kubernetes/manifests/nfs-recovered-pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-recovered-pvc
  namespace: web-lab
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs-static
  volumeName: nfs-shared-pv
  resources:
    requests:
      storage: 5Gi
```

The important addition was:

```yaml
volumeName: nfs-shared-pv
```

This explicitly instructed Kubernetes to bind the new claim to the recovered PV.

After applying the manifest, the observed result was:

```text
nfs-shared-pv       5Gi   RWX   Retain   Bound   web-lab/nfs-recovered-pvc   nfs-static
```

And:

```text
nfs-recovered-pvc   Bound  nfs-shared-pv   5Gi   RWX
```

The original PV was successfully bound to the new PVC.

### 17.16 Verifying Data Recovery with a New Pod

Created:

`06-kubernetes/manifests/nfs-recovery-test-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nfs-recovery-test-pod
  namespace: web-lab
spec:
  containers:
    - name: nfs-test
      image: busybox:1.36
      command: ["sh", "-c", "sleep 36000"]
      volumeMounts:
        - name: nfs-storage
          mountPath: /data
  volumes:
    - name: nfs-storage
      persistentVolumeClaim:
        claimName: nfs-recovered-pvc
```

The new Pod mounted the recovered PVC.

Verified that it was Running:

```bash
kubectl get pod nfs-recovery-test-pod -n web-lab -o wide
```

Then read the original files:

```bash
kubectl exec -n web-lab nfs-recovery-test-pod -- sh -c \
  'echo === pod1.txt ===; cat /data/pod1.txt;
   echo === pod2.txt ===; cat /data/pod2.txt;
   echo === kubernetes-test.txt ===; cat /data/kubernetes-test.txt'
```

Observed:

```text
=== pod1.txt ===
Created by Pod 1

=== pod2.txt ===
Created by Pod 2

=== kubernetes-test.txt ===
Hello from Kubernetes NFS Pod
```

**Recovery experiment successful.**

A new Pod using a newly created PVC could read files written before the original PVC was deleted.

This confirmed that the NFS data had survived the original claim deletion and PV recovery process.

### 17.17 Final Kubernetes Storage State

Final verification command:

```bash
kubectl get pv,pvc,pods -n web-lab
```

Observed PV state:

```text
NAME                                                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM
persistentvolume/nfs-shared-pv                              5Gi        RWX            Retain           Bound    web-lab/nfs-recovered-pvc
persistentvolume/pvc-4ee2ecc9-d116-4cb2-81fb-c6dece27d98a   1Gi        RWO            Delete           Bound    storage-lab/app-data
persistentvolume/pvc-e9acbbf7-51c3-44a2-9bdf-66dc0b914fc9   1Gi        RWO            Delete           Bound    storage-lab/app-data-2
```

Recovered PVC:

```text
NAME                                      STATUS   VOLUME          CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/nfs-recovered-pvc   Bound    nfs-shared-pv   5Gi        RWX            nfs-static
```

Recovery Pod:

```text
pod/nfs-recovery-test-pod   1/1   Running   0
```

The recovery Pod and PVC were intentionally left in place after the experiment.

### 17.18 Local Path vs NFS Storage

| Feature | Local Path Provisioner | NFS |
|---|---|---|
| Storage location | Worker node filesystem | Separate NFS server |
| Provisioning | Dynamic | Static in this lab |
| Shared across nodes | No, not as shared storage | Yes |
| Access mode demonstrated | RWO | RWX |
| Pod rescheduling | Subject to PV node affinity | Can mount from another worker |
| External dependency | Worker storage | NFS server and network |
| Failure consideration | Worker/local disk | NFS server/network |

The Local Path experiment showed how Kubernetes can dynamically create storage directories on a worker node.

The NFS experiment showed how storage can be separated from the worker nodes and shared across the cluster.

### 17.19 Important Engineering Lessons

1. **Persistent storage is independent of Pod lifecycle.** Deleting a Pod does not necessarily delete its persistent data.

2. **A PVC is a request for storage, not the storage itself.** The PV represents the actual storage resource Kubernetes makes available.

3. **Access modes matter.** RWO and RWX describe how storage can be mounted, not how many Pods may exist.

4. **NFS supports shared storage across nodes.** Multiple Pods on different workers can access the same exported filesystem.

5. **Reclaim policies determine what happens to a PV after its PVC is released.** Retain preserves the underlying storage for administrator-managed recovery.

6. **A Released PV is not automatically Available.** Its old claim reference must be handled before reuse.

7. **Static NFS provisioning requires manual PV management.** The `nfs-static` class in this lab is a matching identifier, not a dynamic NFS provisioner.

8. **Shared storage is not automatically highly available.** This lab uses one NFS server, so that server remains a single point of failure.

9. **Declared PV capacity is not necessarily an actual filesystem quota.** The underlying NFS filesystem still has its own capacity.

10. **Storage security matters.** The permissive export and `no_root_squash` settings used here must not be copied into production without redesign.

### 17.20 Conclusion

This experiment completed the next stage of the bare-metal Kubernetes storage journey.

The homelab now demonstrates:

- Kubernetes local persistent storage using Local Path Provisioner.
- Static NFS PersistentVolumes and PersistentVolumeClaims.
- ReadWriteMany shared storage.
- Multiple Pods accessing the same PVC.
- Cross-worker shared file access.
- Data persistence after Pod deletion.
- Retain reclaim policy.
- Manual PV recovery and rebinding to a new PVC.

The practical experience provides a foundation for understanding how shared persistent storage works in managed Kubernetes environments such as Google Kubernetes Engine (GKE), where applications may need storage that is accessible independently of the worker node running a Pod.

---

# 18. Deploying an NGINX Application with Shared NFS Storage

## Objective

Build a Kubernetes application that uses shared NFS persistent storage.

This lab combines several Kubernetes concepts:

- Deployments and ReplicaSets
- Multiple application replicas
- PersistentVolumeClaims
- NFS shared storage
- ReadWriteMany (RWX)
- Volume mounts and subPath
- Kubernetes Services and DNS discovery
- Cross-namespace communication
- Self-healing and persistent application data

The existing nginx-web application remains untouched. This lesson uses separate resources.

## 18.1 Architecture

The application consists of:

- Deployment: nginx-nfs
- Replicas: 2
- Service: nginx-nfs-service
- Namespace: web-lab
- PVC: nfs-recovered-pvc
- PV: nfs-shared-pv
- NFS server: 192.168.8.132
- NFS export: /srv/nfs/kubernetes

Both NGINX replicas run on separate Kubernetes worker nodes and mount the same NFS-backed PVC.

The website files are stored in the nginx-site subdirectory of the NFS export.

Application flow:

Client Pod -> Kubernetes Service -> NGINX Pod -> NFS-backed website content

## 18.2 Create the website directory on NFS

The existing nfs-recovery-test-pod already mounts nfs-recovered-pvc at /data.

Create a dedicated directory:

    kubectl exec -n web-lab nfs-recovery-test-pod -- mkdir -p /data/nginx-site

Create the website:

    kubectl exec -n web-lab nfs-recovery-test-pod -- sh -c 'printf "%s\n" "<h1>Hello from Kubernetes</h1>" "<p>This page is served by NGINX using shared NFS storage.</p>" > /data/nginx-site/index.html'

Verify:

    kubectl exec -n web-lab nfs-recovery-test-pod -- cat /data/nginx-site/index.html

Verified content:

    <h1>Hello from Kubernetes</h1>
    <p>This page is served by NGINX using shared NFS storage.</p>

The website content is stored on the NFS server, not in the recovery Pod's container filesystem.

## 18.3 NGINX Deployment

Manifest: manifests/nginx-nfs-deployment.yaml

The Deployment creates two NGINX replicas using the same PVC.

Important volume configuration:

    volumeMounts:
      - name: website-content
        mountPath: /usr/share/nginx/html
        subPath: nginx-site
        readOnly: true

    volumes:
      - name: website-content
        persistentVolumeClaim:
          claimName: nfs-recovered-pvc

Explanation:

- claimName references the existing NFS-backed PVC.
- subPath selects the nginx-site directory inside the shared volume.
- mountPath specifies where that directory appears inside the NGINX container.
- readOnly prevents the NGINX container from modifying the website through this mount.

The mapping is:

    NFS:
    /srv/nfs/kubernetes/nginx-site

    Container:
    /usr/share/nginx/html

The contents of nginx-site appear directly inside the NGINX document root.

Apply the Deployment:

    kubectl apply -f /tmp/nginx-nfs-deployment.yaml

Verify:

    kubectl get deployment nginx-nfs -n web-lab

Verified result:

    NAME        READY   UP-TO-DATE   AVAILABLE
    nginx-nfs   2/2     2            2

## 18.4 Verify replicas across worker nodes

Command:

    kubectl get pods -n web-lab -l app=nginx-nfs -o wide

Both Pods reached Running and Ready status and were scheduled on different worker nodes.

This demonstrated that both Kubernetes workers could access the same NFS-backed storage.

Unlike local-path storage, the shared NFS filesystem is accessible from multiple nodes.

## 18.5 Create the Kubernetes Service

Manifest: manifests/nginx-nfs-service.yaml

The Service provides a stable network endpoint for the NGINX replicas.

Configuration:

    apiVersion: v1
    kind: Service
    metadata:
      name: nginx-nfs-service
      namespace: web-lab
    spec:
      selector:
        app: nginx-nfs
      ports:
        - name: http
          port: 80
          targetPort: 80
      type: ClusterIP

Apply:

    kubectl apply -f /tmp/nginx-nfs-service.yaml

Verified Service:

    service/nginx-nfs-service   ClusterIP   10.108.57.215   <none>   80/TCP

The Service selector matches Pods carrying the label app=nginx-nfs.

Kubernetes maintains the matching backend endpoints through EndpointSlices.

Verify:

    kubectl get endpointslices -n web-lab -l kubernetes.io/service-name=nginx-nfs-service

## 18.6 Test the application inside each NGINX Pod

Test the first replica:

    kubectl exec -n web-lab POD_NAME -- curl -s http://localhost

Test the second replica:

    kubectl exec -n web-lab POD_NAME -- curl -s http://localhost

Both replicas returned the same website content.

This verifies that each NGINX container can serve the shared website from its mounted NFS directory.

## 18.7 Test Kubernetes Service discovery

From a Pod in the same namespace, the Service can be accessed using its short DNS name:

    curl http://nginx-nfs-service

The full DNS name is:

    nginx-nfs-service.web-lab.svc.cluster.local

From another namespace, use the namespace-qualified name:

    nginx-nfs-service.web-lab

The fully qualified name also works:

    nginx-nfs-service.web-lab.svc.cluster.local

Cross-namespace test:

    kubectl exec -n storage-lab storage-free -- wget -qO- http://nginx-nfs-service.web-lab.svc.cluster.local

Verified result: the custom NGINX website was successfully served from a Pod in storage-lab.

This demonstrates that namespaces provide logical separation but do not automatically prevent network communication between Pods. NetworkPolicies can be used to restrict traffic.

## 18.8 Demonstrate Kubernetes self-healing

The Deployment maintains a desired replica count of two.

Delete one NGINX Pod:

    kubectl delete pod POD_NAME -n web-lab

The ReplicaSet controller detected that the actual replica count had fallen below the desired count and created a replacement Pod.

Verify:

    kubectl get pods -n web-lab -l app=nginx-nfs -o wide

The replacement Pod received a new unique Pod identifier but remained managed by the same ReplicaSet because the Pod template had not changed.

## 18.9 Verify persistent data after Pod replacement

Read the website file from the replacement Pod:

    kubectl exec -n web-lab NEW_POD_NAME -- cat /usr/share/nginx/html/index.html

Verified content:

    <h1>Hello from Kubernetes</h1>
    <p>This page is served by NGINX using shared NFS storage.</p>

The replacement Pod successfully mounted the existing PVC and served the original website content.

No website files needed to be recreated or copied into the replacement container.

This demonstrates the separation between application lifecycle and persistent data lifecycle.

## 18.10 Final verified application state

Deployment:

    deployment.apps/nginx-nfs   2/2   2   2

ReplicaSet:

    replicaset.apps/nginx-nfs-6fbdc6bd45   2   2   2

Pods:

    nginx-nfs-6fbdc6bd45-n9wjd   1/1   Running
    nginx-nfs-6fbdc6bd45-r7cql   1/1   Running

Service:

    service/nginx-nfs-service   ClusterIP   10.108.57.215   <none>   80/TCP

PVC:

    nfs-recovered-pvc   Bound

The existing nginx-web Deployment and nginx-service remained healthy and untouched.

## 18.11 Important concepts learned

1. A Deployment stores the desired application state in Kubernetes.
2. A ReplicaSet maintains the required number of Pods.
3. The ReplicaSet uses its stored Pod template to recreate deleted Pods.
4. A Pod replacement does not mean persistent data must be recreated.
5. ReadWriteMany allows multiple Pods on different nodes to mount the same shared volume.
6. subPath mounts a selected directory from a volume into a container.
7. A read-only volume mount allows the application to consume shared content without modifying it through that mount.
8. A Service provides a stable endpoint for changing Pod IP addresses.
9. EndpointSlices track the Service's backend endpoints.
10. Kubernetes DNS supports Service discovery within and across namespaces.
11. Namespaces provide logical separation; NetworkPolicies provide network traffic restrictions.
12. Kubernetes self-healing maintains the desired replica count.
13. NFS separates the lifecycle of application containers from the lifecycle of website data.

## 18.12 Local Path vs NFS

| Feature | Local Path | NFS |
|---|---|---|
| Storage location | Local worker filesystem | Separate NFS server |
| Access across nodes | Node-local | Shared across nodes |
| Typical access mode in this lab | RWO | RWX |
| Dynamic provisioning | Yes | Static PV in this lab |
| Pod replacement | Data persists on its local PV | Data persists on NFS |
| Multiple workers sharing the same files | Not provided by this local-path setup | Supported |

Important: RWX describes the volume's access capability. It does not mean every application can safely write to the same files concurrently without application-level coordination.

The NFS server used in this lab is a single point of failure. It is not a highly available storage architecture.



---

# 19. Kubernetes NetworkPolicies — Controlling Pod-to-Pod Communication

## 19.1 Learning objectives

The objective of this lab was to understand how Kubernetes NetworkPolicies control communication between Pods.

We explored:

- How NetworkPolicies select destination Pods.
- How ingress rules control incoming connections.
- How to deny all ingress traffic to selected Pods.
- How to selectively allow traffic from specific Pods in the same namespace.
- How to allow traffic from specific Pods in another namespace.
- How `podSelector` and `namespaceSelector` work together.
- How multiple NetworkPolicy rules combine.

The Kubernetes cluster uses Calico v3.33.1 as its networking plugin, which enforces the NetworkPolicies.

## 19.2 Understanding NetworkPolicies

By default, Kubernetes allows Pod-to-Pod communication across the cluster, subject to the networking implementation and any existing policies.

A NetworkPolicy allows us to define which traffic is permitted to reach selected Pods.

Important concepts:

| Concept | Meaning |
|---|---|
| `podSelector` | Selects the destination Pods protected by the policy. |
| `ingress` | Controls incoming traffic to selected Pods. |
| `egress` | Controls outgoing traffic from selected Pods. |
| `namespaceSelector` | Selects namespaces based on their labels. |
| `policyTypes` | Specifies whether the policy controls Ingress, Egress or both. |
| `ports` | Restricts permitted traffic to specified ports and protocols. |

A NetworkPolicy is namespace-scoped. The policy applies to Pods in the namespace where the NetworkPolicy is created.

A Pod selected by an ingress policy becomes ingress-isolated. Only traffic allowed by the applicable ingress rules can reach it.

Multiple policies selecting the same Pod have additive allow rules: traffic permitted by any applicable policy is allowed.

## 19.3 Inspect the existing workloads

Before creating a policy, we inspected the Pods and Services.

```bash
kubectl get pods -n web-lab --show-labels
kubectl get pods -n default --show-labels
kubectl get networkpolicies -A
kubectl get services -n web-lab
```

The application we used for the experiment was:

- Namespace: `web-lab`
- Deployment: `nginx-web`
- Pod label: `app=nginx-web`
- Service: `nginx-service`
- Service IP: `10.99.62.120`
- Service port: TCP/80

Initially, no NetworkPolicies existed.

## 19.4 Create a test client in web-lab

We created a temporary client Pod to test connectivity.

```bash
kubectl run netpol-client \
  -n web-lab \
  --image=curlimages/curl:latest \
  --restart=Never \
  --command -- sleep 3600
```

Verify:

```bash
kubectl get pod netpol-client -n web-lab --show-labels
```

The Pod had the label:

```text
run=netpol-client
```

Before applying any NetworkPolicy, we tested connectivity:

```bash
kubectl exec -n web-lab netpol-client -- \
  curl -v --max-time 5 http://nginx-service
```

The connection worked.

This established our baseline: the client could reach the NGINX Service before ingress restrictions were introduced.

## 19.5 Stage 1 — Deny all ingress traffic

The first policy selected the `nginx-web` Pods and denied all incoming connections.

Manifest: `manifests/nginx-deny-ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nginx-deny-ingress
  namespace: web-lab
spec:
  podSelector:
    matchLabels:
      app: nginx-web
  policyTypes:
    - Ingress
  ingress: []
```

Important:

- `podSelector` selects the destination Pods labelled `app=nginx-web`.
- `policyTypes: Ingress` tells Kubernetes to isolate those Pods for incoming traffic.
- `ingress: []` defines no permitted ingress rules.

We copied the manifest to the control plane and validated it:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=nginx-deny-ingress.yaml dest=/tmp/nginx-deny-ingress.yaml"

ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply --dry-run=server -f /tmp/nginx-deny-ingress.yaml"
```

Apply:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/nginx-deny-ingress.yaml"
```

Test connectivity again:

```bash
kubectl exec -n web-lab netpol-client -- \
  curl -v --max-time 5 http://nginx-service
```

**Verified result:** The connection timed out.

The client could no longer reach the selected NGINX Pods.

The NetworkPolicy did not stop the Pods or the Service. It restricted incoming network traffic to the selected Pods.

Other Pods not selected by this policy, such as the `nginx-nfs` Pods, were not affected by this particular policy.

## 19.6 Stage 2 — Allow a specific Pod in the same namespace

Next, we modified the policy to allow only `netpol-client` to access `nginx-web` on TCP port 80.

Updated manifest:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nginx-deny-ingress
  namespace: web-lab
spec:
  podSelector:
    matchLabels:
      app: nginx-web
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              run: netpol-client
      ports:
        - protocol: TCP
          port: 80
```

The important part is:

```yaml
from:
  - podSelector:
      matchLabels:
        run: netpol-client
```

Because the policy has no `namespaceSelector`, this source Pod selector is restricted to the same namespace as the NetworkPolicy: `web-lab`.

We copied, validated and applied the updated manifest using Ansible.

Verification:

```bash
kubectl describe networkpolicy nginx-deny-ingress -n web-lab
```

The policy showed:

```text
PodSelector:     app=nginx-web
Allowing ingress traffic:
  To Port: 80/TCP
  From:
    PodSelector: run=netpol-client
Policy Types: Ingress
```

We tested connectivity again:

```bash
kubectl exec -n web-lab netpol-client -- \
  curl -v --max-time 5 http://nginx-service
```

**Verified result:** The connection succeeded.

The client received the custom NGINX response:

```text
Hello from Kubernetes!
Served by: nginx-web-...
```

This demonstrated that NetworkPolicies can distinguish between Pods in the same namespace using labels.

Other Pods in `web-lab` that did not have the matching label were not permitted by this policy.

## 19.7 Stage 3 — Test cross-namespace communication

We then created a second namespace:

```bash
kubectl create namespace frontend
```

Verify:

```bash
kubectl get namespaces
```

Next, we created a client Pod in that namespace:

```bash
kubectl run frontend-client \
  -n frontend \
  --image=curlimages/curl:latest \
  --restart=Never \
  --command -- sleep 3600
```

Verify:

```bash
kubectl get pods -n frontend --show-labels
```

The Pod had the label:

```text
run=frontend-client
```

We tested access to the NGINX Service using its fully qualified Kubernetes DNS name:

```bash
kubectl exec -n frontend frontend-client -- \
  curl -v --max-time 5 \
  http://nginx-service.web-lab.svc.cluster.local
```

**Verified result:** DNS resolution succeeded, but the TCP connection timed out.

The output showed:

```text
Host nginx-service.web-lab.svc.cluster.local:80 was resolved.
IPv4: 10.99.62.120
Trying 10.99.62.120:80...
Connection timed out
```

This was important because it demonstrated two separate things:

1. Kubernetes DNS was working. The frontend Pod could resolve the Service name.
2. The NetworkPolicy was blocking the connection to the destination Pod.

The original `podSelector` allowed only a matching Pod in `web-lab`. It did not automatically allow matching Pods from other namespaces.

## 19.8 Stage 4 — Allow a specific Pod from another namespace

We now extended the existing policy to permit both:

- `netpol-client` in `web-lab`.
- `frontend-client` in `frontend`.

Final manifest: `manifests/nginx-deny-ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nginx-deny-ingress
  namespace: web-lab
spec:
  podSelector:
    matchLabels:
      app: nginx-web
  policyTypes:
    - Ingress
  ingress:
    - from:
        # Allow the selected client in web-lab
        - podSelector:
            matchLabels:
              run: netpol-client

        # Allow the selected client in frontend
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: frontend
          podSelector:
            matchLabels:
              run: frontend-client

      ports:
        - protocol: TCP
          port: 80
```

The namespace label:

```yaml
kubernetes.io/metadata.name: frontend
```

is automatically assigned by Kubernetes and identifies the namespace by name.

### Understanding the two selectors

The following selectors are in the same `from` list entry:

```yaml
- namespaceSelector:
    matchLabels:
      kubernetes.io/metadata.name: frontend
  podSelector:
    matchLabels:
      run: frontend-client
```

They are combined using AND logic.

This means the source Pod must:

1. Belong to the `frontend` namespace.
2. Have the label `run=frontend-client`.

Both conditions must be true.

The two separate entries in the `from` list are combined using OR logic:

- Allow `netpol-client` in `web-lab`.
- OR allow `frontend-client` in `frontend`.

**Important:** If `namespaceSelector` and `podSelector` were placed in separate `from` entries, they would be OR conditions. That could unintentionally permit every Pod in the selected namespace.

### Validate and apply

From the Ansible controller, in the manifests directory:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=nginx-deny-ingress.yaml dest=/tmp/nginx-deny-ingress.yaml"
```

Server-side dry run:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply --dry-run=server -f /tmp/nginx-deny-ingress.yaml"
```

Verified result:

```text
networkpolicy.networking.k8s.io/nginx-deny-ingress configured (server dry run)
```

Apply:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/nginx-deny-ingress.yaml"
```

Inspect:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl describe networkpolicy nginx-deny-ingress -n web-lab"
```

The policy was configured with both permitted source selectors.

## 19.9 Verify permitted cross-namespace access

We tested again from `frontend-client`:

```bash
kubectl exec -n frontend frontend-client -- \
  curl -v --max-time 5 \
  http://nginx-service.web-lab.svc.cluster.local
```

**Verified result:** The connection succeeded.

Actual response:

```text
Hello from Kubernetes!
Served by: nginx-web-84d9c97765-5ftv8

Host nginx-service.web-lab.svc.cluster.local:80 was resolved.
IPv4: 10.99.62.120
Established connection to nginx-service.web-lab.svc.cluster.local
(10.99.62.120 port 80)
```

This confirmed that a Pod in `frontend` could reach the NGINX Service in `web-lab` after being explicitly allowed by the NetworkPolicy.

## 19.10 Verify that other Pods in the allowed namespace remain blocked

We wanted to prove that allowing one Pod from `frontend` did not automatically allow every Pod in that namespace.

We created another client:

```bash
kubectl run other-client \
  -n frontend \
  --image=curlimages/curl:latest \
  --restart=Never \
  --command -- sleep 3600
```

Its label was:

```text
run=other-client
```

We tested connectivity:

```bash
kubectl exec -n frontend other-client -- \
  curl -v --max-time 5 \
  http://nginx-service.web-lab.svc.cluster.local
```

**Verified result:** The connection did not succeed.

The Pod belonged to the allowed namespace, but its label did not match the policy's required `run=frontend-client`.

This proved that the combination of `namespaceSelector` and `podSelector` provides more precise access control than a namespace selector alone.

## 19.11 Final verification summary

| Source Pod | Namespace | Source label | Result |
|---|---|---|---|
| `netpol-client` | `web-lab` | `run=netpol-client` | Allowed |
| `frontend-client` | `frontend` | `run=frontend-client` | Allowed |
| `other-client` | `frontend` | `run=other-client` | Denied |

Destination:

- Namespace: `web-lab`
- Application: `nginx-web`
- Destination port: TCP/80
- Service: `nginx-service`

## 19.12 Important Kubernetes concepts learned

### NetworkPolicies select destination Pods

The top-level `podSelector` identifies which Pods the policy protects.

It does not identify the source clients.

### Ingress and egress are different

- Ingress controls incoming traffic to selected Pods.
- Egress controls outgoing traffic from selected Pods.

This lab focused on ingress.

### A policy is namespace-scoped

A NetworkPolicy created in `web-lab` controls selected Pods in `web-lab`.

A source Pod in another namespace needs to be explicitly included using a namespace selector when required.

### Selectors use labels

Kubernetes labels let us group and select resources without depending on Pod names or IP addresses.

### Selector logic matters

- Separate `from` entries represent OR alternatives.
- `namespaceSelector` and `podSelector` in the same entry represent AND conditions.

### DNS resolution and network access are separate

A Pod can successfully resolve a Kubernetes Service name and still be blocked from connecting to the destination.

Successful DNS resolution does not prove that the application port is reachable.

### NetworkPolicies do not stop Pods

They control network communication. They do not stop, delete or restart the Pods they select.

## Key lesson

NetworkPolicies give us fine-grained control over communication between workloads.

Namespaces provide logical separation, labels identify workloads, and NetworkPolicies determine which selected workloads can communicate.

This lab demonstrated how to move from unrestricted Pod communication to controlled access within a namespace and then across namespace boundaries, using Calico to enforce the policies.






# 20. Kubernetes Secrets and RBAC — Managing Sensitive Application Configuration

## 20.1 Learning objectives

The objective of this lesson was to understand how Kubernetes manages sensitive application configuration and controls access to Secrets.

We explored:

- What Kubernetes Secrets are and why applications use them.
- Creating and inspecting Secrets.
- Understanding Base64 encoding.
- Injecting Secret values into container environment variables.
- Mounting Secrets as files inside containers.
- Understanding the difference between environment variables and mounted Secret volumes.
- Understanding ServiceAccounts and workload identities.
- Creating namespace-scoped Roles and RoleBindings.
- Authenticating workloads to the Kubernetes API.
- Controlling Secret access using RBAC.
- Applying the principle of least privilege.

All experiments were performed in the `web-lab` namespace.

## 20.2 Inspect existing ConfigMaps and Secrets

Before creating anything, inspect the existing configuration resources.

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get configmaps,secrets -n web-lab"
```

Initially, the namespace contained ConfigMaps but no application Secrets.

Verified Secret inspection:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get secrets -n web-lab"
```

Result:

```text
No resources found in web-lab namespace.
```

This established the starting point for the Secret experiments.

## 20.3 Create a Kubernetes Secret

We created an application database credential Secret named `app-db-credentials`.

The Secret contained two keys:

- `username`
- `password`

We used the imperative `kubectl create secret generic` command.

```bash
kubectl create secret generic app-db-credentials \
  --from-literal=username=appuser \
  --from-literal=password='<LAB_PASSWORD>' \
  -n web-lab
```

The password above is a placeholder. The original lab password should not be committed to Git.

Verify:

```bash
kubectl get secrets -n web-lab
```

Inspect the Secret:

```bash
kubectl describe secret app-db-credentials -n web-lab
```

Verified details:

```text
Name:         app-db-credentials
Namespace:    web-lab
Type:         Opaque
Data
====
password:  11 bytes
username:  7 bytes
```

The Secret was created successfully.

### Understanding Secret types

Kubernetes supports different Secret types.

`Opaque` is the default type for arbitrary user-defined key/value data.

Other Secret types include:

- `kubernetes.io/tls` — TLS certificates and private keys.
- `kubernetes.io/dockerconfigjson` — Docker registry credentials.
- `kubernetes.io/service-account-token` — ServiceAccount token Secrets (legacy mechanism).

## 20.4 Inspect Secret data and understand Base64 encoding

Inspect the Secret in YAML format:

```bash
kubectl get secret app-db-credentials -n web-lab -o yaml
```

The data appeared encoded:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-db-credentials
  namespace: web-lab
type: Opaque
data:
  username: <BASE64_ENCODED_USERNAME>
  password: <BASE64_ENCODED_PASSWORD>
```

Kubernetes represents Secret data using Base64 encoding.

For example:

```bash
echo -n 'appuser' | base64
```

Result:

```text
YXBwdXNlcg==
```

Decode:

```bash
echo 'YXBwdXNlcg==' | base64 --decode
```

Result:

```text
appuser
```

**Important security lesson:**

Base64 is encoding, not encryption.

Anyone who can retrieve a Secret can decode its contents.

Kubernetes Secrets should be protected through RBAC, appropriate cluster security controls and encryption at rest.

## 20.5 Consume Secrets through environment variables

The next experiment demonstrated how a container can consume Secret values through environment variables.

Create:

`manifests/secret-test-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-test-pod
  namespace: web-lab
spec:
  containers:
    - name: secret-test-container
      image: nginx:1.27
      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: app-db-credentials
              key: username
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-db-credentials
              key: password
```

Copy the manifest:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=secret-test-pod.yaml dest=/tmp/secret-test-pod.yaml"
```

Validate:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply --dry-run=server -f /tmp/secret-test-pod.yaml"
```

Verified dry-run result:

```text
pod/secret-test-pod created (server dry run)
```

Apply:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/secret-test-pod.yaml"
```

Verify:

```bash
kubectl get pod secret-test-pod -n web-lab
```

Inspect the environment variables inside the container:

```bash
kubectl exec secret-test-pod -n web-lab -- \
  sh -c 'echo DB_USERNAME=$DB_USERNAME; if [ -n "$DB_PASSWORD" ]; then echo "DB_PASSWORD is set"; else echo "DB_PASSWORD is missing"; fi'
```

Verified result:

```text
DB_USERNAME=appuser
DB_PASSWORD is set
```

We confirmed that Kubernetes injected the Secret values into the container environment.

### Important behaviour

Environment variables are populated when the container starts.

If the underlying Secret is updated, existing container environment variables do not automatically refresh.

The Pod must be recreated for the container to receive the updated environment variable values.

## 20.6 Consume Secrets through mounted volumes

Our next experiment demonstrated another way to provide Secret data to containers.

Instead of environment variables, Kubernetes can expose Secret keys as files inside a container.

Create:

`manifests/secret-volume-test-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-volume-test-pod
  namespace: web-lab
spec:
  containers:
    - name: secret-volume-test-container
      image: nginx:1.27
      volumeMounts:
        - name: db-credentials
          mountPath: /etc/db-credentials
          readOnly: true
  volumes:
    - name: db-credentials
      secret:
        secretName: app-db-credentials
```

Copy:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=secret-volume-test-pod.yaml dest=/tmp/secret-volume-test-pod.yaml"
```

Validate:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply --dry-run=server -f /tmp/secret-volume-test-pod.yaml"
```

Apply:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/secret-volume-test-pod.yaml"
```

Verify:

```bash
kubectl get pod secret-volume-test-pod -n web-lab
```

Inspect the mounted directory:

```bash
kubectl exec secret-volume-test-pod -n web-lab -- \
  ls -la /etc/db-credentials/
```

Verified output showed:

```text
..2026_12_22_03_38_59.4085419409
..data -> ..2026_12_22_03_38_59.4085419409
password -> ..data/password
username -> ..data/username
```

### Understanding the mounted Secret structure

Kubernetes uses an internal directory structure with symbolic links.

The `..data` symlink points to the currently active data directory.

The individual Secret files point through `..data`.

This arrangement allows Kubernetes to update the projected files when the Secret changes.

### Environment variables versus mounted volumes

| Behaviour | Environment variables | Secret volumes |
|---|---|---|
| Delivery mechanism | Container environment | Files |
| Initial availability | Container startup | Volume projection |
| Secret updates | Requires container restart | Eventually refreshed by kubelet |
| Application access | Environment variable | File read |
| Typical use | Application configuration | File-based credentials and certificates |

A Secret volume is read-only by default.

The application must also be designed to reload files if it needs to react to updated credentials.

## 20.7 Understanding Kubernetes ServiceAccounts

We moved from Secret consumption to controlling which workloads can retrieve Secrets through the Kubernetes API.

First, inspect ServiceAccounts:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get serviceaccounts -n web-lab"
```

Initially, the namespace had the default ServiceAccount.

We tested whether the default ServiceAccount could retrieve or list Secrets.

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m shell -a \
  "kubectl auth can-i get secrets --as=system:serviceaccount:web-lab:default -n web-lab; true"
```

Result:

```text
no
```

A ServiceAccount provides an identity to a workload.

It does not automatically grant permission to access Kubernetes resources.

Two Pods in the same namespace can have different API permissions because they can use different ServiceAccounts.

## 20.8 Create a dedicated ServiceAccount

Create:

`manifests/serviceaccount-secret-reader.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: secret-reader
  namespace: web-lab
```

Copy:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=serviceaccount-secret-reader.yaml dest=/tmp/serviceaccount-secret-reader.yaml"
```

Validate:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply --dry-run=server -f /tmp/serviceaccount-secret-reader.yaml"
```

Apply:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/serviceaccount-secret-reader.yaml"
```

Verify:

```bash
kubectl get serviceaccounts -n web-lab
```

The namespace now contained the `default` and `secret-reader` ServiceAccounts.

Creating the ServiceAccount alone does not grant additional permissions.

## 20.9 Create a Role defining Secret permissions

A Role defines what an identity is allowed to do within a namespace.

Create:

`manifests/role-secret-reader.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
  namespace: web-lab
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get"]
```

Understanding the configuration:

- `apiGroups: [""]` — Secrets belong to the core Kubernetes API group.
- `resources: ["secrets"]` — The protected resource type.
- `verbs: ["get"]` — Allows retrieval of individual Secret objects.

We deliberately did not grant `list` or `watch`.

Copy:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=role-secret-reader.yaml dest=/tmp/role-secret-reader.yaml"
```

Validate:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply --dry-run=server -f /tmp/role-secret-reader.yaml"
```

Apply:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/role-secret-reader.yaml"
```

The Role defines permissions but does not assign them to a ServiceAccount.

## 20.10 Create a RoleBinding

A RoleBinding connects an identity to a Role.

Create:

`manifests/rolebinding-secret-reader.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: secret-reader-binding
  namespace: web-lab
subjects:
  - kind: ServiceAccount
    name: secret-reader
    namespace: web-lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: secret-reader
```

Understanding the relationship:

- `subjects` identifies who receives the permission.
- `roleRef` identifies which Role provides the permission.
- The RoleBinding connects the two.

Copy:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=rolebinding-secret-reader.yaml dest=/tmp/rolebinding-secret-reader.yaml"
```

Validate:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply --dry-run=server -f /tmp/rolebinding-secret-reader.yaml"
```

Apply:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/rolebinding-secret-reader.yaml"
```

The ServiceAccount now receives the permissions defined by the Role.

## 20.11 Verify RBAC permissions

Test whether `secret-reader` can retrieve Secrets:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m shell -a \
  "kubectl auth can-i get secrets --as=system:serviceaccount:web-lab:secret-reader -n web-lab; true"
```

Verified result:

```text
yes
```

This confirmed that the RoleBinding successfully connected the ServiceAccount to the Role.

The permission is specific to `secret-reader`.

It does not automatically extend to every Pod in `web-lab`.

## 20.12 Create a Pod using the dedicated ServiceAccount

We now needed to demonstrate that a real workload could use the identity and its permissions.

Create:

`manifests/secret-reader-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-reader-pod
  namespace: web-lab
spec:
  serviceAccountName: secret-reader
  containers:
    - name: secret-reader-container
      image: curlimages/curl:latest
      command: ["sleep", "3600"]
```

The important configuration is:

```yaml
serviceAccountName: secret-reader
```

This assigns the dedicated ServiceAccount to the Pod.

Copy:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy -a \
  "src=secret-reader-pod.yaml dest=/tmp/secret-reader-pod.yaml"
```

Validate:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply --dry-run=server -f /tmp/secret-reader-pod.yaml"
```

Apply:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl apply -f /tmp/secret-reader-pod.yaml"
```

Verify:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get pod secret-reader-pod -n web-lab"
```

The Pod reached:

```text
STATUS: Running
```

Verify its assigned ServiceAccount:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl get pod secret-reader-pod -n web-lab -o jsonpath='{.spec.serviceAccountName}'"
```

Expected identity:

```text
secret-reader
```

## 20.13 Inspect automatically mounted ServiceAccount credentials

Kubernetes automatically projected the ServiceAccount credentials into the container.

Inspect the directory:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl exec secret-reader-pod -n web-lab -- ls -l /var/run/secrets/kubernetes.io/serviceaccount/"
```

The directory contains:

```text
ca.crt
namespace
token
```

Their purposes:

| File | Purpose |
|---|---|
| `token` | Authenticates the Pod to the Kubernetes API |
| `ca.crt` | Verifies the API server's TLS certificate |
| `namespace` | Identifies the Pod's namespace |

The token is a credential and should never be printed or committed to Git.

By default, Kubernetes uses a projected, short-lived ServiceAccount token that is automatically rotated.

### Understanding what happened

When we assigned the ServiceAccount to the Pod:

1. Kubernetes associated the Pod with `secret-reader`.
2. Kubernetes projected the ServiceAccount credentials into the container.
3. The container could use the token to authenticate to the Kubernetes API.
4. The API server could identify the requesting workload.

The token establishes identity. RBAC determines what that identity is allowed to do.

## 20.14 Retrieve a Secret directly from inside the Pod

This was the most important practical RBAC experiment.

Instead of using the administrator's kubeconfig, we used the Pod's own ServiceAccount token to communicate directly with the Kubernetes API.

Run:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl exec secret-reader-pod -n web-lab -- sh -c 'TOKEN=\$(cat /var/run/secrets/kubernetes.io/serviceaccount/token); CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt; NS=\$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace); curl --cacert \$CACERT -H \"Authorization: Bearer \$TOKEN\" https://kubernetes.default.svc/api/v1/namespaces/\$NS/secrets/app-db-credentials'"
```

The request succeeded.

The container:

1. Read its own ServiceAccount token.
2. Read its namespace.
3. Connected to `kubernetes.default.svc`.
4. Used HTTPS with the mounted CA certificate.
5. Presented its token as a Bearer credential.
6. Received the Secret object from the API server.

The API server authenticated the request as:

```text
system:serviceaccount:web-lab:secret-reader
```

The API server then checked RBAC and allowed the `get` operation.

The response included the Secret metadata and Base64-encoded data.

**Important:** This demonstrated that a workload can retrieve a Kubernetes Secret directly through the API when its ServiceAccount has the required RBAC permission.

It did not use administrator credentials.

## 20.15 Test the difference between get and list

Our Role only grants:

```yaml
verbs: ["get"]
```

We deliberately omitted `list`.

We tested whether the same Pod could enumerate all Secrets in the namespace.

Command:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl exec secret-reader-pod -n web-lab -- sh -c 'TOKEN=\$(cat /var/run/secrets/kubernetes.io/serviceaccount/token); CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt; curl -s -o /tmp/response -w \"HTTP_STATUS=%{http_code}\\n\" --cacert \$CACERT -H \"Authorization: Bearer \$TOKEN\" https://kubernetes.default.svc/api/v1/namespaces/web-lab/secrets; cat /tmp/response'"
```

Actual result:

```text
HTTP_STATUS=403
{
  "kind": "Status",
  "apiVersion": "v1",
  "metadata": {},
  "status": "Failure",
  "message": "secrets is forbidden: User \"system:serviceaccount:web-lab:secret-reader\" cannot list resource \"secrets\" in API group \"\" in the namespace \"web-lab\"",
  "reason": "Forbidden",
  "details": {
    "kind": "secrets"
  },
  "code": 403
}
```

This was exactly the expected result.

The API server recognised the identity but refused the operation because the Role did not grant `list`.

### Verified permissions

| Operation | Result |
|---|---|
| GET individual Secret | Allowed |
| LIST Secrets | Denied — HTTP 403 |
| Access through default ServiceAccount | Denied |

This demonstrated that Kubernetes checks each API operation against the permissions assigned to the requesting identity.

## 20.16 Understanding resource-level RBAC restrictions

Our current Role allows `secret-reader` to retrieve any individual Secret in `web-lab`, provided its name is known.

We discussed how `resourceNames` can narrow this permission.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
  namespace: web-lab
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["app-db-credentials"]
    verbs: ["get"]
```

The difference:

**Without `resourceNames`:**

```yaml
resources: ["secrets"]
verbs: ["get"]
```

The identity can retrieve any individual Secret in the namespace.

**With `resourceNames`:**

```yaml
resources: ["secrets"]
resourceNames: ["app-db-credentials"]
verbs: ["get"]
```

The identity can retrieve only the named Secret.

This is an additional layer of least-privilege access control.

**Status:** This restriction was discussed but has not yet been implemented or verified in the lab.

## 20.17 Important security lessons

### 1. Identity is different from permission

A ServiceAccount identifies a workload.

A Role defines permissions.

A RoleBinding connects the identity to those permissions.

### 2. Namespace membership does not automatically grant API access

Two Pods can exist in the same namespace but have different permissions because they use different ServiceAccounts.

### 3. Authentication is different from authorization

Authentication answers:

Who are you?

Authorization answers:

What are you allowed to do?

The ServiceAccount token establishes identity. RBAC determines the permitted operations.

### 4. GET is different from LIST

Permission to retrieve an individual Secret does not automatically permit enumerating all Secrets.

### 5. Secret consumption is different from Secret API access

A Pod can consume a Secret through an environment variable or mounted volume without having permission to retrieve Secrets through the Kubernetes API.

### 6. Base64 is not encryption

Secret values returned by the Kubernetes API are Base64 encoded. They can be decoded easily.

### 7. Workload identity is important

Applications that need Kubernetes API access should use dedicated ServiceAccounts with only the permissions they require.

### 8. Resource-level restrictions improve security

Using `resourceNames` can further narrow access to individual Kubernetes resources.

## 20.18 Connection to cloud IAM concepts

The RBAC concepts explored in this lesson are closely related to cloud IAM.

| Security concept | Kubernetes | AWS |
|---|---|---|
| Workload identity | ServiceAccount | IAM Role |
| Permission definition | Role | IAM Policy |
| Permission assignment | RoleBinding | IAM policy attachment and trust configuration |
| Resource restriction | `resourceNames` | Resource ARN |
| Allowed operations | Verbs | IAM Actions |
| Scope | Namespace | Account and resource policy scope |

For example, AWS Secrets Manager uses actions such as:

```text
secretsmanager:GetSecretValue
```

An IAM policy can restrict this action to a particular Secret ARN.

This is conceptually similar to restricting a Kubernetes Role to a named Secret.

The systems have different authorization models, but the underlying principles of identity, permissions, resource scope and least privilege are transferable.

## 20.19 Final outcome

This lesson took us from basic Secret creation to workload-level authentication and authorization.

We created an application Secret, consumed it through environment variables and mounted files, and explored the security implications of both approaches.

We then created a dedicated ServiceAccount, defined a namespace-scoped Role, connected them using a RoleBinding and deployed a Pod using that identity.

Finally, we authenticated directly to the Kubernetes API from inside the Pod.

The successful GET request and denied LIST request demonstrated that Kubernetes RBAC was enforcing the exact permissions we defined.

The most important lesson:

**Kubernetes permissions follow the identity making the API request, not simply the namespace in which a Pod runs.**

## 20.20 Next steps

- Implement and test `resourceNames` restrictions.
- Compare Kubernetes RBAC with AWS IAM policies.
- Explore Kubernetes Secret encryption at rest.
- Explore external secret management and integration with cloud secret managers.

This lesson established a foundation for understanding workload identity, Kubernetes security and cloud IAM.


---

# 21. Kubernetes Security Contexts — Controlling Container and Pod Privileges

## 21.1 Learning objectives

The objective of this lesson was to understand how Kubernetes Security Contexts control the security properties of Pods and containers.

We explored how Kubernetes uses Linux security mechanisms to control:

- The user and group identities under which containers run.
- Whether containers can run as root.
- Whether processes can escalate their privileges.
- Which Linux capabilities are available to container processes.
- Whether the container root filesystem is writable.
- How volume permissions are affected by `fsGroup` and supplementary groups.
- How seccomp restricts system calls.
- How Pods can share host namespaces.
- How `hostPath` volumes expose the underlying worker-node filesystem.

The main goal was to understand that container security is not controlled by one setting. It is achieved through several Linux security mechanisms working together.

## 21.2 Understanding container identity

Linux containers use the host Linux kernel while maintaining isolation through mechanisms such as namespaces, capabilities and filesystem permissions.

A process inside a container still has a Linux user ID (UID), group ID (GID), supplementary groups and associated privileges.

Kubernetes Security Contexts allow us to configure several of these properties.

An important distinction from this lesson was that running a process as root inside a container does not automatically mean that the process has unrestricted root access to the worker node.

However, additional privileges, host namespace sharing, host filesystem mounts and excessive Linux capabilities can significantly increase the security risk.

## 21.3 Controlling container identity: runAsUser, runAsGroup and runAsNonRoot

Kubernetes provides three important Security Context fields for controlling the identity under which a container process runs.

| Field | Purpose |
|---|---|
| `runAsUser` | Sets the Linux UID for the container process. |
| `runAsGroup` | Sets the primary Linux GID for the container process. |
| `runAsNonRoot` | Requires the container to run as a non-root user. |

### 21.3.1 Inspecting the default container identity

We first inspected the identity used by a container without explicitly configuring a Security Context.

We also examined the NGINX processes to distinguish between the identity returned by `id` and the identities of individual processes.

An important observation was that the default NGINX container runs with a root master process and non-root worker processes.

This demonstrated that a container can contain processes running under different Linux identities.

**Important distinction:** Running `id` through `kubectl exec` reports the identity of the process executing that command. It does not tell us the identity of every process inside the container.

### 21.3.2 Setting a non-root identity

We then configured a container to run with an explicit UID and GID.

Example Security Context:

```yaml
securityContext:
  runAsUser: 1000
  runAsGroup: 2000
```

The container process was configured to use:

- UID `1000`
- Primary GID `2000`

We verified the identity from inside the container using:

```bash
id
```

The important lesson was that container processes use normal Linux UID and GID identities. These numeric identities are what the Linux kernel uses for permission checks.

A username displayed by a command is simply a name associated with a numeric UID in the container's user database.

### 21.3.3 Enforcing non-root execution

We then introduced:

```yaml
securityContext:
  runAsNonRoot: true
```

This tells Kubernetes that the container must not run as UID 0.

We tested this requirement against a container configured to run as root.

The Pod object was accepted by the Kubernetes API and scheduled, but the container failed to start because its configured identity violated the non-root requirement.

This demonstrated an important distinction:

- Kubernetes can accept a Pod specification.
- The kubelet and container runtime still have to enforce the configured security requirements when starting the container.

`runAsNonRoot: true` does not automatically select a non-root UID. We must configure an appropriate non-root identity, either explicitly or through an image configuration that provides one.

**Lesson:** `runAsUser` selects the identity, while `runAsNonRoot` enforces the requirement that the identity must not be root.

## 21.4 Controlling privilege escalation

Linux processes can sometimes gain additional privileges when executing programs that have special permission bits or file capabilities.

Kubernetes provides the `allowPrivilegeEscalation` field to control whether a container process can gain more privileges than its parent process.

### 21.4.1 Disabling privilege escalation

We tested:

```yaml
securityContext:
  allowPrivilegeEscalation: false
```

This setting instructs the container runtime to enable Linux `no_new_privs` for the process.

With `no_new_privs` enabled, processes cannot gain new privileges through mechanisms such as setuid and setgid executables or file capabilities.

The important point is that this setting does not automatically:

- Change the process UID.
- Make the container run as non-root.
- Drop Linux capabilities.
- Make the container filesystem read-only.
- Prevent all access to host resources.

It specifically prevents privilege gains through supported execution mechanisms.

### 21.4.2 Understanding the difference between security settings

These settings address different security concerns:

| Setting | What it controls |
|---|---|
| `runAsNonRoot: true` | Prevents the container from running as UID 0. |
| `allowPrivilegeEscalation: false` | Prevents processes from gaining additional privileges through execution mechanisms. |
| `privileged: false` | Does not request privileged container mode. |
| `capabilities.drop: ["ALL"]` | Removes all Linux capabilities from the container process. |

These controls complement one another. One does not replace the others.

For example, a container could run as UID 0 while `allowPrivilegeEscalation` is false. It would still be running as root, even though it cannot gain additional privileges through the mechanisms restricted by `no_new_privs`.

**Lesson:** Disabling privilege escalation is an important security control, but it does not automatically make a container non-root or remove its existing privileges.

## 21.5 Linux capabilities

Traditionally, Linux divided privileges into two broad categories:

- Root (UID 0), which generally had extensive privileges.
- Non-root users, who had restricted privileges.

Linux capabilities provide a more granular permission model by dividing traditionally privileged operations into individual capabilities.

Instead of giving a process broad privileges, Linux can grant it specific capabilities.

Examples include:

| Capability | Purpose |
|---|---|
| `CAP_NET_ADMIN` | Allows network administration operations. |
| `CAP_NET_RAW` | Allows use of raw and packet sockets. |
| `CAP_SYS_ADMIN` | Grants a broad collection of system administration privileges. |
| `CAP_CHOWN` | Allows changing file ownership. |
| `CAP_DAC_OVERRIDE` | Allows bypassing certain discretionary file permission checks. |

### 21.5.1 Inspecting the default capabilities

We inspected the Linux capability information exposed through:

```bash
cat /proc/self/status
```

We focused on these fields:

```text
CapPrm
CapEff
CapBnd
```

Their meanings:

- `CapPrm`: Capabilities the process is permitted to use.
- `CapEff`: Capabilities currently effective for the process.
- `CapBnd`: The capability bounding set, which limits capabilities that can be acquired.

Our default NGINX container showed non-zero capability values.

This demonstrated that even when an application runs inside a container, Linux capabilities can still provide it with privileges beyond those of an ordinary unprivileged process.

### 21.5.2 Dropping all capabilities

We then tested:

```yaml
securityContext:
  capabilities:
    drop:
      - ALL
```

We inspected `/proc/self/status` again.

The observed result was that the capability sets we examined were zeroed.

This demonstrated that Kubernetes can remove the Linux capabilities available to a container process.

### 21.5.3 Why dropping capabilities matters

An application may not need Linux capabilities to perform its normal function.

For example, a simple web application serving HTTP traffic on an unprivileged port generally does not need broad system administration privileges.

Dropping unnecessary capabilities reduces the operations an attacker could potentially perform if the application were compromised.

A useful security configuration combines capability restrictions with other controls:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
```

The exact capabilities required depend on the application.

**Lesson:** Running a container as non-root is not the only way to reduce privileges. Linux capabilities provide another layer of control over what a process can do.

## 21.6 Read-only root filesystem

A container normally has a writable root filesystem unless it is configured otherwise.

This means that an application process may be able to create, modify or delete files inside its container filesystem, subject to Linux permissions.

Kubernetes provides `readOnlyRootFilesystem` to restrict this behaviour.

### 21.6.1 Making the container root filesystem read-only

We tested:

```yaml
securityContext:
  readOnlyRootFilesystem: true
```

This instructs the container runtime to mount the container's root filesystem as read-only.

As a result, an application cannot write to locations in the container root filesystem unless a separate writable volume is mounted at the relevant location.

This is useful because applications should ideally not need to modify their own container image filesystem at runtime.

### 21.6.2 Providing writable temporary storage

Some applications still require writable directories for temporary files, caches or runtime data.

We tested this by mounting an `emptyDir` volume at `/tmp`.

Example:

```yaml
spec:
  containers:
    - name: security-test
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      securityContext:
        readOnlyRootFilesystem: true
      volumeMounts:
        - name: temporary-storage
          mountPath: /tmp

  volumes:
    - name: temporary-storage
      emptyDir: {}
```

The container root filesystem remained read-only, but `/tmp` was writable because it was backed by a separate volume.

### 21.6.3 Understanding the distinction

There are two separate storage locations in this example:

| Location | Behaviour |
|---|---|
| Container root filesystem | Read-only |
| Mounted `/tmp` volume | Writable |

This is an important Kubernetes design pattern.

Instead of allowing an application to write anywhere in its container filesystem, we explicitly provide writable storage only where required.

The same principle applies to other mounted volumes, including PVCs and NFS volumes. Their write behaviour depends on the mount configuration and the underlying filesystem permissions.

**Lesson:** `readOnlyRootFilesystem: true` protects the container image filesystem. It does not automatically make every mounted volume read-only.

## 21.7 Pod-level vs container-level Security Contexts

Kubernetes supports Security Context configuration at two levels:

1. Pod-level Security Context (`spec.securityContext`).
2. Container-level Security Context (`spec.containers[].securityContext`).

The distinction matters because some settings apply to the entire Pod, while others are specific to individual containers.

### 21.7.1 Pod-level Security Context

Example:

```yaml
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 2000
    runAsNonRoot: true
    fsGroup: 3000
```

These settings establish security defaults for the Pod's containers, where the particular field supports Pod-level configuration.

For example, containers inherit the configured UID and primary GID unless they have corresponding container-level overrides.

### 21.7.2 Container-level Security Context

Example:

```yaml
spec:
  containers:
    - name: app
      image: busybox
      securityContext:
        runAsUser: 2001
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

These settings apply specifically to this container.

Container-level settings can override corresponding Pod-level settings.

### 21.7.3 Important distinction

Not every Security Context field can be configured at both levels.

| Pod-level | Container-level |
|---|---|
| `runAsUser` | `runAsUser` |
| `runAsGroup` | `runAsGroup` |
| `runAsNonRoot` | `runAsNonRoot` |
| `fsGroup` | Not available |
| `supplementalGroups` | Not available |
| `allowPrivilegeEscalation` | `allowPrivilegeEscalation` |
| Not available | `readOnlyRootFilesystem` |
| Not available | `capabilities` |
| Not available | `privileged` |
| Not available | `seccompProfile` can be configured at either level |

### 21.7.4 What we learned

We tested the relationship between Pod-level and container-level security configuration.

The key observation was that the Pod-level configuration provides defaults, while a container can override applicable fields.

This is particularly useful when a Pod contains multiple containers that need different security settings.

For example, an application container might require a different UID from a sidecar container, while both can inherit the same Pod-level supplementary group configuration.

**Lesson:** Pod-level Security Contexts establish shared defaults, while container-level Security Contexts allow individual containers to have more specific restrictions.

## 21.8 fsGroup and supplementaryGroups

Linux filesystem permissions are based on user ownership, group ownership and permission bits.

Kubernetes provides `fsGroup` and `supplementalGroups` to help control group-based access to mounted storage and processes.

### 21.8.1 Understanding fsGroup

We tested the following Pod-level Security Context:

```yaml id="m7g8c2"
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 2000
    fsGroup: 3000
```

The configured identities were:

| Setting | Value |
|---|---:|
| UID | 1000 |
| Primary GID | 2000 |
| fsGroup | 3000 |

`fsGroup` adds the configured group as a supplementary group for the container processes.

It also allows Kubernetes to apply group ownership and permission changes to supported mounted volumes, depending on the volume type and driver behaviour.

### 21.8.2 Observing directory ownership

We inspected the mounted directory using:

```bash id="f4r3kq"
ls -ld /data
```

Our observed output was:

```text id="q7e1nc"
drwxrwsrwx 2 root 3000 ...
```

This showed:

- Owner: `root`
- Group: `3000`
- Permissions: `rwxrwsrwx`
- The `s` in the group permission position indicates the setgid bit.

The setgid bit on a directory causes newly created files and subdirectories to inherit the directory's group ownership.

We then created a file from inside the container and inspected its ownership.

The observed file was owned by UID `1000` and GID `3000`.

This demonstrated how `fsGroup` can help workloads share access to files through group ownership.

### 21.8.3 Understanding supplementalGroups

We also tested:

```yaml id="j2p4xv"
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 2000
    supplementalGroups:
      - 4000
      - 5000
```

We inspected the container identity using:

```bash id="e4n6yc"
id
```

The resulting identity included:

- UID `1000`
- Primary GID `2000`
- Supplementary groups `4000` and `5000`

` supplementalGroups` adds additional Linux group memberships to the process.

Unlike `fsGroup`, it does not have the same volume ownership-management role.

### 21.8.4 fsGroup vs supplementalGroups

| Feature | fsGroup | supplementalGroups |
|---|---|---|
| Adds a supplementary group | Yes | Yes |
| Can affect supported volume ownership and permissions | Yes | No |
| Configured at Pod level | Yes | Yes |
| Useful for group-based storage access | Yes | Yes, when existing ownership and permissions match |

An important point from this experiment is that group membership alone does not guarantee write access.

The filesystem's actual ownership and permission bits still determine whether a process can read, write or execute files.

Storage backends such as NFS can also impose additional restrictions through server-side ownership, export options and permission settings.

**Lesson:** `fsGroup` and `supplementalGroups` influence Linux group membership, but successful filesystem access still depends on the underlying storage permissions.

## 21.9 Seccomp — System call filtering

Seccomp (Secure Computing Mode) is a Linux kernel security mechanism that restricts the system calls a process can make.

Applications interact with the Linux kernel through system calls.

Examples include operations involving:

- File access.
- Process creation.
- Memory management.
- Networking.
- System administration.

A compromised application could potentially abuse available system calls to perform unwanted operations.

Seccomp allows us to restrict the system calls available to a process.

### 21.9.1 Inspecting the default seccomp status

We inspected the process security information using:

```bash
cat /proc/self/status
```

We focused on:

```text
Seccomp:
Seccomp_filters:
```

Our baseline container showed:

```text
Seccomp: 0
```

This indicated that the inspected process was not operating under seccomp filtering.

### 21.9.2 Applying RuntimeDefault

We then configured a Pod to use the runtime's default seccomp profile:

```yaml
securityContext:
  seccompProfile:
    type: RuntimeDefault
```

We inspected `/proc/self/status` again.

The observed result was:

```text
Seccomp: 2
Seccomp_filters: 1
```

This demonstrated that seccomp filtering was active.

The values mean:

| Field | Value | Meaning |
|---|---:|---|
| `Seccomp` | 0 | Seccomp disabled |
| `Seccomp` | 2 | Seccomp filtering mode |
| `Seccomp_filters` | 1 | One seccomp filter is attached |

### 21.9.3 Understanding RuntimeDefault

`RuntimeDefault` instructs the container runtime to apply its default seccomp profile.

The profile restricts selected system calls according to the runtime's security policy.

It is important to understand that the exact profile is runtime-dependent. Different container runtimes or versions may apply different default restrictions.

In our homelab, the container runtime is containerd.

### 21.9.4 Seccomp and other security controls

Seccomp works alongside other Linux security mechanisms.

| Security mechanism | Main responsibility |
|---|---|
| UID/GID | Controls process identity |
| Linux capabilities | Controls privileged operations |
| Seccomp | Filters system calls |
| Linux namespaces | Isolates system resources |
| Filesystem permissions | Controls file access |

**Lesson:** Seccomp reduces the system calls available to a container process. It is another layer of defence, not a replacement for non-root execution, capability restrictions or filesystem permissions.

## 21.10 Host namespaces — Sharing worker-node resources

Kubernetes normally isolates Pods from the underlying worker node using Linux namespaces.

Namespaces provide isolation for resources such as:

- Process IDs (PID).
- Network interfaces and routing.
- Inter-process communication (IPC).

Kubernetes allows a Pod to share selected host namespaces through specific Pod specification fields.

We explored three settings:

- `hostPID`
- `hostNetwork`
- `hostIPC`

### 21.10.1 hostPID — Sharing the host process namespace

Normally, a container has its own PID namespace.

We first inspected a normal Pod and compared its process view with the worker node.

Inside the normal container, we observed that its main process appeared as PID 1.

The worker node, however, had many other processes running.

We also inspected process namespace information through:

```bash
cat /proc/self/status
```

We focused on the `NSpid` field.

A process in a nested PID namespace can have different PID values at different namespace levels.

We then deployed another Pod with:

```yaml
spec:
  hostPID: true
```

The Pod was pinned to worker2 using a node selector.

With `hostPID: true`, the container shared the worker node's PID namespace.

We could now see worker-node processes from inside the Pod.

The `NSpid` observation also changed: the process had a single PID value corresponding to its host PID rather than separate nested namespace values.

Importantly, the Pod still ran with:

- UID `1000`.
- Dropped Linux capabilities.
- `RuntimeDefault` seccomp profile.

This demonstrated that sharing the host PID namespace does not automatically make a container root or grant it every Linux capability.

However, it exposes information about host processes and can increase the risk of process inspection or interaction, depending on the permissions available.

**Lesson:** `hostPID: true` removes PID namespace isolation between the Pod and its worker node. It does not automatically remove every other security boundary.

### 21.10.2 hostNetwork — Sharing the host network namespace

Normally, every Kubernetes Pod receives its own network namespace.

This provides an isolated network environment with its own:

- Network interfaces.
- IP address.
- Routing table.
- Network configuration.
- Network port space.

We first inspected a normal Pod.

Inside the Pod, we ran:

```bash
hostname -i
cat /proc/net/dev
```

The Pod had its own Kubernetes Pod IP:

```text
10.244.36.244
```

Its network interface listing showed only:

```text
lo
eth0
```

We then compared this with the worker node's interfaces.

Worker1 (`192.168.8.218`) had interfaces including:

```text
lo
eth0
vxlan.calico
```

This demonstrated that the normal Pod was operating in its own network namespace rather than directly sharing the worker's network namespace.

#### Testing hostNetwork

We then deployed a Pod with:

```yaml
spec:
  hostNetwork: true
```

The Pod was scheduled on worker2.

Inside the Pod, we inspected its IP address and network interfaces.

The Pod reported:

```text
192.168.8.134
```

This was worker2's own IP address.

Its network interface listing also exposed the worker's network interfaces, including:

```text
lo
eth0
vxlan.calico
```

This demonstrated that the Pod was sharing the worker's network namespace.

#### Testing connectivity to Proxmox

We then tested whether the Pod could reach the Proxmox management interface.

The command was:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m command -a \
  "kubectl exec security-test-hostnetwork -n web-lab -- curl -k -I --connect-timeout 5 https://192.168.8.102:8006"
```

The response included:

```text
HTTP/1.1 501 method 'HEAD' not available
Server: pve-api-daemon/3.0
```

The HTTP 501 response was important.

It did not indicate a network connectivity failure. The request successfully reached the Proxmox API service, but the service did not support the HTTP HEAD method used by `curl -I`.

This demonstrated that the Pod could reach the Proxmox management interface through the worker's network namespace.

#### Security implications

With `hostNetwork: true`, a Pod shares the worker's network namespace.

This means:

- It uses the host's network interfaces.
- It uses the host's routing configuration.
- It shares the host's network port space.
- It can potentially reach services accessible from the worker node.

Port conflicts are also possible because the Pod and host use the same network namespace.

However, sharing the network namespace does not automatically grant root privileges or unrestricted access to every network destination. Routing, firewalls and other security controls still apply.

**Lesson:** `hostNetwork: true` removes network namespace isolation. A Pod can operate directly within the worker node's network environment, so this setting should only be used when there is a clear operational requirement.

### 21.10.3 hostIPC — Sharing the host IPC namespace

IPC stands for Inter-Process Communication.

Linux provides mechanisms that allow processes to communicate and exchange data.

Examples include:

- System V shared memory.
- System V message queues.
- System V semaphores.
- POSIX message queues.

Linux IPC namespaces isolate these IPC resources between different namespace environments.

#### Inspecting the default IPC namespace

We first inspected the IPC namespace identifier of a normal Pod:

```bash id="g6n4ab"
readlink /proc/self/ns/ipc
```

The observed identifier was:

```text id="b3v6wq"
ipc:[4026533335]
```

We then inspected the worker2 IPC namespace:

```bash id="f4n8qk"
readlink /proc/self/ns/ipc
```

The worker reported:

```text id="z5k8vt"
ipc:[4026531839]
```

The different identifiers demonstrated that the normal Pod had its own IPC namespace.

#### Deploying a Pod with hostIPC

We then created a Pod with:

```yaml id="p5k2vn"
spec:
  hostIPC: true
```

The Pod was pinned to worker2 using a node selector.

We inspected its IPC namespace identifier again.

The Pod reported:

```text id="r8v3qm"
ipc:[4026531839]
```

This matched the worker2 IPC namespace identifier.

The experiment confirmed that the Pod was sharing the worker node's IPC namespace.

#### Security implications

With `hostIPC: true`, processes inside the Pod can potentially interact with IPC resources belonging to processes on the worker node.

However, sharing the IPC namespace does not automatically:

- Make the container run as root.
- Grant additional Linux capabilities.
- Disable filesystem permissions.
- Mount the host's `/dev/shm` automatically.

Access to individual IPC resources is still subject to the applicable Linux permissions and security restrictions.

**Lesson:** `hostIPC: true` removes IPC namespace isolation between the Pod and its worker node. Like `hostPID` and `hostNetwork`, it should only be enabled when there is a justified operational requirement.

## 21.11 hostPath — Accessing the worker-node filesystem

A `hostPath` volume mounts a file or directory from the worker node's filesystem into a container.

Unlike `emptyDir`, which Kubernetes creates and manages for a Pod, `hostPath` exposes an existing path from the underlying node.

This can be useful for certain infrastructure workloads, but it introduces additional security risks because a Pod can access files that belong to the worker node.

### 21.11.1 Mounting a host file read-only

We first created a Pod named:

```text
security-test-hostpath
```

The Pod was pinned to worker2.

Its container used the following security configuration:

```yaml
securityContext:
  runAsUser: 1000
  runAsGroup: 2000
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
  seccompProfile:
    type: RuntimeDefault
```

We mounted the worker's `/etc/hostname` file into the container.

The relevant volume configuration was:

```yaml
volumeMounts:
  - name: host-hostname
    mountPath: /host/hostname
    readOnly: true

volumes:
  - name: host-hostname
    hostPath:
      path: /etc/hostname
      type: File
```

We inspected the mounted file:

```bash
kubectl exec security-test-hostpath -n web-lab -- cat /host/hostname
```

Observed output:

```text
k8s-worker-02
```

This confirmed that the container was reading the actual hostname file from worker2.

We also checked the container identity:

```bash
kubectl exec security-test-hostpath -n web-lab -- id
```

The container was running as:

```text
uid=1000 gid=2000 groups=2000
```

#### Verifying the read-only mount

We inspected the mount table:

```bash
kubectl exec security-test-hostpath -n web-lab -- \
  grep '/host/hostname' /proc/mounts
```

Observed output:

```text
/dev/sda1 /host/hostname ext4 ro,relatime,discard,errors=remount-ro,commit=30 0 0
```

The important part was:

```text
ro
```

This indicated that the mount was read-only.

We also attempted to write to the mounted file and confirmed that the operation was denied.

**Observation:** The container could read a real file from the worker node while the read-only mount prevented modifications through that mount.

### 21.11.2 Mounting a writable host directory

We then tested a writable `hostPath` directory.

First, we created a directory directly on worker2:

```bash
ansible k8s-worker-02 -i ~/ansible-lab/inventory.ini \
  -b -m shell -a \
  "mkdir -p /tmp/k8s-hostpath-lab && chmod 0777 /tmp/k8s-hostpath-lab && ls -ld /tmp/k8s-hostpath-lab"
```

The directory was initially created with permissions allowing the non-root container process to write to it.

We then deployed a Pod named:

```text
security-test-hostpath-writable
```

It was also pinned to worker2.

The container used the same non-root security restrictions:

```yaml
securityContext:
  runAsUser: 1000
  runAsGroup: 2000
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
  seccompProfile:
    type: RuntimeDefault
```

The host directory was mounted at `/host-data`:

```yaml
volumeMounts:
  - name: host-data
    mountPath: /host-data

volumes:
  - name: host-data
    hostPath:
      path: /tmp/k8s-hostpath-lab
      type: Directory
```

Inside the container, we created a file:

```bash
kubectl exec security-test-hostpath-writable -n web-lab -- \
  sh -c 'echo "Created from inside Kubernetes Pod" > /host-data/test.txt'
```

We then inspected the same directory directly on worker2.

The file was present, confirming that a write performed inside the container had modified the worker node's filesystem.

This demonstrated that a `hostPath` mount is not an isolated copy of the directory. It exposes the underlying host path.

### 21.11.3 Testing Linux filesystem permissions

Next, we changed the host directory permissions from `0777` to `0755`.

We ran:

```bash
ansible k8s-worker-02 -i ~/ansible-lab/inventory.ini \
  -b -m shell -a \
  "chmod 0755 /tmp/k8s-hostpath-lab && ls -ld /tmp/k8s-hostpath-lab"
```

The directory was owned by root and no longer allowed other users to write to it.

We then attempted another write from the container:

```bash
kubectl exec security-test-hostpath-writable -n web-lab -- \
  sh -c 'echo "This should fail" > /host-data/restricted.txt'
```

The operation was denied with:

```text
Permission denied
```

This was an important result.

The container was still running with:

- UID `1000`.
- Primary GID `2000`.
- No Linux capabilities.
- Privilege escalation disabled.
- RuntimeDefault seccomp.

However, the host directory was owned by root and had permissions `0755`.

The process could not write because its numeric UID and GID did not satisfy the directory's write permissions.

### 21.11.4 Inspecting the files on worker2

We finally inspected the directory on the worker node.

The observed output was:

```text
total 12K
drwxr-xr-x  2 root   root 4.0K Dec 25 01:10 .
drwxrwxrwt 14 root   root 4.0K Dec 25 01:15 ..
-rw-r--r--  1 devops 2000   35 Dec 25 01:10 test.txt
```

This confirmed:

- The directory was owned by `root:root`.
- Its permissions were `0755`.
- `test.txt` still existed.
- The file was owned by UID `1000` and GID `2000`.
- `restricted.txt` was not created.

The host displayed the username `devops` for UID `1000`, because that UID mapped to the `devops` account in the worker's user database.

The important point is that Linux permission checks use numeric UID and GID values, not the usernames displayed by `ls`.

### 21.11.5 Security implications of hostPath

`hostPath` is powerful because it exposes the worker node's actual filesystem to a Pod.

Depending on the path and mount permissions, a workload could:

- Read host configuration files.
- Access application or infrastructure data.
- Modify files on the worker node.
- Interfere with node-level services.
- Potentially compromise the worker if sensitive paths are exposed with excessive permissions.

A read-only mount reduces the ability to modify files through that mount, but it does not eliminate the risks of exposing sensitive host information.

Mounting the host root filesystem (`/`) would be particularly dangerous and was deliberately not tested.

Kubernetes generally recommends avoiding `hostPath` unless there is a clear operational requirement.

**Lesson:** A container running as non-root with all capabilities dropped can still access host files through a `hostPath` volume when the mounted path and Linux filesystem permissions allow it. Container security controls and host filesystem permissions must be considered together.

## 21.12 Security lessons and key takeaways

This lesson demonstrated that Kubernetes container security relies on several Linux security mechanisms working together.

The major lessons were:

1. **Identity matters:** `runAsUser` and `runAsGroup` determine the Linux identity of container processes.
2. **Non-root execution matters:** `runAsNonRoot` prevents a container from starting with UID 0.
3. **Privilege escalation is separate:** `allowPrivilegeEscalation: false` enables Linux `no_new_privs`; it does not automatically remove existing privileges.
4. **Capabilities matter:** Dropping unnecessary Linux capabilities reduces the privileged operations available to a process.
5. **Filesystem protection matters:** `readOnlyRootFilesystem` prevents writes to the container root filesystem while separately mounted volumes can remain writable.
6. **Group ownership matters:** `fsGroup` and `supplementalGroups` influence group-based access, but actual filesystem permissions still determine access.
7. **System calls matter:** Seccomp can restrict the system calls available to a container process.
8. **Namespace isolation matters:** `hostPID`, `hostNetwork` and `hostIPC` expose selected worker-node resources by sharing host namespaces.
9. **Host filesystem exposure matters:** `hostPath` can expose real worker-node files and directories to containers.
10. **Security is layered:** No single Security Context setting provides complete container isolation.

The experiments also reinforced that Kubernetes does not replace Linux security. Kubernetes configures and orchestrates many of the underlying Linux security mechanisms.

## 21.13 Final outcome

This lesson took us from basic container identity controls to understanding how Kubernetes security interacts with the underlying Linux kernel.

We configured container users and groups, enforced non-root execution, disabled privilege escalation, dropped Linux capabilities and enabled a read-only root filesystem.

We then explored Pod-level and container-level Security Contexts, tested `fsGroup` and `supplementalGroups`, and inspected seccomp filtering.

Finally, we examined the isolation boundaries between Pods and their worker nodes through `hostPID`, `hostNetwork` and `hostIPC`.

Our final experiments with `hostPath` demonstrated that a container can access the actual worker-node filesystem when a host path is mounted into it. We also proved that Linux numeric UID/GID ownership and filesystem permission bits continue to control access across the container boundary.

The most important lesson:

**Kubernetes container security is built on Linux security mechanisms. Running a container does not remove the need to understand Linux identities, capabilities, namespaces, system calls and filesystem permissions.**

## 21.14 Next steps

- Explore Pod Security Standards and Pod Security Admission.
- Understand how Kubernetes enforces security policies at namespace level.
- Explore how security policies prevent workloads from requesting dangerous privileges.
- Connect workload security with Kubernetes RBAC and NetworkPolicies.
- Later, explore how Kubernetes security events and logs can feed into monitoring and SIEM systems.

This lesson established a foundation for understanding workload isolation, least privilege and Kubernetes security enforcement.


# 22. Pod Security Standards and Pod Security Admission

## 22.1 Introduction

In Lesson 21, we explored Kubernetes Security Contexts and how they control the security configuration of individual Pods and containers.

However, Security Contexts alone do not guarantee that users will configure workloads securely.

A user with permission to create Pods could still submit a manifest requesting dangerous privileges, such as:

- Privileged containers.
- Host namespace access.
- HostPath volume mounts.
- Running containers as root.
- Unrestricted Linux capabilities.

Kubernetes provides Pod Security Standards (PSS) and Pod Security Admission (PSA) to establish and enforce security requirements at namespace level.

The objective of this lesson is to understand how Kubernetes evaluates Pod security configurations and prevents workloads from violating defined security policies.

## 22.2 Pod Security Standards

Pod Security Standards define three security policy levels.

### Privileged

The Privileged policy is the least restrictive.

It allows almost all Pod configurations, including configurations that would be prohibited by Baseline or Restricted.

It is intended for trusted system workloads that require extensive privileges.

### Baseline

The Baseline policy provides a reasonable level of security by preventing known privilege-escalation risks.

It restricts configurations such as:

- Privileged containers.
- Host namespace sharing.
- Dangerous hostPath configurations.
- Unrestricted Linux capabilities.

Baseline still permits some configurations that Restricted prohibits, including running containers as root.

### Restricted

Restricted is the most restrictive standard.

It applies stronger security requirements, including:

- Containers must run as non-root.
- Privilege escalation must be disabled.
- Linux capabilities must be dropped.
- Seccomp must use RuntimeDefault or Localhost.
- Host namespace access and other risky configurations are prohibited.

Restricted is intended for workloads that should operate with least privilege.

## 22.3 Pod Security Admission

Pod Security Admission is a built-in Kubernetes admission controller that evaluates Pods against Pod Security Standards.

It uses namespace labels to determine which security policy applies.

PSA operates in three modes:

| Mode | Behaviour |
|---|---|
| enforce | Rejects Pods that violate the selected policy. |
| audit | Adds policy violation information to API audit events. |
| warn | Allows the Pod but returns warnings to the user. |

The three modes can use different policy levels in the same namespace.

For example:

- enforce=baseline
- warn=restricted
- audit=restricted

This allows administrators to enforce a minimum security level while identifying workloads that need additional hardening.

Audit information is added to API audit events. Whether those events are retained and accessible depends on the API server's audit logging configuration.

## 22.4 Inspecting namespace Pod Security labels

We first inspected the existing namespace labels:

```bash
kubectl get namespaces --show-labels
```

The output showed that the Calico namespaces already had Privileged enforcement labels.

The `web-lab` namespace did not have explicit Pod Security labels.

This meant that no restrictive namespace-level policy had been configured for our test workloads.

Modern Kubernetes enables Pod Security Admission by default unless it is explicitly disabled.

We also inspected the API server manifest:

```bash
sudo grep -n 'enable-admission-plugins\|disable-admission-plugins' \
  /etc/kubernetes/manifests/kube-apiserver.yaml
```

Observed output:

```text
19:    - --enable-admission-plugins=NodeRestriction
```

The presence of NodeRestriction in this argument does not mean that it is the only enabled admission plugin. Kubernetes also enables its default admission plugins unless they are explicitly disabled.

## 22.5 Testing a privileged Pod without restrictive enforcement

We created the following test manifest:

`06-kubernetes/manifests/security-contexts/psa-privileged-test.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: psa-privileged-test
  namespace: web-lab
spec:
  containers:
    - name: test
      image: ubuntu:24.04
      command: ["sleep", "3600"]
      securityContext:
        privileged: true
```

We copied the manifest to the control plane:

```bash
ansible k8s_control_plane -i ~/ansible-lab/inventory.ini \
  -m copy \
  -a "src=06-kubernetes/manifests/security-contexts/psa-privileged-test.yaml dest=/tmp/psa-privileged-test.yaml"
```

We applied it:

```bash
kubectl apply -f /tmp/psa-privileged-test.yaml
```

The Pod was successfully created and reached Running.

This demonstrated that the namespace's default enforcement level permitted the privileged workload.

## 22.6 Configuring Baseline warning and audit modes

We added Baseline warning and audit labels to `web-lab`:

```bash
kubectl label namespace web-lab \
  pod-security.kubernetes.io/warn=baseline \
  pod-security.kubernetes.io/audit=baseline \
  pod-security.kubernetes.io/warn-version=v1.37 \
  pod-security.kubernetes.io/audit-version=v1.37 \
  --overwrite
```

We deleted the existing test Pod and recreated it so the new policy would be evaluated during admission.

```bash
kubectl delete pod psa-privileged-test -n web-lab

kubectl apply -f /tmp/psa-privileged-test.yaml
```

Observed output:

```text
pod/psa-privileged-test created

Warning: would violate PodSecurity "baseline:v1.37":
privileged (container "test" must not set securityContext.privileged=true)
```

The Pod was admitted despite the warning.

This demonstrated that warning mode identifies policy violations without rejecting the workload.

Changing namespace labels does not automatically re-evaluate existing Pods. We recreated the Pod to observe the new policy.

## 22.7 Enabling Baseline enforcement

We enabled Baseline enforcement:

```bash
kubectl label namespace web-lab \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/enforce-version=v1.37 \
  --overwrite
```

We deleted the existing privileged Pod and attempted to recreate it:

```bash
kubectl delete pod psa-privileged-test -n web-lab

kubectl apply -f /tmp/psa-privileged-test.yaml
```

Observed rejection:

```text
Error from server (Forbidden):
violates PodSecurity "baseline:v1.37":

privileged (container "test" must not set securityContext.privileged=true)
```

The API server rejected the Pod during admission.

Unlike warning mode, enforcement prevented the non-compliant Pod from being created.

## 22.8 Comparing Baseline and Restricted

Baseline and Restricted do not enforce identical requirements.

A configuration that is accepted by Baseline may still violate Restricted.

For example, Baseline allows containers to run as root, provided they do not violate other Baseline requirements.

Restricted requires workloads to run as non-root and satisfy additional security controls.

We changed the warning and audit policies to Restricted while keeping Baseline enforcement:

```bash
kubectl label namespace web-lab \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn-version=v1.37 \
  pod-security.kubernetes.io/audit-version=v1.37 \
  --overwrite
```

We created another test manifest:

`06-kubernetes/manifests/security-contexts/psa-restricted-test.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: psa-restricted-test
  namespace: web-lab
spec:
  containers:
    - name: test
      image: ubuntu:24.04
      command: ["sleep", "3600"]
      securityContext:
        runAsUser: 0
```

We copied and applied the manifest.

```bash
kubectl apply -f /tmp/psa-restricted-test.yaml
```

The Pod was admitted because Baseline enforcement was still active.

However, Kubernetes returned five Restricted policy violations:

```text
Warning: would violate PodSecurity "restricted:v1.37":

allowPrivilegeEscalation != false

unrestricted capabilities

runAsNonRoot != true

runAsUser=0

seccompProfile
```

This demonstrated that the workload satisfied Baseline but did not satisfy Restricted.

## 22.9 Understanding the Restricted violations

The five violations identified the following missing security controls.

| Violation | Required configuration |
|---|---|
| allowPrivilegeEscalation | Set to false. |
| unrestricted capabilities | Drop ALL capabilities. |
| runAsNonRoot | Set to true. |
| runAsUser=0 | Use a non-zero UID. |
| seccompProfile | Set to RuntimeDefault or Localhost. |

These controls reinforce the principles explored in Lesson 21.

## 22.10 Creating a Restricted-compliant Pod

We created a compliant test manifest:

`06-kubernetes/manifests/security-contexts/psa-restricted-compliant.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: psa-restricted-compliant
  namespace: web-lab
spec:
  containers:
    - name: test
      image: ubuntu:24.04
      command: ["sleep", "3600"]
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
        seccompProfile:
          type: RuntimeDefault
```

We copied and applied the manifest.

```bash
kubectl apply -f /tmp/psa-restricted-compliant.yaml
```

The Pod was successfully admitted and reached Running without Restricted policy warnings.

This demonstrated that a properly configured workload could satisfy the Restricted policy.

## 22.11 Enabling Restricted enforcement

We changed the namespace enforcement level from Baseline to Restricted:

```bash
kubectl label namespace web-lab \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=v1.37 \
  --overwrite
```

We then attempted to recreate the root-user test Pod:

```bash
kubectl apply -f /tmp/psa-restricted-test.yaml
```

Observed rejection:

```text
Error from server (Forbidden):

violates PodSecurity "restricted:v1.37":

allowPrivilegeEscalation != false

unrestricted capabilities

runAsNonRoot != true

runAsUser=0

seccompProfile
```

The API server rejected the workload because it violated Restricted requirements.

The existing compliant Pod continued running.

This demonstrated that Restricted enforcement rejects workloads that do not satisfy the selected security standard.

## 22.12 Final namespace policy

After the experiments, we verified the namespace labels:

```bash
kubectl get namespace web-lab --show-labels
```

Observed final configuration:

```text
pod-security.kubernetes.io/enforce=restricted
pod-security.kubernetes.io/enforce-version=v1.37
pod-security.kubernetes.io/warn=restricted
pod-security.kubernetes.io/warn-version=v1.37
pod-security.kubernetes.io/audit=restricted
pod-security.kubernetes.io/audit-version=v1.37
```

For the final homelab configuration, we changed enforcement back to Baseline while retaining Restricted warning and audit policies:

```bash
kubectl label namespace web-lab \
  pod-security.kubernetes.io/enforce=baseline \
  --overwrite
```

The intended final policy is:

| Mode | Policy | Version |
|---|---|---|
| enforce | Baseline | v1.37 |
| warn | Restricted | v1.37 |
| audit | Restricted | v1.37 |

This configuration provides Baseline enforcement while identifying workloads that do not yet satisfy Restricted.

It also avoids unexpectedly blocking future workload recreation because of stricter Restricted requirements.

## 22.13 Cleaning up test workloads

After completing the experiments, we removed the temporary test Pods.

The test manifests were retained in the Git repository for future reference and reproduction.

The temporary workloads included:

- psa-privileged-test
- psa-restricted-test
- psa-restricted-compliant

We confirmed that the test Pods had been cleaned up.

## 22.14 Key takeaways

This lesson demonstrated how Kubernetes can enforce workload security at namespace level.

Important concepts:

1. Pod Security Standards define Privileged, Baseline and Restricted security levels.
2. Pod Security Admission evaluates workloads against namespace policies.
3. Warning mode identifies violations without blocking workloads.
4. Audit mode adds violation information to API audit events.
5. Enforcement mode rejects non-compliant workloads.
6. Baseline prevents several known privilege-escalation risks but still permits some configurations, including running as root.
7. Restricted applies stronger security requirements, including non-root execution, capability restrictions and seccomp.
8. Policy versions can be pinned to avoid unexpected changes when Kubernetes policy definitions evolve.
9. Existing Pods are not automatically terminated when namespace enforcement labels change.
10. Security Contexts configure workload security, while PSA provides namespace-level admission enforcement.

Pod Security Admission complements the other Kubernetes security mechanisms explored in earlier lessons:

- NetworkPolicies control network communication.
- RBAC controls access to the Kubernetes API.
- Secrets provide a mechanism for managing sensitive application configuration.
- Security Contexts configure Linux security properties for workloads.
- Pod Security Admission prevents Pods from being admitted when they violate namespace security policies.

## 22.15 Final outcome

We successfully configured and tested Pod Security Admission in our Proxmox Kubernetes homelab.

We demonstrated the difference between warning and enforcement, compared Baseline and Restricted policies, and verified that Kubernetes rejected workloads that violated the selected enforcement level.

This lesson established another important part of Kubernetes security: preventing unsafe workload configurations before they enter the cluster.

## 22.16 Next steps

- Explore Kubernetes service accounts and workload identity.
- Understand how admission policies complement RBAC and Security Contexts.
- Explore image security, image scanning and trusted registries.
- Later, investigate Kubernetes security monitoring and audit logging.
