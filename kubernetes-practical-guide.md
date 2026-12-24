# Kubernetes (K8s) — Practical Training Guide

> Run the commands **one by one, in order**. Replace values inside `< >` with your own.

## Lab Setup
- **VM1 = Master** (controls the cluster). **VM2 = Worker** (runs the applications). Both run Amazon Linux 2023.

| Sections | Where to run |
| --- | --- |
| 1 to 3 (common installation) | **Both VM1 and VM2** |
| 4 (create the cluster) | **VM1 only** |
| 5 (join) | **VM2** (join command), VM1 (checks) |
| 6 onwards | **VM1 only** |
- Each VM needs at least 2 CPUs and 2 GB RAM.
- Put both VMs in one Security Group and allow **all traffic from that same group**.
- On AWS, turn off **Source/Destination check** on both VMs (needed for pod networking).


## 1. Prepare the System (Common: VM1 and VM2)

Kubernetes manages containers across many servers. First we prepare both servers for it.

```bash
sudo hostnamectl set-hostname k8s-master
```
Run on **VM1 only**. Names the master.

```bash
sudo hostnamectl set-hostname k8s-worker
```
Run on **VM2 only**. Names the worker.

Run all remaining commands in sections 1 to 3 on **both VMs**.

```bash
sudo swapoff -a
```
Turns off swap, because kubelet does not run with swap by default.

```bash
sudo sed -i '/swap/d' /etc/fstab
```
Keeps swap off after a reboot.

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```
Loads these kernel modules at every boot.

```bash
sudo modprobe overlay
```
Loads the module used for container file systems.

```bash
sudo modprobe br_netfilter
```
Loads the module used for pod network traffic.

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
EOF
```
Writes the network settings.

```bash
sudo sysctl --system
```
Applies the settings.


## 2. Install containerd (Common: VM1 and VM2)

containerd is the runtime that actually runs the containers.

```bash
sudo dnf install -y containerd iproute-tc
```
Installs containerd and a network tool.

```bash
sudo mkdir -p /etc/containerd
```
Creates the configuration directory.

```bash
containerd config default | sudo tee /etc/containerd/config.toml
```
Creates the default configuration.

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
```
Makes containerd use systemd, the same as kubelet.

```bash
grep SystemdCgroup /etc/containerd/config.toml
```
Check that it shows `true`.

```bash
sudo systemctl restart containerd
```
Restarts containerd with the new settings.

```bash
sudo systemctl enable containerd
```
Starts containerd at boot.


## 3. Install Kubernetes Tools (Common: VM1 and VM2)

**kubeadm** creates the cluster, **kubelet** runs on every server and **kubectl** is the command tool.

```bash
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/repodata/repomd.xml.key
EOF
```
Adds the Kubernetes package repository.

```bash
sudo dnf install -y kubelet kubeadm kubectl
```
Installs the three tools.

```bash
sudo systemctl enable kubelet
```
Starts kubelet at boot.


## 4. Create the Cluster (master, VM1)

The master controls the cluster. Calico provides the network between pods.

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```
Creates the cluster and prints a join command.

```bash
mkdir -p $HOME/.kube
```
Creates the kubectl directory.

```bash
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
```
Copies the admin configuration.

```bash
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
Gives your user permission to read it.

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.0/manifests/calico.yaml
```
Installs Calico.


## 5. Join the Worker (VM2)

The worker is the server where the applications run.

```bash
sudo kubeadm join <master-private-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```
Run on **VM2**, using the values printed by `kubeadm init`.

```bash
kubeadm token create --print-join-command
```
Run on **VM1** if you lost the join command.

```bash
kubectl get nodes
```
Run on **VM1**. Both nodes should become `Ready` after a few minutes.


## Quick Setup: Full Copy-Paste

This is the same setup as sections 1 to 5, in one block per VM. Use **either** the step-by-step sections **or** these blocks, not both.

### VM1 (Master): copy and paste everything

```bash
sudo hostnamectl set-hostname k8s-master
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
EOF
sudo sysctl --system
sudo dnf install -y containerd iproute-tc
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/repodata/repomd.xml.key
EOF
sudo dnf install -y kubelet kubeadm kubectl
sudo systemctl enable kubelet
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.0/manifests/calico.yaml
```

### VM2 (Worker): copy and paste everything

```bash
sudo hostnamectl set-hostname k8s-worker
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
EOF
sudo sysctl --system
sudo dnf install -y containerd iproute-tc
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/repodata/repomd.xml.key
EOF
sudo dnf install -y kubelet kubeadm kubectl
sudo systemctl enable kubelet
```

### Connect VM2 to VM1

1. On **VM1**, get the join command:

```bash
kubeadm token create --print-join-command
```

2. On **VM2**, paste that output with `sudo` in front of it.

3. On **VM1**, check both nodes:

```bash
kubectl get nodes
```

## 6. Basic Commands (master)

A **pod** is the smallest unit in Kubernetes and holds one or more containers. We create a test pod to practise.

```bash
kubectl run testpod --image=nginx
```
Creates a pod with one command.

```bash
kubectl get pods
```
Lists pods.

