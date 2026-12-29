# ASTER | CASE 3 : expertise indépendante des mesures EpCAM (CCR)

## 1. Contexte, objectif et contributions

Le Northbridge Institute et le Westhaven Centre ont analysé les mêmes images simulées de cancer colorectal (marqueur EpCAM) et rapportent des conclusions divergentes. Notre groupe réalise une expertise indépendante : nous mesurons nous-mêmes les 14 images avec Fiji, contrôlons la qualité des données partagées avec Python, puis déterminons quelles affirmations sont soutenues.

**Objectif scientifique :** établir si le traitement diminue le marquage EpCAM et la viabilité apparente, et si l'ampleur annoncée par chaque laboratoire est justifiée par les données et les méthodes déclarées.

| Identifiant | Contribution |
|---|---|
| Membre 1 | Dépôt Git, branches, fusion, évaluation FAIR, assemblage du README |
| Membre 2 | Fiji : quantification IHC (`dab_area_pct`), test méthodologique sur un champ |
| Membre 3 | Fiji : immunofluorescence (`mean_red`) |
| Membre 4 | Fiji : comptage vivant/mort (`live_count`, `dead_count`) |
| Membre 5 | Python/Colab : contrôle qualité, synthèses, graphiques |

## 2. Évaluation FAIR du dossier initial

| Principe | Constat | Conséquence | Amélioration |
|---|---|---|---|
| Findable | Pas de README, pas de description du lot, pas d'identifiant persistant | Jeu de données difficile à retrouver et à citer | README, identifiant (DOI/Zenodo), mots-clés |
| Accessible | Fichiers disponibles mais sans licence ni conditions d'usage | Réutilisation juridiquement incertaine | Licence explicite (ex. CC BY 4.0) |
| Interoperable | CSV ouvert, mais `mean_red` désigne deux grandeurs différentes selon le laboratoire (voir §4) | Comparaison entre équipes trompeuse | Dictionnaire de données, noms de métriques non ambigus, unités |
| Reusable | Paramètres de mesure absents du CSV, doublons, valeur manquante, valeur impossible, note interne non publiable dans le dossier | Résultats difficiles à reproduire et à vérifier | Paramètres documentés par mesure, contrôle qualité, séparation des fichiers internes |

## 3. Méthodes et preuves

### 3.1 Immunohistochimie (IHC)
Mesure de la fraction de surface DAB (%) sur l'image entière après déconvolution H-DAB, avec un seuil identique pour les 9 images. Les contrôles négatifs (sans anticorps primaire) fixent le bruit de fond : tout signal mesuré dessus est un artefact de méthode.
- Paramètres retenus et justification : **[À COMPLÉTER APRÈS FIJI : seuil, intervalle]**
- Test méthodologique sur un champ (seuil unique contre seuils différents de Westhaven) : **[À COMPLÉTER APRÈS FIJI]**
- Preuves : **[liens relatifs vers exports et captures dans `results/`]**

### 3.2 Immunofluorescence (IF)
Intensité moyenne du canal rouge sur l'image entière, sans binarisation (échelle 0–255). Preuves : **[liens relatifs]**

### 3.3 Comptage vivant/mort
Séparation des canaux vert (vivantes) et rouge (mortes), puis comptage des objets. **[À COMPLÉTER APRÈS FIJI : seuil, taille minimale, Watershed, objets de bordure]**. Preuves : **[liens vers les quatre tableaux de comptage Fiji dans `results/`]**

### 3.4 Analyse Python
Notebook exécuté : [`analysis_starter.ipynb`](analysis_starter.ipynb) (Google Colab, pandas et matplotlib). La source `measurements_raw.csv` n'est jamais modifiée.

## 4. Contrôle qualité, nettoyage et divergences des laboratoires

| Problème dans `measurements_raw.csv` | Décision | Justification |
|---|---|---|
| 2 doublons exacts (Northbridge IHC_NEG_01, Westhaven IHC_NEG_02) | Suppression de la copie | Une mesure enregistrée deux fois n'est pas deux observations |
| 1 valeur manquante (Northbridge IHC_NEG_02) | Exclue, non imputée | Ne pas inventer de données |
| 1 valeur à 140 % (Westhaven IHC_TRT_03) | Exclue | Une fraction de surface ne peut pas dépasser 100 % |

