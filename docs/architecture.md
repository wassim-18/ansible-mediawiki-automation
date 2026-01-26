\# Architecture — Automatisation MediaWiki avec Ansible



\## 1. Objectif du projet

Ce projet vise à automatiser le déploiement complet d’une plateforme MediaWiki

en utilisant Ansible, sur une infrastructure Linux distribuée.



L’objectif principal est de :

\- Réduire les interventions manuelles

\- Garantir la reproductibilité

\- Standardiser le déploiement

\- Faciliter la maintenance



---



\## 2. Vue globale de l’architecture



L’infrastructure repose sur trois machines virtuelles distinctes :



| Rôle            | Nom         | Description                              |

|-----------------|-------------|------------------------------------------|

| Contrôleur      | ansible-ctrl| Exécute les playbooks Ansible             |

| Serveur Web     | http1       | Héberge Apache, PHP et MediaWiki          |

| Serveur DB      | db1         | Héberge MariaDB (base MediaWiki)          |



---



\## 3. Topologie réseau (exemple laboratoire)



| Machine | Adresse IP        | Interface |

|---------|-------------------|-----------|

| http1   | 192.168.56.11     | eth0      |

| db1     | 192.168.56.12     | eth0      |



> Les adresses IP peuvent être adaptées selon l’environnement.



---



\## 4. Technologies utilisées



| Domaine        | Technologies |

|----------------|--------------|

| Automatisation | Ansible      |

| Web            | Apache, PHP  |

| Wiki           | MediaWiki    |

| Base de données| MariaDB      |

| OS             | Debian       |

| Sécurité       | SSH, Firewall|



---



\## 5. Organisation Ansible



Le projet est structuré selon les bonnes pratiques Ansible :



ansible/

├── site.yml

├── inventory.ini

├── group\_vars/

│ └── all.yml

└── roles/

├── apache/

├── mariadb/

└── mediawiki/





Chaque rôle gère un service spécifique.



---



\## 6. Flux de déploiement automatisé



1\. Le contrôleur Ansible se connecte aux serveurs via SSH.

2\. Installation automatique des paquets requis.

3\. Configuration de MariaDB et création de la base.

4\. Installation de MediaWiki sur le serveur web.

5\. Configuration Apache (VirtualHost).

6\. Redémarrage et validation des services.



---



\## 7. Sécurité et bonnes pratiques



\- Authentification SSH par clé

\- Séparation Web / DB

\- Gestion centralisée via Ansible

\- Variables externalisées

\- Possibilité d’intégration Ansible Vault



---



\## 8. Évolutions possibles



\- Sécurisation HTTPS (Let’s Encrypt)

\- Sauvegardes automatisées

\- Haute disponibilité

\- Monitoring (Zabbix)

\- CI/CD pour les playbooks





