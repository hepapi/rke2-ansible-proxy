## 1. RKE2 Cluster Installation with Ansible

This guide describes how to set up an RKE2 Kubernetes cluster using Ansible and a locally downloaded tarball.

---

### Prerequisites

- Ansible installed on your local machine
- SSH access to your target servers
- SSH private key (.pem) file if required
- Harbor registry with a Docker Hub proxy cache project (e.g. `dockerhub`)
- Nodes can reach the internet through the corporate proxy (for OS packages)
- `kubectl` installed locally (optional for testing after setup)

---

### Kurulum Akisi ve Degistirilecek Yerler

Kurulum su sirayla ilerler:

1. Repoyu klonla → 2. RKE2 tarball'unu indir → 3. Asagidaki tablodaki degerleri doldur →
4. Erisim testlerini calistir (hepsi gecmeli) → 5. Playbook'u calistir → 6. Kurulum sonrasi dogrulama

Tum degerler dosyalarda `# DEĞİŞTİR` ile isaretlidir. Kontrol icin: `grep -rn "DEĞİŞTİR" rke2-ansible/inventory client`

| # | Dosya | Alan | Aciklama |
|---|-------|------|----------|
| 1 | `client/tarball.sh` | `RKE2_VER`, `RKE2_DL_URL` (`+rke2rN`) | Kurulacak RKE2 surumu |
| 2 | `inventory/client_tarball/hosts.yml` | `<MASTER_x_IP>`, `<WORKER_x_IP>`, `node_name` | Sunucu IP'leri ve node isimleri |
| 3 | `inventory/client_tarball/group_vars/all.yml` | `rke2_install_local_tarball_path` | tarball.sh'in indirdigi `rke2.linux-amd64.tar.gz` yolu |
| 4 | `inventory/client_tarball/group_vars/all.yml` | `rke2_install_version` | 1. maddedeki surum (orn. `v1.31.7+rke2r1`) |
| 5 | `inventory/client_tarball/pre_deploy_manifests/rke2-calico-config.yaml` | `linuxDataplane`, `hostPorts` | Calico nftables dataplane (RKE2 >= v1.34.10 / v1.35.7 / v1.36.3 gerekir) |
| 6 | `inventory/client_tarball/group_vars/all.yml` | `registry_hosts_entry` | Opsiyonel: Harbor DNS'te cozulmuyorsa `"IP FQDN"` |
| 7 | `inventory/client_tarball/group_vars/all.yml` | `ansible_user`, `ansible_ssh_private_key_file` | SSH kullanicisi ve anahtari |
| 8 | `inventory/client_tarball/files/registries.yaml` | `endpoint`, `configs` altindaki host | Harbor adresi |
| 9 | `inventory/client_tarball/files/registries.yaml` | `rewrite` (`dockerhub/$1`) | Harbor'daki Docker Hub proxy cache proje adi |
| 10 | `inventory/client_tarball/files/registries.yaml` | `username`, `password`, `tls` | Harbor kullanici/sifre, sertifika ayari |
| 11 | `inventory/client_tarball/group_vars/rke2_servers.yml` | `tls-san` | Opsiyonel: LB/VIP FQDN'i |
| 12 | `inventory/client_tarball/group_vars/rke2_servers.yml` | `etcd-snapshot-*` | Opsiyonel: yedekleme sikligi/saklama |
| 13 | `inventory/client_tarball/files/audit-policy.yaml` | - | Audit policy (hazir, gerekirse duzenlenir) |
| 14 | `client/upgrade_plan/server-plan-*.yaml` | `version` | Sadece upgrade yapilacaksa: hedef surum |
| 15 | `client/rancher/rancher-values.yaml` | `hostname`, `bootstrapPassword` | Sadece Rancher kurulacaksa |

> Dosyalarda **gercek sifre/anahtar commit etmeyin**; repo public'tir.

---

### 1. Clone the Repository

```bash
git clone https://github.com/hepapi/rke2-ansible-proxy.git
```


### 2. Prepare the RKE2 Tarball

Navigate to the `client` directory and run the `tarball.sh` script to download the RKE2 tarball:

```bash
cd client
bash tarball.sh
```

> **Note:**  
> The downloaded tarball path will be required later in the `all.yaml` configuration.


### 3. Prepare Ansible Inventory and Configuration

Navigate to the Ansible directory:

```bash
cd ../rke2-ansible
```

Before running the Ansible playbook, update the following configuration files.


> Tum dosyalar `inventory/client_tarball/` altindadir. `# DEĞİŞTİR` ile isaretli degerler ortama gore doldurulmalidir.
> Linux paketleri artik offline RPM olarak dagitilmaz. Sunucularda dnf proxy'si OS seviyesinde (`/etc/dnf/dnf.conf`) tanimli olmalidir.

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
  node-taint:
    - "CriticalAddonsOnly=true:NoExecute"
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

