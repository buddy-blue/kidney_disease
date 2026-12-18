# Insuffisance rénale chronique — Analyse de 400 dossiers

**Projet UA3 — Analyse de données, Collège La Cité**  
IFM30518-0020-A2026, automne 2026  
[Dépôt GitHub de l’équipe](https://github.com/buddy-blue/kidney_disease)

## 1. Description du projet

Nous étudions 400 dossiers pour répondre à deux questions. Quels profils apparaissent quand on regroupe les dossiers sans connaître leur classe ? Dans quelle mesure un modèle peut-il ensuite retrouver la mention « malade » ou « sain » à partir des données disponibles ?

Nous comparons deux méthodes de regroupement et cinq modèles de classification, avec et sans analyse en composantes principales (ACP). La forêt aléatoire avec ACP retrouve **79 des 80 étiquettes du test**. Le [contrôle des résultats](#limites) explique pourquoi il faut interpréter ce score avec prudence.

## 2. Objectifs de l’analyse

- Repérer les valeurs manquantes, les doublons et les catégories écrites de plusieurs façons.
- Comparer les profils des deux classes à partir des mesures numériques et des antécédents.
- Déterminer quelle part des différences entre dossiers l’ACP conserve avec deux, trois et huit axes.
- Comparer K-Means et la classification ascendante hiérarchique (CAH) de Ward pour trois groupes.
- Mesurer l’effet de l’ACP sur les prédictions et examiner les erreurs de chaque modèle.

## 3. Source et description des données

Nous utilisons le fichier **`kidney_disease.csv`** fourni avec le projet. Ses 400 lignes et ses 24 variables explicatives correspondent au schéma du jeu [Chronic Kidney Disease de l’UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease). La fiche UCI sert de dictionnaire des variables. L’archive ne précise pas la plateforme de téléchargement du CSV utilisé par l’équipe.

| Fichier | Dimensions | Contenu |
| --- | --- | --- |
| `kidney_disease.csv` | 400 × 26 | Identifiant, 24 variables explicatives et cible `classification` |
| `kidney_disease_clean.csv` | 400 × 21 | 11 variables traitées comme numériques, 9 catégorielles et la cible |

Les données portent notamment sur l’âge (`age`), la pression artérielle (`bp`), la glycémie (`bgr`), l’hémoglobine (`hemo`), la créatinine sérique (`sc`), l’hypertension (`htn`) et le diabète (`dm`).

Le code `ckd` désigne la classe positive et `notckd` la classe négative. Le fichier nettoyé utilisé pour les résultats du rapport contient **248 dossiers « malade » et 152 « sain »**. Après suppression des tabulations dans les codes bruts, on retrouve 250 et 150 dossiers respectivement.

## 4. Technologies et bibliothèques

| Outil | Rôle dans le projet |
| --- | --- |
| Python, Jupyter Notebook et IPython Kernel | Exécuter les analyses et conserver les résultats dans les notebooks |
| pandas et NumPy | Lire les fichiers, préparer les variables et calculer les statistiques |
| SciPy | Étudier les associations avec les valeurs manquantes par les tests de Mann-Whitney et du khi-deux |
| Matplotlib et Seaborn | Tracer les distributions, les projections et les matrices de confusion |
| scikit-learn | Standardiser les données, calculer l’ACP, regrouper les dossiers et évaluer les modèles |
| Jira, Git et GitHub | Répartir les tâches, suivre les versions et fusionner les contributions |

## 5. Méthodologie CRISP-DM

| Phase | Application au projet |
| --- | --- |
| 1. Compréhension du besoin | Distinguer la recherche de profils sans étiquettes de la prédiction d’une classe connue. |
| 2. Compréhension des données | Explorer les types, les distributions et les valeurs absentes. Seules 158 lignes sur 400 étaient complètes au départ. |
| 3. Préparation des données | Retirer l’identifiant et les quatre variables les plus incomplètes (`rbc`, `rc`, `wc`, `pot`). Remplacer les nombres manquants par la médiane et les catégories manquantes par le mode. |
| 4. Modélisation | Standardiser les mesures. Comparer K-Means et la CAH sur 11 mesures ou 8 axes. Tester cinq classifieurs sur 11 mesures ou 3 axes, avec les mêmes variables catégorielles encodées. |
| 5. Évaluation | Comparer les groupes avec trois indices. Pour la prédiction, effectuer une validation croisée stratifiée à cinq plis sur 320 dossiers, puis évaluer les modèles sur 80 dossiers réservés. |
| 6. Partage des résultats | Documenter les analyses dans les notebooks, le rapport et le PowerPoint. Partager le code sur GitHub. Le projet reste une étude pédagogique sans déploiement clinique. |

## 6. Organisation des dossiers et fichiers

Dans l’archive `kidney_disease-main.zip`, ouvrir le sous-dossier qui contient les quatre notebooks. Les chemins de lecture des CSV sont relatifs à ce dossier. Voici son organisation après ajout des fichiers de documentation.

```text
kidney_disease-main/
├── README.md
├── requirements.txt
├── .gitignore
├── kidney_disease.csv
├── kidney_disease_clean.csv
├── 01_exploration_donnees.ipynb
├── 02_nettoyage.ipynb
├── 03_acp.ipynb
└── 04_modele_prediction.ipynb
```

- **`README.md`** présente le projet, les étapes et les résultats.
- **[`requirements.txt`](requirements.txt)** indique les bibliothèques à installer.
- **[`.gitignore`](.gitignore)** exclut les environnements virtuels, les caches, les secrets, les archives et les nouveaux CSV. Git continue de suivre les fichiers déjà enregistrés dans le dépôt.

Pour une copie organisée en dossiers `Data/` et `Notebooks/`, placer les deux CSV dans le dossier de travail des notebooks ou adapter les chemins de lecture et d’écriture dans les quatre fichiers.

## 7. Installation et exécution

### Préparer les fichiers

Utiliser l’archive du projet ou cloner le dépôt avec Git.

```bash
git clone https://github.com/buddy-blue/kidney_disease.git
cd kidney_disease
```

Ouvrir un terminal dans le dossier qui contient les notebooks et `requirements.txt`. Si les CSV sont absents de la copie Git, récupérer `kidney_disease.csv` dans l’archive fournie par l’équipe. Le notebook 02 crée le fichier nettoyé. Pour reproduire directement les étapes 03 et 04, utiliser la copie de `kidney_disease_clean.csv` fournie avec le rapport.

### Créer un environnement Python

Utiliser Python 3.12 ou une version plus récente compatible avec les dépendances. Créer un environnement local neuf. Le dossier `.venv` inclus dans certaines archives dépend de la machine d’origine.

**Windows, avec PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

**macOS ou Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m notebook
```

### Exécuter les notebooks

Dans Jupyter, ouvrir chaque fichier dans l’ordre et exécuter toutes ses cellules. **Sauvegarder une copie du CSV nettoyé avant de relancer le notebook 02**, car il réécrit ce fichier.

| Ordre | Notebook | Résultat attendu |
| --- | --- | --- |
| 01 | [Exploration](01_exploration_donnees.ipynb) | Types, doublons, valeurs manquantes et graphiques de distribution |
| 02 | [Nettoyage](02_nettoyage.ipynb) | Création de `kidney_disease_clean.csv`, avec 400 lignes et 21 colonnes |
| 03 | [ACP et regroupement](03_acp.ipynb) | Variance cumulée, projections des dossiers et comparaison des quatre regroupements |
| 04 | [Prédiction](04_modele_prediction.ipynb) | Dix configurations, scores de validation et de test, matrices de confusion et importance des variables |

Le projet utilise la graine aléatoire `42` pour le découpage, les plis et les modèles qui acceptent ce paramètre. K-Means utilise `n_init=10`. Les versions des bibliothèques peuvent faire varier les dernières décimales.

<details>
<summary>Si Jupyter utilise encore pandas 2.2</summary>

Vérifier la version avec `import pandas as pd`, puis `print(pd.__version__)`. Sélectionner en priorité le noyau de l’environnement créé ci-dessus. Pour conserver pandas 2.2, deux adaptations ont été vérifiées sur une copie du projet.

Dans le notebook 01, utiliser `data.select_dtypes(include=["object", "category"])` pour sélectionner les colonnes de texte. Le sélecteur `"str"` provoque une erreur avec pandas 2.2.

Dans le notebook 02, remplacer la ligne de nettoyage de `dm` par la ligne suivante pour conserver les valeurs manquantes jusqu’à l’imputation.

```python
data["dm"] = data["dm"].str.strip().str.replace("\t", "", regex=False)
```

</details>

## 8. Principaux résultats

### Profils et composantes principales

La médiane de l’hémoglobine atteint **11,3** dans le groupe « malade » et **15,0** dans le groupe « sain ». Pour la créatinine, la tendance s’inverse avec **2,2** contre **0,9**. Ces écarts décrivent les groupes dans le fichier étudié.

| Représentation | Variance cumulée | Utilisation |
| --- | ---: | --- |
| 2 axes | 50,60 % | Visualiser les dossiers sur un plan |
| 3 axes | 60,87 % | Résumer les mesures pour la classification |
| 8 axes | 93,39 % | Comparer les méthodes de regroupement |

Ces pourcentages proviennent de l’ACP exploratoire sur les 400 dossiers. Le troisième axe ajoute 10,27 points de variance. La créatinine et l’âge y vont dans le même sens, à l’opposé du sodium. Pour la prédiction, chaque entraînement recalcule les trois axes sur ses propres données.

### Regroupement en trois profils

| Méthode | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
| --- | ---: | ---: | ---: |
| K-Means sans ACP | 0,264 | 1,696 | 101,8 |
| K-Means avec ACP | **0,281** | 1,628 | **112,4** |
| CAH de Ward sans ACP | 0,240 | 1,670 | 96,0 |
| CAH de Ward avec ACP | 0,259 | **0,979** | 104,2 |

Les flèches indiquent le sens du meilleur score. K-Means avec ACP forme des groupes de **144, 200 et 56 dossiers**. Il arrive en tête sur deux critères, mais sa silhouette de 0,281 indique que les groupes se recouvrent encore. La CAH avec ACP obtient le meilleur indice de Davies-Bouldin et isole un dossier dans un groupe à part. Les trois groupes ne représentent pas trois stades de maladie.

### Prédiction sur les 80 dossiers du test

| Modèle | Exactitude sans ACP | Exactitude avec ACP | AUC ROC sans ACP | AUC ROC avec ACP |
| --- | ---: | ---: | ---: | ---: |
| Régression logistique | 98,75 % | 98,75 % | 0,9787 | 0,9820 |
| SVM à noyau radial | 98,75 % | 98,75 % | 0,9707 | 0,9780 |
| KNN, 5 voisins | 96,25 % | 98,75 % | 0,9800 | 0,9827 |
| Forêt aléatoire, 200 arbres | 97,50 % | 98,75 % | 0,9757 | **0,9910** |
| Gradient Boosting | 97,50 % | 97,50 % | 0,9633 | 0,9907 |

La **forêt aléatoire avec ACP** obtient la meilleure AUC sur le test. Elle retrouve les 50 étiquettes positives et 29 des 30 étiquettes négatives. Son rappel atteint 100 % et sa précision 98,04 %. Cinq autres configurations obtiennent la même exactitude de 98,75 %.

En validation croisée, la **régression logistique sans ACP** obtient la meilleure AUC moyenne (0,9961). Le classement dépend donc de l’échantillon d’évaluation. Dans la forêt sans ACP, l’hémoglobine, la créatinine, l’hématocrite et la densité urinaire représentent ensemble 63,35 % de l’importance des variables.

<a id="limites"></a>

### Limites et vérifications à refaire

1. **Étiquettes.** Le notebook 02 classe deux valeurs `ckd\t` comme « sain ». L’unique désaccord de la forêt avec ACP sur le test concerne précisément l’un de ces dossiers. Il faut retirer les tabulations avant le recodage et refaire l’évaluation complète avant d’annoncer un score corrigé.
2. **Valeurs manquantes.** Le nettoyage calcule les médianes et les modes avant le découpage. Pour éviter que le test influence leur calcul, il faut intégrer l’imputation à chaque entraînement de la validation croisée.
3. **Cercle des corrélations.** Dans le notebook 03, utiliser `noms_variables = X_num.columns` pour associer chaque flèche à la bonne mesure. Le cercle de la page 8 du rapport tient compte de cette correction.

## 9. Membres de l’équipe et contributions

| Membre | Tâches suivies dans Jira | Contribution |
| --- | --- | --- |
| Abdul | CKV-49 | Standardisation des données numériques |
| Marlyse | CKV-50 | Construction du cercle des corrélations |
| Arsène | CKV-54 et CKV-55 | Étude de la sphère des corrélations et de la variance cumulée |
| Linus | CKV-15 et CKV-56 | Modèle de référence et projection des dossiers sur les axes |

Nous avons suivi les tâches dans Jira et partagé nos versions du code sur les branches GitHub. Du 16 novembre au 16 décembre 2026, l’équipe a intégré **15 demandes de fusion**. GitHub recense 79 commits hors fusions sur l’ensemble des branches, dont 77 sur la branche principale.
