# ansible-k8s — Cluster Kubernetes (1 master + 2 workers) déployé avec Ansible

Hôte de contrôle : **WSL (Ubuntu)** sous Windows · Hyperviseur : **VMware Workstation** · VMs : **Ubuntu Server 26.04**
Installation : **kubeadm** · CRI : **containerd** · CNI : **Calico**

## Architecture

| Nœud | Rôle | vCPU | RAM | Disque (/) | IP |
|---|---|---|---|---|---|
| k8s-master | Control plane | 2 | 4 Go | 10 Go | 192.168.80.10 |
| k8s-worker1 | Worker | 2 | 2 Go | 10 Go | 192.168.80.11 |
| k8s-worker2 | Worker | 2 | 2 Go | 10 Go | 192.168.80.12 |

Réseau des pods (Calico) : `10.244.0.0/16` · Réseau des services : `10.96.0.0/12`

## Structure du projet

```
ansible-k8s/
├── ansible.cfg
├── inventory/
│   ├── hosts.ini                # IP des 3 VMs
│   └── group_vars/all.yml       # versions, CIDR, utilisateur
├── playbooks/
│   ├── bootstrap-ssh.yml        # pousse la clé SSH + sudo sans mot de passe
│   ├── site.yml                 # installe tout le cluster
│   ├── verify.yml               # test nginx en NodePort
│   └── reset.yml                # remet les nœuds à zéro
└── roles/
    ├── common/      # hostname, /etc/hosts, swap off, modules, sysctl
    ├── containerd/  # runtime + SystemdCgroup
    ├── kubernetes/  # kubelet, kubeadm, kubectl (hold)
    ├── master/      # kubeadm init, kubeconfig, Calico, commande de join
    └── worker/      # kubeadm join
```

## Procédure

### 1. Créer les 3 VMs (VMware Workstation)

1. Dans *Edit > Virtual Network Editor*, note le sous-réseau de **VMnet8 (NAT)** et sa passerelle (souvent `.2`).
2. Crée 3 VMs Ubuntu Server 26.04 avec les ressources du tableau, carte réseau en **NAT**.
3. Pendant l'installation :
   - nom d'utilisateur : `abdou` (sinon change `ansible_user` dans `inventory/group_vars/all.yml` et `remote_user` dans `ansible.cfg`)
   - coche **Install OpenSSH server**
   - IP fixe (exemple `/etc/netplan/50-cloud-init.yaml`, interface à adapter avec `ip a`) :

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses: [192.168.80.10/24]
      routes:
        - to: default
          via: 192.168.80.2
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

Puis `sudo netplan apply`. Le hostname est réglé par Ansible, pas besoin de le faire à la main.

> Ne clone pas une VM après l'avoir installée sans régénérer `/etc/machine-id` : des machine-id identiques cassent le réseau Kubernetes.

### 2. Préparer WSL (hôte Ansible)

```bash
sudo apt update && sudo apt install -y ansible sshpass git
ansible-galaxy collection install ansible.posix community.general
```

Place le projet **dans le home WSL** (`~/ansible-k8s`), pas dans `/mnt/c/...` : Ansible ignore `ansible.cfg` dans un dossier accessible en écriture à tous.

Vérifie que WSL voit les VMs : `ping 192.168.80.10`

### 3. Adapter la configuration

- `inventory/hosts.ini` : IP réelles des VMs
- `inventory/group_vars/all.yml` : `node_network_cidr` = sous-réseau VMnet8

### 4. Créer la paire de clés et l'ajouter aux VMs

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
ansible-playbook playbooks/bootstrap-ssh.yml -k -K   # mot de passe de abdou, une seule fois
ansible all -m ping                                  # doit répondre "pong" x3 sans mot de passe
```

### 5. Déployer le cluster

```bash
ansible-playbook playbooks/site.yml
```

Étapes exécutées : préparation OS → containerd → paquets Kubernetes → `kubeadm init` → Calico → `kubeadm join` des workers → vérification `Ready`.

### 6. Vérifier

```bash
ansible-playbook playbooks/verify.yml
```

Depuis WSL (kubeconfig récupéré dans `artifacts/admin.conf`) :

```bash
sudo apt install -y kubectl   # ou depuis pkgs.k8s.io
export KUBECONFIG=$PWD/artifacts/admin.conf
kubectl get nodes -o wide
kubectl get pods -A
curl http://192.168.80.11:30080
```

Résultat attendu : 3 nœuds `Ready`, pods `calico-node` et `coredns` en `Running`, page nginx accessible.

### Recommencer de zéro

```bash
ansible-playbook playbooks/reset.yml
ansible-playbook playbooks/site.yml
```

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `ansible all -m ping` échoue | WSL ne voit pas VMnet8 / SSH absent | `ping` l'IP, vérifier `sudo systemctl status ssh` sur la VM |
| preflight : `NumCPU` | VM avec 1 vCPU | mettre 2 vCPU au master |
| Nœuds `NotReady` | Calico pas encore prêt | `kubectl get pods -n kube-system -w` et attendre 2-3 min |
| `calico-node` en `CrashLoop` | mauvaise IP détectée | vérifier `node_network_cidr` |
| Pods sans IP / conflit réseau | CIDR pods chevauche VMnet8 | garder `10.244.0.0/16` |

## Versions

Définies dans `inventory/group_vars/all.yml` : Kubernetes `1.35` (dépôt pkgs.k8s.io), Calico `v3.31.5`, containerd depuis le dépôt Docker (`containerd.io`).
