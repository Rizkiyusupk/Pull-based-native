jika sebelumnya saya hanya membangun infrastructure push based sekarang saya akan membangun pull based menggunakan argo cd,karena rasa penasaran saya yang selalu bergejolak dan muncul saya
akhirnya memutuskan untuk belajar untuk membangun pull based dan memutuskan untuk menggunakan argo cd sebagai toolsnya,oke langsung saja masuk ke pembahaasanya

![vusbbra](/asset/as.png)



| Node        | CPU     | RAM  | Storage | Network                                             |
|-------------|---------|------|---------|---------------------------------------------------- |
| **Master-cluster-Jakarta**  | 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Worker 1-cluster-Jakarta**| 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Worker 2-cluster-Jakarta**| 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Master-cluster-Bandung**  | 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Worker 1-cluster-Bandung**| 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Worker 2-Cluster-Bandung**| 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Jenkins**                 | 7 cores | 7GB  | 240GB   |                Wlan                 |

### STRUCTURE FOLDER 

Ada dua config folder yang pertama untuk provisioning node,yang kedua itu untuk provsioning k8s dan yang terakhir untuk cluster side  alertmanager yang pertama terlebih 
dahulu

```
terraform-setup/
├── .terraform/
├── compute.tf
├── main.tf
├── prep-vm.tf
├── compute-cluster-2.tf
├── prep-2.tf
```

lalu yang kedua

```
k8s/
├── ansible.cfg
├── inventory
├── playbook-allow-port-native.yaml
├── playbook-ip-native.yaml
├── playbook-join-native.yaml
├── playbook-kubernetes-native.yaml
├── playbook-pkg-native.yaml
├── playbook-swap-native.yaml
├── playbook-config-native.yaml
├── argocd-native.yaml
├── service-account.yaml
├── clusterrole.yaml
├── role-binding.yaml
```


### Tools

- **Wsl** : v0.2.1
- **Terraform** : v1.15.8
- **OS Laptop 1** : Windows 11 Pro
- **OS WSL2 Subsystem** : Ubuntu 24.04 LTS
- **OS Ubuntu VM (K8s Nodes)** : 24.04 LTS
- **OS Ubuntu Jenkins Node (Bare Metal)** : 25.04
- **Kubernetes** : 1.28
- **Containerd** : 2.2.4
- **Java** : 21
- **Docker** : v29.1.3
- **Ansible** : v2.16+
- **Jenkins** : 2.56
- **Network** : Flannel
- **ArgoCD** : v3.5.x
- **GitLab** : SaaS
- **Ngrok** 

### Reasoning

Kenapa saya memutuskan untuk membuat pull based infrastructure?karena saya ingin sekali bereksperimen dan memiliki rasa penasaran karena ingin tahu cara kerja dari infrastructure pull 
based yang tadinya push based,dan di sisi lain saya bosan karena terus menerus membuat push based infrastructure,yang terakhir saya ingin mengasah skill saya juga dengan menantang diri 
saya mengenal hal baru atau teknologi baru

### prerequisites
Untuk syarat sebelum masuk ke projek ini ada beberapa kondisi yang harus di cek apakah sudah memenuhi atau belum
- **K8S**      : Kubernetes sudah harus terinstall di kedua cluster
- **LAPTOP 2** : Laptop sudah harus terinstall jenkins (Berperan sebagai Ci) dan Terrform
- **WSL**      : Di wsll yang berjalan di laptop 1 sudah terinstall KVM/QEMU
- **CLUSTER**  : 2 (Jakarta dan Bandung)
- **NODE**     : 6 Node (masing-masing 3 node untuk setiap cluster)

Untuk melihat full project dasar dari project ini itu silahkan baca [ini](https://rizkiyusupk.github.io/devops/kubernetes/linux/server/iac/infrastructure/kvm/) baca 
sampai instalasi dari k8s selesai,lalu untuk scaling ke dua cluster baca di case studies [disini](https://rizkiyusupk.github.io/case-studies/scale-nodes/) baca sampai 
proses provisioning cluster kedua selesai

untuk full docs pembuatan ada [disini](https://rizkiyusupk.github.io/devops/clouds/linux/server/iac/infrastructure/pull-based1/)
