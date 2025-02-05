**Prérequis**
Connaitre les adresses IP des VMs a configurer

""Config pour exporter les OUTPUTS Terraform dans un fichier JSON""
```
output "vm_ip_list" {
  value = [
    for vm in proxmox_vm_qemu.my_vms : vm.ip_address
  ]
}
```
""Commande pour exporter les OUTPUTS Terraform dans un fichier JSON""
```
terraform output -json > terraform_outputs.json
```

**Configuration de l'environnement Ansible**
""Installation d'Ansible sur une machine de contrôle""
```
sudo apt update
sudo apt install ansible

```

**Créer un inventaire**
Dans le PATH 
```
/etc/ansible/hosts
```
L'exemple de fichier suivant décrit un inventaire pour une infrastructure Proxmox avec 4 serveurs physiques ou chaque serveur physique héberge plusieurs VMs
```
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

# Variables globales : ici, on définit par exemple le chemin vers la clé SSH privée
[all:vars]
ansible_ssh_private_key_file=/home/youruser/.ssh/id_rsa

```
A ce moment, il peut s'averer utile de tester la connectivité 
```
ansible all -m ping
```

**Créer un playbook**
L'exemple de fichier suivant installe un serveur Ngnix
"install_nginx.yml":
```
- name: Installer Nginx sur les serveurs DMZ
  hosts: dmz
  become: yes
  tasks:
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

**Lancement des playbooks**
```
ansible-playbook -i inventory install_nginx.yml
```

On peut tester le déploiement :
```
curl http://10.1.1.10
```

------------------------------------------------------------
**Configurer les connections SSH**

**Test**

**Execution**

