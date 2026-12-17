# Brief Seattle — Consommation d'énergie des bâtiments

Projet de groupe réalisé dans le cadre de la formation Data Engineer (Simplon).

## Objectif

À partir des relevés énergétiques de la ville de Seattle pour 2016, l'objectif est de prédire, pour les bâtiments **non résidentiels** :

- leur **consommation d'énergie** (`SiteEnergyUse(kBtu)`) ;
- leurs **émissions de CO₂** (`TotalGHGEmissions`) ;

puis d'évaluer l'intérêt de l'**ENERGY STAR Score** pour cette prédiction.

Le projet couvre l'**analyse exploratoire**, le **nettoyage**, la **modélisation** (régression linéaire, forêt aléatoire, XGBoost) et la **comparaison des modèles**.

## En bref

- Les trois modèles sont proches en validation croisée pour l'énergie : R² de 0,742 (XGBoost), 0,732 (régression linéaire) et 0,717 (forêt aléatoire).
- **Modèle retenu : la régression linéaire.** Elle se généralise bien (R² de 0,727 sur le test), surapprend très peu et sa formule se lit directement. Sur le test, la moitié des prédictions s'écartent de moins de 34,8 % de la consommation réelle.
- Les émissions de CO₂ sont plus difficiles à prédire (R² de 0,547 sur le test).
- L'ENERGY STAR Score améliore les prédictions, mais il est calculé à partir de la consommation mesurée : il n'est pas retenu.

## Les données

Données ouvertes de la ville de Seattle (*2016 Building Energy Benchmarking*) : **3 376 bâtiments**, **46 colonnes** (localisation, surfaces, usages, année de construction, consommations mesurées, statut de conformité…).

## Partie 1 — Analyse exploratoire

Cette partie observe les données **sans les modifier** et aboutit à une liste de décisions pour le nettoyage.

| Constat | Détail |
|---|---|
| Périmètre | 1 711 bâtiments sont résidentiels (`Multifamily`), hors sujet. Ils consomment nettement moins au pied² (32,0 kBtu contre 51,9) |
| Valeurs manquantes | `Comments` vide à 100 %. Les 2ᵉ et 3ᵉ usages manquent souvent, mais c'est normal : beaucoup de bâtiments n'ont qu'un usage. L'ENERGY STAR Score manque pour 25 % du fichier |
| Lignes signalées par la ville | 165 bâtiments non conformes, 32 marqués `Outlier` |
| Erreurs de saisie | 19 libellés pour 13 quartiers réels (casse différente), 16 bâtiments non résidentiels à 0 étage, 21 consommations ou émissions nulles ou négatives |
| Forme des cibles | Très asymétrique : médiane de 2,6 millions de kBtu, moyenne de 8,5 millions, maximum de 874 millions. Un passage au logarithme sera nécessaire |
| **Fuite de données** | Électricité + gaz + vapeur = consommation totale (rapport médian de 1,000). Ces colonnes et leurs dérivées contiennent la réponse et doivent être retirées |
| Facteurs de consommation | La surface et le type d'usage sont les deux grands facteurs (un hôpital consomme environ 150 fois plus qu'un garde-meubles) |
| ENERGY STAR Score | Disponible pour 1 090 des 1 645 bâtiments non résidentiels. Il est calculé à partir de la consommation mesurée, donc il contient en partie la réponse |

## Partie 2 — Nettoyage

Les décisions de la partie 1 sont appliquées dans l'ordre, sur une copie des données brutes.

### Filtrage des lignes

| Étape | Bâtiments restants |
|---|---|
| Données brutes | 3 376 |
| Retrait des bâtiments résidentiels | 1 665 |
| Retrait des lignes non conformes ou signalées `Outlier` | 1 546 |
| Retrait des cibles manquantes, nulles ou négatives | **1 544** |

### Corrections

- **Quartiers** : mise en majuscules et fusion des variantes (19 libellés → 13 quartiers).
- **Nombre de bâtiments** : 0 remplacé par 1 (52 sites ; 93,3 % des sites ont exactement un bâtiment).
- **Nombre d'étages** : les 16 valeurs à 0 sont remplacées par la **médiane des étages du même type de bâtiment**. La médiane plutôt que la moyenne, pour ne pas être influencé par les gratte-ciel.

### Nouvelles variables (*feature engineering*)

