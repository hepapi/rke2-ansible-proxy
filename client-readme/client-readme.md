## 1. Nexus Installation (Traefik + HTTPS Enabled)

### 1. Clone the Repository

```bash
git clone https://github.com/example-org/registry.git

cd nexus
```

### 2. Add and Configure Certificate Files

- Create a directory named certs and place the following files into it:

  - `fullchain.pem`, `privkey.pem`, and `certificates.yaml` (this file is included in the repository)


```bash
mkdir certs

ls
certificates.yaml   fullchain.pem   privkey.pem

cp fullchain.pem privkey.pem certificates.yaml certs/
```

- Edit the `certificates.yaml` file as shown below:

```yaml
tls:
  certificates:
    - certFile: /certs/fullchain.pem
      keyFile: /certs/privkey.pem
      stores:
        - default
  stores:
    default:
      defaultCertificate:
        certFile: /certs/fullchain.pem
        keyFile: /certs/privkey.pem
```

### 3. Verify the Certificate

- Run the following commands to verify that the certificate and private key match:

```bash
openssl rsa -in privkey.pem -check

openssl rsa -in privkey.pem -out rsa_private_key.pem

diff privkey.pem rsa_private_key.pem

openssl x509 -noout -modulus -in fullchain.pem | openssl md5

openssl rsa -noout -modulus -in privkey.pem | openssl md5

openssl x509 -in fullchain.pem -noout -pubkey

openssl rsa -in privkey.pem -pubout

mv privkey.pem privkey.pem.old

mv rsa_private_key.pem rsa_private_key.pem.old

ls
certificates.yaml fullchain.pem   privkey.pem   privkey.pem.old
```

### 4. (Optional) Disable Unnecessary Features

- This step is optional and intended for Nexus instances running without internet access or behind a restricted proxy.

- By default, Nexus enables several background tasks (such as automatic risk scanning and health checks) that attempt to contact external Sonatype services. In isolated environments, these can cause unnecessary errors or log noise

- Open the Nexus Configuration File

```bash
vi nexus-data/etc/registry.properties
```

- Add the Following Lines

```yaml
registry.risk.autoEnabled=false
registry.healthCheck.autoEnabled=false
registry.outreach.enabled=false
```

**Not**: This is not mandatory, but it significantly reduces connection errors like:

```bash
Connect to rhc.sonatype.com:443 failed: Connect timed out
```

### 5. Configure docker-compose.yml

- Update the `docker-compose.yml` file with your certificate paths and domain name:

```bash
vi docker-compose.yml
```

```yaml
version: "3.3"
services:
  traefik:
    image: "traefik:v3.3.5"
    restart: unless-stopped
    command:
      - "--log.level=DEBUG"
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.file.directory=/certs/"
      - "--entrypoints.web.address=:80"
      - "--entryPoints.websecure.address=:443"
      - "--entrypoints.web.http.redirections.entryPoint.to=websecure"
      - "--serverstransport.insecureskipverify=true"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
      - "./certs/:/certs/"
  nexus:
    image: sonatype/nexus3:3.80.0
    restart: unless-stopped
    volumes:
        - '/data/nexus-data:/nexus-data'
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.registry.rule=Host(`registry.example.com`) && PathPrefix(`/`)"
      - "traefik.http.services.registry.loadbalancer.server.port=8081"
      - "traefik.http.routers.registry.service=nexus"
      - "traefik.http.routers.registry.entrypoints=websecure"
      - "traefik.http.routers.registry.tls=true"
      - "traefik.http.routers.dockerhub.rule=Host(`registry.example.com`) && PathPrefix(`/v2`)"
      - "traefik.http.services.dockerhub.loadbalancer.server.port=8082"
      - "traefik.http.routers.dockerhub.service=dockerhub"
      - "traefik.http.routers.dockerhub.entrypoints=websecure"
      - "traefik.http.routers.dockerhub.tls=true"
      - "traefik.http.routers.hosted.rule=Host(`registry.example.com`) && PathPrefix(`/v2/hosted`)"
      - "traefik.http.services.hosted.loadbalancer.server.port=8083"
      - "traefik.http.routers.hosted.service=hosted"
      - "traefik.http.routers.hosted.entrypoints=websecure"
      - "traefik.http.routers.hosted.tls=true"
```

- traefik provides secure HTTPS access. Each PathPrefix points to a specific repository path (/, /v2, /v2/hosted).

- Start the application:

```bash
sudo docker-compose up -d
```

### 6. Configure Repositories in Nexus UI

#### 6.1 Docker Proxy Repository (for Docker Hub)

- A proxy repository for pulling images from Docker Hub.

- Before creating the proxy, ensure that a blob store named `dockerhub-proxy` exists.

1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Select **docker (proxy)** as the repository type.
5. Fill in the following fields:
   - **Name**: `dockerhub-proxy`
   - **Remote URL**: `https://registry-1.docker.io`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `dockerhub-proxy`
6. Click **Save**.


#### 6.2 Docker Hosted Repository

- Used for hosting your own pushed Docker images.

