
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
