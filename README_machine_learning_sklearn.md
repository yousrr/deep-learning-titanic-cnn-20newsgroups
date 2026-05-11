# Projet Machine Learning : Titanic et 20 Newsgroups

Ce notebook traite deux cas classiques de machine learning avec `scikit-learn` :

- une classification tabulaire sur le dataset Titanic ;
- une classification de textes sur le corpus 20 Newsgroups.

Le but du projet est de montrer une demarche complete : exploration des donnees, pretraitement, construction de pipelines, comparaison de modeles, evaluation et interpretation des resultats.

## Notebook

Fichier principal :

```text
projet_Titanic & 20newgroups.ipynb
```

## Contenu du projet

### Partie 1 : Titanic

Cette partie utilise le dataset Titanic pour predire la survie des passagers.

Les etapes principales sont :

- chargement et exploration du dataset ;
- separation de la variable cible `survived` ;
- traitement des variables numeriques, ordinales et nominales ;
- gestion des valeurs manquantes ;
- creation de pipelines de pretraitement avec `ColumnTransformer` ;
- comparaison de modeles avec validation croisee ;
- evaluation finale avec accuracy, F1-score, rapport de classification et matrice de confusion ;
- interpretation des variables avec l'importance par permutation.

Modeles utilises :

- `LogisticRegression` avec standardisation ;
- `LogisticRegression` avec discretisation ;
- pipelines `scikit-learn` complets pour eviter les fuites de donnees.

### Partie 2 : 20 Newsgroups

Cette partie utilise le corpus 20 Newsgroups pour faire de la classification automatique de textes.

Les etapes principales sont :

- chargement du corpus d'entrainement et de test ;
- transformation des textes en representations numeriques ;
- comparaison de plusieurs strategies de vectorisation ;
- entrainement de modeles de classification ;
- evaluation avec accuracy, F1 macro et rapport de classification ;
- analyse des erreurs et comparaison des approches.

Representations textuelles utilisees :

- `CountVectorizer` ;
- `TfidfVectorizer` ;
- `HashingVectorizer`.

Modeles utilises :

- `MultinomialNB` ;
- `LogisticRegression` ;
- `LinearSVC`.

## Structure des fichiers

```text
.
|-- README.md
|-- README_machine_learning_sklearn.md
|-- README_deep_learning_pytorch.md
|-- projet_Titanic & 20newgroups.ipynb
|-- rapport_Titanic & 20newgroups.tex
|-- data/
|-- figures/
`-- .sklearn_data/
```

README associe au deuxieme notebook : `README_deep_learning_pytorch.md`.

## Dependances

Le notebook utilise principalement :

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
```

Installation possible avec :

```powershell
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## Execution

Depuis le dossier du projet, lancer :

```powershell
jupyter notebook
```

Puis ouvrir :

```text
projet_Titanic & 20newgroups.ipynb
```

Il est important d'executer le notebook depuis ce dossier pour garder les chemins relatifs corrects vers `data/`, `figures/` et `.sklearn_data/`.

## Resultats principaux

Sur Titanic, le projet montre que la qualite du pretraitement est essentielle : les variables numeriques, ordinales et nominales doivent etre traitees differemment avant l'entrainement.

Sur 20 Newsgroups, les resultats montrent l'importance de la representation des textes. Les approches basees sur TF-IDF ou Hashing avec un modele lineaire donnent de bons resultats pour la classification de documents.

## Rapport

Le rapport LaTeX associe au notebook est disponible ici :

```text
rapport_Titanic & 20newgroups.tex
```