- Before creating the hosted repo, ensure that a blob store named `docker-hosted` exists.

1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Select **docker (hosted)** as the repository type.
5. Fill in the following fields:
   - **Name**: `hosted`
   - **HTTP**: `8083`
   - **Remote URL**: `https://registry-1.docker.io`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `docker-hosted`
6. Click **Save**.


### 7. Manual Test via Docker

- Perform the following steps to validate your proxy and hosted registries:

```bash
# Login to Nexus Docker registry
docker login registry.example.com

# Pull an image using the proxy repository
docker pull registry.example.com/nginx:latest

# Tag and push the image to the hosted repository
docker tag registry.example.com/nginx:latest registry.example.com/hosted/nginx:v1
docker push registry.example.com/hosted/nginx:v1
```

- In the Nexus UI:
  - The nginx image should appear under dockerhub-proxy (fetched via proxy)
  - The nginx:v1 image should appear under hosted (pushed manually)


## 2. RKE2 Cluster Installation with Ansible

This guide describes how to set up an RKE2 Kubernetes cluster using Ansible and a locally downloaded tarball.

---

### Prerequisites

- Ansible installed on your local machine
- SSH access to your target servers
- SSH private key (.pem) file if required
- Access to a private Docker registry
- `kubectl` installed locally (optional for testing after setup)

---

### 1. Add Configuration to docker-compose.yml

- Add the following lines to your docker-compose.yml file:

```bash
vi docker-compose.yml
```

```yaml
      - "traefik.http.routers.quay.rule=Host(`registry.example.com`) && PathPrefix(`/v2/quay`)"
      - "traefik.http.services.quay.loadbalancer.server.port=8084"
      - "traefik.http.routers.quay.service=hosted"
      - "traefik.http.routers.quay.entrypoints=websecure"
      - "traefik.http.routers.quay.tls=true"
```

- Restart the application:

```bash
sudo docker-compose down
sudo docker-compose up -d
```

### 2. Configure Repositories via Nexus UI

#### 2.1 Docker Proxy Repository (for quay.io)

- A proxy repository used for pulling container images from `quay.io`

- Before creating the proxy repository, ensure that a blob store named `quay-proxy` exists.


1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Select **docker (proxy)** as the repository type.
5. Fill in the following fields:
   - **Name**: `quay-proxy`
   - **HTTP**: `8084`
   - **Remote URL**: `https://quay.io`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `quay-proxy`
6. Click **Save**.

#### 2.2 Docker Group Repository

- Combines multiple proxy repositories into one single endpoint for clients.

- Before creating the group repository, ensure that a blob store named `docker-group` exists.

1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Select **docker (group)** as the repository type.
5. Fill in the following fields:
   - **Name**: `docker-group`
   - **HTTP**: `8082`
   - **Member repositories**: `dockerhub-proxy` and `quay-proxy`
   - **Blob store**: `docker-group`
6. Click **Save**.

### 3. Manual Docker Test

- Use the following commands to test the functionality of the proxy and group repositories on Nexus:

```bash
# Login to the Nexus Docker registry
docker login registry.example.com

# Pull image via dockerhub-proxy
docker pull registry.example.com/busybox:latest

# Pull image via quay-proxy
docker pull registry.example.com/prometheus/node-exporter:latest
```

- In Nexus UI:
  - The busybox image should appear under `dockerhub-proxy` (indicating it was pulled via proxy).
  - The node-exporter image should appear under `quay-proxy` (indicating it was pulled via proxy).



### 4. Clone the Repository

```bash
git clone https://github.com/hepapi/rke2-ansible-proxy.git
```


### 5. Prepare the RKE2 Tarball

Navigate to the `client` directory and run the `tarball.sh` script to download the RKE2 tarball:

```bash
cd client
bash tarball.sh
```

> **Note:**  
> The downloaded tarball path will be required later in the `all.yaml` configuration.


### 6. Prepare Ansible Inventory and Configuration

Navigate to the Ansible directory:

```bash
cd ../rke2-ansible
```

Before running the Ansible playbook, update the following configuration files.


> Tum dosyalar `inventory/client_tarball/` altindadir. `# DEĞİŞTİR` ile isaretli degerler ortama gore doldurulmalidir.
> Linux paketleri (iptables-nft vb.) artik offline RPM olarak dagitilmaz; sunucular proxy uzerinden dnf ile kurar.

#### a) Edit `hosts.yml`

```yaml
---
rke2_cluster:
  children:
    rke2_servers:
      hosts:
        <MASTER_1_IP>:             # DEĞİŞTİR
          node_name: "<master-1>"  # DEĞİŞTİR
    rke2_agents:
      hosts:
        <WORKER_1_IP>:             # DEĞİŞTİR
          node_name: "<worker-1>"  # DEĞİŞTİR
```

---

#### b) Edit `group_vars/rke2_servers.yml`

