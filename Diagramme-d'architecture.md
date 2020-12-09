### Diagramme d'architecture

![](https://cdn.discordapp.com/attachments/765858190926938122/786174185184952320/unknown.png)

1. Le joueur arrive sur la page d'accueil du jeu
2. Il a ensuite la possibilité d’accéder à sa page profil ou au classement du jeu
     * Ces deux pages auront accès au cloud/backend afin de récupérer toutes les informations qui s’y trouvent (score, pseudo, niveau)

3. Depuis la page “Sauvegarde profil” il peut accéder au premier niveau du jeu
4. A la fin du niveau 1, il peut accéder au niveau suivant.
     * A chaque niveau, il y aura une sauvegarde automatique qui enverra les informations vers le cloud

5. A la fin du dernier niveau, il retourne à la page d'accueil où il peut relancer une nouvelle partie.

Les sauvegardes se feront à la demande du joueur ou se feront à la fin des niveaux de manière automatique quand on passera au niveau suivant.