```bash
kubectl describe pod testpod
```
Shows full details and events.

```bash
kubectl logs testpod
```
Shows the application logs.

```bash
kubectl exec -it testpod -- bash
```
Opens a shell inside the pod.

```bash
exit
```
Leaves the pod.

```bash
kubectl get all
```
Lists the main objects in the current namespace.

```bash
kubectl delete pod testpod
```
Deletes the pod.

```bash
kubectl get ns
```
Lists namespaces.

```bash
kubectl create ns dev
```
Creates a namespace named `dev`.

```bash
kubectl get pods -n dev
```
Lists pods in `dev`.

```bash
kubectl delete ns dev
```
Deletes the namespace and everything inside it.


## 7. Pod

Now we describe a pod in a YAML file, so it can be saved and reused.

```bash
nano pod.yml
```
Creates the YAML file.

Type this inside nano (use spaces, not tabs):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
kubectl apply -f pod.yml
```
Creates the object described in the file.

```bash
kubectl get pod
```
Lists pods.

```bash
kubectl get pod -o wide
```
Shows more details, such as IP and node.

```bash
kubectl delete -f pod.yml
```
Deletes what the file created.


## 8. Deployment

A Deployment keeps the required number of pods running. If a pod is deleted, a new one is created with a **new IP**. It finds its pods using **labels and selectors**.

```bash
nano dep.yml
```
Creates the YAML file.

Type this inside nano (use spaces, not tabs):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
kubectl apply -f dep.yml
```
Creates the object described in the file.

```bash
kubectl get deployment
```
Lists deployments.

```bash
kubectl scale deployment nginx-deployment --replicas=5
```
Increases or decreases the number of pods.

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.27
```
Updates the image.

```bash
kubectl rollout status deployment/nginx-deployment
```
Waits for the update to finish.

```bash
kubectl rollout undo deployment/nginx-deployment
```
Returns to the previous version.


## 9. Service

Pod IPs change, so a Service gives one **stable IP** for a group of pods. It selects them by label. `NodePort` also opens a port on every node.

```bash
nano service.yml
```
Creates the YAML file.

Type this inside nano (use spaces, not tabs):
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 32000
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
kubectl apply -f service.yml
```
Creates the object described in the file.

```bash
kubectl get service
```
Lists services.

```bash
kubectl describe service nginx-service
```
Shows details and the pod IPs behind it.

Open `http://<worker-public-ip>:32000` (allow port 32000 from your IP).


## 10. Namespace

A namespace separates resources, for example `dev` and `prod`, inside one cluster.

```bash
nano nz.yml
```
Creates the YAML file.

Type this inside nano (use spaces, not tabs):
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
kubectl apply -f nz.yml
```
Creates the object described in the file.

```bash
kubectl get ns
```
Confirms `dev` is created.


## 11. Secret

A Secret stores sensitive values such as passwords. The values are **base64 encoded, not encrypted**.

```bash
echo -n 'myuser' | base64
```
Converts a value to base64.

```bash
nano Secret.yml
```
Creates the YAML file.

Type this inside nano (use spaces, not tabs):
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-app-secret
  namespace: default
type: Opaque
data:
  DB_USERNAME: bXl1c2Vy
  DB_PASSWORD: bXlwYXNzd29yZA==
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
kubectl apply -f Secret.yml
```
Creates the object described in the file.

```bash
kubectl get secret
```
Lists secrets.

```bash
kubectl describe secret my-app-secret
```
Shows details without showing the values.


## 12. ConfigMap

A ConfigMap stores normal settings outside the application image.

```bash
nano ConfigMap.yml
```
Creates the YAML file.

Type this inside nano (use spaces, not tabs):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-app-config
  namespace: default
data:
  APP_ENV: production
  LOG_LEVEL: info
  DB_HOST: mysql-service
  DB_PORT: "3306"
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
kubectl apply -f ConfigMap.yml
```
Creates the object described in the file.

```bash
kubectl get configmap
```
Lists ConfigMaps.

```bash
kubectl describe configmap my-app-config
```
Shows the stored settings.


## 13. Volume (emptyDir)

An `emptyDir` volume is temporary storage. It stays while the pod exists and is deleted with the pod.

```bash
nano volume.yml
```
Creates the YAML file.

Type this inside nano (use spaces, not tabs):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: emptydir-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: cache-volume
      mountPath: /cache
  volumes:
  - name: cache-volume
    emptyDir: {}
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
kubectl apply -f volume.yml
```
Creates the object described in the file.

```bash
kubectl describe pod emptydir-pod
```
Shows the volume under `Volumes`.


## 14. Persistent Volume

A PersistentVolume (PV) is storage that exists separately from pods. `hostPath` uses a folder on the node and is for practice only.

```bash
nano p-volume.yml
```
Creates the YAML file.

Type this inside nano (use spaces, not tabs):
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: app-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data/app
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
kubectl apply -f p-volume.yml
```
Creates the object described in the file.

```bash
kubectl get pv
```
Lists persistent volumes.

```bash
kubectl describe pv app-pv
```
Shows its details. Status `Available` means nothing is using it yet.

---

### End of Lab Document
