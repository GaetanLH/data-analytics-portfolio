# NYC Real Estate Market Analysis

Résumé
Analyse du marché immobilier de New York (NYC) afin d'étudier l'évolution des prix, l'impact de la localisation et d'identifier des tendances de marché.

Contexte business
- Fournir des insights pour des investisseurs immobiliers, agents ou acheteurs.
- Identifier les quartiers à forte croissance, l'évolution des prix par type de bien et les facteurs associés aux variations de prix.

Dataset
- Source : ensembles de données publiques (ex. NYC Open Data, Zillow, ou CSVs publics) — fichier CSV attendu dans `data/raw/`.
- Contenu typique : adresse, quartier (borough), type de propriété, surface, prix de vente, date de la transaction, nombre de pièces.
- Remarques : nécessite jointures possibles, nettoyage des valeurs aberrantes, standardisation des formats d'adresse.

Objectifs
- Nettoyage et enrichissement des données géographiques.
- Analyse spatiale et temporelle des prix.
- Modélisation simple (régression) pour expliquer les facteurs de prix.
- Visualisations cartographiques/plots et rapport synthétique.

Résultats clés (attendus)
- Cartes et graphiques montrant la distribution des prix par borough/quartier.
- Modèle de régression simple et interprétation des coefficients.
- Recommandations pour investisseurs et rapport PDF : `reports/rapport_nyc_real_estate.pdf`

Structure du projet
- data/raw/: données brutes (CSV)
- data/cleaned/: données nettoyées prêtes à l'analyse
- notebooks/analysis.ipynb: Notebook principal d'analyse
- reports/: rapport PDF final
- images/: visuels (charts)