```yaml
---
rke2_audit_policy_config_file_path: "{{ inventory_dir }}/files/audit-policy.yaml"
group_rke2_config:
  cni: calico
  etcd-snapshot-schedule-cron: "0 */8 * * *"
  etcd-snapshot-retention: 21
  node-name: "{{ node_name }}"
  # tls-san:
  #   - <API_FQDN_OR_VIP>   # DEĞİŞTİR (opsiyonel)
  audit-policy-file: /etc/rancher/rke2/audit-policy.yaml
  kube-apiserver-arg:
    - audit-log-path=/var/lib/rancher/rke2/server/logs/audit.log
    - audit-log-format=json
    - audit-log-maxage=7
    - audit-log-maxbackup=5
    - audit-log-maxsize=100
```

- Audit policy: `files/audit-policy.yaml`
- `tls-san`: LB/VIP FQDN uzerinden erisim varsa acilir (HA icin onemli).

---

#### c) Edit `files/registries.yaml` (Harbor - Docker Hub proxy cache)

Docker Hub imajlari Harbor'daki `dockerhub` proxy cache projesi uzerinden cekilir
(`docker.io/rancher/x` -> `harbor.example.com/dockerhub/rancher/x`). Bu nedenle
`system-default-registry` kullanilmaz; imajlar normal Docker Hub isimleriyle yazilir.

```yaml
mirrors:
  docker.io:
    endpoint:
      - "https://harbor.example.com"   # DEĞİŞTİR
    rewrite:
      "^(.*)$": "dockerhub/$1"        # DEĞİŞTİR: proxy cache proje adi

configs:
  harbor.example.com:                  # DEĞİŞTİR
    auth:
      username: "<HARBOR_USER>"       # DEĞİŞTİR
      password: "<HARBOR_PASSWORD>"   # DEĞİŞTİR
    tls:
      insecure_skip_verify: false
```

---

#### d) Edit `group_vars/rke2_agents.yml`

```yaml
---
group_rke2_config:
  node-name: "{{ node_name }}"
```

---

#### e) Edit `group_vars/all.yml`

```yaml
---
rke2_install_local_tarball_path: "/path/to/rke2_install/<RKE2_VERSION>/rke2.linux-amd64.tar.gz"  # DEĞİŞTİR
rke2_install_version: "<RKE2_VERSION>"  # DEĞİŞTİR: ornek "v1.31.7+rke2r1"
rke2_registry_config_file_path: "{{ inventory_dir }}/files/registries.yaml"

package_proxy: ""                        # DEĞİŞTİR: ornek "http://<PROXY_HOST>:<PROXY_PORT>" (dnf proxy zaten tanimliysa bos)
package_no_proxy: "localhost,127.0.0.1"  # DEĞİŞTİR
registry_hosts_entry: ""                 # DEĞİŞTİR (opsiyonel): Harbor DNS'te cozulmuyorsa "IP FQDN"

ansible_user: "<SSH_USER>"                              # DEĞİŞTİR
ansible_ssh_private_key_file: "/path/to/<SSH_KEY>.pem"  # DEĞİŞTİR
ansible_python_interpreter: "/usr/bin/python3"

cluster_rke2_config:
  selinux: false
```

- iptables backend'i `nft` olarak sabitlenir (`iptables-nft` kurulur, `iptables-legacy` kaldirilir, alternatives nft'ye ayarlanir).

---

### 7. Verify Ansible Connectivity

Test connection to your nodes:

```bash
ansible all -m ping -i inventory/client_tarball/hosts.yml
```


### 8. Run the Ansible Playbook

Install RKE2 on all nodes:

```bash
ansible-playbook site.yml -i inventory/client_tarball/hosts.yml -b
```


### 9. Post-Installation Setup (Master Node)

SSH into your **master node**:

```bash
ssh <SSH_USER>@<MASTER_NODE_IP>
```

Then execute the following:

1. Create a symbolic link for `kubectl`:

```bash
sudo ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
```

2. Change kubeconfig file permissions:

```bash
sudo chown <SSH_USER>:<SSH_USER> /etc/rancher/rke2/rke2.yaml
sudo chmod 644 /etc/rancher/rke2/rke2.yaml
```

3. Set `KUBECONFIG` environment variable:

```bash
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
```

4. (Optional) Add it permanently to `.bashrc`:

```bash
echo 'export KUBECONFIG=/etc/rancher/rke2/rke2.yaml' >> ~/.bashrc
source ~/.bashrc
```

5. Test your RKE2 Cluster:

```bash
kubectl get nodes
```

### 10. Accessing the Cluster from a Bastion Host 

- After completing the setup on your master node, you can also manage the cluster remotely from a bastion machine by copying the kubeconfig file.

-  Copy kubeconfig to Bastion on the master node, run:

```bash
cat /etc/rancher/rke2/rke2.yaml
```

- On your bastion host, create a local kubeconfig file:

```bash
vi ~/.kube/config
```
- Paste the contents you copied from the master node

- Make sure the server address in the kubeconfig file points to your cluster's VIP, not 127.0.0.1.

- Example adjustment inside `~/.kube/config`:

```yaml
clusters:
- cluster:
    server: https://<API_FQDN_OR_VIP>:6443   # DEĞİŞTİR: VIP/FQDN 
```

##  3. Rancher Deployment in RKE2 Airgap Environment (Using Nexus Helm Proxy)

