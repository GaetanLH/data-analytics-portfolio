# Online Retail Customer Analytics

Résumé
Ce projet analyse les comportements d'achat d clients sur un site e-commerce (jeu de données Online Retail) afin d'identifier des segments clients, analyser la fréquence/valeur d'achat et proposer des recommandations marketing.

Contexte business
- Comprendre le comportement des clients pour améliorer la rétention et augmenter la valeur à vie (Customer Lifetime Value).
- Identifier des segments clients (churn, VIP, nouveaux, réguliers) pour ciblage marketing.

Dataset
- Source : dataset "Online Retail" (ex. UCI / sources publiques) — fichier CSV attendu dans `data/raw/`.
- Contenu typique : InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country.
- Remarques : données transactionnelles, nécessite nettoyage des valeurs manquantes, doublons, traitement des dates et des quantités négatives (retours).

Objectifs
- Nettoyage et préparation des données.
- Analyse exploratoire (EDA) descriptive des ventes et clients.
- Calcul RFM (Recency, Frequency, Monetary) et segmentation.
- Détection des outliers et recommandations pour les actions marketing.
- Visualisations principales et rapport synthétique.

Résultats clés (attendus)
- Tableaux et visualisations récapitulant les top produits, ventes par pays, évolution temporelle.
- Segments RFM avec recommandations marketing par segment.
- Rapport PDF : `reports/rapport_online_retail.pdf`

Structure du projet
- data/raw/: données brutes (CSV)
- data/cleaned/: données nettoyées prêtes à l'analyse
- notebooks/analysis.ipynb: Notebook principal d'analyse
- reports/: rapport PDF final
- images/: visuels (charts)