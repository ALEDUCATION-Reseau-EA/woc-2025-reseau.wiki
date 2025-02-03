
# ✅ **Convention de Nommage pour les Serveurs Proxmox**



## 📌 **1. Structure du Nom**

Format général :

```
[Prefix]-[Service]-[Environment]-[Number]
```

Exemple :

```
srv-web-prod-01
```

Cela signifie :

- `srv` → Type de machine (serveur)
- `web` → Service (ex. web, db, ldap, vpn)
- `prod` → Environnement (ex. dev, test, prod)
- `01` → Index pour distinguer plusieurs instances



## 📌 **2. Exemples par Service**

| Service | Nom Exemple |
|---------|-------------|
| Web | srv-web-prod-01, srv-web-dev-02 |
| Base de données | srv-db-prod-01, srv-db-test-02 |
| LDAP | srv-ldap-prod-01 |
| VPN | srv-vpn-prod-01 |
| Proxy | srv-proxy-prod-01 |
| Firewall | fw-proxmox-01, fw-opnsense-01 |


## 📌 **5. Exemple Complet**

Si tu gères plusieurs VMs :

```
srv-web-prod-01
srv-web-prod-02
srv-db-prod-01
srv-db-test-01
fw-proxmox-01
ct-nginx-prod-01
```



## 📌 **6. Génération Automatique des Noms**


```hcl
variable "server_prefix" {
  type    = string
  default = "srv-web-prod"
}

resource "proxmox_vm_qemu" "vm" {
  name        = "${var.server_prefix}-${count.index + 1}"
  count       = 3
  target_node = "proxmox-node1"
}
```

## **💡 Résultat** :

```
srv-web-prod-1
srv-web-prod-2
srv-web-prod-3
```