- `node-taint`: Master'lara sadece RKE2 sistem bilesenleri gider; uygulamalar worker'larda calisir. Sadece node ilk katilirken uygulanir, sonradan eklemek icin `kubectl taint nodes <node> CriticalAddonsOnly=true:NoExecute`.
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

registry_hosts_entry: ""                 # DEĞİŞTİR (opsiyonel): Harbor DNS'te cozulmuyorsa "IP FQDN"

ansible_user: "<SSH_USER>"                              # DEĞİŞTİR
ansible_ssh_private_key_file: "/path/to/<SSH_KEY>.pem"  # DEĞİŞTİR
ansible_python_interpreter: "/usr/bin/python3"

cluster_rke2_config:
  selinux: false
```

- **nftables modu** ([RKE2 docs](https://docs.rke2.io/networking/basic_network_options)). Sadece **v1.34.10+, v1.35.7+, v1.36.3+** surumlerde desteklenir:
  - kube-proxy: `group_vars/all.yml` → `cluster_rke2_config.kube-proxy-arg: [proxy-mode=nftables]` (server + agent)
  - Calico: `pre_deploy_manifests/rke2-calico-config.yaml`

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-calico
  namespace: kube-system
spec:
  valuesContent: |-
    installation:
      calicoNetwork:
        linuxDataplane: Nftables
        # hostPorts: Disabled   # hostPort kullanilmayacaksa (portmap plugin iptables ister)
```

  Bu klasordeki manifestler ilk server ayaga kalkarken `server/manifests` altina kopyalanir (`rke2_manifest_config_directory`).

---

### 4. Erisim Testleri (Kurulum Oncesi)

Playbook'u calistirmadan once asagidaki testlerin **hepsi** basarili olmalidir.
Komutlar `rke2-ansible` dizininden calistirilir. `-b` (sudo) kullanan komutlardaki `-K`, sudo sifresini bir kez sorar
(kullanicida sifresiz sudo varsa `-K` kaldirilabilir):

```bash
cd rke2-ansible
export INV=inventory/client_tarball/hosts.yml
export HARBOR=harbor.example.com      # DEĞİŞTİR: Harbor adresi
```

**4.1 Inventory ve playbook kontrolu (kontrol makinesi)**

```bash
ansible-inventory -i $INV --graph                         # rke2_servers / rke2_agents gruplari dogru mu
ansible-playbook -i $INV site.yml --syntax-check          # syntax hatasi olmamali
ls -l <rke2_install_local_tarball_path>                   # tarball kontrol makinesinde var mi
```

**4.2 SSH ve sudo erisimi**

```bash
ansible all -i $INV -m ping                               # beklenen: "pong"
ansible all -i $INV -b -K -m command -a "id -u"              # beklenen: 0 (sudo calisiyor)
```

**4.3 Isletim sistemi ve kaynaklar**

```bash
ansible all -i $INV -m setup -a "filter=ansible_distribution*"   # RHEL/Rocky 8-9 beklenir
ansible all -i $INV -m command -a "hostname"                     # hostname'ler benzersiz olmali
ansible all -i $INV -m shell -a "nproc; free -g | grep Mem; df -h / /var | tail -n +2"
ansible all -i $INV -m command -a "timedatectl show -p NTPSynchronized --value"   # beklenen: yes
```

**4.4 Proxy uzerinden paket deposu erisimi (dnf)**

```bash
ansible all -i $INV -b -K -m command -a "dnf -q makecache"                  # hata vermemeli
ansible all -i $INV -m command -a "iptables --version"                   # kuruluysa "(nf_tables)" gorulmeli
```

> dnf proxy'si yoksa sunucuda `/etc/dnf/dnf.conf` dosyasina `proxy=http://<PROXY_HOST>:<PROXY_PORT>` eklenmelidir.

**4.5 Harbor erisimi (containerd proxy KULLANMAZ, dogrudan erismeli)**

```bash
ansible all -i $INV -m command -a "getent hosts $HARBOR"                 # DNS cozulmeli
ansible all -i $INV -m shell -a "curl -sS -o /dev/null -w '%{http_code}\n' --noproxy '*' https://$HARBOR/v2/"
# beklenen: 401 veya 200 (000 ise erisim/sertifika sorunu var)
ansible all -i $INV -m shell -a "curl -sS -o /dev/null -w '%{http_code}\n' --noproxy '*' -u '<HARBOR_USER>:<HARBOR_PASSWORD>' https://$HARBOR/api/v2.0/projects/dockerhub"
# beklenen: 200 (dockerhub proxy cache projesi var ve kullanici erisebiliyor)
```

