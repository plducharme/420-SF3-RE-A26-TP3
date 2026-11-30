# 420-SF3-RE Travail Pratique 3 : RéfrAction 2026

## Contexte

RéfrAction 2026 est un jeu scientifique qui modélise la **réfraction de la lumière** entre deux milieux. Une source lumineuse émet un rayon vers la frontière (la division) entre deux milieux. Le joueur doit prédire où passera le rayon après la division en plaçant une cible sur le canevas.

Le comportement du rayon est régi par la **loi de Snell-Descartes** :

```
n1 · sin(θ1) = n2 · sin(θ2)
```

où `n1` et `n2` sont les indices de réfraction des milieux incident et réfracté, `θ1` est l'angle d'incidence et `θ2` est l'angle de réfraction.

Lorsque la lumière passe d'un milieu plus réfringent vers un milieu moins réfringent (`n1 > n2`) et que l'angle d'incidence dépasse l'**angle critique**, il n'y a pas de rayon réfracté : c'est la **réflexion totale interne**. Le rayon est alors entièrement réfléchi vers le milieu incident. Votre jeu doit gérer ce cas.

Ce travail vous fait pratiquer :

- le dessin sur un canevas avec `QPainter`, `QPen`, `QBrush`, etc.;
- la gestion des événements de la souris;
- la gestion d'états d'un jeu;
- la sauvegarde persistante de données entre les exécutions.

## Consignes générales

- Travail en équipe de **2 ou 3 personnes**. Un travail fait seul ne sera pas corrigé.
- Inscrivez les noms et les noms d'utilisateur GitHub des membres de l'équipe à l'endroit prévu en haut du fichier `refraction.py`.
- Python 3.13 ou plus récent, avec **PySide6**.
- Les bibliothèques externes sont permises (ex. `numpy`, `scipy`, `tinydb`). Ajoutez-les au fichier `requirements.txt`.
- Le dessin se fait **obligatoirement sur un canevas** avec `QPainter`. Les classes `QGraphics*` (`QGraphicsScene`, `QGraphicsView`, `QGraphicsItem`, etc.) sont **interdites**.
- Le canevas a une taille fixe de **1280 x 720** pixels.
- La structure de code est fournie. **Les noms des méthodes existantes ne doivent pas être modifiés.** Vous pouvez ajouter des méthodes, des attributs et des classes.
- **Encapsulation obligatoire** pour toutes les propriétés accédées à l'extérieur de leur classe, sauf dans la classe fournie `JeuRefrAction.Milieu`.
- Le code doit être lisible, découpé en méthodes, conforme à PEP 8 et aux conventions de nommage, et contenir des commentaires significatifs.

## Système de coordonnées

- L'origine `(0, 0)` est dans le coin supérieur gauche du canevas.
- L'axe des x va de gauche à droite et l'axe des y va de haut en bas.
- Les angles sont en degrés, mesurés par rapport à l'horizontale, et augmentent dans le **sens horaire**. Un angle positif pointe donc vers le bas de l'écran.
- Un rayon qui part du point `(x, y)` avec un angle `θ` a pour vecteur de direction `(cos θ, sin θ)`.

## Code de départ

Le fichier `refraction.py` contient la structure de départ :

- `RefrAction` : la fenêtre principale (`QMainWindow`). Elle crée le jeu et un `QTimer` qui appelle `JeuRefrAction.boucle_jeu()` toutes les 200 ms.
- `Division` : la frontière entre les deux milieux.
- `SourceLumineuse` : la source du rayon, avec sa position et son angle.
- `JeuRefrAction` : la logique du jeu, ses états (`DEBUT_TOUR`, `FIN_TOUR`, `FIN_PARTIE`) et ses méthodes de dessin.
- `JeuRefrAction.Milieu` : la classe interne des milieux (voir ci-dessous).

Le canevas peut, par exemple, être un `QPixmap` de 1280 x 720 sur lequel vous dessinez avec un `QPainter`, puis que vous affichez dans un `QLabel`. Attention : les coordonnées reçues par les événements de la souris doivent être converties dans le système de coordonnées du canevas.

## Les milieux et la division

La division est une ligne verticale placée à **`x = 400`** (attribut `position` de la classe `Division`). Le milieu **incident** est à gauche de la division et le milieu **réfracté** est à droite.

Les milieux sont fournis par les méthodes statiques de la classe interne `JeuRefrAction.Milieu` (ex. `JeuRefrAction.Milieu.eau()`). Ne modifiez pas cette classe, sauf pour changer les couleurs.

