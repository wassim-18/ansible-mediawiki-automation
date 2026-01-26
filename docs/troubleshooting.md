\# Troubleshooting — Dépannage MediaWiki avec Ansible



\## 1. Erreur : Host unreachable / Permission denied (SSH)



\### Symptôme



UNREACHABLE! => Failed to connect





\### Cause

\- Clé SSH non copiée

\- Mauvais utilisateur

\- Pare-feu bloquant SSH



\### Solution

```bash

ssh-copy-id root@IP\_SERVEUR

systemctl status ssh



2\. Erreur : community.mysql not found

Symptôme

ERROR! couldn't resolve module community.mysql



Cause



Collection MySQL non installée.



Solution

ansible-galaxy collection install community.mysql



3\. Erreur : MariaDB socket not found

Symptôme

Can't connect to local MySQL server



Cause



Service MariaDB arrêté.



Solution

systemctl restart mariadb

systemctl status mariadb



4\. Erreur : Apache ne démarre pas

Symptôme

Job for apache2.service failed



Cause



Erreur VirtualHost ou port occupé.



Solution

apachectl configtest

journalctl -xeu apache2



5\. Erreur : Page MediaWiki blanche

Cause



Permissions incorrectes



PHP manquant



Solution

chown -R www-data:www-data /var/www/html/mediawiki

apt install php-mbstring php-intl

systemctl reload apache2



6\. Erreur : Accès DB refusé

Symptôme

Access denied for user



Cause



Mauvais mot de passe DB.



Solution



Modifier :



ansible/group\_vars/all.yml





Puis relancer le playbook.



7\. Debug avancé



Mode verbose :



ansible-playbook -i inventory.ini site.yml -vvv





Permet d’analyser précisément les erreurs.

