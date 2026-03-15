# data-analytics-portfolio

Bienvenue dans mon portfolio de Data Analyst. Ce dépôt regroupe plusieurs projets d'analyse de données réalisés en Python, avec des notebooks, des jeux de données, des rapports et des visuels.

Structure du dépôt
- projects/
  - online-retail-analysis/: Projet d'analyse du e-commerce (Online Retail).
  - nyc-real-estate-analysis/: Analyse du marché immobilier de New York.
- assets/: Images et diagrammes pour la page portfolio.
- requirements.txt: Dépendances Python recommandées.
- .gitignore: Fichiers et dossiers ignorés par Git.

Installation (rapide)
1. Créez un environnement virtuel Python :
   python -m venv .venv
2. Activez-le :
   - macOS / Linux : `source .venv/bin/activate`
   - Windows (PowerShell) : `.venv\Scripts\Activate.ps1`
3. Installez les dépendances :
   pip install -r requirements.txt

Comment utiliser
- Ouvrez les notebooks dans `projects/<project>/notebooks/analysis.ipynb`
  (ex : `jupyter notebook` ou `jupyter lab`).
- Les données brutes vont dans `projects/<project>/data/raw/`.
- Les données nettoyées vont dans `projects/<project>/data/cleaned/`. (Il est possible qu'aucun fichier ne soit présent si une méthode de flags a été utilisée dans le projet pour conserver les données brutes)
- Les rapports PDF se trouvent dans `projects/<project>/reports/`.

Contribuer
- Les contributions (nouveaux projets, améliorations, corrections) sont bienvenues.
- Ouvrez une issue pour proposer un nouveau projet ou amélioration.

Contact
- GitHub: @GaetanLH
