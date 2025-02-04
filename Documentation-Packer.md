# 📌 1. Fonctionnalités principales de Packer : 
Dans notre projet, Packer va nous permettre de créer un template de VM qui va pouvoir être réutilisable. Packer va donc nous permettre de créer des images optimisées pour les futures VMs. 

# 📌 2. L'objectif 
L'objectif est de créer un template Windows Server 2022 sur Proxmox en automatisant : 
- La création d'une VM
- L'installation de Windows Server 2022 sur cette VM
- L'ajout des drivers VirtIo pour améliorer les performances
- L'installation de scripts de configuration
- La conversion en template pour un usage ultérieur

# 📌 3. Pré-requis : 
- Server Proxmox avec API activée
- Un compte utilisateur API avec les droits d'administration
- Avoir installé Packer (apt install packer)
- ISO de Windows Server 2022 
- ISO VirtIo placée sur Proxmox 
- Fichier de réponse pour automatiser l'installation (ici, autounattend.xml)

# 📌 4. Fichier de configuration de Packer
    {
      "variables": {
        "proxmox_host": "192.168.1.100",
        "proxmox_user": "root@pam",
        "proxmox_password": "SuperSecretPassword",
        "vm_id": "9001",
        "node": "pve",
        "iso_file": "local:iso/Windows_Server_2022.iso",
        "virtio_iso": "local:iso/virtio-win.iso"
      },
      "builders": [
        {
          "type": "proxmox",
          "proxmox_url": "https://{{user `proxmox_host`}}:8006/api2/json",
          "username": "{{user `proxmox_user`}}",
          "password": "{{user `proxmox_password`}}",
          "node": "{{user `node`}}",
          "vm_id": "{{user `vm_id`}}",
          "iso_file": "{{user `iso_file`}}",
          "iso_checksum": "none",
          "storage": "local-lvm",
          "cores": 4,
          "memory": 8192,
          "disk_size": "50G",
          "format": "qcow2",
          "os_type": "windows",
          "network_adapters": [
            {
              "model": "virtio",
              "bridge": "vmbr0"
            }
          ],
          "floppy_files": [
            "./autounattend.xml"
          ],
          "boot_wait": "2m",
          "boot_command": [
            "<tab><wait>",
            "autounattend.xml<enter>"
          ]
        }
      ],
      "provisioners": [
        {
          "type": "shell",
          "inline": [
            "Set-ExecutionPolicy Bypass -Scope Process -Force",
            "Write-Output 'Installation des drivers VirtIO...'",
            "Start-Process -Wait -FilePath 'D:\\virtio-win-guest-  tools.exe' -ArgumentList '/quiet /norestart'"
          ],
          "inline_win": [
            "Install-WindowsFeature -Name Remote-Desktop-Services",
            "Write-Output 'Windows Server est prêt !'"
          ]
        }
      ],
      "post-processors": [
        {
          "type": "shell-local",
          "inline": [
            "echo 'VM Windows Server 2022 créée sur Proxmox !'"
          ]
        }
      ]
    }
Ce fichier (proxmox-windows.json) décrit la configuration de la VM. 

Voici les explications des différentes sections du fichier : 
### 🔨 Section builders 
- Se connecte à Proxmox via API
- Crée une VM Windows Server 2022 (dans notre fichier ici, la VM a 4CPU, 8Go de RAM et un disque de 50Go)
- Monte l'ISO Windows et l'ISO VirtIo pour installer les pilotes 
- Utilise le fichier autounattend.xml pour automatiser l'installation
### 🔨 Section provisioners 
- Installe les drivers VirtIo pour de meilleures performances 
- Active le bureau à distance 
- Affiche un message d'installation 
### 🔨 Section post-processors 
- Affiche un message une fois l'installation terminée

# Fichier autounattend.xml pour automatiser l'installation
    <?xml version="1.0" encoding="utf-8"?>
    <unattend xmlns="urn:schemas-microsoft-com:unattend">
     <settings pass="windowsPE">
      <component name="Microsoft-Windows-International-Core-WinPE">
       <InputLocale>040C:0000040C</InputLocale>
       <SystemLocale>fr-FR</SystemLocale>
       <UILanguage>fr-FR</UILanguage>
       <UserLocale>fr-FR</UserLocale>
     </component>
     <component name="Microsoft-Windows-Setup">
      <UserData>
        <ProductKey>
          <Key>XXXXX-XXXXX-XXXXX-XXXXX-XXXXX</Key>
        </ProductKey>
        <AcceptEula>true</AcceptEula>
       </UserData>
       <DiskConfiguration>
         <Disk wcm:action="add">
           <CreatePartitions>
             <CreatePartition wcm:action="add">
               <Order>1</Order>
               <Size>100</Size>
               <Type>Primary</Type>
             </CreatePartition>
            <CreatePartition wcm:action="add">
              <Order>2</Order>
              <Extend>true</Extend>
              <Type>Primary</Type>
            </CreatePartition>
           </CreatePartitions>
           <ModifyPartitions>
            <ModifyPartition wcm:action="add">
              <Order>1</Order>
              <Active>true</Active>
              <Format>NTFS</Format>
              <Label>System</Label>
              <Letter>C</Letter>
            </ModifyPartition>
           </ModifyPartitions>
           <WillWipeDisk>true</WillWipeDisk>
         </Disk>
       </DiskConfiguration>
       <ImageInstall>
        <OSImage>
          <InstallFrom>
            <Path>D:\sources\install.wim</Path>
          </InstallFrom>
          <InstallTo>
            <DiskID>0</DiskID>
            <PartitionID>2</PartitionID>
          </InstallTo>
        </OSImage>
       </ImageInstall>
      </component>
     </settings>
    </unattend>
Ce fichier sera utilisé par Windows pour automatiser l'installation

# 📌 5. Exécution
Commande à exécuter : 

    packer build proxmox-windows.json

Packer va : 
- Créer une VM sur Proxmox 
- Lancer une installation automatique de Windows Server 2022
- Installation des drivers VirtIo
- Configurer Windows (RDP, Windows Features, etc)
- Afficher un message de fin d'installation

# 📌 6. Convertir la VM en template 
Commande à exécuter pour cloner le template pour créer de nouvelles VMs plus rapidement : 
    
    qm template 9001