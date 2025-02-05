# **Documentation Ansible pour une Infrastructure Proxmox**

## **1️⃣ Prérequis**
- Connaitre les **adresses IP des VMs** à configurer.
- Avoir **Terraform installé** et configuré pour générer les VMs.
- Avoir une **machine de contrôle** (sous Linux) avec Ansible installé.

---

## **2️⃣ Exporter les OUTPUTS de Terraform**

### **Définir l’output Terraform**
Ajoute cette sortie dans ton fichier `main.tf` :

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

## **4️⃣ Création de l’inventaire**

### **Fichier d’inventaire (`/etc/ansible/hosts`)**
Dans un environnement Proxmox avec **4 serveurs physiques** et plusieurs VMs par serveur :

```ini
[physical1]
vm1_physical1 ansible_host=192.168.10.101 ansible_user=ubuntu
vm2_physical1 ansible_host=192.168.10.102 ansible_user=ubuntu

[physical2]
vm1_physical2 ansible_host=192.168.10.201 ansible_user=ubuntu
vm2_physical2 ansible_host=192.168.10.202 ansible_user=ubuntu

[physical3]
vm1_physical3 ansible_host=192.168.10.301 ansible_user=ubuntu
vm2_physical3 ansible_host=192.168.10.302 ansible_user=ubuntu

[physical4]
vm1_physical4 ansible_host=192.168.10.401 ansible_user=ubuntu
vm2_physical4 ansible_host=192.168.10.402 ansible_user=ubuntu

# Groupe global regroupant toutes les VMs
[vms:children]
physical1
physical2
physical3
physical4

# Variables globales : définit le chemin de la clé SSH privée
[all:vars]
ansible_ssh_private_key_file=/home/youruser/.ssh/id_rsa
```

### **Tester la connectivité des VMs**
```bash
ansible all -m ping
```

---

## **5️⃣ Organisation avec un rôle Ansible**
Plutôt que d’écrire un playbook unique, **utilisons un rôle**.

### **Création du rôle**
```bash
ansible-galaxy init roles/nginx
```

### **Structure du rôle**
```
roles/nginx/
│── tasks/
│   ├── main.yml  # Tâches principales
│── handlers/
│   ├── main.yml  # Actions déclenchées après certaines tâches
│── vars/
│   ├── main.yml  # Variables spécifiques au rôle
│── defaults/
│   ├── main.yml  # Variables par défaut
│── meta/
│   ├── main.yml  # Métadonnées du rôle
│── README.md     # Documentation du rôle
```

---

## **6️⃣ Implémentation du rôle**

### **📌 `tasks/main.yml`**
```yaml
---
- name: Mettre à jour les paquets
  apt:
    update_cache: yes

- name: Installer Nginx
  apt:
    name: nginx
    state: present

- name: Démarrer et activer Nginx
  service:
    name: nginx
    state: started
    enabled: yes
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

## **7️⃣ Création du Playbook**
Plutôt que d’écrire toutes les tâches dans un seul fichier, on appelle directement le rôle.

### **Fichier `install_nginx.yml`**
```yaml
---
- name: Déploiement de Nginx sur les serveurs DMZ
  hosts: dmz
  become: yes
  roles:
    - nginx
```

---

## **8️⃣ Exécution du Playbook**
Lancer le déploiement avec :
```bash
ansible-playbook -i inventory install_nginx.yml
```

### **Tester le déploiement**
```bash
curl http://10.1.1.10
```

---

## **9️⃣ Configuration des connexions SSH**
Si tes VMs ne permettent pas une connexion SSH par défaut :
1. Vérifie que le service SSH est actif sur chaque VM :
   ```bash
   systemctl status ssh
   ```
2. Active le service SSH si nécessaire :
   ```bash
   sudo systemctl enable --now ssh
   ```
3. Ajoute ta clé SSH sur chaque VM :
   ```bash
   ssh-copy-id ubuntu@192.168.10.101
   ```

---

## **📌 Résumé des améliorations**
✅ **Utilisation d’un rôle** pour modulariser la configuration.  
✅ **Inventaire structuré** pour gérer les VMs de manière efficace.  
✅ **Déploiement automatisé et reproductible** avec Ansible.  

Tu es maintenant prêt à gérer ton infra Ansible sur Proxmox ! 🚀

