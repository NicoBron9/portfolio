# Rapport final

### Contexte et objectifs

L'objectif de ce projet est de répondre à la question de recherche principale: 

* Quelles sont les zones les plus susceptibles à un départ d’avalanche au Valais, en se basant sur le relief, les précipitations ainsi que sur la présence de forêt ?

Puis, de répondre à la question secondaire:

* Un modèle entraîné sur une partie du canton prédit-il correctement les départ d’avalanche d’une partie qu’il n’a jamais vue ?


La question de recherche principale est pértinente car le canton du Valais est très exposé aux avalanches à cause de son relief montagneux et de son climat. Ces évènements peuvent représenter un danger pour la populations ou les infrastructures. Il est donc important de mieux comprendre les facteurs qui influencent leur déclenchement pour distinguer les zones potentiellement à risques des zones plus sures. La localisation du départ des avalanches dépend de plusieurs facteurs comme la pente, l'altitude, la nordicité, les précipitations moyennes et la couverture forestière. Et une seule variable ne suffit pas à expliquer la répartition du phénomène. C'est pour cette raison qu'utiliser un modèle entrainé tenant compte de toutes ces variables est intéressant. Afin de répondre à la question de recherche principale, deux carte seront produites. Une d'entre elle affichera la susceptibilité d'avalanche pour chaque point d'une grille de 100m de résolution. L'autre affichera les résultats d'une prédiction conforme pour la même grille de point. Comme c'est un problème de classification binaire, deux modèles de classification seront utilisés. Le premier est basé sur une forêt aléatoire, tandis que le deuxième est basé sur le régression logistique. Après une série de tests, seul le plus performant des deux sera gardé pour la réalisation des deux cartes. La zone d'étude sera divisée en huit parties. Ensuite, les modèles seront entrainés sur six d'entre elles puis testés sur deux d'entre elles.

##### Hypothèses:

* Hypothèse 1: La pente et l'altitude sont les deux variables qui contribuent le plus aux prédictions du modèle.
* Hypothèse 2: Le model Randomforest prédit mieux la présence d’une avalanche que le modèle de régression logistique.

### Méthodologie:

##### Géodonnées :

