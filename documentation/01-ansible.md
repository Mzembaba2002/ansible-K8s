# Documentation Ansible du projet

Ce document explique le fonctionnement d'Ansible dans le projet `ansible-K8s` : l'architecture, chaque fichier et chaque rôle, et les commandes utiles.

## 1. Qu'est-ce qu'Ansible ?

Ansible est un outil d'automatisation de la configuration (« Infrastructure as Code »). Il décrit l'état voulu des serveurs dans des fichiers YAML et l'applique à distance.

| Caractéristique | Ce que ça veut dire dans le projet |
|---|---|
| **Sans agent** | Rien n'est installé sur les nœuds. Ansible se connecte en SSH et exécute des modules Python, puis les supprime. |
| **Déclaratif** | On décrit le résultat attendu (« le port 6443 est ouvert »), pas la suite de commandes. |
| **Idempotent** | Relancer un playbook ne refait pas ce qui est déjà en place. Une 2e exécution donne `changed=0`. |
| **Push** | Le contrôleur pousse la configuration vers les nœuds, au moment où on lance le playbook. |

## 2. Architecture

```
          Contrôleur Ansible (Ubuntu / WSL, DESKTOP-8US3DKA)
                     │  SSH + clé ed25519 (utilisateur root)
     ┌───────────────┼────────────────┐
     ▼               ▼                ▼
 k8s-master      k8s-worker1      k8s-worker2
192.168.133.150 192.168.133.151  192.168.133.152
```

Les 3 nœuds sont des VM CentOS Stream 10. Le contrôleur n'est pas un nœud du cluster.

## 3. Les fichiers du projet

### 3.1 `ansible.cfg`

Configuration locale d'Ansible, lue automatiquement quand on lance une commande depuis le dossier du projet.

| Paramètre | Rôle |
|---|---|
| `inventory = ./inventory/hosts.ini` | Plus besoin de `-i` à chaque commande |
| `roles_path = ./roles` | Emplacement des rôles |
| `host_key_checking = False` | Pas de question « yes/no » à la première connexion SSH (lab uniquement) |
| `pipelining = True` | Moins de connexions SSH, exécution plus rapide |

### 3.2 `inventory/hosts.ini`

L'inventaire liste les machines et les range en groupes.

| Groupe | Membres | Utilisé par |
|---|---|---|
| `master` | k8s-master | rôle `master`, ports du control plane |
| `workers` | k8s-worker1, k8s-worker2 | rôle `workers` |
| `k8s_cluster` | les deux groupes ci-dessus | rôles communs à tous les nœuds |

Les variables `ansible_user=root` et `ansible_python_interpreter=/usr/bin/python3` s'appliquent à tout le groupe `k8s_cluster`.

### 3.3 `group_vars/all.yml`

Toutes les valeurs modifiables sont centralisées ici. Pour changer de version ou de réseau, on modifie ce fichier sans toucher aux rôles.

| Variable | Valeur | Usage |
|---|---|---|
| `k8s_version` | `1.37` | Dépôt pkgs.k8s.io |
| `pod_network_cidr` | `10.244.0.0/16` | `kubeadm init`, Calico, zone trusted du pare-feu |
| `calico_version` | `v3.33.1` | Manifestes Calico (nouvelle installation uniquement) |
| `calico_encapsulation` | `VXLAN` | Mode réseau de Calico |
| `firewall_common_ports` | 179, 4789, 5473, 10250, 30000-32767 | Ports ouverts sur tous les nœuds |
| `firewall_master_ports` | 6443, 2379-2380, 10257, 10259 | Ports ouverts sur le master |

### 3.4 `site.yml` — le playbook principal

Il enchaîne 3 « plays » :

1. **Préparation de tous les nœuds** (`k8s_cluster`) : rôles `common`, `firewall`, `containerd`, `kubernetes`.
2. **Initialisation du master** (`master`) : rôle `master`.
3. **Ajout des workers** (`workers`) : rôle `workers`.

