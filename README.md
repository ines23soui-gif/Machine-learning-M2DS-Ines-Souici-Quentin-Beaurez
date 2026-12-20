# Une heure active dans le couloir du Goûter

Projet de machine learning, question B. Ines Souici et Quentin Beaurez.

À la fin de l’heure $t$, le notebook prévoit si **au moins trois éboulements** seront détectés à l’heure $t+1$. La cible vaut 1 lorsque ce seuil est atteint, et 0 sinon. Le découpage est chronologique. Les références de classe majoritaire et de probabilité par heure sont comparées au Bayes naïf gaussien, aux $k$ plus proches voisins et à l’arbre de décision.

## Reproduire l’analyse

Utiliser Python 3.14.2. Placer le classeur `Mourey et al_NHESS_2021_128.xlsx` à côté de `Question_B_Couloir_du_Gouter.ipynb` et lancer les commandes depuis la racine du dépôt.

**Windows (PowerShell)**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute Question_B_Couloir_du_Gouter.ipynb --output Question_B_execute.ipynb --ExecutePreprocessor.timeout=300
```

**Linux et macOS**

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m nbconvert --to notebook --execute Question_B_Couloir_du_Gouter.ipynb --output Question_B_execute.ipynb --ExecutePreprocessor.timeout=300
```

## Sources et licences

Les données horaires du Grand Couloir du Goûter sont fournies par **Mourey et al. (2022)**, sous licence **CC BY 4.0**. Le classeur fourni est une copie du jeu de données, avec le nom attendu par le notebook. [Données sur Zenodo](https://doi.org/10.5281/zenodo.6074472) · [Article](https://doi.org/10.5194/nhess-22-445-2022) · [Licence des données](https://creativecommons.org/licenses/by/4.0/).

Le code et la documentation du projet sont sous licence MIT. [Texte de la licence](LICENSE).
