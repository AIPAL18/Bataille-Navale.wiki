# Bataille Navale

# I - Règles du jeux

## Le matériel

- Une grille de jeu numérotée de 1 à 10 horizontalement et de A à J verticalement de forme carré
- 1 porte-avions (5 cases)
- 1 croiseur (4 cases)
- 1 contre-torpilleur (3 cases)
- 1 sous-marin (3 cases)
- 1 torpilleur (2 cases)

## Mise en place du jeu

Au début du jeu, chaque joueur place à sa guise tous les bateaux sur sa grille de façon stratégique. Le but étant de compliquer au maximum la tache de son adversaire, c’est-à-dire détruire tous vos navires. Bien entendu, le joueur ne voit pas la grille de son adversaire.

Une fois tous les bateaux en jeu, la partie peut commencer.

## Le déroulement de la partie

Un à un, les joueurs se tirent dessus pour détruire les navires ennemis.

Le joueur dit à voix haute la case sur laquelle il tire (H7, A9 etc), s’en suis 3 situations:

- Si le joueur ne touche pas de navire, l’adversaire le signale en disant « **dans l’eau** ».
- Si un joueur tire sur un navire ennemi, l’adversaire doit le signaler en disant « **touché** ». Il ne peut pas jouer deux fois de suite et doit attendre le tour de l’autre joueur.
- Si le navire est entièrement touché, l’adversaire doit dire « **touché coulé** ».

Les pions blancs et des pions rouges servent à se souvenir des tirs ratés (blancs) et les tirs touchés (rouges). Il est indispensable de les utiliser pour ne pas tirer deux fois au même endroit et donc ne pas perdre de temps inutilement. Ces pions se placent sur la grille du dessus.

## Gagner

Une partie de bataille navale se termine lorsque l’un des joueurs n’a plus de navires.

## Astuces pour gagner à la bataille navale

Pour gagner plus rapidement, vous pouvez jouer vos tirs en croix, étant donné que le plus petit navire fait deux cases alors vous ne pourrez éviter aucun autre bateau sur votre chemin. Cette méthode est infaillible, car elle est purement logique.

# II - Cahier des Charges Fonctionnel (CdCF)

## 1. Le projet

Qui n’a jamais joué à la Bataille Navale ? Ce jeu emblématique de notre enfance nécessite deux joueurs, un plateau, des pions… est peu adapté à une utilisation quotidienne. L’application éponyme cherche donc à réunir tout cela pour pouvoir offrir à l’utilisateur des sensations d’antan. L’idée est d’apprendre à concevoir et réaliser un projet tout en créant une application qui nous rendent fier.

## 2. Les objectifs

Apprendre à structurer un projet, se répartir les tâches, organiser le développement.

## 3. Les responsabilités