- [📄 Install Rancher](https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/install-upgrade-on-a-kubernetes-cluster) 

### 1. Creating a Helm Proxy Repository on Nexus

- To access Rancher's Helm charts in an airgap environment, we create a Helm proxy repository in Nexus.

### 1.1. Steps to Create Helm Proxy Repo

1. Log in to Nexus UI: `https://registry.example.com`
2. Go to the **Repositories** menu.
3. Select **Create repository**.
4. Choose the **helm (proxy)** repository type.
5. Fill in the following information:
   - **Name**: `rancherhelm-proxy`
   - **Remote URL**: `https://releases.rancher.com/server-charts/stable`
   - **Use the Nexus Repository Manager truststore**: Enable this option.
   - **Blob store**: Choose `rancherhelm`.
6. Click **Save**.

> **Note:** `https://releases.rancher.com/server-charts/stable` is Rancher's official stable Helm charts repository.


### 2. Configuring Helm Client to Use Nexus Proxy

- On the bastion machine, run the following commands:

```bash
helm repo add rancher-stable https://registry.example.com/repository/rancherhelm-proxy
helm repo update
```

- Download the Rancher Helm chart to the bastion machine:

```bash
helm fetch rancher-stable/rancher
ls
```

- You should see a file like `rancher-21..1.1.tgz``

- Then verify that the rancherhelm-proxy repository on Nexus has cached the chart.

### 3. Creating a Namespace for Rancher

```bash
kubectl create namespace cattle-system
```

### 4. Validating Certificates 

- Ensure that the certificate and private key files match correctly.

- Run the following commands:

```bash
openssl rsa -inform PEM -in tls.key

openssl x509 -inform PEM -in tls.crt

openssl x509 -noout -modulus -in  tls.crt | openssl md5
openssl rsa -noout -modulus -in  tls.key  | openssl md5

openssl x509 -in tls.crt -noout -pubkey
openssl rsa -in tls.key -pubout

openssl x509 -noout -subject -in tls.crt

openssl x509 -noout -in tls.crt -text | grep DNS

openssl verify -CAfile cacerts.pem tls.crt
```

- If the modulus values match, it means the certificate and key pair correctly.

### 5. Preparing the Certificate File

- Rename the fullchain file to `cacerts.pem:`

```bash
mv fullchain.pem cacerts.pem
```

### 6. Creating TLS Secrets

[📄 Adding TLS Secrets ](https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/resources/add-tls-secrets)

- Create Kubernetes secrets so that Rancher can use the TLS certificates.

- Create a CA certificate secret:

```bash
kubectl -n cattle-system create secret generic tls-ca --from-file=cacerts.pem
```

- Create a TLS secret for the Rancher ingress:

```bash
kubectl -n cattle-system create secret tls tls-rancher-ingress --cert=tls.crt --key=tls.key
```

### 7. Preparing Rancher Values File (ranchervalues.yaml)

```bash
vi ranchervalues.yaml
```

- Content of the file:

```yaml
hostname: rke-nonprod.example.com
bootstrapPassword: "password"
ingress:
  tls:
    source: secret
privateCA: true
systemDefaultRegistry: "registry.example.com"
auditLog:
  destination: sidecar
  hostPath: /var/log/rancher/audit/
  level: 2
  maxAge: 1
  maxBackup: 1
  maxSize: 100
```

**Not**: The `bootstrapPassword` field is the initial password you will use to log into Rancher UI.

### 8. Deploying Rancher with Helm

```bash
helm install rancher rancher-stable/rancher --namespace cattle-system -f ranchervalues.yaml
```

- Check the Rancher deployment status:

```bash
kubectl -n cattle-system get deploy rancher
```

- Example output:

```bash
NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
rancher   3         3         3            3           3m
```

### 9. Verifying Ingress

- Verify that the ingress resource has been created:

```bash
kubectl -n cattle-system get ing
```

- You should see an ingress object pointing to the three master nodes.

### 10. Accessing Rancher UI

- Open your browser and navigate to:

```text
https://rke-nonprod.example.com
```

- After logging in with the `bootstrapPassword`, you will access the Rancher UI.

### 11. Testing Node Reboots

- To ensure that everything works correctly, you can reboot your nodes and check if Rancher and the ingress controller stay healthy:


```bash
sudo reboot
```

- After rebooting the nodes, verify that you can still access the Rancher UI.


### 12. Adding CA Certificate to Downstream Clusters

- Copy the Rancher CA certificate (cacerts.pem) to `each downstream cluster node`:

```bash
scp cacerts.pem <user>@<downstream-node-ip>:/etc/pki/ca-trust/source/anchors/
```

- Update the CA trust store for each downstream cluster node:

```bash
ssh <user>@<downstream-node-ip>
sudo update-ca-trust extract
```

- Verify Rancher UI access using curl:

```bash
curl -v https://<YourRancherFQDNName>
```
- If the TLS handshake succeeds without certificate errors, the CA is trusted correctly.

### 13. Importing Existing Clusters via Rancher UI

- Login to Rancher UI

```bash
https://<YourRancherFQDNName>
```

- From the left-hand menu, go to: `Cluster Management` click `Create`and `Import Existing` and enter a `Cluster Name` (Example: dev-cluster). This is the display name that Rancher will use.

- Rancher will generate a kubectl apply command, for example:

```bash
kubectl apply -f https://<YourRancherFQDNName>/v3/import/xxxx.yaml
```

### 14. Running the Import Command on Downstream Cluster

- On the downstream cluster’s bastion or management node, run the generated command:

```bash
kubectl apply -f https://<YourRancherFQDNName>/v3/import/xxxx.yaml
```

- This deploys the Rancher agent pods, which connect back to Rancher.
- Return to Rancher UI and verify that the cluster status changes to Active.




## 4. NFS Installation in Airgap Environment (Using Nexus Helm & Docker Proxy)

### 1. Installing NFS Client on Nodes

- Run the following commands on **all worker and server nodes**:

```bash
sudo yum install -y nfs-utils

