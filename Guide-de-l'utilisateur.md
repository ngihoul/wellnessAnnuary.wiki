Le but de ce wiki est d'aider les utilisateurs à découvrir et comprendre comment utiliser l'annuaire Bien-Être.

# Modules communs
## Menu de navigation
Le menu de navigation reste toujours accessible en haut de page. Il se compose de :  
* Le logo Bien-Être qui permet de revenir à la [page d'accueil](https://github.com/ngihoul/wellnessAnnuary/wiki/_new#accueil---) à tout moment
* Un lien "Catégories" qui déroule la liste de toutes les [catégories](https://github.com/ngihoul/wellnessAnnuary/wiki/_new#cat%C3%A9gories---category) disponibles sur le site
* Un lien vers la page "Newsletter"
* Un lien vers la page "Nous contacter"
* Un lien vers la page "A propos"
* Une loupe qui permet d'accéder au module de recherche à tout moment. La loupe apparait seulement lorsque le module de recherche principal n'est plus visible à l'écran.
* Un personnage qui permet soit : 
  * d'accéder au formulaire de connexion ou d'inscription
  * à son profil, si on est déjà connecté (un cercle vert indique si vous êtes connecté ou non).

## Module de recherche
Le module de recherche est toujours accessible : 
* en haut de la [page d'accueil](https://github.com/ngihoul/wellnessAnnuary/wiki/_new#accueil---)
* via la loupe dans le [menu de navigation](https://github.com/ngihoul/wellnessAnnuary/wiki/_new#menu-de-navigation)  
Les recherches fonctionnent sur base de 3 critères : 
* nom d'un prestataire
* une catégorie
* un lieu
Si aucun de ces critères n'est complété, la recherche affiche tous les prestataires.


# Pages
## Accueil - /
La page d'accueil est le point d'entré du site Bien-Être.  
Sur cette page, vous retrouvez : 
* Le module de recherche principal
* La catégorie du moment
* Un slider d'images selectionnées par l'administrateur
* Les 4 derniers prestataires inscrits et vérifiés

## Catégories - /category/
La page catégories liste toutes les catégories disponibles sur le site.  
Les catégories sont listées par ordre alphabétique.  
La description de chaque catégorie est affichée ainsi qu'un lien vers tous les prestataires de la catégorie.  

## Détail d'une catégorie - /category/{nom_categorie}/
La page de détail d'une catégorie reprend le nom, la description et l'image de présentation de la catégorie en haut de page.  
En dessous, les prestataires de cette catégorie sont listés : une page contient 10 prestataires et un système de pagination permet de naviguer de page en page.  

## Fiche d'un prestataire - /provider/{id_prestataire}
La fiche prestataire reprend : 
* Le nom, l'adresse complète et le logo en haut de page
* La description ainsi que la liste des catégories auxquelles est attaché ce prestataire
* Une carte indiquant où se trouve le prestataire ainsi que ses coordonnées (site internet, téléphone et adresse mail).
* La liste des stages en cours ou à venir
* La liste des promotions en cours ou à venir
* Les photos de ce prestataire
* Les prestataires similaires (les prestataires de la même catégorie et de la même région)

Un internaute connecté peut ajouter ou supprimer ce prestataire de ses favoris grâce au pouce vert ou rouge en haut à droite.  

Sur cette même page, le prestataire connecté peut : 
* Se déconnecter
* Modifier la page (les données principales)
* Ajouter ou supprimer une catégorie
* Ajouter, modifier ou supprimer un stage
* Ajouter, modifier ou supprimer une promotion

## Login - /login/
La page de connexion contient un formulaire classique de connexion (adresse mail et mot de passe).  
Il est possible de demander que le site se souvienne de l'utilisateur. Ainsi, l'utilisateur n'est pas déconnecté pendant une durée d'1 mois sauf s'il se déconnecte manuellement ou utilise un nettoyeur automatique de données (ex: CCleaner).  
La page de connexion permet également aux nouveaux utilisateurs de s'inscrire. Dans ce cas, il est redirigé vers la page d'inscription.  
Cette page contient aussi un lien "Mot de passe oublié ?" qui permet de demander un nouveau mot de passe.  

## Inscription - /register/{customer|provider}
Un premier écran demande si l'utilisateur souhaite s'inscrire en tant que prestataire de service ou utilisateur particulier. Ensuite, l'utilisateur est redirigé vers le formulaire d'inscription adéquat.  
L'inscription est validée uniquement après avoir cliqué sur le lien envoyé par mail.

## Profil d'un internaute - /profile/
Cette page présente le profil d'un internaute.  
Sur cette page, l'internaute peut : 
* Se déconnecter
* Mettre à jour son profil
* Gérer ses prestataires favoris

## Panneau d'administration - /admin/
L'interface administrateur permet aux administrateurs de :
* Gérer les catégories
  * Ajouter, Modifier, supprimer
  * Définir comme cvatégorie du moment
  * Valider une catégorie
* Gérer les utilisateurs
* Gérer le slider
  * Ajouter, modifier, supprimer des images
  * Modifier l'ordre des slides