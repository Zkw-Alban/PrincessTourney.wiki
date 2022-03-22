# Objets
Tous les objets décris ci-dessous sont en réalité des tableaux. Chaque entrée de ces tableaux a une signification particulière ce sens doit être gardé.
## Joueurs
L'état du jeu est contrôlé par un tableau représentant les joueurs. C'est ce tableau (listeJoueurs) qui est envoyé aux clients pour qu'ils puissent actualiser le jeu. Il y a un grand tableau contenant tous les joueurs de partie. Chaque joueur est définit par 7 attributs :
- id du joueur (allant de 0 à 4)
- statut (1 = en vie, 0 = mort) 
- main du joueur (les 2 cartes qu'il possède, il existe l'emplacement 0 (gauche) et 1 (droite))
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

- **initDeck()** : réinitialise le DECK avec les 21 cartes à l'intérieur et renvoie le DECK mélangé dans la variable globale DECK. Utilisé lorsqu'une nouvelle partie est lancée.
- **tourSuivant()** : une fois qu'un joueur a achevé son tour, vérifie qui est le prochain joueur à jouer et met  à jour la variable globale tourActuel. tourActuel contient un objet Joueur.
- **getCard(idCard, emplacement, joueur)** : _idCard : entier, emplacement : entier (0 ou 1), joueur : objet Joueur._ Assigne au joueur donné la carte donnée à l'emplacement donné.
- **getCardInHand(joueur)** : _joueur : objet Joueur_. Renvoie la carte que le joueur donné a en main.
- **pioche(joueur)** : _joueur : objet Joueur_. Enlève la première carte du DECK et l'assigne à l'emplacement vide dans la main du joueur (ou la main gauche (emplacement 0) si aucune carte n'est en main).
- **checkVictory()** : détermine quel(s) joueur(s) ont gagné la partie. Renvoie la variable globale winner avec le nom du/des vainqueur(s).
- **jouer(joueur, carteJouee, emplacement, joueurCible, roleCible)** : _joueur : objet Joueur, carteJouee : objet Carte, emplacement : 0 ou 1, joueurCible : entier allant de 0 à 4, roleCible : nom de la carte ciblée (ex. : "Espionne", "Roi", "Prince")._ Vérifie que les conditions pour jouer la carte sélectionnée sont valides. Les effets de la cartes sont ensuite appliqués. Cette fonction appelle validerJouer(), puis checkVictory() et tourSuivant().
- **validerJouer(joueur, carteJouee, emplacement)** : _joueur : objet Joueur, carteJouee : objet Carte, emplacement : 0 ou 1._ Historise la carte jouée (Joueur[3] et [4]) et vide son emplacement source.
- **newGame(nbJoueurs)** : _nbJoueurs : nombre entier (non utilisé pour le moment)._ Commence une nouvelle partie en réinitialisant toutes les variables.
- **getPlayerFromName(name)** : _name : nom du joueur en chaîne de caractères._ Retrouve l'id du Joueur associé au nom (Joueur[0]).

# Communications client-server

# Déroulement de la partie d'un point de vue technique