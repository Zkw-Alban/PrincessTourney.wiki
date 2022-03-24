La solution a été construite sous Visual Studio 2019.

# Objets
Tous les objets décris ci-dessous sont en réalité des tableaux. Chaque entrée de ces tableaux a une signification particulière dont le sens doit être gardé. Dans ce Guide, lorsqu'on parlera d'un objet Joueur ou Carte, la première lettre sera en majuscule.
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

# Communications client-server

Ce projet utilise la librairie socket.io pour gérer la communication entre le serveur nodeJS Express et les clients par websocket. Ce serveur écoute sur le port 1337 et va maintenir l'état du jeu dans des variables locales. Lorsque le client envoie un message ou réalise une action, un message est envoyé au serveur. Selon le type de message reçu, le serveur met à jour le jeu et renvoie l'état du jeu à tous les clients (qui actualisent leur affichage).

La librairie socket.io utilise un système de type de message. Lorsqu'un message est émit par le client ou le serveur, il prend deux arguments : le type et le message (exemple : _io.emit('piocher', [DECK.length, listeJoueurs, tourActuel]);_ - le type est "piocher" et le message est une liste d'informations). 

Pour que ce type de communication soit réceptionné, il faut que l'autre côté écoute avec la commande _socket.on('piocher', (objet) => {<écrire sa fonction>})_. On peut à tout moment créer de nouveaux types quand de nouvelles actions sont implémentées.

Ci-dessous les types de messages existants :
- loveLetterChat message : utilisé pour actualiser le chat quand quelqu'un envoie un message
- register : sert à vérifier l'inscription de l'utilisateur quand il rentre son nom (et lui assigne un rôle dans le jeu)
- startNewGame : envoie l'information qu'une nouvelle partie doit se lancer et réinitialise l'affichage du jeu
- piocher : envoie l'information que le joueur a pioché et renvoie l'état du jeu pour affichage
- jouer : envoie l'information que le joueur a joué et renvoie l'état du jeu pour affichage
- pretre : lorsqu'un joueur joue le prêtre, un message contenant la main du joueur ciblé est envoyé dans le chat uniquement à la personne ayant joué le prêtre

# Fonctions et variables principales
## Client

- **refreshGameState(listeJoueurs)** : _listeJoueurs : tableau contenant l'état du jeu envoyé par le serveur_. Fonction appelée quand le serveur envoie un message avec la liste des joueurs côté serveur (= l'état du jeu). Rafraîchit l'état du jeu visuellement.
- **getShowingOrder()** : Assigne à chaque joueur son placement sur le terrain de jeu sous forme d'entier placé dans la cellule [6] de chaque Joueur.
- **showCard(idCard, emplacement, joueur)** : _idCard : entier correspondant à Carte[0], emplacement : entier 0 ou 1, joueur : objet Joueur._ Affiche la carte donnée à l'emplacement sélectionné pour le Joueur passé en paramètre. Si le joueur est mort, affiche "Joueur éliminé".
- **checkComtesse(joueur)** : _joueur : objet Joueur._ Vérifie si la Comtesse doit obligatoirement être jouée.
- **piocher()** : Lorsqu'un joueur clique sur la pioche, cela lance la fonction piocher(). Si c'est bien au tour du joueur de jouer, envoie l'information de pioche au serveur.
- **jouer(emplacement)** : _emplacement : entier 0 ou 1._ Lorsque le joueur clique sur un bouton "Jouer", vérifie que c'est bien son tour de jeu et qu'il n'est pas obligé de joueur la Comtesse. Envoie au serveur la carteJouee, l'emplacement, le joueur ciblé et le rôle ciblé via la fonction validerJouer().
- **newGame(nbJoueurs)** : _nbJoueurs : entier_. Lorsque le joueur clique sur le bouton Nouvelle partie, envoie cette information au serveur. Le paramètre n'est pour l'instant pas utilisé.
- **function sendInfo()** : Lorsque le joueur s'enregistre via le bouton "Envoyer mon nom", le nom du joueur est envoyé au serveur.
- idJoueurClient : objet Joueur servant de référence au client pour savoir qui il est. Son id [0] est souvent comparé au tourActuel pour vérifier que c'est bien à son tour de jouer.
- tourActuel : objet Joueur correspondant au Joueur à qui c'est le tour de jouer.
- listeDesJoueurs : liste contenant tous les Joueurs et leurs informations.
## Serveur

- **DECK** : Variable contenant la liste des Cartes qu'il reste à piocher dans le paquet.
- **shuffle(array)** : _array : DECK_. Mélange le deck selon l'algorithme de Fisher-Yates.
- **initDeck()** : réinitialise le DECK avec les 21 cartes à l'intérieur et renvoie le DECK mélangé dans la variable globale DECK. Utilisé lorsqu'une nouvelle partie est lancée.
- **tourSuivant()** : une fois qu'un joueur a achevé son tour, vérifie qui est le prochain joueur à jouer et met  à jour la variable globale tourActuel. tourActuel contient un objet Joueur.
- **getCard(idCard, emplacement, joueur)** : _idCard : entier, emplacement : entier (0 ou 1), joueur : objet Joueur._ Assigne au joueur donné la carte donnée à l'emplacement donné.
- **getCardInHand(joueur)** : _joueur : objet Joueur_. Renvoie la carte que le joueur donné a en main.
- **pioche(joueur)** : _joueur : objet Joueur_. Enlève la première carte du DECK et l'assigne à l'emplacement vide dans la main du joueur (ou la main gauche (emplacement 0) si aucune carte n'est en main).
- **checkVictory()** : détermine quel(s) joueur(s) ont gagné la partie. Renvoie la variable globale winner avec le nom du/des vainqueur(s).
- **jouer(joueur, carteJouee, emplacement, joueurCible, roleCible)** : _joueur : objet Joueur, carteJouee : objet Carte, emplacement : 0 ou 1, joueurCible : entier allant de 0 à 4, roleCible : nom de la carte ciblée (ex. : "Espionne", "Roi", "Prince")._ Vérifie que les conditions pour jouer la carte sélectionnée sont valides. Les effets de la cartes sont ensuite appliqués. Cette fonction appelle validerJouer(), puis checkVictory() et tourSuivant().
- **validerJouer(joueur, carteJouee, emplacement)** : _joueur : objet Joueur, carteJouee : objet Carte, emplacement : 0 ou 1._ Historise la carte jouée (Joueur[3] et [4]) et vide son emplacement source.
- **newGame(nbJoueurs)** : _nbJoueurs : nombre entier (non utilisé pour le moment)._ Commence une nouvelle partie en réinitialisant toutes les variables.
- **getPlayerFromName(name)** : _name : nom du joueur en chaîne de caractères._ Retrouve l'id du Joueur associé au nom qu'on passe en paramètre.
- **listeJoueurs** : Variable globale contenant l'état du jeu (l'état de tous joueurs et leur main, historique, etc.).
- **winner** : Nom du joueur qui gagne la partie. Cette variable est remplie lorsqu'un vainqueur est désigné.
- **carteEnlevee** : Au début de la partie, une Carte est enlevée du DECK et stockée dans cette variable pour représenter le fait qu'elle soit mise de côté.
- **tourActuel** : objet Joueur correspondant au Joueur à qui c'est le tour de jouer.