| Données | Nom de la couche | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Résolution / échelle | Rôle dans l’analyse |
|---|---|---|---|---|---|---|---|---|
| Départs d’avalanches | Naturereigniskataster - information_de_base | Canton du Valais | Vecteur (points) | [https://geodienste.ch/downloads/naturereigniskataster](https://geodienste.ch/downloads/naturereigniskataster) | 06.11.2026 | CH1903+ / LV95 (EPSG:2056) | — | Variable à expliquer et donnée d’entrée pour la création des points de pseudo-absence |
| Altitude | MNT25 (DHM25) | swisstopo | Raster | [https://opendata.swiss/fr/dataset/dhm25](https://opendata.swiss/fr/dataset/dhm25) | 06.11.2026 | CH1903 / LV03 (EPSG:21781) | 100 m | Variable explicative, donnée d’entrée pour le calcul de la nordicité et de la pente, et habillage de la carte |
| Surfaces forestières | swissTLM3D - tlm_bb_bodenbedeckung | swisstopo | Vecteur (polygones) | [https://www.swisstopo.admin.ch/de/geodata/landscape/tlm3d.html](https://www.swisstopo.admin.ch/de/geodata/landscape/tlm3d.html) | 06.11.2026 | CH1903+ / LV95 (EPSG:2056) | — | Variable explicative |
| Limites cantonales | swissBOUNDARIES3D - tlm_kantonsgebiet | swisstopo | Vecteur (polygones) | [https://www.swisstopo.admin.ch/en/landscape-model-swissboundaries3d](https://www.swisstopo.admin.ch/en/landscape-model-swissboundaries3d) | 06.11.2026 | CH1903+ / LV95 (EPSG:2056) | — | Donnée d’entrée pour la délimitation de la zone d’étude et habillage de la carte |
| Précipitations moyennes | old-climate-normals-grid.rnormy9120 | MétéoSuisse | Raster | [https://data.geo.admin.ch/browser/index.html#/collections/ch.meteoschweiz.ogd-climate-normals-grid/items/ch](https://data.geo.admin.ch/browser/index.html#/collections/ch.meteoschweiz.ogd-climate-normals-grid/items/ch) | 06.11.2026 | CH1903+ / LV95 (EPSG:2056) | 1 km | Variable explicative |

Puisque certaines couches étaient trop volumineuses, elles ont été découpées au préalable afin de ne garder que la partie concernant le Valais. C'est le cas du raster de l'altitude et de la couche contenant les surfaces forestières. Ces deux couches qui sont présentes dans le geopackage sont donc déjà modifiées. L'outil "clip" a été utilisé pour les surfaces forestières et l'outil clip "raster by mask layer" pour l'altitude. Dans les deux cas, le masque était le canton du valais. Ces deux étapes ne se trouvent pas dans la chaîne de pré-traitement ci-dessous.

### Chaîne de pré-traitement

La chaîne de pré-traitement est à effectuer sur QGIS. Elle suit les étapes suivantes:

##### 1. Délimitation de la zone d’étude

Le canton du Valais est sélectionné de la couche "tlm_kantonsgebiet" grâce à l'outil Extract by expression ("name" = 'Valais'). Cette couche permettra de restreindre les autre couches au domaine d'étude.

##### 2. Préparation des données d’altitude et de précipitations

Le raster d’altitude est reprojeté dans le système de coordonnées CH1903+ / LV95 (EPSG:2056) à l’aide de l’outil Warp (reproject). Le raster des précipitations est découpé en utilisant la couche du canton du Valais avec l’outil Clip raster by mask layer.

##### 3. Calcul de la pente et de la nordicité

La pente et l’orientation des versants sont calculées à partir du raster d'altitude à l’aide des outils Slope et Aspect. Comme Aspect donne des valeurs entre 0 et 360, la nordicité est calculée avec l’outil Raster calculator avec la formule "cos(A * 3.141592653589793 / 180)" où A est la valeur d'aspect. Les nouvelles valeurs obtenues varient entre −1 (sud) et 1 (nord), ce qui correspond à la nordicité.

##### 4. Préparation des surfaces forestières

Les surfaces forestières sont sélectionnées de "tlm_bb_bodenbedeckung" à l’aide de l’outil Extract by expression ("objektart" = 'Wald'). Un index spatial est créé avec Create spatial index afin d’accélérer les traitements. Une colonne "foret" prenant la valeur 1 est ensuite ajoutée avec l’outil Field calculator.

##### 5. Sélection des points d’avalanche

La couche des événements naturels est découpée avec clip selon les limites du Valais. Ensuite, seulement les avalanches sont conservés avec Extract by expression ("processus_determinant" = 'avalanche'). Finalement, une colonne "avalanche" prenant la valeur 1 est ajoutée avec field calculator.

##### 6. Création des points de pseudo-absence

Une zone tampon de 200 m est créée autour de chaque point d’avalanche grâce à l’outil Buffer pour créer des zones d'avalanche. Cela évitera qu'une pseudo-avalanche se trouve trop proche d'une avalanche. Ensuite, l'outil différence est utilisé afin de soustraire ces zones à la surface du Valais. Dans la surface résultante, 2 000 points de pseudo-absence sont répartis aléatoirement avec Random points in polygons. Finalement, une colonne "avalanche" prenant la valeur 0 est ajoutée avec field calculator.

##### 7. Fusion des points et ajout des variables explicatives

Les points d’avalanche et de pseudo-absence sont fusionnés en une seule couche avec Merge vector layers. Join attributes by location est utilisé avec comme entrée, la couche des points et la couche forêt. Cette opération permet d'ajouter la colonne foret aux points. Ceux qui se trouvent dans une foret se voient attribuer une valeur de 1 et les autres, une valeur NULL. Les valeurs d’altitude, de pente, de nordicité et de précipitations sont ajoutées aux points en répétant Sample raster values pour chaque raster.

##### 8. Nettoyage des données

Les valeurs NULL de la colonne foret sont remplacées par 0 avec Field calculator (coalesce("foret", 0)). Seuls les points n'ayant aucune valeur NULL attribuée aux variables explicatives sont conservés avec Extract by expression ("alt_1" IS NOT NULL
AND "pente_1" IS NOT NULL AND "nord_1" IS NOT NULL AND "precip_1" IS NOT NULL). Un identifiant unique est ensuite attribué à chaque point avec Field calculator (@row_number).

##### 9. Préparation de la validation spatiale

Le canton du Valais est divisé en 10 zones numérotées à l’aide de Create grid et Add autoincremental field (voir capture). Comme les zones aux extrémités su valais étaient trop petites, elles sont été fusionnées à leur voisine avec Field calculator (CASE WHEN "NUM" IN (1, 2) THEN 1 WHEN "NUM" IN (9, 10) THEN 8 ELSE "NUM" - 1 END). Une jointure spatiale a permis d’attribuer à chaque point son numéro de zone (valeur "NUM"). Le champ fid est supprimé grâce à l’outil Drop field(s) pour éviter les erreurs liés aux identifiants dupliqués lors de l’enregistrement de la couche dans le GeoPackage.  Finalement, les colonnes X et Y correspondant aux coordonnées sont ajoutées avec Field calculator (x($geometry) et y($geometry)).
![screen1](img/screen1.png)

##### 10. Création de la grille de prédiction

Une grille de points espacés de 100 m est créée avec Create grid (voir figure). Ensuite, Un index spatial est créé pour les points de la grille de prédiction avec l’outil Create spatial index afin de réduire le temps de calcule. Les cinq variables explicatives sont attribuées à chaque point de la même manière que pour les points de classification. Comme pour les points de classification, seuls les points disposant de données complètes sont conservés.

![screen1](img/screen2.png)

![chaîne de pé-traitement](img/Diapositive1.png)

### Résultats

##### Analyse des données
Selon les boxplots ci-dessous, les points d'avalanches se situent en général à une altitude légèrement inférieur comparé aux points de pseudo-absence et leur distribution est aussi moins dispersée. Cela pourrait s'expliquer par le fait que la surveillance est moins présente en haute altitude car il y a moins d'infrastructures ou de potentielles victimes. De plus, les activités humaines exposées en haute altitude sont en grande partie lié au sport d'hiver, pour lesquelles des mesures sont prises pour empêcher ce genre d'événement. Les points d'avalanche ont une pente médiane plus élevée que les points de pseudo-absence, ce qui semble cohérent avec la nature gravitaire de l'avalanche. Selon ces boxplots, les avalanches se produisent plus fréquemment en forêt. Les arbres pourraient avoir dans ce cas une fonction de stabilisation du manteau neigeux. Quant aux précipitations et à la nordicité, les différences ne sont que très faibles, ce qui suggère que ces variable ne permettent pas seules de distinguer les deux types de points.

Selon les résultats de la forêt aléatoire, l'altitude est la variable la plus importante, puis vient la pente , les précipitations,  la nordicité et de la présence de forêt. La régression logistique permet quant à elle de déterminer le sens de la relation entre les variables explicatives et la probabilité d'avalanche. Cela permet de savoir si il y a une correlation positive ou négative. La pente a le coefficient positif le plus élevé, ce qui signifie qu'une augmentation de la pente donne une augmentation de la probabilité d'avalanche selon ce modèle. La présence de forêt a un coefficient négatif et cela semble cohérent car le fait que les arbres pourraient stabiliser le manteau neigeux. L'altitude a aussi un coefficient négatif et cela est cohérent avec les observations faites sur des boxplots. Ce résultat pourrait être lié, comme expliqué plus tôt, au recensement des avalanches plus faible en haute altitude. Les précipitations et la nordicité ont aussi des coefficients négatifs, mais ils sont plus faible. Selon la forêt aléatoire, l'altitude est la variable la plus importante, alors que pour la régression logistique c'est la pente (si on prend la valeur absolue). Cette différence pourrait s'expliquer par le fait que la forêt aléatoire est capable de prendre en compte des relations non linéaires contrairement à la régression logistique. Il est aussi assez surprenant que les précipitations aient un coefficient plutôt élevé alors que les boxplots se chevauchaient beaucoup. Finalement, la forêt est une variable importante pour la régression logistique mais pas pour la forêt aléatoire. Cela pourrait s'expliquer par le fait que la méthode de calcul de l'importance des variables utilisée par la forêt aléatoire favorise les variables continues aux variables binaires.

##### Choix du modèle

Les performances de la forêt aléatoire sont meilleures que celles de la régression logistique pour tout les indicateurs listés ci-dessous. La matrice de confusion montre également que la forêt aléatoire commet moins d'erreur que la régression logistique, que ce soit pour les faux négatifs ou les faux positifs. Cependant, les performances des deux modèles restent relativement faibles, en particulier pour l’identification des points d’avalanche. Les modèles commettent tout deux beaucoup de faux négatifs. Ils semblent avoir plus de facilité à identifier les points de pseudo-absence que les points d’avalanche. Bien que l'exactitude de 73% pour la forêt aléatoire semble plutôt élevée, ce résultat est à nuancer. En effet, comme les pseudo-absences représentes la majorité des points de test, un modèle qui ne prédirait que des absences, aurait fait mieux que la forêt aléatoire. Ces faibles performances pourraient être dues au chevauchement important des distributions des variables explicatives comme observé précédemment, mais également par le manque de certaines variables importantes dans le déclenchement des avalanches comme que l’épaisseur du manteau neigeux, la température, les précipitations neigeuses ou la convexité du versant. Les variables comme la pente, l'altitude et les précipitations moyennes avaient été sélectionnées pour remplacer les trois premières mais elles n'auraient dans tout les cas pas pu remplacer la dernière.

Malgré ces limites, la forêt aléatoire est conservée pour la suite.

##### Analyse des résidus

L’analyse des résidus montre qu'il y a un résidu moyen de +0,57 pour les points d’avalanche et de −0,34 pour les points de pseudo-absence. Cela signifie que le modèle donne en moyenne une probabilité d’avalanche de 43 % aux points d’avalanche et de 34 % aux points de pseudo-absence. Cette faible différence montre la difficulté que le modèle rencontre à faire la différence entre les deux classes. La carte des résidus ne montre cependant pas de corrélation spatiale.

##### Carte de susceptibilité aux avalanches

La carte de susceptibilité aux avalanches montre que les zones avec les probabilités d’avalanche les plus élevées se trouvent principalement sur les versants montagneux, tandis que les fonds de vallée ont une probabilité plus faible. Cela semble cohérent avec l'analyse des variables explicatives qui indiquait que la pente avait une influence positive sur les avalanches. De plus, ce résultat est cohérent avec la nature de l'avalanche qui est un phénomène gravitaire. Il est aussi possible de remarquer que les zones de très hautes altitudes présentent également des probabilités faibles. De nouveau, cela est cohérent avec l'analyse des variables et cela est surement du au manque de recensement en haute altitude. la carte ne présente pas non plus de points avec une probabilité d'avalanche prédite proche de 1 et cela montre à nouveau la difficulté que rencontre le modèle à distinguer les avalanches.

##### Probabilité conforme
Pour estimer l’incertitude associée aux prédictions de chaque points, une prédiction conforme a été utilisée avec un niveau de couverture visé de 90 %. La calibration a été faite sur les points du jeu de test qui n’ont pas été utilisés lors de l’entraînement du modèle. Le quantile des scores de non-conformité qui a été obtenu est de 0,618, ce qui donne un seuil de probabilité de 0,382.

La carte de prédiction conforme donne trois catégories différentes:
* Absence (61,4 %) : la probabilité d’avalanche < 0,382
* Avalanche (3,2 %) : la probabilité d’avalanche > 0,618
* Incertain (35,4 %) : 0,382 < la probabilité d’avalanche < 0,618
* 
Les zones incertaines se trouvent principalement sur les versants montagneux, en particulier autour des zones classées comme avalanches. Il y a une grande proportion de points incertains ce qui montre encore que le modèle a de la la difficulté à distinguer les avalanches des pseudo-absences à partir des variables explicatives choisies.

