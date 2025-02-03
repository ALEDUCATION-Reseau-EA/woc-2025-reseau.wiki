# 📌 **1. Outils et Technologies**
- **Git** : Stockage et gestion du code de configuration
- **Proxmox API** : Pour interagir avec l’hyperviseur
- **Terraform** : Création des VMs et gestion des ressources
- **Ansible** : Configuration des VMs
- **Packer** : Création d’images préconfigurées pour Proxmox


# 📌 **2. Workflow Git pour l’IaC**
Un dépôt Git structuré en IaC pourrait ressembler à ceci :

```
proxmox-iac/
│── terraform/          # Création des VMs et réseaux
│   ├── main.tf         # Configuration principale
│   ├── variables.tf    # Variables des VM
│   ├── outputs.tf      # Sorties Terraform
│── ansible/            # Configuration et provisionnement des VMs
│   ├── playbooks/
│   │   ├── install_nginx.yml
│   │   ├── harden_system.yml
│   ├── inventory/
│── packer/             # Création d'images de base
│   ├── template.json
│── .github/workflows/  # Automatisation avec GitHub Actions
│── README.md
```

# 📌 **3. Déploiement Automatisé avec Terraform**
Terraform permet de définir et d’automatiser la création des VMs sur **Proxmox**.

## 🛠 **Installation de Terraform**
```bash
wget https://releases.hashicorp.com/terraform/1.4.6/terraform_1.4.6_linux_amd64.zip
unzip terraform_1.4.6_linux_amd64.zip
sudo mv terraform /usr/local/bin/
terraform --version
```

## 🔧 **Fichier `main.tf` de Terraform**
```hcl
provider "proxmox" {
  pm_api_url  = "https://proxmox.example.com:8006/api2/json"
  pm_user     = "root@pam"
  pm_password = "mot_de_passe"
}

resource "proxmox_vm_qemu" "vm1" {
  name        = "vm-de-test"
  target_node = "proxmox-node1"
  clone       = "debian-template"

  cpu {
    cores = 2
  }

  memory {
    dedicated = 2048
  }

  disk {
    size    = "20G"
    storage = "local-lvm"
  }

  network {
    model  = "virtio"
    bridge = "vmbr0"
  }
}


## 🚀 **Exécuter Terraform**
```bash
cd terraform/
terraform init
terraform plan
terraform apply
```



# 📌 **4. Provisionnement avec Ansible**
Après la création des VMs, Ansible peut être utilisé pour configurer le système.

## 🛠 **Installation d’Ansible**
```bash
sudo apt update
sudo apt install ansible -y
```

## 🔧 **Inventaire Ansible `inventory.ini`**
```ini
[proxmox]
192.168.1.100 ansible_user=root ansible_password=motdepasse
```

## 🔧 **Playbook Ansible `install_nginx.yml`**
```yaml
- name: Installer Nginx sur les VMs
  hosts: proxmox
  tasks:
    - name: Installer nginx
      apt:
        name: nginx
        state: present
```
## 🚀 **Exécuter Ansible**
```bash
ansible-playbook -i inventory.ini install_nginx.yml
```

---

# 📌 **5. Automatisation CI/CD avec GitHub Actions**
On peut déclencher automatiquement Terraform et Ansible à chaque **push** dans Git.

#### 🔧 **Fichier `.github/workflows/deploy.yml`**
```yaml
name: Déploiement Proxmox IaC

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Cloner le repo
        uses: actions/checkout@v3

      - name: Installer Terraform
        run: |
          wget https://releases.hashicorp.com/terraform/1.4.6/terraform_1.4.6_linux_amd64.zip
          unzip terraform_1.4.6_linux_amd64.zip
          sudo mv terraform /usr/local/bin/

      - name: Appliquer Terraform
        run: |
          cd terraform
          terraform init
          terraform apply -auto-approve

      - name: Installer Ansible
        run: sudo apt install ansible -y

      - name: Exécuter Ansible
        run: ansible-playbook -i ansible/inventory.ini ansible/playbooks/install_nginx.yml
```

# 📌 **6. Création d’images avec Packer**
Pour éviter de tout réinstaller à chaque fois, on peut créer une image avec **Packer**.

## 🔧 **Fichier `template.json` pour Packer**
```json
{
  "builders": [{
    "type": "proxmox",
    "vm_name": "ubuntu-template",
    "node": "proxmox-node1",
    "storage": "local-lvm",
    "format": "qcow2",
    "ssh_username": "root",
    "ssh_password": "motdepasse"
  }],
  "provisioners": [{
    "type": "shell",
    "inline": [
      "apt update",
      "apt install -y nginx"
    ]
  }]
}


## 🚀 **Générer une image**
```bash
packer build template.json
```


# 📌 **7. Résumé du Workflow**
1. **Terraform** crée les VMs sur **Proxmox**.
2. **Ansible** configure les machines automatiquement.
3. **GitHub Actions** permet d’exécuter le tout en CI/CD.
4. **Packer** permet de créer des images optimisées pour les futures VMs.



# 🎯 **Avantages**
✅ Automatisation complète  
✅ Déploiement rapide et reproductible  
✅ Sécurisation et centralisation dans Git  
✅ Adapté aux grandes infrastructures  

Tu peux tester cette architecture pour gérer un environnement **Proxmox** avec **IaC** efficacement. 🚀