# OTTO : Recommandation basée sur les sessions

**Prédire les prochains clics, ajouts au panier et commandes d'un site e-commerce avec des matrices de co-visitation**

Python · Pandas · NumPy · Kaggle · Co-visitation

🎥 **Vidéo de présentation : [lien ]([#](https://drive.google.com/file/d/1sO6Xd5xdXbWR7WpRi-guZJvV9AifrJQo/view?usp=drive_link))**

---

## Table des matières

- [Introduction](#introduction)
- [Architecture du projet](#architecture-du-projet)
- [Partie 1 - Exploration et validation locale](#partie-1---exploration-et-validation-locale)
- [Partie 2 - Baseline de popularité](#partie-2---baseline-de-popularité)
- [Partie 3 - Matrices de co-visitation](#partie-3---matrices-de-co-visitation)
- [Résultats](#résultats)
- [Installation et utilisation](#installation-et-utilisation)
- [Conclusion](#conclusion)

---

## Introduction

### Description

La compétition Kaggle **OTTO – Multi-Objective Recommender System** fournit des millions de sessions anonymes d'un grand site e-commerce allemand. Chaque session est une suite d'événements (article consulté, ajouté au panier ou commandé) avec leur horodatage. Le but est de prédire, pour chaque session de test, **les 20 articles** que l'utilisateur va le plus probablement **cliquer**, **mettre au panier** et **commander** ensuite.

Ce projet construit une solution pas à pas : exploration des données, validation locale, baseline de popularité, puis matrices de co-visitation soumises sur Kaggle.

### Objectifs

- Comprendre la structure des données de sessions (clicks, carts, orders)
- Mettre en place une **validation locale** fiable avant de soumettre sur Kaggle
- Construire une baseline simple fondée sur la popularité des articles
- Exploiter les **co-occurrences** d'articles dans les sessions (co-visitation)
- Mesurer chaque étape avec la métrique officielle de la compétition

### Métrique

Recall@20 pondéré :

```
score = 0.10 × Recall(clicks) + 0.30 × Recall(carts) + 0.60 × Recall(orders)
```

Les commandes comptent le plus : prédire un achat vaut six fois plus que prédire un clic.

### Structure du projet

```
otto-recommandation/
├── otto.ipynb             # Exploration, validation, baseline, co-visitation, soumission Kaggle
├── README.md              # Ce fichier
└── .gitignore             # Exclut les gros fichiers de données
```

Non versionnés (voir `.gitignore`) : fichiers `.parquet`, `.jsonl`, `.csv` de données et de soumission (plusieurs Go, disponibles sur Kaggle).

---

## Architecture du projet

```
 Données Kaggle (sessions) ──► Échantillon 10 % ──► Validation locale (evaluate)
            │                                              ▲
            ▼                                              │
   Matrices de co-visitation ──► Prédiction top 20 ────────┘
   (clicks / carts-orders / buy2buy)        │
                                            ▼
                                  Soumission Kaggle
```

| Composant | Technologie |
|---|---|
| Langage | Python 3 |
| Environnement | Notebooks Kaggle (CPU, RAM limitée) |
| Données | Pandas, NumPy, Parquet |
| Validation locale | Dataset `otto-validation` (cdeotte) |

---

## Partie 1 - Exploration et validation locale

### Exploration

- Chargement des sessions et analyse du nombre d'événements par type (clicks, carts, orders)
- Longueur des sessions, articles les plus populaires, distribution temporelle

### Validation locale

Soumettre sur Kaggle à chaque essai est lent et limité. Nous avons donc utilisé le dataset **otto-validation** de cdeotte, qui découpe les données d'entraînement en une partie « historique » et une partie « à prédire », comme le vrai test.

- Échantillon de **10 % des sessions** pour tenir dans la RAM de Kaggle
- Fonction `evaluate()` qui calcule le Recall@20 de chaque type et le score pondéré

---

## Partie 2 - Baseline de popularité

### Principe

Pour chaque session, on propose d'abord les articles déjà vus dans la session, puis on complète avec les articles **les plus populaires** globalement.

### Résultat

Score local : **0.4870**. C'est le point de référence à battre.

---

## Partie 3 - Matrices de co-visitation

### Idée

Si deux articles apparaissent souvent ensemble dans les mêmes sessions, quelqu'un qui consulte l'un s'intéressera probablement à l'autre. On compte ces co-occurrences et on garde, pour chaque article, ses **top-k voisins**.

### Les trois matrices

| Matrice | Utilisation | Pondération |
|---|---|---|
| **Clicks** | Prédire les clics | Pondérée par le temps (les événements récents comptent plus) |
| **Carts-Orders** | Prédire paniers et commandes | Pondérée par le type : clicks = 1, carts = 6, orders = 3 |
| **Buy2Buy** | Lier les achats entre eux | Paniers et commandes sur une fenêtre de 14 jours |

### Prédiction

1. On garde les articles de l'historique de la session (les plus récents et les plus fréquents d'abord)
2. On complète avec les voisins les plus fréquents dans les matrices de co-visitation
3. On complète si besoin avec les articles populaires

### Soumission Kaggle (données complètes)

| Score | Valeur |
|---|---|
| Public | **0.57552** |
| Privé | **0.57516** |

---

## Résultats

| Méthode | Données | Score |
|---|---|---|
| Baseline popularité | Local (10 %) | 0.4870 |
| Co-visitation | Kaggle public | **0.57552** |
| Co-visitation | Kaggle privé | **0.57516** |

La co-visitation améliore nettement le score par rapport à la simple popularité.

---

## Installation et utilisation

### Prérequis

- Un compte [Kaggle](https://www.kaggle.com)
- Accès aux données de la compétition [OTTO](https://www.kaggle.com/competitions/otto-recommender-system)
- Le dataset `otto-validation` (cdeotte) ajouté au notebook

### Exécution sur Kaggle

1. Importer `otto.ipynb` dans Kaggle (*File → Import Notebook*)
2. Ajouter les données de la compétition et le dataset `otto-validation` (*Add Input*)
3. Exécuter le notebook cellule par cellule : exploration, validation, baseline, co-visitation et fichier de soumission

### Exécution en local (optionnel)

```bash
git clone https://github.com/<votre-compte>/otto-recommandation.git
cd otto-recommandation
pip install pandas numpy pyarrow jupyter
jupyter notebook
```

Il faut alors télécharger les données Kaggle et adapter les chemins (`/kaggle/input/...`). Prévoir beaucoup de RAM.

---

## Conclusion

### Enseignements clés

- Une **validation locale** fiable est indispensable : elle permet de tester des idées sans attendre Kaggle.
- La **co-visitation** est simple mais très efficace : elle fait passer le score de 0.487 à 0.575.
- Pondérer par le **type d'événement** et par le **temps** rend les voisins plus pertinents.

### Limitations

- **RAM limitée** sur Kaggle : les matrices sont calculées par morceaux et la validation locale utilise un échantillon de 10 %
- Les règles de classement des candidats sont fixées à la main (poids, fenêtres de temps)
- Les données sont **anonymes** : pas de catégorie, de prix ni de description d'article

### Perspectives

- Ajouter une étape de re-ranking par apprentissage automatique (par exemple LightGBM Ranker)
- Ajouter d'autres signaux (similarité entre articles, tendances récentes, embeddings type Word2Vec)
- Utiliser un environnement avec plus de RAM ou un GPU (cuDF, Polars)

---

## Auteur

**Chaymae Semnoun**

Encadré par : M. Nfaoui

## Licence

Projet réalisé dans un cadre pédagogique : Master WISD, module Web Mining.

Faculté des Sciences Dhar El Mahraz (FSDM), Fès · A.U. 2026/2027

Données : compétition Kaggle OTTO, utilisées selon les règles de la compétition.
