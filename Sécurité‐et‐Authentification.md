# 🔐 Sécurité et Authentification

## 🔒 UFW – pare-feu
- Ports ouverts : `22`, `8080`, `8081`, `1812`
- Commande utilisée :
  ```bash
  sudo ufw allow 22
  sudo ufw allow 1812/udp
  sudo ufw enable

Fail2Ban – défense brute-force
Surveille les connexions SSH

Bloque l'IP après plusieurs tentatives échouées

Journal : /var/log/fail2ban.log
 Authentification PAM-RADIUS
VM1 se connecte à VM3 (FreeRADIUS)

Configuration : /etc/pam_radius_auth.conf

radtest khadija motdepasse 192.168.229.131 0 cle-secrete

radtest khadija motdepasse 192.168.229.131 0 cle-secrete

 Protection des secrets
Fichier .gitignore : empêche de publier clients.conf, authorize, certs/

Authentification chiffrée

---

## ⚙️ Page 2 – `Automatisation-avec-Ansible-&-Terraform`

```markdown
# ⚙️ Automatisation avec Ansible & Terraform

## 📂 Arborescence Ansible
├── sauvegarde.yml
├── securisation.yml
└── backup-vm2.yml


### 🔁 sauvegarde.yml
Automatise le backup de VM2 → VM1

### 🔐 securisation.yml
Installe UFW, Fail2Ban, et sécurise SSH

## 🏗️ Terraform – Docker provisioning

Fichier :
terraform/
└── main.tf


Utilisé pour déployer le conteneur web + exposer le port 8081.