sudo systemctl enable nfs-client.target

sudo systemctl status nfs-client.target
```

### 2. Manual Mount Test of the NFS Server

- Test access by manually mounting from the NFS server:

```bash
sudo mkdir -p /mnt/test-nfs
sudo mount -t nfs <NFS_SERVER_IP>:/<Your_Path> /mnt/test-nfs

sudo mount -t nfs stlbtfile:/stbtfile_NFS_FS/rancher_test /mnt/test-nfs
```

- If the mount is successful, you should be able to write files under /mnt/test-nfs

- Unmount path

```bash
sudo umount -l /mnt/test-nfs
```
  

### 3. Creating a Helm Proxy Repository on Nexus

#### 3.1. Helm Proxy Repository Creation Steps
1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Choose **helm (proxy)** as the repository type.
5. Fill in the following fields:
   - **Name**: `nfs_subdir_proxy`
   - **Remote URL**: `https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `registry-k8s`
6. Click **Save**.


### 4. Creating a Docker Proxy Repository on Nexus

1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Select **docker (proxy)** as the repository type.
5. Fill in the following fields:
   - **Name**: `registry_k8s_proxy`
   - **Remote URL**: `https://registry.k8s.io`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `registry-k8s`
6. Click **Save**.


### 5. Adding Proxy to Docker Group Repository

- Ensure that `registry_k8s_proxy` is added to the group repository along with `dockerhub-proxy` and `quay-proxy`.

### 6. Add Traefik Proxy Rules

- Add the following lines to your docker-compose.yaml file:

```yaml
- "traefik.http.routers.k8sproxy.rule=Host(`registry.example.com`) && PathPrefix(`/v2/k8s`)"
- "traefik.http.services.k8sproxy.loadbalancer.server.port=8085"
- "traefik.http.routers.k8sproxy.service=k8sproxy"
- "traefik.http.routers.k8sproxy.entrypoints=websecure"
- "traefik.http.routers.k8sproxy.tls=true"
```
- Then restart:

```bash
docker-compose down

docker-compose up -d
```


### 7. Add Helm Repository via Nexus Proxy

- We will deploy this Helm chart to the downstream cluster.

```bash
kx test
```

