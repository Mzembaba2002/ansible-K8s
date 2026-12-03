# ansible-K8s — Déploiement d'un cluster Kubernetes avec Ansible

Projet d'évaluation — Master 2 Réseaux et Systèmes Informatiques, Institut Supérieur d'Informatique (ISI).

Réalisé par **Fardati MZEMBABA** — Enseignant : **M. Matar DIOP** — Décembre 2026.

Déploiement automatisé d'un cluster Kubernetes de 3 nœuds (1 master, 2 workers) sous CentOS Stream 10, entièrement configuré avec Ansible.

## Architecture

| Nœud | Rôle | IP |
|---|---|---|
| k8s-master | Control plane | 192.168.133.150 |
| k8s-worker1 | Worker | 192.168.133.151 |
| k8s-worker2 | Worker | 192.168.133.152 |

Le contrôleur Ansible est une machine Ubuntu (WSL) qui se connecte en SSH aux 3 nœuds par clé (ed25519).

| Composant | Choix |
|---|---|
| OS | CentOS Stream 10 |
| Installation Kubernetes | kubeadm (v1.37) |
| Runtime de conteneurs (CRI) | containerd (driver cgroup systemd) |
| Réseau (CNI) | Calico via Tigera Operator, pods en 10.244.0.0/16, encapsulation VXLAN |
| Pare-feu | firewalld actif, ports ouverts au strict nécessaire |

## Structure du projet

```
ansible-K8s/
├── ansible.cfg              # Configuration Ansible (inventaire, rôles)
├── inventory/hosts.ini      # Inventaire : groupes master / workers / k8s_cluster
├── group_vars/all.yml       # Variables : versions, CIDR, ports du pare-feu
├── requirements.yml         # Collections Ansible nécessaires
├── site.yml                 # Playbook principal (déploiement complet)
├── verify.yml               # Playbook de vérification du cluster
├── roles/
│   ├── common/              # hostname, /etc/hosts, swap, SELinux, modules, sysctl
│   ├── firewall/            # firewalld : ports + réseau des pods + masquerade
│   ├── containerd/          # Installation et configuration du runtime
│   ├── kubernetes/          # Dépôt pkgs.k8s.io + kubeadm, kubelet, kubectl
│   ├── master/              # kubeadm init + kubeconfig + Calico + jeton de jonction
│   └── workers/             # kubeadm join
├── documentation/           # Documentation détaillée (voir ci-dessous)
└── rapport/captures/        # Captures d'écran des tests
```

## Documentation

| Document | Contenu |
|---|---|
| [01-ansible.md](documentation/01-ansible.md) | Fonctionnement d'Ansible, fichiers, rôles, idempotence, commandes |
| [02-installation-kubernetes.md](documentation/02-installation-kubernetes.md) | Procédure d'installation pas à pas (kubeadm, containerd, Calico) |
| [03-tests-et-depannage.md](documentation/03-tests-et-depannage.md) | Tests de validation, problèmes rencontrés et solutions |

## Procédure

### 1. Préparer le contrôleur Ansible

```bash
sudo apt update && sudo apt install -y ansible
ansible-galaxy collection install -r requirements.yml
```

### 2. Générer et distribuer la paire de clés SSH

```bash
ssh-keygen -t ed25519 -C "ansible-k8s"
ssh-copy-id root@192.168.133.150
ssh-copy-id root@192.168.133.151
ssh-copy-id root@192.168.133.152
```

### 3. Tester la connexion

```bash
ansible all -m ping
```

### 4. Déployer le cluster

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml
```

### 5. Vérifier le cluster

```bash
ansible-playbook verify.yml
```

Le playbook de vérification attend que les 3 nœuds soient `Ready`, affiche les pods Calico, déploie nginx (2 réplicas) exposé en NodePort et teste l'accès HTTP sur chaque worker.

## Idempotence

Le playbook peut être relancé sans risque sur un cluster existant :
- `kubeadm init` ne s'exécute que si `/etc/kubernetes/admin.conf` n'existe pas ;
- `kubeadm join` ne s'exécute que si `/etc/kubernetes/kubelet.conf` n'existe pas ;
- Calico n'est installé que si la ressource `installation default` est absente.

## Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Workers `NotReady` après redémarrage | VM workers éteintes (« Hôte de destination injoignable ») | Démarrer toutes les VM, vérifier avec `ping` et `kubectl get nodes` |
| Pas de communication entre pods de nœuds différents | firewalld bloquait le trafic des pods, même avec les ports Calico ouverts | Ajouter `10.244.0.0/16` à la zone `trusted` + activer le masquerade (rôle `firewall`) |
| kubelet ne démarre pas après redémarrage | CentOS Stream 10 réactive un swap zram au boot | Fichier `/etc/systemd/zram-generator.conf` vide + `swapoff -a` (rôle `common`) |
