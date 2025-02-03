# **📌 Prérequis**
Avant de commencer, assurez-vous que :
- **Proxmox est installé et accessible** via `https://<IP_PROXMOX>:8006`.
- **Terraform a un utilisateur dédié** sur Proxmox pour éviter d'utiliser `root`.


## **1️⃣ Création d’un Utilisateur Terraform sur Proxmox**
Terraform nécessite un **utilisateur dédié** avec un **Token API** pour interagir avec l’API de Proxmox.

📍 **Dans l'interface graphique de Proxmox :**
1. Allez dans **Datacenter > Users** et cliquez sur **"Add"**.

   ![image](https://github.com/user-attachments/assets/c9f43580-896e-4ac7-a264-cda7f61d0165)

2. Remplissez les informations :
   - **Nom d'utilisateur** : `terraform@pam`
   - **Mot de passe sécurisé**.

   ![image](https://github.com/user-attachments/assets/a7ba58ad-83c0-48a5-8589-5ee5f72db77f)

3. Cliquez sur **"Add"** et vérifiez que l'utilisateur apparaît dans la liste.

   ![image](https://github.com/user-attachments/assets/366487ac-3b6b-485f-9bbd-77c01d67c606)

📍 **Créer un Token API pour Terraform**
1. Allez dans **Datacenter > API Tokens**.
2. Sélectionnez **l'utilisateur `terraform@pam`**.
3. **Créez un Token API** et **décochez** l'option **"Privilege Separation"**.

   ![image](https://github.com/user-attachments/assets/63eb1eaf-9222-4dc1-bb8f-5b8009c5bf3f)

4. **Copiez bien l’ID du token et le secret** car il **ne s’affichera qu’une seule fois**.

   ![image](https://github.com/user-attachments/assets/0d0da956-d581-4c6b-aaae-9fe2c45f4e4d)

📍 **Donner les permissions à Terraform**
1. Allez dans **Datacenter > Permissions**.
2. Cliquez sur **Add** et configurez :
   - **Path** : `/`
   - **User** : `terraform@pam`
   - **Role** : `Administrator` *(ou un rôle personnalisé avec les permissions nécessaires)*.

   ![image](https://github.com/user-attachments/assets/0942ad55-32a6-49d9-93f0-a7eb579d4b5d)

3. **Cochez "Propagate"** pour que les permissions s'appliquent à toutes les ressources.


## **2️⃣ Création d’un Template de VM dans Proxmox**
### **📍 Option 1 : Télécharger un Template LXC tout fait**
1. Dans **Datacenter > Storage > local > CT Templates**, cliquez sur **"Templates"**.
2. Sélectionnez un template (`debian-11-standard.tar.zst` par exemple).
3. **Téléchargez** et **validez**.
4. Problème c'est un type de template compressé et il faut modifier le code en conséquence.

📍 **Option 2 : Créer une VM et la transformer en Template**
1. **Créez une VM avec un ISO** :
   - Allez dans **Create VM**, ajoutez un disque dur et installez le système d’exploitation.
2. **Convertissez la VM en template** :
   - Arrêtez la VM (`Shutdown`).
   - Sélectionnez la VM dans **Proxmox**, puis **More > Convert to Template**.


## **3️⃣ Installation de Terraform**
📍 **Sur votre PC en local :**
```bash
sudo apt update
sudo apt install terraform -y
```
Si `apt` ne fonctionne pas :
```bash
snap install terraform --classic
```

📍 **Vérifiez que Terraform est bien installé :**
```bash
terraform -v
```

![image](https://github.com/user-attachments/assets/65717af8-4e1a-4616-8603-7a83955e32dc)



## **4️⃣ Configuration de Terraform**
Dans un **dossier projet Terraform**, créez les fichiers :
- `providers.tf` *(Configuration du provider Proxmox)*
- `main.tf` *(Définition de la VM à créer sur Proxmox)*

📍 **Fichier `providers.tf`**
```hcl
terraform {
  required_providers {
    proxmox = {
      source  = "TheGameProfi/proxmox"
      version = "2.9.15"
    }
  }
}

provider "proxmox" {
  pm_api_url      = "https://192.168.0.49:8006/api2/json"
  pm_api_token_id = "terraform@pam!terra"
  pm_api_token_secret = "63f8fade-c8de-4754-95c9-0f71dcb9adcd"
  pm_tls_insecure = true
}
```
📍 **Fichier `main.tf`**
```hcl
resource "proxmox_vm_qemu" "test_vm" {
  name        = "terraform-vm"
  target_node = "formation"
  vmid        = 150
  clone       = "debiantm"

  os_type = "cloud-init"
  cores   = 2
  memory  = 2048

  network {
    model  = "virtio"
    bridge = "vmbr0"
  }

  disk {
    type    = "scsi"
    storage = "local-lvm"
    size    = "10G"
  }
}
```


## **5️⃣ Déploiement de la VM avec Terraform**
📍 **Exécuter Terraform**
1. **Initialiser Terraform** *(télécharge les dépendances)*
   ```bash
   terraform init
   ```
2. **Vérifier le plan de déploiement**
   ```bash
   terraform plan
   ```
3. **Appliquer le plan et créer la VM**
   ```bash
   terraform apply -auto-approve
   ```