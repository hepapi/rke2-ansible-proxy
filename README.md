# rke2-ansible-proxy

[rancherfederal/rke2-ansible](https://github.com/rancherfederal/rke2-ansible) (main, v2.1.0+) tabanli RKE2 kurulumu.
Sunucularin internete proxy uzerinden ciktigi, imajlarin Harbor (Docker Hub proxy cache) uzerinden cekildigi ortamlar icindir.

## Upstream'e gore farklar
- `roles/rke2/tasks/pre_customer.yml`: ulimit, sysctl, swap kapatma, br_netfilter, opsiyonel `/etc/hosts` kaydi.
- `inventory/client_tarball`: Calico CNI + kube-proxy nftables modu (RKE2 >= v1.34.10 / v1.35.7 / v1.36.3), Harbor `dockerhub` proxy mirror'i, audit policy + audit log ayarlari.

## Kurulum oncesi
`rke2-ansible/inventory/client_tarball/` altinda `# DEĞİŞTİR` ile isaretli tum degerleri doldurun:
- `hosts.yml`: sunucu IP'leri ve node isimleri
- `group_vars/all.yml`: RKE2 tarball yolu/versiyonu, proxy, SSH kullanici/anahtar
- `files/registries.yaml`: Harbor adresi, proje adi, kullanici/sifre

Ayrintili adimlar: [client-readme/client-readme.md](client-readme/client-readme.md)

```
cd rke2-ansible && ansible-playbook site.yml -i inventory/client_tarball/hosts.yml -b -K
```
