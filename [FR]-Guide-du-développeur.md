Ce guide a pour but de donner plus d'explications sur certaines pratiques qui sortent des sentiers battus.

## Stack
* Docker & Docker-compose
* Symfony 6.0.2
* PHP 8.0.12
* PHPMyAdmin 5.1.1
* MySQL 8.0.27
* SaSS
* Maildev
* Cron jobs

## URLs
Website : `http://localhost:8000`  
PHPMyAdmin: `http://localhost:8080`  
Maildev : `http://localhost:8081`  

## Répertoires
* Fichiers Javascript : [`/annuary/assets/js/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/assets/js)
* Fichiers SCSS (SASS) : [`/annuary/assets/styles/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/assets/styles)
* Images du design : [`/annuary/public/img/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/public/img)
* Images du slider & photos des prestataires : [`/annuary/public/uploads/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/public/uploads)
* Avatars des internautes : [`/annuary/public/uploads/avatar/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/public/uploads/avatar)
* Images des catégories : [`/annuary/public/uploads/category/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/public/uploads/category)
* Logos des prestataires : [`/annuary/public/uploads/logo/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/public/uploads/logo)
* PDF des promotions : [`/annuary/public/uploads/promotions/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/public/uploads/promotions)

## Commande personnalisée
Afin de supprimer les utilisateurs enregistrés mais non vérifiés par mail après 24h, une commande personnalisée a été créée.  
Celle-ci se trouve dans : [`/annuary/src/Command/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/src/Command).  
Cette commande peut s'exécuter manuellement via le terminal : `php bin/console app:delete:unverified-users`  
  
Cette commande supprimera toutes les données en base de données liées aux utilisateurs qui n'ont pas vérifié leur adresse mail endéans les 24 heures.  
De plus, cette commande inscrit le nombre d'utilisateurs supprimés dans le fichier de log : `annuary/var/log`
  
Elle est aussi utilisée dans le cron job décrit ci-dessous.


## Cron jobs
Un serveur particulier est déployé dans un conteneur Docker afin d'exécuter tous les jours à 4h du matin la commande `php bin/console app:delete:unverified-users` expliquée ci-dessus.
  
Afin de modifier la périodicité d'exécution, il faut modifier le fichier [crontab](https://github.com/ngihoul/wellnessAnnuary/blob/main/cron/crontab).  
  
Le script peut également être adapté : [script.sh](https://github.com/ngihoul/wellnessAnnuary/blob/main/cron/script.sh)

## Service FileService
Un service FileService a été créé afin de gérer les fichiers.  
Ce service traite le fichier uploadé et l'enregistre dans le dossier adéquat.  
Ce service ne possède qu'une méthode : `save(uploadedFile, uploadDirectory)`  
  
Ce service se trouve dans le répertoire [`/annuary/src/Service/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/src/Service)

## Extension Twig
Une extension Twig a été créée pour afficher le dropdown menu des catégories.  
Il se trouve dans le répertoire [`/annuary/src/Twig/`](https://github.com/ngihoul/wellnessAnnuary/tree/main/annuary/src/Twig)

## Cache
Initialement, le site devait utiliser le cache du serveur.  
Cette fonctionnalité a été abandonnée par manque de temps.

## Paramètres
Les paramètres sont paramétrés pour fonctionner sur un environnement de DEV.  
Pour la mise en production, il faut modifier les fichiers [`/annuary/config/services.yaml`](https://github.com/ngihoul/wellnessAnnuary/blob/main/annuary/config/services.yaml)et /[`/annuary/config/packages/twig.yaml`](https://github.com/ngihoul/wellnessAnnuary/blob/main/annuary/config/packages/twig.yaml) en decommentant les paramètres commentés et en commentant les non-commentés.
