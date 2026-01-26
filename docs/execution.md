\# Exécution du déploiement — MediaWiki avec Ansible



\## 1. Objectif

Ce document décrit la procédure complète pour lancer

l’automatisation Ansible et déployer MediaWiki sur les serveurs.



---



\## 2. Préparation de l’inventaire



Copier le fichier exemple :



`bash



cp ansible/inventory.ini.example ansible/inventory.ini



Modifier ensuite :



nano ansible/inventory.ini





Adapter les adresses IP et utilisateurs si nécessaire.



3\. Configuration des variables



Copier le fichier de variables :



cp ansible/group\_vars/all.yml.example ansible/group\_vars/all.yml





Éditer :



nano ansible/group\_vars/all.yml





Modifier au minimum :



db\_password: CHANGE\_ME



4\. Installation des dépendances Ansible



Installer la collection MySQL :



ansible-galaxy collection install community.mysql





Vérifier :



ansible-galaxy collection list | grep mysql



5\. Test de connectivité



Avant exécution :



ansible -i ansible/inventory.ini all -m ping





Tous les hôtes doivent répondre : SUCCESS.



6\. Lancement du playbook principal



Se placer dans le dossier ansible :



cd ansible





Lancer :



ansible-playbook -i inventory.ini site.yml





Pendant l’exécution :



Vérifier l’absence d’erreurs rouges



Surveiller les tâches FAILED



7\. Résultat attendu



À la fin du déploiement :



Apache installé et actif



MariaDB installé et actif



Base MediaWiki créée



MediaWiki déployé dans /var/www/html/mediawiki



VirtualHost Apache actif



8\. Journalisation



Pour conserver une trace :



ansible-playbook -i inventory.ini site.yml | tee deploy.log





Le fichier deploy.log contiendra la sortie complète.



9\. Relance après correction



En cas d’erreur :



ansible-playbook -i inventory.ini site.yml --limit webservers

ansible-playbook -i inventory.ini site.yml --limit dbservers





Permet de relancer partiellement.

