# Présentation du projet

Ce programme permet d’aider au quotidien les techniciens réseaux. 
En effet il permet de vérifier et consulter plusieurs informations essentielles au bon fonctionnement d’une configuration réseau.
L’objectif est donc de pouvoir gagner du temps pour la gestion de son parc informatique grâce à des  scripts en Bash. Mais on peut également gérer une base de données SQL


## Commencer lancer le projet ?

Pour lancer le projet, il faut souplement télécharger le fichier qui correspond à la gestion du parc informatique.
Par la suite il vous suffit d’aller directement dans le dossier via le terminal et ainsi l’exécuter avec la commande «./myGest_IOnR»


### Description

Je vais vous présenter les fonctionnalités possibles grâce à ce gestionnaire de l’inventaire du parc informatique.
Il vous suffit d’écrire le chiffre 1 pour accéder au serveur et 0 pour le client.


Voici les paramètres possibles dans gestion du parc : 

    • Consulter des données
      - Le nom de la machine
      - Adresse Mac
      - Adresse IP
      - Masque
      - Type  ( machine, switch, serveur)

Il est également possible de voir l’ensemble des informations ou bien seulement celles que vous désirez.
      
    • L’ajout de données

L’ajout des données correspond à celle que nous pouvons consulter.

    • La suppression des données

    • La modification est également possible.


Voici les paramètres possibles dans Outils réseau : 

    • Tester une IP
      
    • Tester un port TCP

    • Tester un DNS
      
    • Consulter les IP actives
      
    • Générer un .txt depuis la base de données

Répartition des tâches :

Pour pouvoir réaliser le projet nous nous sommes répartis les tâches car je n’étais pas seul. 
Maréchal Thonny et Tafroukte Noam m’ont accompagné sur ce projet.

Pour commencer nous avons créé un trello pour savoir qui devait faire quoi.

### Voici les tâches réparties

    • Partie 1,4,5 : Maréchal Thonny
    • Partie 2,4,5 : Leroy Théo
    • Partie 4,5 : Tafroukte Noam

### Partie 1 – Gestion du parc

Cette mission consiste à créer une base de données pour pouvoir ainsi créer, ajouter, supprimer et modifier des informations pour gérer le parc informatique.

### Partie 2 – Outils réseau 

Cette mission avait pour but de pouvoir offrir des éléments qui seront utiles pour les techniciens réseaux. 
Ce sont donc, des petits scripts en Bash qui ont été conçus afin de pouvoir tester une IP, un port TCP.
Puis, un outil permettant de générer un .txt depuis la base de données.
Et pour finir cette partie, c’est la consultation des IP actives pour les tester.

### Partie 3 – Installateur

Ici c’est l’installation des paquets au bon fonctionnement des scripts.
De ce fait, au lancement du fichier.sh MyGestIOnR.sh il y aura une installation automatique des paquets.

### Partie 4 – Ajout de fonctionnalités

Par la suite, nous avons ajouté le fait de pouvoir tester le DNS dans outils réseau.

### Partie 5 – Gestion des versions et publications

Cette partie consiste à la création d'un profil GitHub en publique afin de publier notre projet avec une présentation de celui-ci.