Effectifs : 34 lignes avant, 30 après. Journal : [`results/qc_log.csv`](results/qc_log.csv). Données nettoyées : [`results/measurements_clean.csv`](results/measurements_clean.csv).

**Reproductibilité des rapports.** À partir du CSV nettoyé, les moyennes IHC de Northbridge (positif 66.61, traité 47.98) sont retrouvées. La moyenne « négatif » (0.07 sur 2 champs contre 0.05 publiée) est compatible avec une valeur manquante comptée comme zéro (hypothèse). Pour Westhaven, la moyenne « traité » publiée (9.77) ne peut pas être reproduite : les deux valeurs valides donnent 8.72, et la troisième est enregistrée à 140 %.

**Différences de méthode entre laboratoires :**

| Élément | Northbridge | Westhaven |
|---|---|---|
| Seuil IHC | 0–200, identique pour tous les champs | 0–150 (contrôles), 0–75 (traités) |
| `mean_red` IF | intensité moyenne, sans binarisation | moyenne d'une image binarisée (pixels ≥ 50) |
| Seuil de comptage | 40–255 | 80–255 |

Les seuils IHC de Westhaven varient avec la condition : le contraste positif/traité y mélange l'effet du traitement et le réglage. Son `mean_red` n'est pas une intensité de fluorescence mais une proportion de pixels au-dessus du seuil, donc non comparable à celui de Northbridge malgré le même nom de métrique.

## 5. Résultats

Résultats déclarés par les laboratoires (rapports) : variation IHC positif → traité de −27.97 % (Northbridge) et −82.40 % (Westhaven) ; variation IF de −55.0 % et −68.9 % (calculées à partir des valeurs publiées) ; viabilité apparente de 86.05 % → 50.00 % (Northbridge) et 91.23 % → 50.91 % (Westhaven).

Nos mesures indépendantes :
- IHC : [`results/ihc_summary.csv`](results/ihc_summary.csv)
- IF : tableau dans le notebook (section 4)
- Viabilité : [`results/viability_summary.csv`](results/viability_summary.csv)
- Données combinées : [`results/comparison_all.csv`](results/comparison_all.csv)

![IHC](results/figures/ihc_comparison.png)
![Viabilité](results/figures/viability_comparison.png)

**[À COMPLÉTER APRÈS FIJI : tableau de nos valeurs (IHC, IF, viabilité) et variation relative positif → traité.]**

## 6. Comparaison avec les laboratoires et verdict

**[À COMPLÉTER APRÈS FIJI : écart entre nos valeurs et celles de chaque laboratoire ; laquelle des deux affirmations est soutenue, et pourquoi.]**

## 7. Limites

- Les images IHC et IF traitées sont des dérivés numériques de champs positifs : ce ne sont pas des réplicats biologiques indépendants.
- Un seul champ par condition pour la viabilité : les différences entre équipes sont descriptives.
- Viabilité apparente (vivantes / total détecté), non viabilité biologique réelle ; elle dépend des seuils de détection.
- Effectifs réduits après nettoyage (2 champs pour Northbridge négatif et Westhaven traité) ; aucun test statistique avancé.

## 8. Reproduire le travail

1. Cloner le dépôt.
2. Ouvrir `analysis_starter.ipynb` dans Google Colab, charger `measurements_raw.csv` et `fiji_results.csv`, puis « Exécuter tout ».
3. Les sorties sont écrites dans `results/` et `results/figures/`.

Les mesures Fiji sont vérifiables à partir des exports et captures de paramètres dans `results/`.

## 9. Assistance technique et IA

Un assistant IA (Claude, Anthropic) a été utilisé pour comprendre les consignes, préparer le squelette du notebook et du README, repérer les anomalies de `measurements_raw.csv` et expliquer les commandes Git et GitHub. Les mesures Fiji, les décisions méthodologiques, l'interprétation et le verdict sont ceux du groupe, qui a vérifié les résultats produits par le code.
