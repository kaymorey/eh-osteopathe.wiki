### Téléchargement des sources et configuration du serveur
1. Télécharger les sources du projet
2. Placer les sources dans un dossier sur le serveur
3. Faire pointer le nom de domaine vers le dossier web/ du projet
- Sur l'espace OVH, se rendre dans l'onglet "Hébergements" (barre de gauche) et cliquer sur son domaine
- Cliquer sur l'onglet "Multisite"
- Sur la ligne correspondant au nom de domaine, cliquer sur l'icône crayon à droite et modifier le dossier racine pour qu'il corresponde au chemin vers le dossier web/ (par exemple www/emine-hakan/web si les sources du projet sont placées dans le dossier emine-hakan)
![](https://www.dropbox.com/s/zu9k3ic77qtqsdl/multisite-ovh.png?dl=0)
### Configuration de la base de données
4. Se connecter à sa base de données
- Pour OVH, accéder à https://phpmyadmin.ovh.net/
- Rentrer les informations de connexion à la base de données (indiquées sur l'espace client OVH) : Adresse du serveur, nom d'utilisateur et mot de passe.
![](https://www.dropbox.com/s/6samhqw7wonlg87/infos-bdd-ovh.png?dl=0)
5. Sur PHPMyAdmin, dans l'onglet SQL (barre du haut), copier-coller le contenu du fichier data.sql, et cliquer sur "Exécuter"
### Configuration du projet
6. Modifier le fichier de configuration 
- ouvrir le fichier app/config/prod.php
- Modifier les lignes host (adresse du serveur), dbname (nom de la base de données), user et password en fonction des informations de connexion à la base de données.
7. C'est tout !