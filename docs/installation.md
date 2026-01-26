\# Installation initiale — Environnement MediaWiki avec Ansible



\## 1. Objectif

Ce document décrit la procédure d’installation et de préparation

des machines nécessaires au déploiement automatisé de MediaWiki.



Il permet de garantir un environnement cohérent avant l’exécution

des playbooks Ansible.



---



\## 2. Machines requises



| Rôle        | Nom         | Système |

|-------------|-------------|---------|

| Contrôleur  | ansible-ctrl| Debian  |

| Serveur Web | http1       | Debian  |

| Serveur DB  | db1         | Debian  |



---



\## 3. Installation du système



Sur chaque machine :



1\. Installer Debian (installation minimale recommandée)

2\. Configurer le réseau

3\. Mettre à jour le système :



`bash



apt update \&\& apt upgrade -y

&nbsp;

4\. Configuration réseau



Attribuer des adresses IP statiques.



Exemple :



Machine	IP

http1	192.168.56.11

db1	192.168.56.12



Vérifier :



ip a

ping 8.8.8.8



5\. Configuration SSH

5.1 Génération de clé (ansible-ctrl)

ssh-keygen -t ed25519





Appuyer sur Entrée pour accepter les valeurs par défaut.



5.2 Copie des clés

ssh-copy-id root@192.168.56.11

ssh-copy-id root@192.168.56.12





Tester :



ssh root@192.168.56.11

ssh root@192.168.56.12



6\. Installation d’Ansible (ansible-ctrl)

apt install -y ansible





Vérifier :



ansible --version



7\. Préparation des hôtes



Sur http1 et db1 :



apt install -y python3 sudo





Ansible nécessite Python pour fonctionner.



8\. Configuration du fichier hosts (optionnel)



Sur ansible-ctrl :



Éditer /etc/hosts :



nano /etc/hosts





Ajouter :



192.168.56.11   http1

192.168.56.12   db1



9\. Vérification de la connectivité Ansible



Depuis ansible-ctrl :



cd ansible

ansible -i inventory.ini webservers -m ping

ansible -i inventory.ini dbservers -m ping





Résultat attendu :



SUCCESS => pong



10\. Validation finale



Avant de continuer, vérifier :



SSH sans mot de passe fonctionnel



Ansible installé



Accès réseau OK



Python présent



Si tout est validé, passer à l’exécution du déploiement.

