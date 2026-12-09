# Contrôleur Ansible · Labo local sous Windows (WSL)

**Wassim Ben Younes** · Inventaire → rôles → aperçu → application → deuxième passage.

Cette édition lance **vraiment Ansible** sous Linux. Pour rendre l’exercice simple, les deux noms de serveur `http1` et `db1` sont des alias qui exécutent leurs tâches **sur le même poste**. Le playbook écrit seulement deux petits fichiers dans `etat/`. Il ne lance pas Apache, MariaDB, une VM ni un serveur distant, et n’a pas besoin d’un compte cloud.

## 1. Préparer ton PC

1. Extrais le ZIP. Ouvre `demo-controleur-ansible.html` dans ton navigateur pour commencer sans installation.
2. Si Ubuntu/WSL n’est pas encore installé, suis [Installer WSL – Microsoft Learn](https://learn.microsoft.com/fr-ca/windows/wsl/install) : ouvre PowerShell en administrateur, lance `wsl --install -d Ubuntu`, redémarre si Windows le demande et ouvre Ubuntu.
3. Dans Ubuntu, ouvre le dossier extrait. Pour obtenir son chemin, ouvre le dossier dans l’explorateur de fichiers Windows et lance `wsl -d Ubuntu` dans sa barre d’adresse. Ubuntu s’ouvre dans ce dossier. Puis copie-le dans ton dossier Linux :

   ```bash
   mkdir -p ~/laboratoires
   cp -r . ~/laboratoires/Controleur-Ansible
   cd ~/laboratoires/Controleur-Ansible
   ```

   Cette étape suppose que le fichier `labo.sh` est visible dans le dossier de départ (`ls`) et que la destination n’existe pas déjà.

4. Dans ce dossier Linux, prépare l’environnement isolé :

   ```bash
   sudo apt update
   sudo apt install -y python3-venv
   python3 -m venv .venv
   .venv/bin/python -m pip install "ansible-core>=2.19,<2.20"
   ```

   Ansible Core 2.19 demande Python 3.11 ou plus récent sur le contrôleur. Ubuntu 24.04 LTS convient. L’installation utilise Internet, mais le labo s’exécute hors ligne après l’installation. N’utilise pas `sudo` pour lancer le labo.

## 2. Faire le labo

| Commande | À observer |
| --- | --- |
| `bash labo.sh ping` | Les deux alias affichent `pong`. C’est le test du module Ansible, pas un ping ICMP. |
| `bash labo.sh apercu` | L’aperçu affiche les changements prévus sans écrire les fichiers. |
| `bash labo.sh appliquer` | Premier passage : `changed=1` pour chaque hôte. |
| `bash labo.sh appliquer` | Second passage : `changed=0` pour chaque hôte si rien n’a changé. |

Vérifie les fichiers produits avec `cat etat/http1/wiki.ini etat/db1/base.ini`.

**Exercice :** dans `inventaire.yml`, change `wiki_title`. Fais un aperçu, puis lance `bash labo.sh web`. Compare les deux fichiers : seul le fichier Web doit changer. Voilà le rôle de `--limit web`.

**Prochaine étape :** [voir le projet MediaWiki d’origine](https://github.com/wassim-18/ansible-mediawiki-automation) pour la topologie avec un contrôleur, deux vraies machines Debian et une connexion SSH. Le labo local ne valide pas ce déploiement. Pour une exécution cloud distincte sans WSL, voir le [labo Apache avec GitHub Actions](https://github.com/wassim-18/labo-cloud-ansible).
