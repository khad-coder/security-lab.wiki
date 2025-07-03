# 🐳 Conteneurisation et Services Docker

## 📂 docker/
Contient :
- `docker-compose.yml`

### 📦 Services lancés :
- `nginx` : site web
- `zabbix` : supervision
- `git-server` : versioning local

### 🔌 Ports ouverts :
- Site : `localhost:8081`
- Zabbix : `localhost:8080`

💡 Tous les services sont redémarrables via :
```bash
docker-compose up -d


---

## 📈 Page 4 – `Supervision-avec-Zabbix`

```markdown
# 📈 Supervision avec Zabbix

## 🧠 Zabbix conteneurisé

### ✅ Objectifs :
- Superviser les services en local
- Alerte en cas de plantage

### 🖥️ Lancement :
```bash
docker-compose up -d zabbix

Vérifications :
Accès interface : http://localhost:8080

Login par défaut : Admin / zabbix

📷 Capture recommandée :
Page d'accueil Zabbix

Graphes mémoire ou uptime SSH

---

## ✅ Page 5 – `Tests-fonctionnels`

```markdown
# ✅ Tests fonctionnels

## 🔐 radtest
```bash
radtest khadija motdepasse 192.168.229.131 0 cle-secrete

Réponse : Access-Accept ✅

🌐 Site web
Conteneur web actif

Accès : http://localhost:8081/

🧠 Zabbix
Dashboard disponible : localhost:8080

Monitoré : RAM, HTTP, SSH

💾 Backups
Ansible lance un rsync de VM2 vers VM1

🔄 Git versioning
bash
Copier le code
git status
git push origin main
→ Déploiement réussi sur GitHub Pages

yaml

---

## 📂 Page 6 – `Arborescence-du-projet`

```markdown
# 📁 Arborescence du projet

security-lab/
├── ansible/
│ ├── sauvegarde.yml
│ ├── securisation.yml
│ └── backup-vm2.yml
├── terraform/
│ └── main.tf
├── radius/
│ ├── clients.conf
│ ├── authorize
│ └── test-radius.sh
├── docker/
│ └── docker-compose.yml
├── images/
│ └── architecture-khadija.png
├── .gitignore
├── README.md
└── LICENSE



