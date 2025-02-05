## **1️⃣ Prérequis**
- Connaitre les **adresses IP des VMs** à configurer.
- Avoir **Terraform installé** et configuré pour générer les VMs.
- Avoir une **machine de contrôle** avec Ansible installé.

---

## **2️⃣ Exporter les OUTPUTS de Terraform**

### **Définir l’output Terraform**
Ajoute cette sortie dans un fichier `main.tf` :

```hcl
output "vm_ip_list" {
  value = [
    for vm in proxmox_vm_qemu.my_vms : vm.ip_address
  ]
}
```

### **Exporter les OUTPUTS en JSON**
```bash
terraform output -json > terraform_outputs.json
```

---

## **3️⃣ Installation d’Ansible**
Sur la machine de contrôle :
```bash
sudo apt update
sudo apt install ansible -y
```

---

---

## **4️⃣ Configuration des connexions SSH**
### **Génération d'une paire de clés SSH**

Sur la machine de contrôle on créer des cléf ssh pour chaques VM que Ansible devra accèder, exécuter la commande suivante pour générer une clé SSH qui correspond à une VM :
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_vm1
```
Cela générera deux fichiers :
```
~/.ssh/id_rsa_ansible (clé privée)
~/.ssh/id_rsa_ansible.pub (clé publique)
```
Pour chaques paires de clés, copier la clé publique dans le fichier authorized_keys de la VM concernée :
```
ssh-copy-id -i ~/.ssh/id_rsa_vm1.pub user@hostname
```
> - user -> nom d'utilisateur de l'hôte distant 
> - hostname -> adresse IP ou nom d'hôte du serveur distant

Si la commande ssh-copy-id n'est pas disponible, voici comment copier manuellement la clé publique en se connectant au serveur distant et en ajoutant la clé à ~/.ssh/authorized_keys :
```
cat ~/.ssh/id_rsa.pub | ssh user@hostname 'cat >> ~/.ssh/authorized_keys'
```
Tester la connexion ssh, ça doit fonctionner sans devoir taper de mot de passe.
```
ssh user@hostname
```
---

## **5️⃣ Création de l’inventaire**

### **Fichier d’inventaire (`/etc/ansible/hosts`)**
Dans un environnement Proxmox avec **4 serveurs physiques** et plusieurs VMs par serveur :

```
[physical1]
vm1_physical1 ansible_host=192.168.10.101 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa_ansible
vm2_physical1 ansible_host=192.168.10.102 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa_ansible

[physical2]
vm1_physical2 ansible_host=192.168.10.201 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa_ansible
vm2_physical2 ansible_host=192.168.10.202 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa_ansible

[physical3]
vm1_physical3 ansible_host=192.168.10.301 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa_ansible
vm2_physical3 ansible_host=192.168.10.302 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa_ansible

[physical4]
vm1_physical4 ansible_host=192.168.10.401 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa_ansible
vm2_physical4 ansible_host=192.168.10.402 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa_ansible

[vms:children]
physical1
physical2
physical3
physical4

[all:vars]
ansible_ssh_common_args='-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
```

### **Tester la connectivité des VMs**
```bash
ansible all -m ping
```

---

## **6️⃣ Organisation avec un rôle Ansible**

### **Création d'un rôle**
```bash
ansible-galaxy init roles/nginx
```

### **Structure du rôle**
```
site.yml                  # Playbook principal
inventaire.ini            # Fichier d'inventaire
roles/
└── nginx/                # Nom du rôle
    ├── tasks/            # Contient les tâches
    │   └── main.yml      # Point d'entrée principal des tâches
    ├── handlers/         # Contient les handlers
    │   └── main.yml      # Point d'entrée pour les handlers
    ├── templates/        # Contient les templates Jinja2 (fichiers de config)
    │   └── nginx.conf.j2 # Exemple de template Nginx
    ├── files/            # Contient les fichiers statiques à copier
    ├── vars/             # Contient les variables spécifiques au rôle
    │   └── main.yml      
    ├── defaults/         # Variables par défaut du rôle
    │   └── main.yml      
    ├── meta/             # Métadonnées (dépendances du rôle)
    │   └── main.yml      
    └── tasks/main.yml
```
> - Exemple : roles/nginx/templates/nginx.conf.j2
```
server {
    listen 80;
    server_name {{ inventory_hostname }};
    root /var/www/html;
}
```
> - Exemple : roles/nginx/vars/main.yml
```yaml
nginx_port: 80
```

---

## **7️⃣ Implémentation du rôle**

### **📌 `tasks/main.yml`**
```yaml
---
- name: Installer Nginx
  apt:
    name: nginx
    state: present

- name: Copier le fichier de configuration depuis un template
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: Redémarrer Nginx
```

### **📌 `handlers/main.yml`**
```yaml
---
- name: Redémarrer Nginx
  service:
    name: nginx
    state: restarted
```

---

## **8️⃣ Création d'un Playbook**
Plutôt que d’écrire toutes les tâches dans un seul fichier, on appelle directement le rôle.

### **Fichier `install_nginx.yml`**
```yaml
---
- name: Déploiement et configuration de Nginx
  hosts: vms
  become: yes
  roles:
    - nginx
```

---

## **9️⃣ Exécution du Playbook**
Lancer le déploiement avec :
```bash
ansible-playbook -i inventory.ini install_nginx.yml
```

### **Tester le déploiement**
```bash
curl http://10.1.1.10
```
### **Automatisation des Playbooks**
Exemple de script Bash "run_playbook.sh"
```
#!/bin/bash

echo "Exécution des playbooks Ansible..."

# Mise à jour des paquets et installation de services sur les VMs DMZ
ansible-playbook -i inventory.ini update_and_install.yml

# Configuration des paramètres réseau sur les VMs internes
ansible-playbook -i inventory.ini network_config.yml

echo "Tous les playbooks ont été exécutés avec succès."
```

On rend ensuite le script exécutable
```
chmod +x run_playbooks.sh
```

---



