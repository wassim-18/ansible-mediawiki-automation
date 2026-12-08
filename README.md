# MediaWiki : un déploiement automatisé avec Ansible

**Un contrôleur, deux serveurs Debian et un playbook pour passer de machines vides à un wiki prêt à configurer.** Ce laboratoire sépare le serveur Web de la base et regroupe les étapes répétitives dans des rôles Ansible.

```mermaid
flowchart LR
    C["Contrôleur Ansible"] -->|SSH| W["http1 · Apache + PHP + MediaWiki"]
    C -->|SSH| D["db1 · MariaDB"]
    W -->|Connexion à la base du wiki| D
```

| Étape | Ce que le dépôt montre |
|---|---|
| Préparer MariaDB | Installer le service, créer la base et attribuer des privilèges au compte applicatif |
| Préparer le serveur Web | Installer Apache et PHP, activer la réécriture d’URL |
| Déployer MediaWiki | Récupérer l’archive, préparer le répertoire et configurer l’hôte virtuel Apache à partir d’un modèle |

## Refaire le laboratoire

Sur un réseau de test isolé, préparer deux hôtes Debian joignables en SSH depuis le contrôleur Ansible, avec Python et un compte autorisé à élever ses privilèges. Utiliser un compte dédié plutôt que d’autoriser les connexions root par mot de passe.

Depuis la racine du dépôt :

```bash
cd ansible
cp inventory.ini.example inventory.ini
cp group_vars/all.yml.example group_vars/all.yml
ansible-galaxy collection install community.mysql
```

Adapter les hôtes, le compte SSH, la version MediaWiki et les variables de base de données. Garder le secret hors du dépôt. L’exemple utilise une version de laboratoire : avant tout redéploiement, vérifier la version et le chemin de l’archive dans le rôle. Restreindre l’accès réseau à MariaDB au seul serveur Web et adapter l’autorisation du compte de base avant tout usage hors laboratoire.

```bash
ansible -i inventory.ini all -m ping
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml
```

Le playbook prépare l’hébergement. Il ne termine pas l’installation depuis l’assistant Web ni ne crée le fichier `LocalSettings.php`. Après l’exécution, vérifier qu’Apache et MariaDB sont actifs, terminer l’assistant, puis créer et relire une page de test.

[Playbook](ansible/site.yml) · [Rôles](ansible/roles/) · [Modèle d’hôte virtuel](ansible/roles/mediawiki/templates/mediawiki.conf.j2)

**Périmètre :** revue des fichiers du dépôt, sans nouveau déploiement sur des machines Debian.
