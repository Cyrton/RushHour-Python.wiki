# Projet Python
## RushHour

### Présentation Client

Notre projet de jeu “RushHour” est réalisé dans le cadre d’un de nos cours, nous n’avons donc pas de réel client. 
Mais nos potentiels clients sont toutes les personnes voulant jouer au jeu et possédant un ordinateur.

### Glossaire

UML : Langage de Modélisation Unifié (en: Unified Modeling Language)

MVP : Produit minimum viable (en: minimum viable product)

Agile : Les méthodes agiles caractérisent un mode de gestion des projets informatiques privilégiant le dialogue entre toutes les parties prenantes, clients, utilisateurs, développeurs et autres professionnels du projet, la souplesse en cours de réalisation, la capacité à modifier les plans et la rapidité de livraison.

Sprint : On entend par sprint des itérations de courtes durées décomposant un processus de développement souvent complexe afin de le rendre plus simple et plus facile à réadapter et à améliorer en fonction du résultat des évaluations intermédiaires.

Pair Programming : programmation par pairs est une méthode de travail dans laquelle deux développeurs travaillent ensemble sur un même poste de travail.

### Présentation du Projet
Le choix de notre projet est le suivant : nous avons décidé de réaliser le jeu “RushHour” qui est un jeu assez connu. 

Celui-ci consiste à faire sortir une voiture rouge d’un carré contenant d’autres voitures lui bloquant la sortie, en les bougeant horizontalement ou verticalement vous arriverez à faire sortir la voiture rouge du carré et gagner la partie. 


Toute personne ayant un ordinateur pourra donc jouer au jeu. Quand le joueur aura lancé le jeu, il pourra s’identifier via un pseudo. 
Ensuite, il pourra décider de charger sa partie s’il en avait déjà une en cours ou de repartir de 0 et donc de refaire tous les niveaux disponibles.

Chaque niveaux de difficultés contiendra 3 “parties différentes” (cela évitera que le joueur réalise à chaque fois les mêmes parties et donc la disposition des véhicules au début de la partie ne sera pas la même) pour permettre au joueur d’avoir une expérience de jeu variée. 
Il pourra aussi sauvegarder son avancement pour reprendre sa partie plus tard ou encore avoir une vision sur ses différents scores réalisés sur les différents niveaux.




### Objectif Client
L’objectif est de permettre à toute personne voulant jouer au jeu et possédant un ordinateur de pouvoir le faire de manière simple.
Que l’utilisateur ait une expérience de jeu sans bug et qu’il s’amuse avant toute chose c’est ce que nous recherchons lors d’un jeu.

### Intervenant
Nos professeurs pour notre évaluation et nous même PERDAENS Martin et TONGRES Cyril responsable de ce projet.
 
### Cible/Utilisateurs
Le jeu cible toutes les tranches d'âge de personnes étant capables d’utiliser et ayant un ordinateur. 

### Méthodologie de travail
Pour ce projet, nous allons travailler de manière “agile” en se fixant des petits objectifs comme des “users stories” et nous allons les implémenter petit à petit. 

Nous aurons aussi des contacts réguliers avec notre client sous forme sprint review à la fin de chaque sprint (un sprint durera 2 semaines). Cela aura pour but de lui faire des démos régulièrement et savoir ce qui lui convient ou non. 

Nous réaliserons aussi des séances de peer programming afin de ne pas coder chacun dans notre coin avec la situation actuelle et garder un contact fréquent au sein du groupe.

### Planification
Le projet se déroule sur environ 2 mois comme nous nous disons agile cette période peut être variable tout cela n’est qu’une estimation de la charge de travail à réaliser.

La date de fin du projet est prévue pour le 25 décembre.
Dans un premier temps, nous allons réaliser le MVP de notre projet. Celui-ci sera réalisé pour le 13 novembre au plus tard.
Une fois notre MVP réalisé nous pourrons passer au développement de la version GUI de notre application et de ses fonctionnalités. 
Nous aurons des objectifs toutes les 2 semaines comme expliqué dans la méthodologie utilisée. 
Remise du projet pour les vacances de Noël.







