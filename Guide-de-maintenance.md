# Objets
Tous les objets décris ci-dessous sont en réalité des tableaux. Chaque entrée de ces tableaux a une signification particulière ce sens doit être gardé.
## Joueurs
L'état du jeu est contrôlé par un tableau représentant les joueurs. C'est ce tableau (lsiteJoueurs) qui est envoyé aux clients pour qu'ils puissent actualiser le jeu. Il y a un grand tableau contenant tous les joueurs de partie. Chaque joueur est définit par 7 attributs :
- id du joueur (allant de 0 à 4)
- statut (1 = en vie, 0 = mort) 
- main du joueur (les 2 cartes qu'il possède)
- dernière carte jouée 
- historique des cartes jouées 
- pseudo du joueur
- emplacement sur l'affichage (géré côté client, vide côté serveur). Sert à gérer l'ordre d'affichage pour que le joueur soit toujours sur les grandes cartes à gauche et que le joueur en haut soit le joueur suivant, et le joueur en bas le joueur précédent.

![image](https://user-images.githubusercontent.com/55787605/159028990-c10d731b-a1c9-4081-9888-b6ca7b55d909.png)

## Cartes
Les cartes sont aussi représentées sous forme de tableau.
- id carte (représente aussi la puissance de la carte)
- image (lien vers l'image dans le serveur)
- nom 
- description

![image](https://user-images.githubusercontent.com/55787605/159030780-6599f073-e449-417d-8e0d-5912c645d3e3.png)

La carte "NOCARD" avec l'id -1 sert à représenter l'absence de carte et permet un affichage spécifique. Cette carte n'est jamais dans le paquet.

Au début de la partie, les 21 cartes sont placées dans le paquet (appelé DECK, voir la répartition des cartes dans le manuel utilisateur) et une carte en est enlevée. Le DECK est lui même une liste contenant les différentes cartes. Au début de la partie, le DECK est mélangé selon l'algorithme de Fisher-Yates pour garantir un tri aléatoire. Chaque fois qu'un joueur pioche une carte, la première carte du DECK disparaît de celui-ci et apparaît dans la main du joueur.

# Fonctions principales
## Client
## Serveur

# Communications client-server