\# 📚 Automatisation MediaWiki — Ansible (Debian)

![Login](assets/screenshots/login-instructions.png)

\## 📄 Rapport complet



Le rapport académique détaillé (avec captures, configurations et explications) est disponible ici :



📥 \[Télécharger le rapport PDF](https://raw.githubusercontent.com/wassim-18/ansible-mediawiki-automation/main/docs/report/Automatisation_complete_MediaWiki.pdf)





\## 🎯 Objectif



Mettre en place une solution \*\*automatisée, reproductible et sécurisée\*\*

pour déployer une plateforme \*\*MediaWiki\*\* sur une infrastructure Linux

à l’aide d’Ansible (Infrastructure as Code).



Ce projet vise à réduire les tâches manuelles et à standardiser

les déploiements en environnement professionnel.



---



\## ⚙️ Fonctionnalités



✅ Installation automatique d’Apache et PHP  

✅ Déploiement automatisé de MediaWiki  

✅ Configuration de MariaDB (base + utilisateur)  

✅ VirtualHost Apache dédié  

✅ Gestion centralisée via Ansible  

✅ Déploiement reproductible  

✅ Documentation complète  



---



\## 🏗️ Architecture



Infrastructure basée sur 3 machines :



| Rôle           | Nom          | Fonction |

|----------------|--------------|----------|

| Contrôleur     | ansible-ctrl | Exécution Ansible |

| Serveur Web     | http1        | Apache + MediaWiki |

| Serveur DB      | db1          | MariaDB |



📄 Détails : `docs/architecture.md`



---



\## 🛠️ Technologies utilisées



| Domaine | Technologies |

|---------|--------------|

| OS | Debian |

| Automatisation | Ansible |

| Web | Apache, PHP |

| Wiki | MediaWiki |

| DB | MariaDB |

| Sécurité | SSH, Firewall |



---



\## 📂 Structure du projet



ansible-mediawiki-automation/

├── ansible/

├── docs/

├── screenshots/

└── README.md





---



\## 📋 Prérequis



✔ 3 machines Debian (VM ou physique)  

✔ Accès SSH par clé  

✔ Ansible ≥ 2.12  

✔ Python3 installé  



📄 Voir : `docs/installation.md`



---



\## 🚀 Installation



\### 1️⃣ Préparer l’environnement



```bash

apt update \&\& apt upgrade -y

apt install ansible -y



2️⃣ Configurer l’inventaire

cp ansible/inventory.ini.example ansible/inventory.ini





Adapter les IP.



3️⃣ Configurer les variables

cp ansible/group\_vars/all.yml.example ansible/group\_vars/all.yml





Modifier :



db\_password: CHANGE\_ME



▶️ Exécution



Installer les dépendances :



ansible-galaxy collection install community.mysql





Lancer :



cd ansible

ansible-playbook -i inventory.ini site.yml





📄 Détails : docs/execution.md



✅ Vérification



Après déploiement :



✔ Apache actif

✔ MariaDB actif

✔ Base créée

✔ MediaWiki accessible



URL :



http://IP\_SERVEUR\_WEB/





📄 Voir : docs/verification.md



🔐 Sécurité



Bonnes pratiques appliquées :



🔒 Authentification SSH par clé

🔒 Séparation Web / DB

🔒 Variables externalisées

🔒 Support Ansible Vault (optionnel)

🔒 Permissions strictes



🧪 Troubleshooting



Guide de dépannage :



📄 docs/troubleshooting.md



Inclut :



Erreurs SSH



Problèmes DB



Bugs Apache



Debug Ansible



📸 Captures d’écran



Les preuves sont disponibles dans :



screenshots/





Exemples :



📷 Exécution playbook

📷 Services actifs

📷 Interface MediaWiki

📷 Tests DB



📈 Améliorations futures



🚀 HTTPS (Let’s Encrypt)

🚀 Sauvegardes automatisées

🚀 Monitoring (Zabbix)

🚀 CI/CD GitHub Actions

🚀 Haute disponibilité



👨‍💻 Auteur



Wassim Ben Younes

🎓 Étudiant — Infrastructure \& Cybersécurité

📍 Québec, Canada



🔗 GitHub : https://github.com/wassim-18



⭐ N’hésitez pas à laisser une étoile si ce projet vous a aidé !





