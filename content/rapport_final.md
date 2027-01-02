# Rapport final

### Contexte et objectifs

L'objectif de ce projet est de répondre à la question de recherche principale: 

* Quelles sont les zones les plus susceptibles à un départ d’avalanche au Valais, en se basant sur le relief, les précipitations ainsi que sur la présence de forêt ?

Puis, de répondre à la question secondaire:

* Un modèle entraîné sur une partie du canton prédit-il correctement les départs d’avalanche d’une partie qu’il n’a jamais vue ?

La question de recherche principale est pertinente car le canton du Valais est très exposé aux avalanches à cause de son relief montagneux et de son climat. Ces évènements peuvent représenter un danger pour la la population ou les infrastructures. Il est donc important de mieux comprendre les facteurs qui influencent leur déclenchement pour distinguer les zones potentiellement à risque des zones plus sûres. La localisation du départ des avalanches dépend de plusieurs facteurs comme la pente, l'altitude, la nordicité, les précipitations moyennes et la couverture forestière. Et une seule variable ne suffit pas à expliquer la répartition du phénomène. C'est pour cette raison qu'utiliser un modèle entrainé tenant compte de toutes ces variables est intéressant. Afin de répondre à la question de recherche principale, deux cartes seront produites. Une d'entre elles affichera la susceptibilité aux avalanches pour chaque point d'une grille de 100m de résolution. L'autre affichera les résultats d'une prédiction conforme pour la même grille de points. Comme c'est un problème de classification binaire, deux modèles de classification seront utilisés. Le premier est basé sur une forêt aléatoire, tandis que le deuxième est basé sur une régression logistique. Après une série de tests, seul le plus performant des deux sera gardé pour la réalisation des deux cartes. La zone d'étude sera divisée en huit parties. Ensuite, les modèles seront entrainés sur six d'entre elles puis testés sur deux d'entre elles.

### Téléchargement des données

le dossier contenant tout les fichiers énoncés dans ce rapport est disponible sous le lien suivant: https://unils-my.sharepoint.com/:u:/r/personal/nicolas_bron_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fnicolas%5Fbron%5Funil%5Fch%2FDocuments%2FBron%5FNicolas%5Fprojet%2Ezip&parent=%2Fpersonal%2Fnicolas%5Fbron%5Funil%5Fch%2FDocuments&share=cQoU0ERZGwsfTr3OFrRCP%2DVsEgUDfqSiH0pUjPIkQqFoOvIvYA

##### Hypothèses:

* Hypothèse 1: La pente et l'altitude sont les deux variables qui contribuent le plus aux prédictions du modèle.
* Hypothèse 2: Le modèle Random Forest prédit mieux la présence d’une avalanche que le modèle de régression logistique.

### Méthodologie:

##### Géodonnées :

