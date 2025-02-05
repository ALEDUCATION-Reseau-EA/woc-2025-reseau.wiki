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


**Créer un inventaire**
```
# Inventaire pour une infrastructure Proxmox avec 4 serveurs physiques
# Chaque serveur physique héberge plusieurs VMs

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

**Créer un playbook**

**Configurer les connections SSH**

**Test**

**Execution**

