
# IMDb — Top Movies Analysis (Portfolio)

Ce projet analyse le dataset IMDb (dump TSV via Kaggle) pour identifier les **films** les mieux notés, en évitant les biais dus aux épisodes TV ou aux très faibles nombres de votes.

## Points techniques
- `pandas`, `numpy`, `matplotlib`
- Nettoyage : gestion des `\N`, typage, filtrage `titleType == "movie"`, exclusion `isAdult == 1`
- Fusion sur `tconst` entre `title.basics.tsv` et `title.ratings.tsv`
- Seuil `numVotes >= 5000` (ajustable)
- Visualisations enregistrées dans `images/`

## Résultats
- **Top 10** des films les mieux notés (avec contrainte de votes).
- Distribution des notes et aperçu des **genres** les mieux notés (optionnel).

## Lancer sur Google Colab
1. Ouvrir `imdb_top_movies_clean.ipynb` dans Colab.
2. Exécuter la section **Setup** pour télécharger les données Kaggle (sans exposer la clé).
3. Exécuter tout le notebook.

## Structure
```
IMDb-Top-Ratings/
├── imdb_top_movies_clean.ipynb
├── images/                # crée lors de l'exécution
└── README.md
```

## Idée CV
> **Analyse des meilleurs films IMDb** — Python (pandas, matplotlib), Kaggle.  
> Nettoyage et fusion de ~11M de lignes, filtrage par votes, classement des meilleurs films, visualisations.