| Données | Nom de la couche | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Résolution / échelle | Rôle dans l’analyse |
|---|---|---|---|---|---|---|---|---|
| Départs d’avalanches | Naturereigniskataster - information_de_base | Canton du Valais | Vecteur (points) | [https://geodienste.ch/downloads/naturereigniskataster](https://geodienste.ch/downloads/naturereigniskataster) | 06.11.2026 | CH1903+ / LV95 (EPSG:2056) | — | Variable à expliquer et donnée d’entrée pour la création des points de pseudo-absence |
| Altitude | MNT25 (DHM25) | swisstopo | Raster | [https://opendata.swiss/fr/dataset/dhm25](https://opendata.swiss/fr/dataset/dhm25) | 06.11.2026 | CH1903 / LV03 (EPSG:21781) | 100 m | Variable explicative, donnée d’entrée pour le calcul de la nordicité et de la pente, et habillage de la carte |
| Surfaces forestières | swissTLM3D - tlm_bb_bodenbedeckung | swisstopo | Vecteur (polygones) | [https://www.swisstopo.admin.ch/de/geodata/landscape/tlm3d.html](https://www.swisstopo.admin.ch/de/geodata/landscape/tlm3d.html) | 06.11.2026 | CH1903+ / LV95 (EPSG:2056) | — | Variable explicative |
| Limites cantonales | swissBOUNDARIES3D - tlm_kantonsgebiet | swisstopo | Vecteur (polygones) | [https://www.swisstopo.admin.ch/en/landscape-model-swissboundaries3d](https://www.swisstopo.admin.ch/en/landscape-model-swissboundaries3d) | 06.11.2026 | CH1903+ / LV95 (EPSG:2056) | — | Donnée d’entrée pour la délimitation de la zone d’étude et habillage de la carte |
| Précipitations moyennes | old-climate-normals-grid.rnormy9120 | MétéoSuisse | Raster | [https://data.geo.admin.ch/browser/index.html#/collections/ch.meteoschweiz.ogd-climate-normals-grid/items/ch](https://data.geo.admin.ch/browser/index.html#/collections/ch.meteoschweiz.ogd-climate-normals-grid/items/ch) | 06.11.2026 | CH1903+ / LV95 (EPSG:2056) | 1 km | Variable explicative |

Puisque certaines couches étaient trop volumineuses, elles ont été découpées au préalable afin de ne garder que la partie concernant le Valais. C'est le cas du raster de l'altitude et de la couche contenant les surfaces forestières. Ces deux couches qui sont présentes dans le GeoPackage sont donc déjà modifiées. L'outil "clip" a été utilisé pour les surfaces forestières et l'outil clip "raster by mask layer" pour l'altitude. Dans les deux cas, le masque était le canton du Valais. Ces deux étapes ne se trouvent donc pas dans le model designer.

### Chaîne de prétraitement

La chaîne de pré-traitement est à effectuer sur QGIS. Elle suit les étapes suivantes:

##### 1. Délimitation de la zone d’étude

Le canton du Valais est sélectionné dans la couche "tlm_kantonsgebiet" grâce à l'outil Extract by expression ("name" = 'Valais'). Cette couche permettra de découper les autres couches pour qu'elles correspondent au domaine d'étude.

##### 2. Préparation des données d’altitude et de précipitations

Le raster d’altitude est reprojeté dans le système de coordonnées CH1903+ / LV95 (EPSG:2056) à l’aide de l’outil Warp (reproject). Le raster des précipitations est découpé en utilisant la couche du canton du Valais avec l’outil Clip raster by mask layer.

##### 3. Calcul de la pente et de la nordicité

La pente et l’orientation des versants sont calculées à partir du raster d'altitude à l’aide des outils Slope et Aspect. Comme Aspect donne des valeurs entre 0 et 360, la nordicité est calculée avec l’outil Raster calculator avec la formule "cos(A * 3.141592653589793 / 180)" où A est la valeur d'aspect. Les nouvelles valeurs obtenues varient entre −1 (sud) et 1 (nord), ce qui correspond à la nordicité.

##### 4. Préparation des surfaces forestières

Les surfaces forestières sont sélectionnées dans "tlm_bb_bodenbedeckung" à l’aide de l’outil Extract by expression ("objektart" = 'Wald'). Un index spatial est créé avec Create spatial index afin de réduire le temps de calcul. Une colonne "foret" prenant la valeur 1 est ensuite ajoutée avec l’outil Field calculator.

##### 5. Sélection des points d’avalanche

La couche des événements naturels est découpée avec clip selon les limites du Valais. Ensuite, seulement les avalanches sont conservées avec Extract by expression ("processus_determinant" = 'avalanche'). Finalement, une colonne "avalanche" prenant la valeur 1 est ajoutée avec field calculator.

##### 6. Création des points de pseudo-absence

Une zone tampon de 200 m est créée autour de chaque point d’avalanche grâce à l’outil Buffer pour créer des zones d'avalanche. Cela évitera qu'une pseudo-absence se trouve trop proche d'une avalanche. Ensuite, l'outil différence est utilisé afin de soustraire ces zones à la surface du Valais. Dans la surface résultante, 2 000 points de pseudo-absence sont répartis aléatoirement avec Random points in polygons. Finalement, une colonne "avalanche" prenant la valeur 0 est ajoutée avec field calculator.

##### 7. Fusion des points et ajout des variables explicatives

Les points d’avalanche et de pseudo-absence sont fusionnés en une seule couche avec Merge vector layers. Join attributes by location est utilisé avec comme entrée, la couche des points et la couche forêt. Cette opération permet d'ajouter la colonne foret aux points. Ceux qui se trouvent dans une foret se voient attribuer une valeur de 1 et les autres, une valeur NULL. Les valeurs d’altitude, de pente, de nordicité et de précipitations sont ajoutées aux points en répétant Sample raster values pour chaque raster.

##### 8. Conservation des points valides

Les valeurs NULL de la colonne foret sont remplacées par 0 avec Field calculator (coalesce("foret", 0)). Seuls les points n'ayant aucune valeur NULL attribuée aux variables explicatives sont conservés avec Extract by expression ("alt_1" IS NOT NULL
AND "pente_1" IS NOT NULL AND "nord_1" IS NOT NULL AND "precip_1" IS NOT NULL). Un identifiant unique est ensuite attribué à chaque point avec Field calculator (@row_number).

##### 9. Attribution de la zone et ajout des coordonnées

Le canton du Valais est divisé en 10 zones numérotées à l’aide de Create grid et Add autoincremental field (voir capture). Comme les zones aux extrémités du Valais étaient trop petites, elles ont été fusionnées à leur voisine avec Field calculator (CASE WHEN "NUM" IN (1, 2) THEN 1 WHEN "NUM" IN (9, 10) THEN 8 ELSE "NUM" - 1 END). Une jointure spatiale a permis d’attribuer à chaque point son numéro de zone (valeur "NUM"). Le champ fid est supprimé grâce à l’outil Drop field(s) pour éviter les erreurs liées aux identifiants dupliqués lors de l’enregistrement de la couche dans le GeoPackage.  Finalement, les colonnes X et Y correspondant aux coordonnées sont ajoutées avec Field calculator (x(\$geometry) et y(\$geometry)).

![screen1](img/screen1.png)

##### 10. Création de la grille de prédiction

Une grille de points espacés de 100 m est créée avec Create grid (voir figure, Grid extent = Valais). Ensuite, un index spatial est créé pour les points de la grille de prédiction avec l’outil Create spatial index afin de réduire le temps de calcul. Les cinq variables explicatives sont attribuées à chaque point de la même manière que pour les points de classification. Comme pour les points de classification, seuls les points aillant des données complètes (Sans NULL) sont conservés.

![screen1](img/screen3.png)

![chaîne de pé-traitement](img/Diapositive1.png)

### Résultats

L’analyse des variables explicatives montre que l’altitude et la pente sont les variables les plus importantes pour le modèle basé sur la  forêt aléatoire. D'un autre côté, les coefficients de la régression logistique les plus importants sont la pente et la présence de forêt. L'hypothèse 1 n'est donc qu'en partie vérifiée car les deux modèles ne donnent pas les mêmes résultats.

Cependant, en se basant sur l'évaluation des modèles, l'hypothèse qui avançait que le model basé sur une forêt aléatoire prédisait mieux la présence d’une avalanche que le modèle de régression logistique est vérifiée.

##### Carte de susceptibilité aux avalanches

La carte de susceptibilité aux avalanches montre que les zones avec les probabilités d’avalanche les plus élevées se trouvent principalement sur les versants montagneux, tandis que les fonds de vallée ont une probabilité plus faible. Cela semble cohérent avec l'analyse des variables explicatives qui indiquait que la pente avait une influence positive sur les avalanches. De plus, ce résultat est cohérent avec la nature de l'avalanche qui est un phénomène gravitaire. Il est aussi possible de remarquer que les zones de très haute altitude présentent également des probabilités faibles. De nouveau, cela est cohérent avec l'analyse des variables et cela est sûrement dû au manque de recensement des avalanches en haute altitude. La carte ne présente pas non plus de points avec une probabilité d'avalanche prédite proche de 1. Cela montre la difficulté que rencontre le modèle à distinguer les avalanches.

![susceptibilité](img/suscep.png)

##### Prédiction conforme
Pour estimer l’incertitude associée aux prédictions de chaque point, une prédiction conforme a été utilisée avec un niveau de couverture visé de 90 %. La calibration a été faite sur les points du jeu de test qui n’ont pas été utilisés lors de l’entraînement du modèle. Le quantile des scores de non-conformité qui a été obtenu est de 0,618, ce qui donne un seuil de probabilité de 0,382.

La carte de prédiction conforme donne trois catégories différentes:
* Absence (61,4 %) : la probabilité d’avalanche < 0,382
* Avalanche (3,2 %) : la probabilité d’avalanche > 0,618
* Incertain (35,4 %) : 0,382 < la probabilité d’avalanche < 0,618

Les zones incertaines se trouvent principalement sur les versants montagneux, en particulier autour des zones classées comme avalanches. Il y a une grande proportion de points incertains ce qui montre encore que le modèle a de la difficulté à distinguer les avalanches des pseudo-absences à partir des variables explicatives choisies.

![conforme](img/conforme.png)

## Incertitudes de mesure

Les données sources présentent des incertitudes car la localisation des avalanches, les mesures de l'altitude, les mesures des précipitations et la délimitation des surfaces forestières ne sont pas toujours précises. Par exemple, le modèle numérique de terrain a une résolution spatiale de 100 m, ce qui ne permet pas de représenter les variations locales du relief.

L'autre source d’incertitude pourrait être les points de pseudo-absence qui ne correspondraient pas forcément à des zones dans lesquelles aucune avalanche ne s’est déclenchée.

## Incertitudes d’estimation

L’analyse des résidus affiche un résidu moyen de +0,57 pour les points d’avalanche et de −0,34 pour les points de pseudo-absence. Le modèle donne donc en moyenne une probabilité d’avalanche de 43 % aux points d’avalanche et de 34 % aux points de pseudo-absence. Cette différence de seulement 9 points de % montre bien la difficulté que le modèle rencontre à distinguer les deux types de points.

### Limites
Les limites de ce projet sont en grande partie liées aux variables explicatives. Comme le montre la figure ci-dessous, les variables explicatives des deux types de points se chevauchent énormément. Cela a pour effet que le modèle n'arrive pas bien à distinguer les points d'avalanche des points de pseudo-absence. De plus, certaines variables explicatives sont manquantes. Le modèle n'a alors pas assez d'informations pour réaliser une classification convenable. Afin d'améliorer le modèle, il faudrait ajouter d'autres variables explicatives comme l'épaisseur du manteau neigeux, la température ou les précipitations neigeuses.

![screen1](img/box1.png)

![screen1](img/box2.png)

### Réponse aux questions de recherche
Pour conclure, les avalanches se produisent en grande partie sur les versants montagneux, plus souvent hors des forêts et à des altitudes comprises entre 1700m et 2200m. Les fonds de vallée sont, quant à eux, moins susceptibles aux avalanches. Comme les performances des deux modèles n'étaient pas satisfaisantes, il n'est pas possible d'affirmer qu'un modèle entraîné sur une partie du canton prédit correctement les départs d’avalanche d’une partie qu’il n’a jamais vue. Mais cela aurait pu potentiellement être différent si les variables explicatives avaient été différentes.

### Usage de l'IA
Pour la partie écriture, l'IA conversationnelle a été utilisée dans ce projet pour corriger les fautes de français du rapport final et du Notebook. Pour la partie code, elle a été utilisée pour rechercher des manières de personnaliser l'affichage des cartes (couleurs, titre en gras, etc...) et pour résoudre des bugs qui persistaient.