L'ordre compte : les workers ne peuvent rejoindre le cluster qu'une fois le master initialisé et la commande de jonction générée.

### 3.5 `verify.yml` — le playbook de vérification

Exécuté sur le master, il :
1. attend que tous les nœuds soient `Ready` (`kubectl wait`, 5 min max) ;
2. affiche les nœuds et les pods Calico ;
3. crée un déploiement nginx de 2 réplicas exposé en NodePort (s'il n'existe pas) ;
4. teste l'accès HTTP à nginx sur chaque worker avec le module `uri` ;
5. échoue si la page « Welcome to nginx » n'est pas reçue.

### 3.6 `requirements.yml`

Collections Ansible utilisées en plus du cœur : `ansible.posix` (modules `firewalld`, `selinux`, `sysctl`) et `community.general` (module `modprobe`).

## 4. Les rôles

| Rôle | Cible | Tâches principales |
|---|---|---|
| `common` | tous | nom d'hôte, `/etc/hosts`, paquets de base, swap désactivé (fstab + zram), SELinux permissive, modules `overlay` et `br_netfilter`, sysctl réseau, NetworkManager ignore les interfaces Calico |
| `firewall` | tous | firewalld actif, ports ouverts, réseau des pods en zone `trusted`, masquerade |
| `containerd` | tous | dépôt Docker, paquet `containerd.io`, configuration par défaut, `SystemdCgroup = true` |
| `kubernetes` | tous | dépôt pkgs.k8s.io v1.37, kubelet, kubeadm, kubectl, kubelet activé |
| `master` | master | `kubeadm init`, kubeconfig de root, attente de l'API, installation de Calico, génération de la commande `kubeadm join` |
| `workers` | workers | exécution de la commande `kubeadm join` récupérée sur le master |

### Handlers

| Handler | Déclenché par | Action |
|---|---|---|
| `Recharger NetworkManager` | fichier `calico.conf` modifié | `systemctl reload NetworkManager` |
| `Redémarrer containerd` | `config.toml` modifié | `systemctl restart containerd` |

Un handler ne s'exécute qu'une fois, à la fin du play, et seulement si une tâche l'a notifié.

### Templates (Jinja2)

| Template | Fichier généré | Contenu |
|---|---|---|
| `common/templates/hosts.j2` | `/etc/hosts` | une ligne par nœud de l'inventaire (IP + nom) |
| `master/templates/calico-custom-resources.yaml.j2` | `/root/calico-custom-resources.yaml` | configuration Calico avec le CIDR des pods |

## 5. Comment l'idempotence est garantie

| Étape sensible | Mécanisme |
|---|---|
| `kubeadm init` | `creates: /etc/kubernetes/admin.conf` : ignoré si le cluster existe |
| `kubeadm join` | `creates: /etc/kubernetes/kubelet.conf` : ignoré si le nœud a déjà rejoint |
| Installation de Calico | test `kubectl get installation default` avant d'installer |
| Config containerd | `creates: /etc/containerd/config.toml` |
| Commandes de lecture | `changed_when: false` pour ne pas fausser le bilan |

Résultat mesuré : 2e exécution de `site.yml` → `changed=0`, `failed=0` sur les 3 nœuds.

## 6. Aide-mémoire des commandes

```bash
# Tester la connexion à tous les nœuds
ansible all -m ping

# Vérifier la syntaxe
ansible-playbook site.yml --syntax-check

# Voir les tâches qui seront exécutées
ansible-playbook site.yml --list-tasks

# Déployer
ansible-playbook site.yml

# Limiter à un nœud
ansible-playbook site.yml --limit k8s-worker2

# Vérifier le cluster
ansible-playbook verify.yml

# Commande ponctuelle (ad hoc) sur un groupe
ansible workers -m shell -a "firewall-cmd --list-all"
```
