# MakeUrPixelArt --- Mode d'emploi

MakeUrPixelArt est un outil destiné à faciliter le travail des artistes
pixel art. Il transforme une image classique en une version pixelisée
dont la résolution et les couleurs peuvent être guidées à l'aide de
pipettes. Le résultat peut ensuite être retouché pixel par pixel, puis
exporté au format PNG.

Ce guide présente les fonctionnalités disponibles dans les deux espaces
de travail : **Conversion** et **Retouche**.

## Sommaire

### 1. Conversion de l'image en pixel art

1.  [Importer une image](#11-importer-une-image)
2.  [Définir la résolution du pixel
    art](#12-définir-la-résolution-du-pixel-art)
3.  [Recadrer l'image originale](#13-recadrer-limage-originale)
4.  [Naviguer dans l'image
    originale](#14-naviguer-dans-limage-originale)
5.  [Comprendre le rendu et la
    transparence](#15-comprendre-le-rendu-et-la-transparence)
6.  [Détecter et préserver les traits
    fins](#16-détecter-et-préserver-les-traits-fins)
7.  [Utiliser les pipettes guides](#17-utiliser-les-pipettes-guides)
8.  [Régler l'influence des
    pipettes](#18-régler-linfluence-des-pipettes)
9.  [Passer à la retouche et
    exporter](#19-passer-à-la-retouche-et-exporter)

### 2. Retouche du pixel art

1.  [Prendre en main l'espace de
    retouche](#21-prendre-en-main-lespace-de-retouche)
2.  [Choisir une couleur](#22-choisir-une-couleur)
3.  [Utiliser les outils de dessin](#23-utiliser-les-outils-de-dessin)
4.  [Utiliser les outils de sélection par
    couleur](#24-utiliser-les-outils-de-sélection-par-couleur)
5.  [Tracer un contour](#25-tracer-un-contour)
6.  [Prélever une couleur avec la
    pipette](#26-prélever-une-couleur-avec-la-pipette)
7.  [Recadrer le pixel art](#27-recadrer-le-pixel-art)
8.  [Annuler et rétablir les
    modifications](#28-annuler-et-rétablir-les-modifications)
9.  [Exporter le résultat](#29-exporter-le-résultat)

### Fin

# Récapitulatif des raccourcis clavier

------------------------------------------------------------------------

# 1. Conversion de l'image en pixel art

Cette première partie permet de charger une image, de choisir les
dimensions du futur pixel art, de guider les couleurs avec des pipettes
et d'ajuster les paramètres de génération.

## 1.1. Importer une image

Trois méthodes permettent de charger une image :

-   Cliquer sur **Choisir une image...** ou sur la zone de dépôt, puis
    sélectionner un fichier.
-   Faire glisser un fichier image depuis l'explorateur de fichiers vers
    la page.
-   Copier une image, puis la coller dans la page avec **`Ctrl + V`**.

Les formats d'image pris en charge dépendent du navigateur, mais
comprennent notamment PNG, JPG, WebP, GIF et SVG. La transparence des
images qui en possèdent une est conservée.

Une fois l'image chargée, la conversion est automatiquement lancée. Les
réglages restent modifiables : le résultat se met à jour au fur et à
mesure des changements.

## 1.2. Définir la résolution du pixel art

Le réglage **Largeur de sortie** détermine le nombre de pixels en
largeur du résultat final.

-   La valeur peut être saisie ou ajustée avec le curseur.
-   Les boutons de valeurs prédéfinies permettent de choisir rapidement
    une largeur.
-   La hauteur est calculée automatiquement pour conserver les
    proportions de l'image.

La largeur peut être réglée de **8 à 256 pixels**. Une largeur faible
donne un rendu plus simplifié ; une largeur élevée conserve davantage de
détails.

**Raccourci clavier :** aucun raccourci dédié.

## 1.3. Recadrer l'image originale

Le recadrage de l'original permet de ne conserver que la partie utile de
l'image avant la pixellisation. Il est particulièrement pratique pour
isoler un personnage ou un objet sans consacrer une partie de la
résolution au fond.

1.  Dans les commandes situées au-dessus de l'image originale, choisir
    le mode **Recadrer** (ou appuyer sur **`R`**).
2.  Cliquer sur l'image et faire glisser le curseur pour dessiner un
    rectangle.
3.  Ajuster la sélection si nécessaire :
    -   faire glisser l'intérieur du rectangle pour le déplacer ;
    -   tirer sur un bord pour modifier un seul côté ;
    -   tirer sur un coin pour modifier deux côtés à la fois.
4.  Cliquer sur **Recadrer** ou appuyer sur **`Entrée`** pour appliquer
    le cadrage.

Les dimensions de la sélection sont indiquées sous l'image.

Autres commandes :

-   **Désélectionner** retire le rectangle sans modifier l'image.
-   **`Échap`** désélectionne également le rectangle.
-   **Revenir à l'image complète** (ou **`Ctrl + Z`**) annule le cadrage
    appliqué et restaure l'image originale entière.

Le recadrage est effectué à partir de l'image d'origine : il ne se
limite pas à découper une version déjà réduite.

**Raccourcis clavier :** - **`R`** : passer en mode Recadrer (ou revenir
au mode Pipettes). - **`Entrée`** : appliquer le recadrage
lorsqu'une sélection est active. - **`Échap`** : supprimer la sélection
en cours. - **`Ctrl + Z`** : revenir à l'image complète.

## 1.4. Naviguer dans l'image originale

Les commandes de zoom permettent d'observer précisément une zone de
l'image, notamment pour placer les pipettes.

-   **`+`** et **`−`** : augmenter ou diminuer le zoom avec les boutons
    correspondants.
-   **Ajuster** : revenir à l'affichage de l'image entière.
-   **`Ctrl + molette`** (ou `Cmd + molette` sur Mac) : zoomer ou
    dézoomer autour de la position du pointeur.
-   **`Espace` + glisser** : déplacer la vue lorsque l'image est zoomée.
-   **Clic molette + glisser** : déplacer la vue sans maintenir Espace.

Le déplacement de la vue ne déplace pas l'image elle-même : il permet
simplement de naviguer dans les zones qui ne sont plus visibles à
l'écran.

## 1.5. Comprendre le rendu et la transparence

### Couleur de base d'un pixel

Ce réglage détermine comment la couleur de chaque pixel du résultat est
calculée à partir de la zone correspondante dans l'image originale.

-   **Moyenne du bloc (doux)** : utilise la moyenne des couleurs de la
    zone. Le résultat est généralement plus doux et mélange les nuances
    présentes dans le bloc.
-   **Couleur dominante (net)** : retient la couleur la plus représentée
    dans le bloc. Le résultat est généralement plus franc et moins
    mélangé.

### Seuil de transparence

Le seuil détermine quelle proportion minimale de pixels opaques doit
être présente dans un bloc pour que le pixel correspondant soit
conservé.

-   Une valeur basse conserve davantage de blocs partiellement
    transparents.
-   Une valeur élevée élimine plus facilement les blocs qui contiennent
    beaucoup de transparence.

Les pixels transparents de l'image source sont ignorés dans le calcul
des couleurs.

**Raccourcis clavier :** aucun raccourci dédié à ces deux réglages.

## 1.6. Détecter et préserver les traits fins

La fonction **Détecter et préserver les traits fins** sert à conserver
les contours sombres et étroits, comme des traits de feutre ou d'encre,
qui risqueraient autrement de se mélanger aux couleurs voisines pendant
la pixellisation.

Activer **Détecter et préserver les traits fins** pour utiliser cette
fonction.

**Raccourci clavier : `T`** --- active ou désactive la détection des
traits fins.

Plusieurs paramètres permettent d'affiner la détection :

-   **Sensibilité** : détermine à quel point un trait doit être sombre
    par rapport à son environnement pour être détecté. Une sensibilité
    élevée détecte davantage de traits, mais peut aussi retenir des
    détails qui ne sont pas des contours.
-   **Épaisseur max. des traits** : règle l'épaisseur maximale
    recherchée. Augmenter cette valeur permet de détecter des traits
    plus épais.
-   **Présence minimale par pixel** : détermine quelle proportion d'un
    bloc doit être occupée par un trait pour que le pixel final soit
    considéré comme un pixel de contour.
-   **Couleur des traits** : choisit la couleur utilisée pour redessiner
    les traits détectés dans le résultat.
-   **Affiner les traits à 1 pixel** : amincit les traits détectés pour
    obtenir des contours plus fins, d'un pixel de large lorsque cela est
    possible.
-   **Voir les traits détectés sur l'original** : affiche une
    surimpression rose sur l'image originale pour visualiser les zones
    reconnues comme des traits.

**Conseil :** activer l'affichage des traits détectés, puis ajuster
progressivement la sensibilité et l'épaisseur jusqu'à ce que la
surimpression corresponde principalement aux contours que l'on souhaite
préserver.

Les réglages de sensibilité, d'épaisseur, de présence minimale et de
couleur n'ont pas de raccourci clavier dédié.

## 1.7. Utiliser les pipettes guides

Les pipettes servent à indiquer au convertisseur les couleurs
importantes à préserver dans le pixel art.

### Ajouter une pipette

1.  Vérifier que le mode **Pipettes** est sélectionné au-dessus de
    l'image originale.
2.  Cliquer sur une zone de l'image dont la couleur doit être prise en
    compte.
3.  Une pipette numérotée apparaît à l'emplacement choisi.

Il est possible de placer jusqu'à **32 pipettes**.

La couleur prélevée est affichée dans la liste des pipettes. Cette
couleur peut être modifiée manuellement grâce au sélecteur coloré
correspondant.

### Déplacer ou supprimer une pipette

-   **Déplacer** : faire glisser la pipette vers une nouvelle zone de
    l'image. Sa couleur est alors prélevée à nouveau à son nouvel
    emplacement.
-   **Supprimer** : double-cliquer sur la pipette.
-   **Tout effacer** : supprimer toutes les pipettes en une seule fois à
    l'aide du bouton correspondant.

Une pipette située en dehors du cadrage actuellement appliqué peut ne
plus être visible sur l'image, mais elle reste conservée et continue
d'être utilisée comme guide.

### Pipette magnétique

L'option **Pipette magnétique** est activée par défaut. Lorsqu'un trait
nettement plus sombre se trouve dans la petite zone échantillonnée
autour du clic, la pipette privilégie ce trait plutôt que la moyenne des
couleurs environnantes.

Cette option est particulièrement utile pour prélever la couleur d'un
contour fin sans obtenir une couleur intermédiaire entre le contour et
son arrière-plan.

**Raccourci clavier : `M`** --- active ou désactive la **Pipette
magnétique**.

Aucun autre raccourci dédié à la pose, au déplacement ou à la
suppression des pipettes.

## 1.8. Régler l'influence des pipettes

Les pipettes guident la conversion, mais plusieurs réglages déterminent
la manière dont leurs couleurs influencent le résultat.

### Priorité des guides

Ce paramètre définit la proportion minimale d'un bloc qui doit
correspondre à une pipette pour que celle-ci puisse imposer sa couleur.

-   **Priorité élevée** : une présence plus faible de la couleur de la
    pipette peut suffire à la faire gagner.
-   **Priorité faible** : la couleur de la pipette doit être davantage
    représentée dans le bloc.

### Tolérance de couleur

La tolérance définit à quel point une couleur doit être proche de celle
d'une pipette pour être considérée comme correspondante.

-   Une tolérance faible reconnaît surtout les couleurs très proches de
    la pipette.
-   Une tolérance élevée accepte une gamme de couleurs plus large.

### Utiliser la couleur exacte de la pipette

Lorsque cette option est activée, le pixel influencé par une pipette
prend exactement la couleur enregistrée dans celle-ci.

Lorsque l'option est désactivée, le résultat utilise plutôt la moyenne
des pixels associés à cette pipette dans le bloc.

### Limiter la palette aux pipettes

Cette option force les couleurs finales à correspondre à l'une des
couleurs des pipettes. Elle permet d'obtenir une palette strictement
limitée aux couleurs choisies.

### Favoriser le contraste

Lorsque cette option est désactivée, la couleur de pipette la plus
représentée dans le bloc est privilégiée.

Lorsqu'elle est activée, un détail peu présent mais très différent de la
couleur de base --- par exemple un petit reflet ou un trait contrasté
--- peut prendre la priorité.

**Raccourci clavier : `C`** --- active ou désactive **Favoriser le
contraste**.

## 1.9. Passer à la retouche et exporter

Lorsque le résultat de la conversion convient, cliquer sur **Retoucher
→** pour ouvrir le deuxième espace de travail.

Le bouton **Télécharger PNG** permet d'exporter le résultat au format
PNG. Le facteur d'échelle choisi dans la zone **Export** multiplie la
largeur et la hauteur du pixel art sans lisser les pixels : chaque pixel
est agrandi en conservant ses bords nets.

Les facteurs d'export proposés sont accessibles dans le sélecteur situé
en haut de la page.

------------------------------------------------------------------------

# 2. Retouche du pixel art

Le mode Retouche permet de modifier directement les pixels du résultat
généré : dessiner, effacer, remplir des zones, tracer des contours,
prélever des couleurs et recadrer l'image.

## 2.1. Prendre en main l'espace de retouche

La zone centrale affiche le pixel art à modifier. Les commandes de zoom
permettent d'agrandir l'image pour travailler avec précision.

-   Les boutons **`+`** et **`−`** augmentent ou diminuent le zoom.
-   **`Ctrl + molette`** (ou `Cmd + molette` sur Mac) permet de zoomer
    ou dézoomer.
-   **Afficher la grille** fait apparaître les limites des pixels
    lorsque le zoom est suffisamment élevé (à partir de 6×).
-   Les informations affichées près de l'image indiquent ses dimensions
    et le nombre de couleurs utilisées.

Il est possible de choisir un outil dans le panneau **Outils** ou
d'utiliser son raccourci clavier.

## 2.2. Choisir une couleur

La **Couleur active** est utilisée par le crayon, le remplissage et le
tracé de contour.

Elle peut être choisie de deux façons :

-   Utiliser le sélecteur de couleur pour choisir librement une couleur.
-   Cliquer sur une nuance de la **Palette de l'image** pour reprendre
    une couleur déjà présente dans le pixel art.

La palette présente les couleurs les plus représentées dans l'image
(jusqu'à 48 nuances).

La couleur active est mise en évidence dans la palette.

**Raccourci clavier :** aucun raccourci dédié au choix de couleur. En
revanche, maintenir **`Alt`** et cliquer sur un pixel avec n'importe
quel outil permet de prélever directement sa couleur (voir
[2.6](#26-prélever-une-couleur-avec-la-pipette)).

## 2.3. Utiliser les outils de dessin

### Crayon --- `P`

Le crayon dessine avec la couleur active.

-   Cliquer sur un pixel pour le colorer.
-   Faire glisser le curseur pour tracer une ligne continue.
-   Le réglage **Taille du pinceau** détermine la largeur et la hauteur
    de la zone dessinée à chaque position du curseur.

La taille du pinceau peut être réglée de 1 à 8 pixels. Une taille de 1
permet de travailler pixel par pixel.

### Gomme --- `E`

La gomme rend transparents les pixels sur lesquels elle passe.

Elle fonctionne comme le crayon : cliquer ou faire glisser pour effacer.
La taille du pinceau détermine également la surface effacée.

### Taille du pinceau

Ce réglage concerne le crayon et la gomme.

-   **1 pixel** : intervention précise sur un pixel à la fois.
-   **Valeur supérieure** : dessine ou efface une zone carrée plus
    large.

**Raccourcis :** - **`P`** : sélectionner le crayon. - **`E`** :
sélectionner la gomme.

## 2.4. Utiliser les outils de sélection par couleur

Ces outils identifient les pixels de même couleur ou de couleur proche à
partir du pixel cliqué.

### Remplir --- `F`

Le remplissage remplace la couleur de la zone reconnue par la couleur
active.

Il permet notamment de recolorer rapidement une surface sans devoir la
peindre manuellement.

### Effacer zone --- `W`

Cet outil supprime les pixels de la zone reconnue en les rendant
transparents.

Il est utile pour retirer rapidement une couleur ou une surface entière.

### Tolérance

Le paramètre **Tolérance** détermine la différence de couleur maximale
acceptée pour considérer deux pixels comme appartenant à la même zone.

-   Une tolérance faible cible les couleurs très proches.
-   Une tolérance élevée inclut des couleurs plus différentes.

### Zone contiguë seulement

Lorsque cette option est activée, seuls les pixels correspondants qui
sont reliés au pixel cliqué sont pris en compte.

Lorsqu'elle est désactivée, tous les pixels correspondants de l'image
sont concernés, même s'ils sont séparés les uns des autres.

**Raccourcis :** - **`F`** : sélectionner l'outil Remplir. - **`W`** :
sélectionner l'outil Effacer zone.

## 2.5. Tracer un contour --- `O`

L'outil **Contour** permet de dessiner le bord d'une zone de couleur
reconnue à partir du pixel cliqué. La couleur utilisée est la couleur
active.

Trois réglages déterminent le résultat :

### Position du contour

-   **Intérieur** : trace le contour sur les pixels situés à l'intérieur
    de la zone sélectionnée.
-   **Extérieur** : trace le contour autour de la zone, à l'extérieur de
    celle-ci.

### Compléter les angles droits (extérieur)

Cette option concerne le contour extérieur. Elle permet de compléter les
coins des angles droits afin d'obtenir un contour plus régulier.

Les pixels de coin superflus ne sont pas ajoutés sur les contours
obliques.

### Tolérance et zone contiguë

Le contour utilise les mêmes réglages **Tolérance** et **Zone contiguë
seulement** que les outils Remplir et Effacer zone. Ils déterminent donc
quelles couleurs appartiennent à la zone dont le contour sera tracé.

**Raccourci clavier : `O`** --- sélectionner l'outil Contour.

## 2.6. Prélever une couleur avec la pipette --- `I`

L'outil **Pipette** permet de récupérer la couleur d'un pixel opaque de
l'image.

1.  Sélectionner la pipette dans le panneau Outils.
2.  Cliquer sur le pixel dont la couleur doit être récupérée.
3.  La couleur prélevée devient la couleur active.

Il est également possible d'utiliser la pipette temporairement sans
changer d'outil : maintenir **`Alt`** et cliquer sur un pixel avec le
bouton gauche de la souris.

Un pixel transparent ne peut pas être prélevé.

**Raccourcis :** - **`I`** : sélectionner l'outil Pipette. - **`Alt` +
clic gauche** : prélever temporairement une couleur, quel que soit
l'outil actif.

## 2.7. Recadrer le pixel art --- `C`

L'outil **Recadrer** permet de conserver uniquement une partie du pixel
art.

1.  Sélectionner l'outil Recadrer.
2.  Cliquer sur l'image et faire glisser le curseur pour dessiner un
    rectangle.
3.  Ajuster la sélection :
    -   glisser son intérieur pour la déplacer ;
    -   tirer sur un bord pour déplacer ce bord ;
    -   tirer sur un coin pour redimensionner deux côtés.
4.  Cliquer sur **Recadrer** ou appuyer sur **`Entrée`** pour appliquer
    la sélection.

Autres commandes :

-   **Désélectionner** annule la sélection en cours sans modifier
    l'image.
-   **`Échap`** retire également la sélection.
-   **Rogner les bords transparents** supprime automatiquement les
    marges transparentes autour du contenu visible. Les pixels
    transparents situés à l'intérieur de l'image sont conservés.

Le recadrage modifie les dimensions du pixel art et peut être annulé
avec la commande Annuler.

**Raccourcis :** - **`C`** : sélectionner l'outil Recadrer. -
**`Entrée`** : appliquer le recadrage lorsqu'une sélection est active. -
**`Échap`** : désélectionner le rectangle.

## 2.8. Annuler et rétablir les modifications

Les commandes d'édition permettent de revenir sur les dernières
opérations ou de les réappliquer.

-   **Annuler** revient à l'état précédent.
-   **Rétablir** restaure une opération qui vient d'être annulée.

L'historique conserve jusqu'à 60 états précédents.

**Raccourcis clavier :** - **`Ctrl + Z`** (ou `Cmd + Z` sur Mac) :
annuler. - **`Ctrl + Y`** (ou `Cmd + Y` sur Mac) : rétablir. -
**`Ctrl + Maj + Z`** (ou `Cmd + Maj + Z` sur Mac) : rétablir également.

## 2.9. Exporter le résultat

Le bouton **Télécharger PNG**, accessible en haut de la page, exporte le
pixel art au format PNG.

Le facteur d'échelle permet d'agrandir l'image exportée tout en
conservant l'aspect pixel art :

-   **×1** : dimensions d'origine du pixel art.
-   **×2, ×4, ×8, ×16 ou ×32** : chaque pixel est agrandi d'autant.

L'agrandissement est réalisé sans lissage : les pixels restent carrés et
leurs contours demeurent nets.

Le fichier téléchargé porte un nom indiquant les dimensions du pixel art
et, si nécessaire, le facteur d'agrandissement.

------------------------------------------------------------------------

## À retenir --- Raccourcis clavier

  --------------------------------------------------------------------------
  Raccourci                  Action                  Espace
  -------------------------- ----------------------- -----------------------
  `Ctrl + V`                 Coller une image        Conversion

  `Ctrl + molette`           Zoomer / dézoomer       Conversion et Retouche

  `Espace + glisser`         Déplacer la vue         Conversion

  `Clic molette + glisser`   Déplacer la vue         Conversion

  `R`                        Mode Recadrer /         Conversion
                             mode Pipettes           

  `M`                        Activer / désactiver la Conversion
                             pipette magnétique      

  `T`                        Activer / désactiver la Conversion
                             détection des traits    
                             fins                    

  `C`                        Activer / désactiver    Conversion
                             Favoriser le contraste  

  `Entrée`                   Valider le recadrage    Conversion
                             après sélection 

  `Echap`                    Sortir du mode          Conversion
                             recadrage sans valider
                             les changements

  `Ctrl + Z`                 Revenir à l'image       Conversion
                             complète                

  `P`                        Crayon                  Retouche

  `E`                        Gomme                   Retouche

  `F`                        Remplir                 Retouche

  `W`                        Effacer zone            Retouche

  `O`                        Contour                 Retouche

  `I`                        Pipette                 Retouche

  `C`                        Recadrer                Retouche

  `Alt + clic gauche`        Prélever une couleur    Retouche
                             temporairement          

  `Ctrl + Z`                 Annuler                 Retouche

  `Ctrl + Y` ou              Rétablir                Retouche
  `Ctrl + Maj + Z`                                   
  --------------------------------------------------------------------------

*Sur macOS, les combinaisons utilisant Ctrl peuvent généralement être
effectuées avec la touche Cmd lorsque le navigateur la transmet comme
touche de modification.*