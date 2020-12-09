### UML du projet

![](https://cdn.discordapp.com/attachments/765858190926938122/786174426780663858/unknown.png)

Dans notre UML nous pouvons apercevoir trois class:
* User
* GameLevel
* vehicules 

La class User correspond à tout ce qui concerne les utilisateurs donc son pseudo et un historique de ses sauvegardes.
Dans celle-ci nous avons trois méthodes (fonctions):
1. sauvegarder: permet à l’utilisateur de stocker sa partie
2. delete: permet de supprimer une des ses sauvegardes.
3. startGame: permet de lancer le jeu






La class GameLevel correspond à tout ce qui permet d’initier un niveau.
Nous avons l’initialisation du score et du timer. 
Dans celle-ci nous avons 2 méthodes:
1. commencer: permet à l'utilisateur de lancer le niveau où il se trouve pour commencer à y jouer
2. nextNiveau: permet d'accéder au niveau suivant lorsque le niveau actuel est gagné

La class vehicules regroupe tous les éléments qui caractérisent les véhicules de chaque niveau.
* Nous initialisations les données des véhicules c’est à dire leur abscisse et leur ordonné
* Nous avons également plusieurs méthodes qui agissent sur les différents véhicules. Exemple: pouvoir les déplacer avec la souris, vérifier les différentes collisions entre 