- [Maitrise d’ouvrage](https://fr.wikipedia.org/wiki/Ma%C3%AEtrise_d%27ouvrage) : Enzo Chauvet, Elie RUGGIERO
- [Maitrise d’œuvre](https://fr.wikipedia.org/wiki/Ma%C3%AEtrise_d%27%C5%93uvre) : Enzo Chauvet, Elie RUGGIERO

## 4. Description de la solution

### A) Les besoins fonctionnels

| Fonctions Principales                                                                                                                   | Fonctions Contraintes                                                                      | Fonction d’Estime                   |
| --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------ |
| FP1: Avoir deux plateaux`<br>` FP2: Positionner ses bateaux `<br>` FP3: Tirer sur les bateaux adverse `<br>` FP4: Gagner `<br>` | FC1: Visionner les tires adverse et les siens`<br>` FC2: Visionner les plateaux `<br>` | (FE1: Avoir une interface graphique) |

### B) Les besoins non fonctionnels

| Caractéristiques     | Valeur Minimales               |                 |                          |               |
| --------------------- | ------------------------------ | --------------- | ------------------------ | ------------- |
| Appareil avec Windows | Espace de stockage nécessaire | RAM nécessaire | Python 3.11 + librairies | Windows 10/11 |

## 5. Les contraintes générales

### A) Qualité de la solution

L’application sera évalué selon les critère et les taux d’acceptabilité suivant, définit par la norme [ISO 25010](https://fr.wikipedia.org/wiki/Qualit%C3%A9_logicielle) relatif à la qualité des logiciels :

| Critères de qualité   | Taux d’acceptabilité |
| ----------------------- | ---------------------- |
| Capacité fonctionnelle | 100                    |
| Facilité d'utilisation | 95                     |
| Fiabilité              | 100                    |
| Performance             | /                      |
| Maintenabilité         | 95                     |
| Portabilité            | /                      |

### B) Temps de développement

Le développement du projet, jusqu’au déploiement doit être inférieur ou égal à 2 mois à compter de la validation du présent document pour une restitution le 19 janvier 2023.

### C) Coût de développement

Le coût de développement doit être nul car aucun budget n’a été alloué au projet.

## 6. Les livrables attendus

### A) Documents

- Le fichier de suivi du projet
- Le guide utilisateur

### B) Fichiers

- Les fichiers sources du logiciel

# III - Architecture logicielle et Distribution des responsabilités

Elie prend en charge les fonctions en jaune.

Enzo prend en charge les fonctions en rouge.

### 1. Variables globales

| Nom                 | Type                                   | Rôle                                                                                                                                        |
| ------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| running             | bool                                   | Statu du jeu                                                                                                                                 |
| plt_player          | list[list[bool]]                       | Plateau contenant les bateaux du joueur                                                                                                      |
| plt_ordi            | list[list[bool]]                       | Plateau contenant les bateaux de l’ordi                                                                                                     |
| plt_joueur_view     | list[list[bool]]                       | Plateau contenant les tirs du joueurs et leurs résultats                                                                                    |
| taille_nom_dict     | dict{int:str}                          | Dictionnaire qui met en relation la taille du bateau avec son nom                                                                            |
| bateaux_dict_player | dict{int: dict{tuple(int, int): bool}} | Dictionnaire mettant en relation la taille du bateau avec un dictionnaire qui met en relation chaque coordonnées du bateau avec leur état. |
| bateaux_dict_ordi   | dict{int: dict{tuple(int, int): bool}} | Dictionnaire mettant en relation la taille du bateau avec un dictionnaire qui met en relation chaque coordonnées du bateau avec leur état. |
| is_tour_joueur      | bool                                   | True si le joueur doit jouer pendant le cycle. Random à l’initialisation.                                                                  |

### 2. Fonctions

| Nom           | Argument                                                                                            | Type | Rôle                                                                                                                           |
| ------------- | --------------------------------------------------------------------------------------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------- |
| construit_plt | taille: tuple(int, int), plts: list[list[list[bool]]], vue_plt: list[list[list[bool]]]              | None | Construit les plateaux de jeu                                                                                                   |
| pose_bateaux  | bateaux : dict{int: dict{tuple(int, int): bool}}, plt: list[list[bool]]                             | None | Positionne les bateaux sur le plateau en demandant à l’utilisateur de saisir les coordonnées                                 |
| est_touche    | plt: list[list[bool]], bateaux_list: dict{int: dict{tuple(int, int): bool}}, cible: tuple(int, int) | bool | Retourne True si la cible touche une case non détruite d’un bateau                                                            |
| affiche_plt   | plt_view: list[list[bool]]                                                                          | None | Affiche le plateau du joueur dans la console                                                                                    |
| jouer         | tour_joueur: bool, plt: list[list[bool]], plt_view: list[list[bool]], running: bool                 | None | Appelle la fonction play_ordi ou play_player en fonction de à qui est le tour                                                  |
| jouer_joueur  | plt: list[list[bool]], plt_view: list[list[bool]]                                                   | None | Fait jouer le joueur                                                                                                            |
| jouer_ordi    | plt: list[list[bool]], plt_view: list[list[bool]]                                                   | None | Fait jouer l’ordi                                                                                                              |
| gagner        | plt: list[list[bool]], plt_view: list[list[bool]], running: bool                                    | bool | Arrête le jeu si le plateau (successivement celui du joueur et de l’ordi) ne contient plus de bateau et annonce le vainqueur. |

# IV - Développement

# V - Améliorations

## 1. Rejouer

## 2. Interface Graphique

## 3. Intelligence Artificiel

## 4. Chronomètre

## 5. Multijoueur
