# Rapport final

### Contexte et objectifs

Le but de ce projet est de répondre à la question de recherche principale: 

* Quelles sont les zones les plus susceptibles à un départ d’avalanche au Valais, en se basant sur le relief, les précipitations ainsi que sur la présence de forêt ?

Puis de répondre à la question secondaire:

* Un modèle entraîné sur une partie du canton prédit-il correctement les départ d’avalanche d’une partie qu’il n’a jamais vue ?


La question de recherche principale est pértinente car le canton du Valais est très exposé aux avalanches à cause de son relief montagneux et de son climat. Ces évènements peuvent représenter un danger pour la populations ou les infrastructures. Il est donc important de mieux comprendre les facteurs qui influencent leur déclenchement pour distinguer les zones potentiellement à risques des zones plus sures. La localisation du départ des avalanches dépend de plusieurs facteurs comme la pente, l'altitude, la nordicité, les précipitations moyennes et la couverture forestière. Et une seule variable ne suffit pas à expliquer la répartition du phénomène. C'est pour cette raison qu'utiliser un modèle entrainé tenant compte de toutes ces variables est intéressant.

##### Hypothèses:

* Hypothèse 1: Les départs d'avalanche se produisent surtout sur des pentes intermédiaires. Une pente trop raide ne permet pas une bonne accumulation tandis qu'une pente trop faible ne permet pas la mise en mouvement de la neige.
* Hypothèse 2: La pente et l'altitude sont les deux variables qui contribuent le plus aux prédictions du modèle.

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

##### Chaîne de pré-traitement

La chaîne de pré-traitement est à effectuer sur QGIS. Elle suit les étapes suivantes:  