| Variable | Calcul |
|---|---|
| `Age` | 2016 − année de construction |
| `NbUsages` | Nombre d'usages déclarés |
| `PartParking` | Surface de parking ÷ surface totale |
| `PartUsagePrincipal` | Surface du 1ᵉʳ usage ÷ surface totale, plafonnée à 1 (180 incohérences corrigées) |
| `LogSurface` | Logarithme de la surface totale |

### Colonnes retirées

- **11 colonnes de fuite** : électricité, gaz, vapeur, intensités énergétiques, versions corrigées de la météo, intensité de CO₂.
- **20 colonnes inutiles** : identifiants administratifs, adresse, colonnes vides, colonnes brutes remplacées par une nouvelle variable.
- **3 surfaces brutes redondantes** : surface totale, surface des bâtiments et surface du 1ᵉʳ usage disent presque la même chose (les deux premières sont identiques pour 78,7 % des bâtiments). La taille est portée par `LogSurface`, la composition par les proportions.

### Ce qui n'est volontairement pas fait ici

La **standardisation** et l'**encodage** des catégories apprennent des paramètres à partir des données. Les faire avant la séparation entraînement / test ferait fuiter le jeu de test dans l'apprentissage. Ces étapes sont donc laissées à la phase de modélisation, dans un `Pipeline` scikit-learn.

### Jeu de données obtenu

Un jeu de données propre de **1 544 bâtiments** avec **12 variables explicatives** :

- 9 numériques : `LogSurface`, `PartParking`, `PartUsagePrincipal`, `NumberofBuildings`, `NumberofFloors`, `Age`, `NbUsages`, `Latitude`, `Longitude` ;
- 3 catégorielles : `PrimaryPropertyType`, `Neighborhood`, `BuildingType` ;

ainsi que les deux cibles et l'ENERGY STAR Score (vide pour 550 bâtiments, conservé pour être étudié à part).

## Partie 3 — Modélisation

### Protocole commun

Les trois modèles sont évalués de la même façon, sur les mêmes bâtiments :

- **Cible** : `log1p` de la consommation ou des émissions, pour que quelques très grands bâtiments ne dominent pas l'apprentissage.
- **Découpage** : 80 % pour l'entraînement (1 235 bâtiments), 20 % pour le test (309 bâtiments).
- **Validation croisée** à 5 plis sur l'entraînement, pour régler et comparer les modèles sans utiliser le test.
- **Métriques** : R² sur le log de la cible, et erreur relative médiane en unités réelles.
- **Référence** : prédire toujours la moyenne donne un R² proche de 0.

**Une différence à garder en tête : les variables.** La régression et la forêt utilisent les 12 variables du jeu nettoyé. XGBoost part du fichier brut, avec les mêmes filtres de lignes, et n'utilise que 7 variables. La comparaison porte donc sur trois approches complètes (variables + modèle), pas sur les algorithmes seuls.

### Régression linéaire

Aucun réglage. Comme la cible et la surface sont en log, les coefficients se lisent comme des multiplications :

- doubler la surface double la consommation (coefficient de `LogSurface` : 1,00) ;
- à caractéristiques égales, un laboratoire consomme 5,0 fois plus qu'un petit bureau, un supermarché 3,7 fois plus, un hôpital 3,0 fois plus, et un entrepôt 0,5 fois.

### Forêt aléatoire

100 arbres. Une recherche aléatoire teste 10 combinaisons sur 36. La meilleure limite chaque question à 60 % des colonnes (`max_features=0.6`), sans limite de profondeur. Le gain est modeste : le R² en validation croisée passe de 0,707 à 0,717.

Variables les plus utilisées : surface (54,1 %), type d'usage (14,5 %), nombre d'étages (10,3 %).

### XGBoost

Des petits arbres construits l'un après l'autre, chacun corrigeant les erreurs des précédents.

**7 variables** : surface des bâtiments, nombre d'étages, nombre de bâtiments, âge, nombre d'usages, type d'usage et district (`CouncilDistrictCode`). La surface n'est pas passée au log : un arbre compare seulement « plus grand » ou « plus petit », donc le log ne changerait rien.

Une recherche complète (`GridSearchCV`) teste **192 combinaisons** pour chaque cible. Meilleurs réglages, sans l'ENERGY STAR Score :

| | Énergie | Émissions |
|---|---|---|
| Nombre d'arbres | 1 000 | 100 |
| Pas d'apprentissage | 0,03 | 0,1 |
| Profondeur | 2 | 3 |
| Bâtiments tirés par arbre | 80 % | 80 % |

