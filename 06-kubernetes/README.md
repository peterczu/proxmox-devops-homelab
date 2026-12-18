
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