### Fonctionnalitées
Pouvoir jouer au jeu.
lancer le jeu
s’identifier via un pseudo
lancer une partie
pouvoir déplacer les voitures horizontalement ou verticalement en fonction de la voiture sélectionnée
pouvoir identifier les différentes voitures et surtout reconnaître la voiture rouge pour savoir la voiture que le joueur doit faire sortir
avoir une animation quand la voiture rouge sort du carré (pour confirmer que le niveau est réussi)
Avoir différentes difficultés de niveaux et différents cas par niveaux (3 niveaux avec 3 cas possibles)
Pouvoir sauvegarder sa partie en cours à la fin d’un niveau via le bouton sauvegarde soit de manière automatique.
Être capable de récupérer une partie grâce aux sauvegardes.
Lors d’une partie, pouvoir remettre les voitures comme au début de la partie via un bouton reset (sans que le score ne soit impacté)
Voir son score dans un classement et le comparer avec celui d’autres personnes en local (par niveau et/ou general)
Grâce à un menu déroulant pouvoir sélectionner le type de comparaison, par niveau ou général 
Pouvoir supprimer une de ses sauvegardes.

### Contraintes
Le projet doit être et sera réalisé dans le langage python version 3.x.
Pouvoir interagir un minimum avec le jeu en console et avec une interface graphique.
Le fait de ne pas avoir de réel client nous rend dans un travail assez flou où nous devons définir nos propres objectifs au niveau fonctionnalités du projet.


















### Le diagramme UML




Dans notre UML nous pouvons apercevoir trois class:
User, GameLevel, vehicules 

![](https://cdn.discordapp.com/attachments/765858190926938122/786174426780663858/unknown.png)

La class User correspond à tout ce qui concerne les utilisateurs donc son pseudo et un historique de ses sauvegardes.
Dans celle-ci nous avons trois méthodes (fonctions):
sauvegarder: permet à l’utilisateur de stocker sa partie
delete: permet de supprimer une des ses sauvegardes.
startGame: permet de lancer le jeu






La class GameLevel correspond à tout ce qui permet d’initier un niveau.
Nous avons l’initialisation du score et du timer. 
Dans celle-ci nous avons 2 méthodes:
commencer: permet à l'utilisateur de lancer le niveau où il se trouve pour commencer à y jouer
nextNiveau: permet d'accéder au niveau suivant lorsque le niveau actuel est gagné

La class vehicules regroupe tous les éléments qui caractérisent les véhicules de chaque niveau.
Nous initialisations les données des véhicules c’est à dire leur abscisse et leur ordonné
Nous avons également plusieurs méthodes qui agissent sur les différents véhicules. Exemple: pouvoir les déplacer avec la souris, vérifier les différentes collisions entre elles, etc.

Lien entre les différentes class:

Entre les class vehicules et GameLevel, nous avons une dépendance, puisque la class GameLevel utilise les méthodes qui se trouvent dans la class vehicules.

Entre les class User et GameLevel, nous avons une association puisque la class user permet d'accéder à la class GameLevel en lançant des méthodes qui permettent d'accéder à cette class.























### Le diagramme d'architecture

![](https://cdn.discordapp.com/attachments/765858190926938122/786174185184952320/unknown.png)

Le joueur arrive sur la page d'accueil du jeu
Il a ensuite la possibilité d’accéder à sa page profil ou au classement du jeu
 Ces deux pages auront accès au cloud/backend afin de récupérer toutes les informations qui s’y trouvent (score, pseudo, niveau)

Depuis la page “Sauvegarde profil” il peut accéder au premier niveau du jeu
A la fin du niveau 1, il peut accéder au niveau suivant.
A chaque niveau, il y aura une sauvegarde automatique qui enverra les informations vers le cloud

A la fin du dernier niveau, il retourne à la page d'accueil où il peut relancer une nouvelle partie.

Les sauvegardes se feront à la demande du joueur ou se feront à la fin des niveaux de manière automatique quand on passera au niveau suivant.

