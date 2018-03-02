# Table of Contents
* Introduction
* Hiérarchisation des cas d’utilisation
* Organisation






***

# Introduction
Contexte:

Différents chercheurs ont mis un place un outil prototype permettant d’effectuer une traduction entre le Wixárika (ou Huichol), langue parlé par des peuples indigènes du centre-ouest mexicain, vers l’espagnol ainsi que la traduction opposée. Notre projet consistera à mettre en place une interface utilisateur se reposant donc sur cet outil.

Objectifs:

Notre projet consistera à mettre en place une interface utilisateur qui exploite ces données récoltées.

* Proposer une interface permettant à l’utilisateur de saisir un texte afin qu’il soit traduit dans la langue opposée.
* Permettre à l’utilisateur de corriger une traduction déjà existante.
* Le système devra être développé en espagnol car il serait principalement utilisé par des chercheurs mexicains.


***

![cas](https://drive.google.com/open?id=1oUJwZkTTHx3S9fYx7wSs4xWyd6YLR7WJ)
# Hiérarchisation des cas d’utilisation
* Cas les plus prioritaires :
  * Entrer un texte en wixarika ou en espagnol
  * Afficher sa traduction

* Cas les moins prioritaires :
  * Modifier la traduction
  * Enregistrer la modification




***

# Description des cas d’utilisation les plus prioritaires


### Cas : Entrer un texte en wixarika ou en espagnol

Niveau : User Goal

Acteur : Utilisateur

Description : Permettre à l’utilisateur d’entrer une phrase dans une langue, afin d’avoir par la suite sa traduction.

Scenarii :

  1- L’utilisateur entre un texte sur le site.

### Cas : Afficher la traduction

Niveau : User Goal

Acteur : Système

Description : Afficher la meilleur traduction du texte saisie par l’utilisateur.

Scenarii:
  
  1- Le site envoie la requête à l’application.
  
  2- L’application cherche la meilleure traduction.

  3- Le site affiche la réponse donnée par l’application.

Extension :

  1.a- Le site n’arrive pas à contacter l’application.

     1.a.1- Le site envoie un message d’erreur
  
  2.a- L’application n’arrive pas à récupérer de traduction.
 
    2.a.1- Le site affichera le texte sans le traduire.

      2.a.2- Demande à l'utilisateur d'entrer une traduction.


### Cas : Modifier la traduction

Niveau : SubFunction

Acteur : Utilisateur

Description : L’utilisateur entre une nouvelle traduction.

Scenarii :

  1- Le site affiche une traduction.

  2- L’utilisateur entre une nouvelle traduction.
 
  3- Le système enregistre cette traduction dans la base de données.

Extension :

  3.a- Le système n’arrive pas à contacter la base de données.

    3.a.1- Prévient l’utilisateur qu’il est impossible de soumettre sa correction.


### Cas : Enregistrer modification dans la Base de Données

Niveau : SubFunction

Acteur : Système

Description : Le système enregistre la nouvelle traduction saisie par l’utilisateur dans la base de données.

Scenarii :

  1- Le système contacte la base de données.

  2- Le système envoie la traduction à la base de données.

Extension :

  1.a- Le système n’arrive pas à contacter la base de données.

    1.a.1- Prévient l’utilisateur qu’il est impossible de soumettre sa correction.


***

# Organisation
## Tâches
* A Appréhension de l’outil fourni
* B Développement de l’interface HTML
* C Interactions Interface/Outil
  * C.1 Saisie dans une langue puis affichage de la traduction dans l’autre
  * C.2 Permettre l’amélioration de la traduction
    * C.2.1 Mise en place d’une base de donnée
* D Tests Finaux