Variables les plus importantes pour l'énergie (baisse du R² sur le test quand on mélange la colonne) : surface (0,862) et type d'usage (0,276), loin devant les autres (0,020 au plus).

## Partie 4 — Comparaison des modèles

### Consommation d'énergie

| | Régression linéaire | Forêt aléatoire | XGBoost |
|---|---|---|---|
| R² entraînement | 0,761 | 0,960 | 0,830 |
| R² validation croisée | 0,732 | 0,717 | **0,742** |
| Écart (surapprentissage) | **0,03** | 0,24 | 0,09 |
| R² test | **0,727** | 0,684 | 0,690 |
| Erreur relative médiane (test) | **34,8 %** | 36,5 % | 37,4 % |

### Émissions de CO₂

| | Régression linéaire | Forêt aléatoire | XGBoost |
|---|---|---|---|
| R² entraînement | 0,596 | 0,934 | 0,707 |
| R² validation croisée | 0,544 | 0,535 | **0,580** |
| Écart (surapprentissage) | **0,05** | 0,40 | 0,13 |
| R² test | **0,547** | 0,481 | 0,490 |
| Erreur relative médiane (test) | **54,7 %** | 59,3 % | 63,3 % |

Les erreurs relatives médianes de XGBoost ont été recalculées avec les réglages de son notebook, qui ne les affiche pas.

### Analyse

- **XGBoost est premier en validation croisée, la régression est première sur le test.** Pour l'énergie, l'écart en validation croisée n'est que de 0,010. Pour les émissions, il est plus net (0,036), mais il ne se retrouve pas sur le test.
- **La forêt aléatoire surapprend le plus** : 0,960 sur l'entraînement contre 0,717 en validation croisée.
- **La régression suffit ici**, car après passage au log, la consommation augmente presque en ligne droite avec la surface.
- **Les émissions restent difficiles pour les trois modèles.** Elles dépendent de la source d'énergie (gaz ou électricité), retirée parce qu'elle contient la réponse.

### Choix du modèle

La **régression linéaire** est retenue. Elle fait presque jeu égal avec XGBoost en validation croisée pour l'énergie, surapprend moins et reste facile à expliquer. Pour les émissions, le choix est plus discutable, puisque XGBoost a une meilleure note en validation croisée. Le test va dans le sens de la régression pour les deux cibles, mais il ne sert pas à justifier le choix : choisir un modèle sur sa note de test rendrait cette note trop optimiste.

### Intérêt de l'ENERGY STAR Score

R² en validation croisée, sans puis avec le score :

| | Bâtiments utilisés | Énergie | Émissions |
|---|---|---|---|
| Régression linéaire | 994, tous avec un score | 0,787 → 0,860 (+0,073) | 0,587 → 0,637 (+0,050) |
| Forêt aléatoire | 994, tous avec un score | 0,769 → 0,838 (+0,068) | 0,569 → 0,605 (+0,036) |
| XGBoost | 1 235, dont une partie sans score | 0,742 → 0,789 (+0,047) | 0,580 → 0,611 (+0,031) |

Le gain de XGBoost **ne se compare pas directement** aux deux autres. XGBoost accepte les cases vides, il a donc été testé aussi sur des bâtiments sans score, pour lesquels le score n'apporte rien : le gain est dilué. Sur le test, son R² passe de 0,690 à 0,747 pour l'énergie et de 0,490 à 0,535 pour les émissions.

Le gain est réel, mais le score est **calculé à partir de la consommation mesurée**. Il n'existe donc pas pour un bâtiment jamais mesuré, et il manque pour 550 des 1 544 bâtiments. Il n'aide pas à éviter les relevés, qui est le but du projet.

## Limites

- XGBoost n'utilise pas les mêmes variables que les deux autres modèles, et les 16 bâtiments à 0 étage n'y sont pas corrigés.
- Le meilleur réglage de XGBoost pour l'énergie est au bord de la grille testée (profondeur minimale, nombre d'arbres maximal) : un meilleur réglage existe peut-être au-delà.
- La médiane des étages est calculée avant la séparation entraînement / test. C'est une légère fuite, limitée à 16 bâtiments.
- Le test ne compte que 309 bâtiments et un seul découpage a été utilisé : de petits écarts entre modèles peuvent venir du tirage.
- L'erreur reste importante pour un bâtiment pris seul. Les prédictions donnent un ordre de grandeur et ne remplacent pas un relevé.

## Outils

Python 3.12, pandas, NumPy, scikit-learn, XGBoost, Matplotlib, seaborn, Jupyter.
