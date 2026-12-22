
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