- [📄 NFS Helm Chart](https://artifacthub.io/packages/helm/nfs-subdir-external-provisioner/nfs-subdir-external-provisioner) 

```bash
helm repo add nfs-subdir-external-provisioner https://<nexus-ip-or-dns>/repository/nfs_subdir_proxy/

helm repo add nfs-subdir-external-provisioner https://registry.example.com/repository/nfs_subdir_proxy/ # (You can get this part from the Nexus repository URL)

helm repo update
```

### 8. Prepare values.yaml

```bash
mkdir nfs
vi values.yaml
```

```yaml
nfs:
  server: stlbtfile    # NFS IP
  path: /stlbtfile_NFS_FS/rancher_test   # NFS Path
  reclaimPolicy: Retain
storageClass:
  allowVolumeExpansion: true
  archiveOnDelete: true
  create: true
  defaultClass: true
  name: nfs-sc
  reclaimPolicy: Delete
  volumeBindingMode: Immediate
  pathPattern: ${.PVC.namespace}-${.PVC.name}
```

### 9. Pull Required Image (Manual Check)

```bash
docker image pull registry.k8s.io/sig-storage/nfs-subdir-external-provisioner:v4.0.2
```
**Not:**  If network is slow, the pod may fall into `ErrImagePull`.

### 10. Deploy NFS Subdir External Provisioner with Helm

```bash
helm install nfs-subdir-external-provisioner nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
    --values values.yaml \
    -n nfs-subdir-external-provisioner --create-namespace
```

### 11. Verify Deployment

```bash
kn nfs-subdir-external-provisioner

watch kubectl get pods
```
- Expected:

```bash
                                            READY   STATUS    RESTARTS   AGE
nfs-client-provisioner-7d8b6fc8f7-nxcv      1/1     Running   0          1m
```

```bash
kubectl get storageclass
```

### 12. Create Test PVC and Pod

```bash
vi testpvc.yaml
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-test-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
  storageClassName: nfs-storage
---
apiVersion: v1
kind: Pod
metadata:
  name: nfs-test-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["/bin/sh", "-c", "while true; do sleep 5; done"]
    volumeMounts:
    - name: nfs-vol
      mountPath: /mnt
  volumes:
  - name: nfs-vol
    persistentVolumeClaim:
      claimName: nfs-test-pvc
```

- Apply and test:

```bash
kubectl apply -f testpvc.yaml

kubectl get pv,pvc,pods
```

```bash
kubectl exec -it nfs-test-pod -- sh
cd /mnt
touch hello.txt
ls -l
```

- If hello.txt is listed, the NFS setup is successful.


## 5. Installing kube-prometheus-stack to RKE2 Cluster

This section describes how to deploy the **kube-prometheus-stack** on an air-gapped RKE2 cluster using Helm and Nexus as a Helm proxy.

---

### 1. Add the Helm Proxy Repository in Nexus

To access the `kube-prometheus-stack` chart in an airgap environment, create a Helm proxy repository in Nexus.

1. Log into Nexus UI:
   `https://registry.example.com`
2. Navigate to **Repositories** > **Create repository**.
3. Choose **helm (proxy)**.
4. Fill in the following details:

   * **Name**: `prometheus-proxy`
   * **Remote URL**: `https://prometheus-community.github.io/helm-charts`
   * Enable **Use the Nexus Repository Manager truststore**
   * **Blob store**: `kube-prometheus-helm-proxy`
5. Click **Save**.

---

### 2. Configure Helm on Bastion Machine

Add the new Nexus-based Helm repo and update it:

```bash
helm repo add prometheus-community https://registry.example.com/repository/prometheus-proxy/
helm repo update
```

---

### 3. Prepare Custom `values.yaml`

Create and edit the `values.yaml` file with the configuration below:

```bash
mkdir -p kube-prometheus
cd kube-prometheus
vi values.yaml
```

Paste the following content:

```yaml
alertmanager:
  enabled: false
  ingress:
    annotations:
      kubernetes.io/ingress.class: nginx
    enabled: false
    hosts:
    - ""

crds:
  enabled: true

grafana:
  adminPassword: ""
  datasources:
    datasources.yaml:
      apiVersion: 1
      datasources:
      - access: proxy
        editable: true
        isDefault: true
        jsonData:
          timeInterval: 5s
        name: ds-test
        type: prometheus
        url: http://prometheus-kube-prometheus-prometheus:9090
      - access: proxy
        editable: true
        isDefault: false
        jsonData:
          timeInterval: 5s
        name: upstream
        type: prometheus
        url: https://
  defaultDashboardsEditable: true
  defaultDashboardsTimezone: Europe/Istanbul
  enabled: true
  ingress:
    annotations:
      kubernetes.io/ingress.class: nginx  #Change
    enabled: true
    hosts:
    - "grafana.example.com" #Use your grafana dns name
    path: /
  persistence:
    accessModes:
    - ReadWriteOnce
    enabled: true
    size: 1Gi
    type: pvc

prometheus:
  enabled: true
  ingress:
    annotations:
      kubernetes.io/ingress.class: nginx  #Change
    enabled: true
    hosts:
    - "prometheus.example.com" #Use your prometheus dns name
  prometheusSpec:
    retention: 90d
    retentionSize: 140GB
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes:
          - ReadWriteOnce
          resources:
            requests:
              storage: 150Gi
```

> ✅ Replace the `hosts:` values with valid DNS entries that point to your ingress controller.

---

### 4. Install kube-prometheus-stack with Helm

Create a namespace and install the chart:

```bash
kubectl create namespace monitoring

helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f values.yaml
```

---

### 5. Verify the Installation

Check the pods:

```bash
kubectl -n monitoring get pods
```

You should see pods like:

```bash
NAME                                                         READY   STATUS    RESTARTS   AGE
kube-prometheus-stack-grafana-xxx                            1/1     Running   0          2m
kube-prometheus-stack-prometheus-xxx                         1/1     Running   0          2m
```

Check ingress resources:

```bash
kubectl -n monitoring get ingress
```

Expected output:

```bash
NAME                           HOSTS                         ADDRESS         PORTS   AGE
kube-prometheus-grafana        grafana.example.com     <IP>            80      1m
kube-prometheus-prometheus     prometheus.example.com  <IP>            80      1m
```

---

### 6. Access the Dashboards

* **Grafana**:
  Visit `https://grafana.example.com` in your browser.
  Default credentials are `admin / <empty_password>` unless changed.

* **Prometheus**:
  Visit `https://prometheus.example.com`


## 6. Installing Elasticserch, Kibana and Fluenbit


- This section walks you through setting up Elasticsearch, Kibana, and Fluent Bit using Helm charts, configuring Nexus as a proxy for required repositories, and routing through Traefik for secure access.

### 1. Add Configuration to docker-compose.yml

- To expose your services through Traefik, add the following routing rules to your `docker-compose.yml` file:

```bash
cd nexus
vi docker-compose.yml
```

- Add these under the appropriate service’s labels section:

```yaml
      - "traefik.http.routers.elkproxy.rule=Host(`registry.example.com`) && PathPrefix(`/v2/elk`)"
      - "traefik.http.services.elkproxy.loadbalancer.server.port=8086"
      - "traefik.http.routers.elkproxy.service=elkproxy"
      - "traefik.http.routers.elkproxy.entrypoints=websecure"
      - "traefik.http.routers.elkproxy.tls=true"
```
- These labels configure Traefik to route incoming traffic from `https://registry.example.com/v2/elk` to the elkproxy service.

- Restart your containers for the changes to take effect:

```bash
sudo docker-compose down
sudo docker-compose up -d
```

### 2. Configure Repositories in Nexus UI

#### 2.1 Docker Proxy Repository Elasticsearch and Fluent Bit

- Create a proxy repository to pull Docker images from `docker.elastic.co`.

- Make sure a blob store named `elastic_docker_proxy` exists before proceeding.

1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Select **docker (proxy)** as the repository type.
5. Fill in the following fields:
   - **Name**: `elastic_docker_proxy`
   - **Remote URL**: `https://docker.elastic.co`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `elastic_docker_proxy`
6. Click **Save**.


- Make sure a blob store named `fluenbit_docker_proxy` exists before proceeding.

1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Select **docker (proxy)** as the repository type.
5. Fill in the following fields:
   - **Name**: `fluentbit_docker_proxy`
   - **Remote URL**: `https://cr.fluentbit.io`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `fluenbit_docker_proxy`
6. Click **Save**.



#### 2.2. Helm Proxy Repositories for Elasticsearch and Fluent Bit

- We’ll need two Helm proxy repositories for pulling Helm charts.

- Ensure a blob store named `elastic_helm_proxy` exists.

1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Choose **helm (proxy)** as the repository type.
5. Fill in the following fields:
   - **Name**: `fluentbit_helm_proxy`
   - **Remote URL**: `https://fluent.github.io/helm-charts`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `elastic_helm_proxy`
6. Click **Save**.


1. Log into the Nexus UI:  
   `https://registry.example.com`
2. Navigate to **Repositories**.
3. Click **Create repository**.
4. Choose **helm (proxy)** as the repository type.
5. Fill in the following fields:
   - **Name**: `elastic_helm_proxy`
   - **Remote URL**: `https://helm.elastic.co`
   - Enable **Use the Nexus Repository Manager truststore**
   - **Blob store**: `elastic_helm_proxy`
6. Click **Save**.


### 3. Add Elastic and Fluent Docker Proxy to Group Repository

- Make sure your group Docker repository includes the following members: 
  - dockerhub-proxy
  - quay-proxy
  - registry_k8s_proxy
  - elastic_docker_proxy
  - fluenbit_docker_proxy

- This allows your Docker clients to fetch images from a single endpoint covering all sources.


### 4. Add Helm Repositories via CLI

- Add the previously configured Nexus Helm proxies to your local Helm setup:

```bash
helm repo add elastic https://registry.example.com/repository/elastic_helm_proxy

helm repo add fluent https://registry.example.com/repository/fluentbit_helm_proxy
```

### 5. Copy Deployment Files

- Prepare the directory and fetch your deployment files:

```bash
mkdir elk
cd new-repo
git pull
cd logging 
cp * /root/elk
cd /root/elk
ls
elastic.yaml    fluentbit.yaml    kibana.yaml
```

- In `elastic.yaml`, make sure to define your Elasticsearch password:

```yaml
secret:
  enabled: true
  password: "<your-password>"         # add password
```


### 6. Install Elasticsearch

- Install the Elasticsearch Helm chart using your custom `elastic.yaml`:

```bash
helm upgrade --install elasticsearch elastic/elasticsearch \
  --namespace logging \
  --create-namespace \
  -f elastic.yaml
```

- Monitor the deployment:

```bash
watch kubectl get pods -n logging
```

### 7. Install Kibana

- Deploy Kibana with your custom values:

```bash
helm upgrade --install kibana elastic/kibana \
  -n logging \
  -f kibana.yaml
```

- Check all resources:

```bash
kubectl get all -n logging
```

### 8. Accessing Kibana (Without Ingress)

- If there is no Ingress defined, change the service type to NodePort to access Kibana via browser:

```bash
kubectl get svc
kibana-kibana

kubectl edit svc kibana-kibana
```

- Update the type to:

```yaml
spec:
  type: NodePort    # This changes the service from the default ClusterIP to NodePort
```

- Then open Kibana in your browser:

```text
http://<NodeIP>:<NodePort>
```

### 9. Install Fluent Bit

- Fluent Bit is used to collect and forward RKE2 audit logs to Elasticsearch for centralized log storage, monitoring, and analysis via Kibana.

```bash
vi fluentbit.yaml
```


```yaml
kind: DaemonSet
replicaCount: 1

image:
  repository: cr.fluentbit.io/fluent/fluent-bit

service:
  type: ClusterIP
  port: 2020

luaScripts:
  impersonation_check.lua: |
    function filter(tag, timestamp, record)
        if record["impersonatedUser"] ~= nil then
            return 1, timestamp, record
        else
            return -1, timestamp, record
        end
    end


## https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode/configuration-file
config:
  service: |
    [SERVICE]
        Daemon Off
        Flush 5
        Log_Level info
        Parsers_File /fluent-bit/etc/parsers.conf
        HTTP_Server On
        HTTP_Listen 0.0.0.0
        HTTP_Port 2020
        Health_Check On

  ## https://docs.fluentbit.io/manual/pipeline/inputs
  inputs: |
    [INPUT]
        Name tail
        Path /var/lib/rancher/rke2/server/logs/audit.log 
        Parser docker
        Tag kube.*
        Mem_Buf_Limit 50MB
        Skip_Long_Lines On



  ## https://docs.fluentbit.io/manual/pipeline/filters

  parser: |
    [PARSER]
      Name        docker
      Format      json
      Time_Key    time
      Time_Format %Y-%m-%dT%H:%M:%S %z

  # https://docs.fluentbit.io/manual/pipeline/outputs
  outputs: |
    [OUTPUT]
        Name es
        Match kube.*
        Type  _doc
        Host elasticsearch-master
        Port 9200
        HTTP_User elastic
        HTTP_Passwd  <your-password>         # add password
        tls On
        tls.verify Off
        Logstash_Format On
        Logstash_Prefix test-ds-audit
        Retry_Limit False
        Suppress_Type_Name On

  filters: |
    [FILTER]
        Name   grep
        Match  kube.*
        Regex  verb ^(create|delete|update)$


    [FILTER]
        Name   lua
        Match  kube.*
        Call   filter
        Script /fluent-bit/scripts/impersonation_check.lua

    [FILTER]
        Name record_modifier
        Match kube.*
        Remove_key user
        Remove_key userAgent
        Remove_key apiVersion
        Remove_key annotations

tolerations:
  - key: "node-role.kubernetes.io/master"
    operator: "Exists"
    effect: "NoSchedule"

volumeMounts:
  - name: config
    mountPath: /fluent-bit/etc/conf

daemonSetVolumes:
  - name: varlog
    hostPath:
      path: /var/log
  - name: varlibdockercontainers
    hostPath:
      path: /var/lib/docker/containers
  - name: etcmachineid
    hostPath:
      path: /etc/machine-id
      type: File
  - name: auditlog
    hostPath:   
      path: /var/lib/rancher/rke2/server/logs
      type: Directory

daemonSetVolumeMounts:
  - name: varlog
    mountPath: /var/log
  - name: varlibdockercontainers
    mountPath: /var/lib/docker/containers
    readOnly: true
  - name: etcmachineid
    mountPath: /etc/machine-id
    readOnly: true
  - name: auditlog
    mountPath: /var/lib/rancher/rke2/server/logs
    readOnly: true

command:
  - /fluent-bit/bin/fluent-bit

args:
  - --workdir=/fluent-bit/etc
  - --config=/fluent-bit/etc/conf/fluent-bit.conf
```


**Not**: The `HTTP_Passwd` value in `fluentbit.yaml` must exactly match the Elasticsearch password defined in `elastic.yaml`. Otherwise, Fluent Bit will not be able to send logs to Elasticsearch.

```yaml
  outputs: |
    [OUTPUT]
        Name es
        Match kube.*
        Type  _doc
        Host elasticsearch-master
        Port 9200
        HTTP_User elastic
        HTTP_Passwd  <your-password>         # add password
        tls On
        tls.verify Off
        Logstash_Format On
        Logstash_Prefix test-ds-audit
        Retry_Limit False
        Suppress_Type_Name On
```

- The `filters` section refines and sanitizes audit log records before forwarding them to Elasticsearch:

  - The `grep filter` includes only events with verb values of create, delete, or update.

  - The `lua filter` further filters logs to include only impersonated user activity.

  - The `record_modifier filter` removes sensitive or unnecessary fields (user, userAgent, apiVersion, and annotations) to reduce log noise and protect privacy.


- Deploy Fluent Bit using the Helm chart along with your customized fluentbit.yaml values file:


```bash
helm upgrade --install fluentbit fluent/fluent-bit \
  -n logging \
  -f fluentbit.yaml
```

- Monitor the deployment:

```bash
watch kubectl get pods -n logging
```

### 10.  Create Index Pattern in Kibana UI

- To visualize logs sent by Fluent Bit, we need to define an index pattern in Kibana. This pattern tells Kibana how to match and read indices stored in Elasticsearch.


- Open your browser and navigate to Kibana:

```text
http://<NodeIP>:<NodePort>
```

- Log in using the username `elastic` and the password defined in your `fluentbit.yaml` file.


- From the left-hand menu, go to `Stack Management` --> `Kibana` --> `Index Patterns`
- Click `Create index pattern`.
- Enter the index name generated by Fluent Bit.
- For example:

```text
test-ds-audit*
```
- Choose `@timestamp` as the time filter field.

- Go to `Discover` from the main menu.
- If logs are visible, the configuration was successful.


