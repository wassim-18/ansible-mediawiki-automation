\# Vérification du déploiement — MediaWiki avec Ansible



\## 1. Objectif

Ce document décrit les procédures permettant de vérifier

le bon fonctionnement de l’infrastructure après l’exécution

du playbook Ansible.



---



\## 2. Vérification des services



\### 2.1 Serveur Web (http1)



Sur le serveur web :



```bash

systemctl status apache2



Résultat attendu :



Service actif (active/running)



Aucun message d’erreur critique



2.2 Serveur Base de données (db1)



Sur le serveur DB :



systemctl status mariadb





Résultat attendu :



Service actif (active/running)



3\. Vérification de la base de données



Sur db1 :



mysql -u root





Puis :



SHOW DATABASES;





Résultat attendu :



mediawiki

information\_schema

mysql

performance\_schema



4\. Vérification réseau



Depuis ansible-ctrl :



ping 192.168.56.11

ping 192.168.56.12





Les deux hôtes doivent répondre.



5\. Vérification Web



Depuis un navigateur :



Accéder à :



http://192.168.56.11/





Résultat attendu :



Page d’installation MediaWiki



Assistant de configuration accessible



6\. Vérification des fichiers



Sur http1 :



ls -l /var/www/html/mediawiki





Résultat attendu :



Propriétaire : www-data



Permissions correctes



7\. Validation Apache



Lister les sites actifs :



apache2ctl -S





Vérifier la présence de :



mediawiki.conf



8\. Tests fonctionnels



Après installation via l’assistant Web :



Création d’un compte administrateur



Création d’une page test



Connexion/déconnexion



9\. Preuves attendues



Les éléments suivants doivent être capturés :



Sortie du playbook sans erreur



Status Apache / MariaDB



Page MediaWiki fonctionnelle



Liste des bases



À placer dans :



screenshots/



10\. Validation finale



Le projet est considéré comme valide si :



Tous les services sont actifs



MediaWiki est accessible



La base est fonctionnelle



Aucun message d’erreur critique n’est présent

