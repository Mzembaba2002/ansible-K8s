# Procédure d'installation de Kubernetes

Cette procédure décrit l'installation complète du cluster, étape par étape. Pour chaque étape, on donne la commande manuelle équivalente et le rôle Ansible qui l'automatise.

**Choix imposés par la consigne :** installation avec **kubeadm**, runtime **containerd**, réseau **Calico**.

## 0. Prérequis

| Élément | Valeur |
|---|---|
| Nœuds | 3 VM CentOS Stream 10 (1 master, 2 workers) |
| Ressources | master : 2 CPU et 4 Go de RAM conseillés ; workers : 2 CPU et 2 Go de RAM minimum |
| Réseau | les 3 VM sur le même réseau `192.168.133.0/24`, IP fixes |
| Contrôleur | Ubuntu (WSL) avec Ansible installé |
| Accès | SSH root par clé depuis le contrôleur |

## 1. Préparer le contrôleur et les clés SSH

```bash
sudo apt update && sudo apt install -y ansible
ssh-keygen -t ed25519 -C "ansible-k8s"
ssh-copy-id root@192.168.133.150
ssh-copy-id root@192.168.133.151
ssh-copy-id root@192.168.133.152
ansible all -m ping
```

La clé privée reste sur le contrôleur ; la clé publique est ajoutée à `/root/.ssh/authorized_keys` de chaque nœud.

## 2. Préparer le système (rôle `common`)

### 2.1 Noms d'hôtes

```bash
hostnamectl set-hostname k8s-master      # idem k8s-worker1, k8s-worker2
cat >> /etc/hosts <<EOF
192.168.133.150 k8s-master
192.168.133.151 k8s-worker1
192.168.133.152 k8s-worker2
EOF
```

### 2.2 Désactiver le swap

Le kubelet refuse de démarrer si le swap est actif.

```bash
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab
touch /etc/systemd/zram-generator.conf     # CentOS Stream 10 : désactive le swap zram
```

### 2.3 SELinux en mode permissive

```bash
setenforce 0
sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config
```

### 2.4 Modules noyau et paramètres réseau

```bash
cat > /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
modprobe overlay
modprobe br_netfilter

cat > /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system
```

- `overlay` : système de fichiers utilisé par les conteneurs.
- `br_netfilter` + `bridge-nf-call-iptables` : le trafic des bridges passe par les règles du pare-feu.
- `ip_forward` : le nœud peut router les paquets des pods.

### 2.5 NetworkManager

```bash
cat > /etc/NetworkManager/conf.d/calico.conf <<EOF
[keyfile]
unmanaged-devices=interface-name:cali*;interface-name:tunl*;interface-name:vxlan.calico;interface-name:vxlan-v6.calico;interface-name:wireguard.cali;interface-name:wg-v6.cali
EOF
systemctl reload NetworkManager
```

Sans cela, NetworkManager peut modifier les interfaces créées par Calico.

## 3. Configurer le pare-feu (rôle `firewall`)

```bash
# Tous les nœuds
firewall-cmd --permanent --add-port={179/tcp,4789/udp,5473/tcp,10250/tcp,30000-32767/tcp}
firewall-cmd --permanent --zone=trusted --add-source=10.244.0.0/16
firewall-cmd --permanent --add-masquerade

# Master uniquement
firewall-cmd --permanent --add-port={6443/tcp,2379-2380/tcp,10257/tcp,10259/tcp}

firewall-cmd --reload
```

| Port / règle | Service |
|---|---|
| 6443/tcp | API server Kubernetes |
| 2379-2380/tcp | etcd |
| 10250/tcp | API du kubelet (`kubectl exec`, `kubectl logs`) |
| 10257/tcp, 10259/tcp | controller-manager, scheduler |
| 179/tcp | BGP (Calico) |
| 4789/udp | VXLAN (Calico) |
| 5473/tcp | Typha (Calico) |
| 30000-32767/tcp | Services NodePort |
| `10.244.0.0/16` en zone trusted | trafic des pods autorisé |
| masquerade | NAT du trafic sortant des pods |

> **Point clé du projet :** ouvrir les ports ne suffit pas. Sans la zone trusted et le masquerade, les pods de deux nœuds différents ne communiquent pas (voir `03-tests-et-depannage.md`).

## 4. Installer containerd (rôle `containerd`)

```bash
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
dnf install -y containerd.io
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl enable --now containerd
systemctl restart containerd
```

`SystemdCgroup = true` aligne containerd sur le gestionnaire de cgroups de systemd, utilisé aussi par le kubelet. Version installée : **containerd 2.4.2**.

## 5. Installer kubeadm, kubelet et kubectl (rôle `kubernetes`)

```bash
cat > /etc/yum.repos.d/kubernetes.repo <<EOF
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF
dnf install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
systemctl enable kubelet
```

La ligne `exclude` empêche une mise à jour accidentelle de Kubernetes par un simple `dnf update`. Version installée : **v1.37.3**.

## 6. Initialiser le master (rôle `master`)

```bash
kubeadm init \
  --apiserver-advertise-address=192.168.133.150 \
  --pod-network-cidr=10.244.0.0/16

mkdir -p /root/.kube
cp /etc/kubernetes/admin.conf /root/.kube/config
```

À ce stade, le master est `NotReady` : il manque le réseau des pods (CNI).

## 7. Installer Calico (rôle `master`)

Installation par le **Tigera Operator** :

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/v3_projectcalico_org.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/tigera-operator.yaml
kubectl create -f /root/calico-custom-resources.yaml
```

Contenu de `calico-custom-resources.yaml` :

```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    nodeAddressAutodetectionV4:
      kubernetes: NodeInternalIP
    ipPools:
      - name: default-ipv4-ippool
        blockSize: 26
        cidr: 10.244.0.0/16
        encapsulation: VXLAN
        natOutgoing: Enabled
        nodeSelector: all()
```

- `cidr` doit être identique au `--pod-network-cidr` de `kubeadm init`.
- `VXLAN` : le trafic entre pods de nœuds différents est encapsulé dans un tunnel VXLAN (port 4789/udp).
- `NodeInternalIP` : Calico utilise l'IP du nœud connue de Kubernetes, ce qui évite de choisir une mauvaise interface (ex. carte NAT).

Suivi de l'installation :

```bash
kubectl get pods -n calico-system -w
kubectl get tigerastatus
```

## 8. Joindre les workers (rôle `workers`)

Sur le master, générer la commande :

```bash
kubeadm token create --print-join-command
```

Sur chaque worker, exécuter la commande obtenue :

```bash
kubeadm join 192.168.133.150:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

Avec Ansible, la commande est générée sur le master, enregistrée dans une variable (`master_join_command`) et lue par les workers via `hostvars`.

## 9. Vérifier

```bash
kubectl get nodes -o wide
kubectl get pods -n calico-system -o wide
```

Ou automatiquement :

```bash
ansible-playbook verify.yml
```

Résultat obtenu :

| Nœud | État | Version | IP | Runtime |
|---|---|---|---|---|
| k8s-master | Ready (control-plane) | v1.37.3 | 192.168.133.150 | containerd 2.4.2 |
| k8s-worker1 | Ready | v1.37.3 | 192.168.133.151 | containerd 2.4.2 |
| k8s-worker2 | Ready | v1.37.3 | 192.168.133.152 | containerd 2.4.2 |