> Sertifika hatasi (`curl: (60)`) aliniyorsa Harbor CA'si sunuculara eklenmeli ya da
> `registries.yaml` icinde `ca_file` tanimlanmali.

**4.6 Node'lar arasi erisim ve firewall**

```bash
ansible all -i $INV -m shell -a "systemctl is-active firewalld || true"   # inactive/active; playbook firewalld'yi kapatir (rke2_ignore_firewalld: false)
ansible all -i $INV -m shell -a "for h in {{ groups['all'] | join(' ') }}; do ping -c1 -W2 \$h >/dev/null && echo \$h ok || echo \$h FAIL; done"
# IP listesi inventory'den otomatik gelir; her node tum IP'ler icin "ok" yazmali
```

> Gerekli portlar: 6443, 9345 (agent → server), 2379-2380 (server ↔ server), 10250 (tum node'lar),
> Calico icin 179/TCP (BGP), 4789/UDP (VXLAN), 5473/TCP (Typha).

### 5. Run the Ansible Playbook

Install RKE2 on all nodes:

```bash
ansible-playbook site.yml -i inventory/client_tarball/hosts.yml -b -K
```


### 6. Post-Installation Setup (Master Node)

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

6. Kurulum sonrasi dogrulama (kontrol makinesinden):

```bash
ansible rke2_servers -i $INV -b -K -m shell -a "/var/lib/rancher/rke2/bin/kubectl --kubeconfig /etc/rancher/rke2/rke2.yaml get nodes -o wide"
ansible all -i $INV -b -K -m shell -a "systemctl is-active rke2-server rke2-agent 2>/dev/null | grep -w active"
ansible all -i $INV -b -K -m shell -a "/var/lib/rancher/rke2/bin/crictl --runtime-endpoint unix:///run/k3s/containerd/containerd.sock pull docker.io/library/busybox:latest"
# Harbor mirror calisiyor mu: imaj cekilmeli ve Harbor'da dockerhub/library/busybox gorunmeli
ansible rke2_servers -i $INV -b -K -m shell -a "tail -n 3 /var/lib/rancher/rke2/server/logs/audit.log"
# audit log JSON formatinda yaziliyor olmali
ansible rke2_servers -i $INV -b -K -m shell -a "/var/lib/rancher/rke2/bin/kubectl --kubeconfig /etc/rancher/rke2/rke2.yaml get pods -A | grep -i calico"
ansible rke2_servers -i $INV -b -K -m shell -a "/var/lib/rancher/rke2/bin/kubectl --kubeconfig /etc/rancher/rke2/rke2.yaml get installation default -o jsonpath='{.spec.calicoNetwork.linuxDataplane}'"
# beklenen: Nftables
ansible all -i $INV -b -K -m shell -a "nft list tables | grep -E 'kube-proxy|calico'"
# beklenen: "table ip kube-proxy" ve calico tablolari
```

### 7. Accessing the Cluster from a Bastion Host 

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

## 2. Rancher Deployment

- [📄 Install Rancher](https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/install-upgrade-on-a-kubernetes-cluster) 

### 1. Add the Rancher Helm Repository

- On the bastion machine (through the proxy):

```bash
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update
```

### 2. Creating a Namespace for Rancher

```bash
kubectl create namespace cattle-system
```

### 3. Validating Certificates 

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

### 4. Preparing the Certificate File

- Rename the fullchain file to `cacerts.pem:`

```bash
mv fullchain.pem cacerts.pem
```

### 5. Creating TLS Secrets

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

### 6. Preparing Rancher Values File (ranchervalues.yaml)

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
auditLog:
  destination: sidecar
  hostPath: /var/log/rancher/audit/
  level: 2
  maxAge: 1
  maxBackup: 1
  maxSize: 100
```

**Not**: The `bootstrapPassword` field is the initial password you will use to log into Rancher UI.

### 7. Deploying Rancher with Helm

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

### 8. Verifying Ingress

- Verify that the ingress resource has been created:

```bash
kubectl -n cattle-system get ing
```

- You should see an ingress object pointing to the three master nodes.

### 9. Accessing Rancher UI

- Open your browser and navigate to:

```text
https://rke-nonprod.example.com
```

- After logging in with the `bootstrapPassword`, you will access the Rancher UI.

### 10. Testing Node Reboots

- To ensure that everything works correctly, you can reboot your nodes and check if Rancher and the ingress controller stay healthy:


```bash
sudo reboot
```

- After rebooting the nodes, verify that you can still access the Rancher UI.


### 11. Adding CA Certificate to Downstream Clusters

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

### 12. Importing Existing Clusters via Rancher UI

- Login to Rancher UI

```bash
https://<YourRancherFQDNName>
```

- From the left-hand menu, go to: `Cluster Management` click `Create`and `Import Existing` and enter a `Cluster Name` (Example: dev-cluster). This is the display name that Rancher will use.

- Rancher will generate a kubectl apply command, for example:

```bash
kubectl apply -f https://<YourRancherFQDNName>/v3/import/xxxx.yaml
```

### 13. Running the Import Command on Downstream Cluster

- On the downstream cluster’s bastion or management node, run the generated command:

```bash
kubectl apply -f https://<YourRancherFQDNName>/v3/import/xxxx.yaml
```

- This deploys the Rancher agent pods, which connect back to Rancher.
- Return to Rancher UI and verify that the cluster status changes to Active.




## 3. NFS Installation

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

```

- If the mount is successful, you should be able to write files under /mnt/test-nfs

- Unmount path

```bash
sudo umount -l /mnt/test-nfs
```
  

### 3. Add the Helm Repository

- [📄 NFS Helm Chart](https://artifacthub.io/packages/helm/nfs-subdir-external-provisioner/nfs-subdir-external-provisioner)

```bash
helm repo add nfs-subdir-external-provisioner https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/
helm repo update
```

> **Not:** Cluster imajlari containerd tarafindan Harbor uzerinden cekilir. Docker Hub disindaki
> registry'ler (`quay.io`, `registry.k8s.io`, `docker.elastic.co`) icin Harbor'da
> ayri proxy cache projesi acilmali ve `inventory/client_tarball/files/registries.yaml` dosyasina
> ilgili mirror eklenmelidir (dosyada yorum satiri olarak ornekleri var).
> `cr.fluentbit.io` Docker Hub'in onyuzudur; ayri proje gerekmez, mirror'i `dockerhub/$1` rewrite ile eklemek yeterlidir.

### 4. Prepare values.yaml

```bash
mkdir nfs
vi values.yaml
```

```yaml
nfs:
  server: <NFS_SERVER>    # DEĞİŞTİR: NFS IP/FQDN
  path: <NFS_PATH>        # DEĞİŞTİR: NFS export path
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

### 5. Pull Required Image (Manual Check)

```bash
sudo /var/lib/rancher/rke2/bin/crictl --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
  pull registry.k8s.io/sig-storage/nfs-subdir-external-provisioner:v4.0.2
```
**Not:**  If network is slow, the pod may fall into `ErrImagePull`.

### 6. Deploy NFS Subdir External Provisioner with Helm

```bash
helm install nfs-subdir-external-provisioner nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
    --values values.yaml \
    -n nfs-subdir-external-provisioner --create-namespace
```

### 7. Verify Deployment

```bash
watch kubectl get pods -n nfs-subdir-external-provisioner
```
- Expected:

```bash
                                            READY   STATUS    RESTARTS   AGE
nfs-client-provisioner-7d8b6fc8f7-nxcv      1/1     Running   0          1m
```

```bash
kubectl get storageclass
```

### 8. Create Test PVC and Pod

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


## 4. Installing kube-prometheus-stack to RKE2 Cluster

This section describes how to deploy the **kube-prometheus-stack** on the RKE2 cluster using Helm.

---

### 1. Add the Helm Repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

---

### 2. Prepare Custom `values.yaml`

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

### 3. Install kube-prometheus-stack with Helm

Create a namespace and install the chart:

```bash
kubectl create namespace monitoring

helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f values.yaml
```

---

### 4. Verify the Installation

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

### 5. Access the Dashboards

* **Grafana**:
  Visit `https://grafana.example.com` in your browser.
  Default credentials are `admin / <empty_password>` unless changed.

* **Prometheus**:
  Visit `https://prometheus.example.com`


## 5. Installing Elasticserch, Kibana and Fluenbit


- This section walks you through setting up Elasticsearch, Kibana, and Fluent Bit using Helm charts.

### 1. Add Helm Repositories

```bash
helm repo add elastic https://helm.elastic.co
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update
```

> **Not:** Cluster imajlari containerd tarafindan Harbor uzerinden cekilir. Docker Hub disindaki
> registry'ler (`quay.io`, `registry.k8s.io`, `docker.elastic.co`) icin Harbor'da
> ayri proxy cache projesi acilmali ve `inventory/client_tarball/files/registries.yaml` dosyasina
> ilgili mirror eklenmelidir (dosyada yorum satiri olarak ornekleri var).
> `cr.fluentbit.io` Docker Hub'in onyuzudur; ayri proje gerekmez, mirror'i `dockerhub/$1` rewrite ile eklemek yeterlidir.

### 2. Copy Deployment Files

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


### 3. Install Elasticsearch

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

### 4. Install Kibana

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

### 5. Accessing Kibana (Without Ingress)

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

### 6. Install Fluent Bit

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

### 7. Create Index Pattern in Kibana UI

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


