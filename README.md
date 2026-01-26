\# Automatisation complète de MediaWiki avec Ansible (Debian)



\## Présentation

Ce projet présente une solution d’automatisation basée sur Ansible

pour le déploiement complet d’une plateforme MediaWiki sur Linux.



L’infrastructure est composée de :

\- Un contrôleur Ansible

\- Un serveur Web (Apache + PHP + MediaWiki)

\- Un serveur Base de données (MariaDB)



L’objectif est de fournir une architecture reproductible, sécurisée

et facilement maintenable.



---



\## Objectifs pédagogiques

\- Comprendre l’Infrastructure as Code (IaC)

\- Maîtriser l’automatisation avec Ansible

\- Déployer un service web complet

\- Séparer les rôles applicatifs (Web / DB)

\- Mettre en place une documentation technique claire



---



\## Architecture

📄 Voir : `docs/architecture.md`



---



\## Arborescence du projet



ansible-mediawiki-automation/

├── ansible/

│ ├── site.yml

│ ├── inventory.ini.example

│ ├── group\_vars/

│ │ └── all.yml.example

│ └── roles/

│ ├── apache/

│ ├── mariadb/

│ └── mediawiki/

├── docs/

├── screenshots/

└── README.md





---



\## Prérequis



\### Matériel / VM

\- 3 machines virtuelles Debian

\- Réseau interne fonctionnel



\### Logiciels

\- Ansible ≥ 2.12

\- OpenSSH

\- Python3



\### Accès

\- Accès root ou sudo

\- Connexion SSH par clé



---



\## Installation initiale

📄 Voir : `docs/installation.md`



---



\## Configuration Ansible



\### 1. Inventaire

Copier l’exemple :



```bash

cp ansible/inventory.ini.example ansible/inventory.ini





Modifier les IP selon l’environnement.



2\. Variables globales



Éditer :



ansible/group\_vars/all.yml





Exemple :



db\_name: mediawiki

db\_user: wikiuser

db\_password: CHANGE\_ME



3\. Collections requises



Installer si nécessaire :



ansible-galaxy collection install community.mysql



Exécution du déploiement



Lancer le playbook principal :



cd ansible

ansible-playbook -i inventory.ini site.yml



Vérification



Après exécution :



Services

systemctl status apache2

systemctl status mariadb



Base de données

mysql -e "SHOW DATABASES;"



Interface Web



Accéder à :



http://IP\_DU\_SERVEUR\_WEB/



Sécurité



Bonnes pratiques appliquées :



Authentification SSH par clé



Séparation Web / DB



Variables externalisées



Support Ansible Vault (optionnel)



Permissions strictes



Preuves \& captures



Les captures d’écran sont disponibles dans :



screenshots/





Exemples :



Exécution playbook



Services actifs



Page MediaWiki



Vérifications DB



Limitations connues



HTTPS non automatisé (à améliorer)



Mot de passe DB en clair (démo)



Pas de haute disponibilité



Améliorations futures



Intégration Let's Encrypt



Sauvegardes automatiques



Monitoring Zabbix



Ansible Vault



CI/CD GitHub Actions



Auteur



Wassim Ben Younes

Étudiant — Infrastructure informatique \& cybersécurité

📍 Québec, Canada

🔗 GitHub : https://github.com/wassim-18





