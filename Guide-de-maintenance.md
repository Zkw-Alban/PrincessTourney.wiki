# Objets
Tous les objets décris ci-dessous sont en réalité des tableaux. Chaque entrée de ces tableaux a une signification particulière ce sens doit être gardé.
## Joueurs
L'état du jeu est contrôlé par les tableaux représentants les joueurs. Il y a un grand tableau contenant tous les joueurs de partie. Chaque joueur est définit par 7 attributs :
- id du joueur (allant de 0 à 4)
- statut (1 = en vie, 0 = mort) 
- main du joueur (les 2 cartes qu'il possède)
- dernière carte jouée 
- historique des cartes jouées 
- pseudo du joueur
- emplacement sur l'affichage (géré côté client, vide côté serveur). Sert à gérer l'ordre d'affichage pour que le joueur soit toujours sur les grandes cartes à gauche et que le joueur en haut soit le joueur suivant, et le joueur en bas le joueur précédent.

![image](https://user-images.githubusercontent.com/55787605/159028990-c10d731b-a1c9-4081-9888-b6ca7b55d909.png)


## Cartes

# Fonctions principales
## Client
## Serveur

# Communications client-server