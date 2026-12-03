# Tests de validation et dépannage

## 1. Tests de validation

| # | Test | Commande | Résultat obtenu |
|---|---|---|---|
| 1 | État des nœuds | `kubectl get nodes -o wide` | 3 nœuds `Ready` |
| 2 | État de Calico | `kubectl get pods -n calico-system -o wide` | 3 `calico-node` en `1/1 Running` |
| 3 | Ping entre pods de nœuds différents | `kubectl exec test1 -- ping -c 3 10.244.126.5` | 3/3 réponses, 0 % de perte |
| 4 | HTTP entre pods de nœuds différents | `kubectl exec test1 -- wget -qO- 10.244.126.4` | page « Welcome to nginx! » |
| 5 | Accès externe NodePort | `curl http://192.168.133.151:30178` et `.152:30178` | page nginx sur les 2 workers |
| 6 | Navigateur | `http://192.168.133.151:30178` | page nginx affichée |
| 7 | Déploiement Ansible | `ansible-playbook site.yml` | `failed=0` sur les 3 nœuds |
| 8 | Idempotence | 2e `ansible-playbook site.yml` | `changed=0`, `failed=0` |
| 9 | Vérification automatique | `ansible-playbook verify.yml` | `failed=0` |

### Créer les pods de test sur des nœuds précis

```bash
kubectl run test1 --image=busybox --overrides='{"spec":{"nodeName":"k8s-worker1"}}' -- sleep 3600
kubectl run test2 --image=busybox --overrides='{"spec":{"nodeName":"k8s-worker2"}}' -- sleep 3600
kubectl get pods -o wide
kubectl exec test1 -- ping -c 3 <IP_de_test2>
kubectl delete pod test1 test2
```

Placer les pods avec `nodeName` garantit que le test traverse réellement le réseau entre deux nœuds.

## 2. Problèmes rencontrés et solutions

### Problème 1 — Workers `NotReady`

**Symptômes**
- `kubectl get nodes` : master `Ready`, workers `NotReady`.
- Le pod `calico-node` du master en `0/1`.
- `ping 192.168.133.151` depuis le master : « Hôte de destination injoignable ».

**Cause** : les VM workers étaient éteintes après un redémarrage de l'hôte. Le message venant de l'IP du master lui-même indique que la résolution ARP échoue : aucune machine ne répond à cette adresse.

**Solution** : démarrer les VM workers, puis vérifier :

```bash
ping -c 2 192.168.133.151
kubectl get nodes
```

**Leçon** : toujours vérifier les couches basses (VM allumée, réseau) avant de chercher un problème Kubernetes ou Calico.

### Problème 2 — Pas de communication entre pods de nœuds différents

**Symptômes**
- Tous les pods Calico `Running`, nœuds `Ready`.
- Ping entre un pod du worker1 et un pod du worker2 : 100 % de perte.

**Diagnostic** : test en coupant temporairement firewalld sur les deux workers :

```bash
ssh root@192.168.133.151 "systemctl stop firewalld"
ssh root@192.168.133.152 "systemctl stop firewalld"
kubectl exec test1 -- ping -c 3 10.244.126.5    # → 0 % de perte
```

Le pare-feu était bien la cause.

**Cause** : les ports Calico (179, 4789, 5473) étaient déjà ouverts, mais firewalld bloquait le **trafic transféré** dont la source est une IP de pod (`10.244.x.x`), car ce réseau n'était autorisé dans aucune zone.

**Solution** (pare-feu réactivé) :

```bash
firewall-cmd --permanent --zone=trusted --add-source=10.244.0.0/16
firewall-cmd --permanent --add-masquerade
firewall-cmd --reload
```

Résultat : ping et HTTP entre pods fonctionnels **avec le pare-feu actif**. Correction intégrée au rôle `firewall`.

**Leçon** : désactiver le pare-feu sert à diagnostiquer, jamais de solution finale. On le rallume avec uniquement les règles nécessaires.

### Problème 3 — Swap réactivé au redémarrage

**Cause** : CentOS Stream 10 peut créer un swap en mémoire (zram) à chaque démarrage, même si `swapoff -a` a été fait.

**Solution** : fichier vide `/etc/systemd/zram-generator.conf`, swap commenté dans `/etc/fstab` (rôle `common`).

```bash
swapon --show      # doit ne rien afficher
```

### Problème 4 — Accès GitHub en HTTPS refusé (403)

**Cause** : jeton d'accès personnel créé sans la permission `repo` ; GitHub n'accepte plus les mots de passe pour Git.

**Solution** : authentification par **clé SSH** (la clé ed25519 du contrôleur ajoutée dans *GitHub → Settings → SSH keys*), puis :

```bash
git remote set-url origin git@github.com:Mzembaba2002/ansible-K8s.git
ssh -T git@github.com
git push -u origin main
```

## 3. Commandes de diagnostic utiles

| Besoin | Commande |
|---|---|
| État des nœuds | `kubectl get nodes -o wide` |
| Détail d'un nœud | `kubectl describe node k8s-worker2` |
| Pods de tous les namespaces | `kubectl get pods -A -o wide` |
| Logs Calico d'un nœud | `kubectl logs <calico-node-xxx> -n calico-system -c calico-node` |
| État de l'installation Calico | `kubectl get tigerastatus` |
| Service kubelet | `systemctl status kubelet` / `journalctl -u kubelet -n 50` |
| Swap actif ? | `swapon --show` |
| Règles du pare-feu | `firewall-cmd --list-all` / `firewall-cmd --zone=trusted --list-all` |
| Routes des pods | `ip route \| grep 10.244` |
| Connectivité nœuds | `ping`, `ssh root@<ip>` |

## 4. Redémarrer le cluster proprement

1. Démarrer **le master** en premier, puis les **workers**.
2. Attendre 1 à 2 minutes.
3. Vérifier : `kubectl get nodes` (3 × `Ready`) et `kubectl get pods -n calico-system`.
4. En cas de doute : `ansible-playbook verify.yml`.
