# Une heure active dans le couloir du Goûter

Projet de machine learning, question B. Ines Souici et Quentin Beaurez.

À la fin de l’heure $t$, le notebook prévoit si **au moins trois éboulements** seront détectés à l’heure $t+1$. La cible vaut 1 lorsque ce seuil est atteint, et 0 sinon. Le découpage est chronologique. Les références de classe majoritaire et de probabilité par heure sont comparées au Bayes naïf gaussien (TP 1), aux $k$ plus proches voisins (TP 2) et à l’arbre de décision (TP 3).

## Reproduire l’analyse

Utiliser Python 3.14.2. Placer le classeur `Mourey et al_NHESS_2021_128.xlsx` à côté de `Question_B_Couloir_du_Gouter_corrige.ipynb` et lancer les commandes depuis la racine du dépôt.

**Windows (PowerShell)**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute Question_B_Couloir_du_Gouter_corrige.ipynb --output Question_B_execute.ipynb --ExecutePreprocessor.timeout=300
```

**Linux et macOS**

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m nbconvert --to notebook --execute Question_B_Couloir_du_Gouter_corrige.ipynb --output Question_B_execute.ipynb --ExecutePreprocessor.timeout=300
```

Le notebook contient le code de lecture du classeur, de mise en forme et d’analyse. Les sorties enregistrées donnent une précision moyenne de **0,366 en validation** et de **0,411 au test** pour le modèle retenu à **51 voisins**. L’environnement fourni dans `requirements.txt` a été testé sous Linux avec Python 3.14.2. Il obtient **0,377 en validation** et **0,406 au test** pour le même modèle. Les égalités de distance entre voisins peuvent expliquer ces petits écarts entre exécutions. Pour retrouver les versions de l’exécution initiale, lancer `%pip show numpy scipy pandas openpyxl matplotlib scikit-learn ipython ipykernel` dans le noyau qui l’a produite.

## Sources et licences

Les données horaires du Grand Couloir du Goûter sont fournies par **Mourey et al. (2022)**, sous licence **CC BY 4.0**. Le classeur fourni est une copie du jeu de données, avec le nom attendu par le notebook. [Données sur Zenodo](https://doi.org/10.5281/zenodo.6074472) · [Article](https://doi.org/10.5194/nhess-22-445-2022) · [Licence des données](https://creativecommons.org/licenses/by/4.0/).

Le code et la documentation du projet sont sous licence MIT. [Texte de la licence](LICENSE).
