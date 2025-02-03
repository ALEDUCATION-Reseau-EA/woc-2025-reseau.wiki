# In progress !!!! PLS don't touch !!!!

# Prérequis Proxmox

* Il faut avoir accès depuis l'extérieur au proxmox via l'ip publique et un port spécifique. Ex : `https://<IP PROXMOX>:8006`

* Terraform aura son propre user spécifique avec un mot de passe sécurisé (le root étant celui de l'administrateur) 


## Créer un User ProMox

Après être connecté à l'interface graphique via un navigateur. 

Il faut aller dans Datacenter>Users et créer un nouvel utilisateur (ex:`terraform@pve`)

![image](https://github.com/user-attachments/assets/c9f43580-896e-4ac7-a264-cda7f61d0165)

![image](https://github.com/user-attachments/assets/a7ba58ad-83c0-48a5-8589-5ee5f72db77f)

le nouvel utilisateur s'affiche 

![image](https://github.com/user-attachments/assets/366487ac-3b6b-485f-9bbd-77c01d67c606)

ensuite il faut aller dans API Tokens il faut gènèrer un token API !!!! Attention décochez le Privilege separation.

![image](https://github.com/user-attachments/assets/63eb1eaf-9222-4dc1-bb8f-5b8009c5bf3f)

Il faut absolument retenir l'id du token et le secret qui ne s'affiche qu'une fois.


!!! Le secret affiché ici est un exemple et n'est donc pas effectif.
![image](https://github.com/user-attachments/assets/0d0da956-d581-4c6b-aaae-9fe2c45f4e4d)

Dans Datacenter> Permissions donnez les roles adéquats à l'user. Ici admin mais vous pouvez créer des roles dans Datacenter>Roles

![image](https://github.com/user-attachments/assets/0942ad55-32a6-49d9-93f0-a7eb579d4b5d)



## Créer une template de VM

Dans un stockage (de préférence commun en cas de cluster), ajoutez une template de vm en cliquant sur CT template puis Templates qui proposent des VM toutes faites. 

Notez qu'il est possible de créer une vm et d'en faire une template. 


# Terraform sur son PC en local
En local il faut installer Terraform : 
```bash 
sudo apt update 
```
Si ne marche pas : 
```bash 
snap install terraform --classic
```
## Vérifier l'installation 
```
terraform -v
```
![image](https://github.com/user-attachments/assets/65717af8-4e1a-4616-8603-7a83955e32dc)

## Configuration Locale Terraform 

![image](https://github.com/user-attachments/assets/beef8ab3-9025-474c-834c-a5f93bf3020b)

Il faut créer un dossier contenant deux fichiers : 
* `main.tf` qui va gèrer la définition des VMs
* `provider.tf` qui va définir le provider (Proxmox, Docker, etc...)

**provider.tf**
```
terraform {
  required_providers {
    proxmox = {
      source  = "Telmate/proxmox"
      version = "~> 2.9.11"
    }
  }
}

provider "proxmox" {
  pm_api_url      = "https://<IP_PROXMOX>:8006/api2/json"
  pm_api_token_id = "terraform@pam!<TOKEN_ID>"
  pm_api_token_secret = "<TOKEN_SECRET>"
  pm_tls_insecure = true
}
```
remplacez <IP_PROXMOX>, <TOKEN_ID> et <TOKEN_SECRET>


main.tf
```
resource "proxmox_lxc" "test_lxc" {
  hostname      = "test-lxc"
  target_node   = "pve"
  ostemplate    = "ubuntu-20.04-standard.tar.zst" # Remplacez par le chemin exact
  vmid          = 101
  storage       = "local-lvm"
  rootfs        = "local-lvm:4G"
  cores         = 2
  memory        = 1024
  net {
    name       = "eth0"
    bridge     = "vmbr0"
    ip         = "dhcp"
  }
}

```
Remplacez ubuntu-template par le nom de la template existante. 



# Errors !!! 
![image](https://github.com/user-attachments/assets/8dadd33c-b914-4ea0-9483-69ee18f0e76c)

J'avais mis des perm sur l'api mais en fait faut les mettre sur le user.


```
Plan: 1 to add, 0 to change, 0 to destroy.
proxmox_vm_qemu.test_vm: Creating...
proxmox_vm_qemu.test_vm: Still creating... [10s elapsed]
proxmox_vm_qemu.test_vm: Still creating... [20s elapsed]
╷
│ Error: Plugin did not respond
│ 
│   with proxmox_vm_qemu.test_vm,
│   on main.tf line 1, in resource "proxmox_vm_qemu" "test_vm":
│    1: resource "proxmox_vm_qemu" "test_vm" {
│ 
│ The plugin encountered an error, and failed to respond to the plugin.(*GRPCProvider).ApplyResourceChange call. The plugin logs may contain more details.
╵

Stack trace from the terraform-provider-proxmox_v2.9.14 plugin:

panic: interface conversion: interface {} is string, not float64

goroutine 16 [running]:
github.com/Telmate/proxmox-api-go/proxmox.NewConfigQemuFromApi(0xc0000d0718, 0xc9d509?)
	github.com/Telmate/proxmox-api-go@v0.0.0-20230319185744-e7cde7198cdf/proxmox/config_qemu.go:584 +0x4605
github.com/Telmate/terraform-provider-proxmox/proxmox.resourceVmQemuCreate(0xc00027a180, {0xb66f60?, 0xc000588960})
	github.com/Telmate/terraform-provider-proxmox/proxmox/resource_vm_qemu.go:972 +0x2c4d
github.com/hashicorp/terraform-plugin-sdk/v2/helper/schema.(*Resource).create(0xdd7840?, {0xdd7840?, 0xc0004c6150?}, 0xd?, {0xb66f60?, 0xc000588960?})
	github.com/hashicorp/terraform-plugin-sdk/v2@v2.25.0/helper/schema/resource.go:695 +0x178
github.com/hashicorp/terraform-plugin-sdk/v2/helper/schema.(*Resource).Apply(0xc0001d67e0, {0xdd7840, 0xc0004c6150}, 0xc0002ae750, 0xc00027ba00, {0xb66f60, 0xc000588960})
	github.com/hashicorp/terraform-plugin-sdk/v2@v2.25.0/helper/schema/resource.go:837 +0xa85
github.com/hashicorp/terraform-plugin-sdk/v2/helper/schema.(*GRPCProviderServer).ApplyResourceChange(0xc000428b88, {0xdd7840?, 0xc0004c6030?}, 0xc000200370)
	github.com/hashicorp/terraform-plugin-sdk/v2@v2.25.0/helper/schema/grpc_provider.go:1021 +0xe8d
github.com/hashicorp/terraform-plugin-go/tfprotov5/tf5server.(*server).ApplyResourceChange(0xc000000460, {0xdd7840?, 0xc0004415c0?}, 0xc0001a1180)
	github.com/hashicorp/terraform-plugin-go@v0.14.3/tfprotov5/tf5server/server.go:818 +0x574
github.com/hashicorp/terraform-plugin-go/tfprotov5/internal/tfplugin5._Provider_ApplyResourceChange_Handler({0xc6bc20?, 0xc000000460}, {0xdd7840, 0xc0004415c0}, 0xc0001a1110, 0x0)
	github.com/hashicorp/terraform-plugin-go@v0.14.3/tfprotov5/internal/tfplugin5/tfplugin5_grpc.pb.go:385 +0x170
google.golang.org/grpc.(*Server).processUnaryRPC(0xc00043e000, {0xddb420, 0xc0002989c0}, 0xc0001a8480, 0xc000440cc0, 0x128f7a0, 0x0)
	google.golang.org/grpc@v1.53.0/server.go:1336 +0xd23
google.golang.org/grpc.(*Server).handleStream(0xc00043e000, {0xddb420, 0xc0002989c0}, 0xc0001a8480, 0x0)
	google.golang.org/grpc@v1.53.0/server.go:1704 +0xa2f
google.golang.org/grpc.(*Server).serveStreams.func1.2()
	google.golang.org/grpc@v1.53.0/server.go:965 +0x98
created by google.golang.org/grpc.(*Server).serveStreams.func1
	google.golang.org/grpc@v1.53.0/server.go:963 +0x28a

Error: The terraform-provider-proxmox_v2.9.14 plugin crashed!

This is always indicative of a bug within the plugin. It would be immensely
helpful if you could report the crash with the plugin's maintainers so that it
can be fixed. The output above should help diagnose the issue.

```



```
Plan: 1 to add, 0 to change, 0 to destroy.
proxmox_vm_qemu.test_vm: Creating...
proxmox_vm_qemu.test_vm: Still creating... [10s elapsed]
proxmox_vm_qemu.test_vm: Still creating... [20s elapsed]
proxmox_vm_qemu.test_vm: Still creating... [30s elapsed]
proxmox_vm_qemu.test_vm: Still creating... [40s elapsed]
╷
│ Error: KVM virtualisation configured, but not available. Either disable in VM configuration or enable in BIOS.
│ 
│   with proxmox_vm_qemu.test_vm,
│   on main.tf line 1, in resource "proxmox_vm_qemu" "test_vm":
│    1: resource "proxmox_vm_qemu" "test_vm" {
│ 

```