| Milieu          | Indice de réfraction |
|-----------------|----------------------|
| Air             | 1.00                 |
| Glace           | 1.31                 |
| Eau             | 1.33                 |
| Éthanol         | 1.36                 |
| Glycérine       | 1.47                 |
| Huile minérale  | 1.47                 |
| Diamant         | 2.42                 |

À chaque tour, deux milieux sont choisis au hasard. Leurs **indices de réfraction doivent être différents** (la glycérine et l'huile minérale ne peuvent donc pas être tirées ensemble).

> Quand le milieu incident est le diamant, certaines combinaisons (ex. Diamant → Air, Diamant → Eau) produisent une réflexion totale interne pour les angles du jeu. C'est voulu.

## Séquence de jeu

Une partie compte un nombre de tours défini par une **constante** de la classe `JeuRefrAction` (`NOMBRE_TOURS = 3` par défaut). Changer cette constante doit suffire pour modifier la durée d'une partie.

### Début de tour (état `DEBUT_TOUR`)

- Le jeu génère aléatoirement la position et l'angle de la source, ainsi que les deux milieux.
- Le joueur **clique** sur le canevas pour placer la cible.
- Le joueur peut **déplacer** la cible en cliquant ailleurs ou en la faisant glisser avec le bouton gauche enfoncé (`mousePressEvent`, `mouseMoveEvent`, `mouseReleaseEvent`).
- Le joueur soumet sa réponse avec le widget prévu à cet effet. La soumission est impossible tant qu'aucune cible n'est placée.
- Les clics sur le canevas sont ignorés dans les autres états.

### Fin de tour (état `FIN_TOUR`)

- Le jeu dessine le rayon après la division : rayon réfracté, ou rayon réfléchi en cas de réflexion totale interne.
- Le jeu calcule et affiche le score du tour.
- Le joueur passe au tour suivant avec le widget prévu à cet effet.

### Fin de partie (état `FIN_PARTIE`)

- Après le dernier tour, l'écran de fin de partie s'affiche.
- Le score de la partie est sauvegardé (voir [Sauvegarde des scores](#sauvegarde-des-scores)).

## Calcul du score

```
score = max(0, 200 - d_rayon) * (d_division / 2)
```

- `d_rayon` : distance la plus courte, en pixels, entre le centre de la cible et le segment du rayon après la division (réfracté ou réfléchi).
- `d_division` : distance horizontale, en pixels, entre la source et la division.
- Le score d'un tour ne peut pas être négatif. Il est arrondi à l'entier le plus proche.

Le calcul peut être fait manuellement ou avec `numpy`.

## Interface graphique

- Fenêtre intitulée **« RéfrAction 2026 »**, avec une icône fournie par l'équipe.
- Canevas de 1280 x 720.
- Un widget pour soumettre la réponse et un widget pour passer au tour suivant. Chacun n'est actif que dans l'état où il est utile.
- Menu **Jeu** :
  - `QAction` « Nouvelle partie »;
  - `QAction` « Statistiques » (voir [Sauvegarde des scores](#sauvegarde-des-scores));
  - séparateur;
  - `QAction` « Quitter », avec le raccourci `Ctrl+Q`.
- Menu **Aide** : `QAction` « À propos », qui ouvre un `QMessageBox.about()` affichant le nom de l'application, la version (1.0), les membres de l'équipe et le Cégep de Saint-Hyacinthe.
- La source et la cible peuvent être remplacées par des images, centrées sur leur position.
- Votre rendu doit être au moins aussi clair et soigné que les captures d'écran ci-dessous.

### Captures d'écran

> ⚠️ **Ces captures proviennent d'une ancienne version du jeu. Elles sont fournies à titre indicatif seulement : les consignes ont changé depuis.** En cas de différence, l'énoncé a toujours priorité (titre de la fenêtre, taille du canevas, position de la division, calcul du score, etc.).

**Début de tour**

![Début de tour (ancienne version)](images/Refraction_debut_tour.png)

**Fin de tour**

![Fin de tour (ancienne version)](images/Refraction_fin_tour.png)

## Méthodes à implémenter

- **`boucle_jeu`** : appelée par le `QTimer`; dessine le contenu du canevas selon l'état du jeu.
- **`dessiner_fond_ecran`** : remplit le canevas avec une couleur de fond.
- **`dessiner_milieu_incident`** : rectangle à gauche de la division, avec le nom et l'indice de réfraction du milieu.
- **`dessiner_milieu_refracte`** : rectangle à droite de la division, avec le nom et l'indice de réfraction du milieu.
- **`dessiner_division`** : ligne verticale verte.
- **`dessiner_source_lumineuse`** : cercle jaune de 15 px de rayon (ou image centrée). Affiche l'angle d'émission en degrés et dessine le rayon incident jusqu'à la division.
- **`dessiner_cible`** : cercle rouge de 5 px de rayon (ou image centrée). Le score se calcule toujours à partir du centre de la cible.
- **`dessiner_rayon_refracte`** : en `FIN_TOUR`, dessine le rayon de la division jusqu'au **premier bord du canevas atteint** (droite, haut ou bas), avec une couleur différente du rayon incident. Affiche l'angle de réfraction en degrés. En cas de réflexion totale interne, dessine plutôt le rayon réfléchi vers la gauche, jusqu'au premier bord atteint (gauche, haut ou bas), et affiche le texte « Réflexion totale interne ».
- **`dessiner_hud`** : affiche le score total, le score du tour précédent et le numéro du tour (le premier tour est le tour 1).
- **`afficher_ecran_fin`** : affiche le score final, un message de félicitations, et un bouton pour quitter. Le design est libre.
- **`calcul_score`** : applique la formule de la section [Calcul du score](#calcul-du-score).
- **`nouveau_tour`** :
  - génère la position de la source : x et y dans le tiers central du milieu incident;
  - génère l'angle de la source : entre 0° et 35° si la source est dans la moitié supérieure du canevas, entre -35° et 0° sinon;
  - génère deux milieux différents;
  - efface la cible, incrémente le numéro du tour et passe à l'état `DEBUT_TOUR`.
- **`jouer_tour`** : passe à l'état `FIN_TOUR` et calcule le score. Si c'est le dernier tour, sauvegarde le score de la partie et passe à l'état `FIN_PARTIE`.

Ajoutez au besoin des méthodes pour :

- calculer l'angle de réfraction et détecter la réflexion totale interne (si `n1 · sin(θ1) / n2 > 1`, il n'y a pas de rayon réfracté);
- calculer le point d'intersection d'un rayon avec un bord du canevas;
- calculer la distance entre un point et un segment.

## Sauvegarde des scores

- À la fin de chaque partie, sauvegardez le score final avec la date et l'heure.
- Mécanisme au choix : fichier texte, JSON, CSV, TinyDB, `sqlite3` ou autre. **Justifiez votre choix dans un commentaire** du code.
- Le fichier ou la base de données est créé dans le dossier du projet. Ajoutez-le au `.gitignore`.
- Au premier lancement, quand aucun score n'existe, le jeu doit fonctionner normalement.
- La fenêtre **Statistiques** affiche :
  - la liste des parties précédentes, y compris celles des exécutions antérieures, avec la date, l'heure et le score;
  - le score maximal;
  - la moyenne des scores;
  - le message « Aucune partie jouée » s'il n'y a encore aucun score.

## Barème (sur 100, 30 % de la note finale)

| Élément | Points |
|---|---|
| **Dessins sur le canevas** : milieux, division, source, rayons, cible, HUD, écran de fin | 25 |
| **Logique de jeu** : réfraction, réflexion totale interne, intersection avec les bords, calcul du score, gestion des états | 30 |
| **Interface et interactions** : souris, widgets actifs selon l'état, menus, raccourci, fenêtre À propos, clarté et esthétique | 25 |
| **Sauvegarde et statistiques** : persistance entre les exécutions, justification du choix, fenêtre Statistiques | 20 |
| **Total** | **100** |

### Pénalités

Des points peuvent être retirés pour :

- le non-respect des consignes (ex. utilisation de `QGraphics*`, noms de méthodes modifiés);
- l'absence d'encapsulation;
- le non-respect de PEP 8 ou des conventions de nommage;
- l'absence de commentaires significatifs;
- un code mal découpé en méthodes ou mal structuré;
- des bogues qui empêchent de jouer une partie complète.

## Points bonis

- **5 points** : rejouer une nouvelle partie depuis l'écran de fin.
- **5 points** : graphique de l'évolution des scores dans la fenêtre Statistiques (ex. avec `QPainter` ou matplotlib).
- **Jusqu'à 5 points** : être la première équipe à signaler un bogue dans le code fourni.
- Autres idées originales : contactez l'enseignant par MIO avant de les réaliser, surtout si elles modifient une exigence.

## Utilisation de l'IA

Si l'utilisation de l'IA est soupçonnée dans le code, l'enseignant peut convoquer l'équipe. Chaque membre doit être capable d'expliquer le code remis.
