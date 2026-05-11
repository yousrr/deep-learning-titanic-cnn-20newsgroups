# Projet Deep Learning : Titanic, CNN et sequences textuelles

Ce notebook presente un projet de deep learning avec `PyTorch`. Il couvre trois familles de donnees et de modeles :

- donnees tabulaires avec un MLP sur Titanic ;
- images avec un CNN sur le dataset Digits ;
- sequences textuelles avec RNN, LSTM, GRU et une experience Seq2Seq.

L'objectif est de comprendre quand utiliser chaque architecture, comment preparer les donnees et comment evaluer les performances obtenues.

## Notebook

Fichier principal :

```text
projet_deep_learning_Titanic ,CNN.ipynb
```

## Contenu du projet

### Partie 1 : MLP sur Titanic

Cette partie applique un reseau de neurones multicouche a des donnees tabulaires.

Les etapes principales sont :

- chargement du dataset Titanic ;
- separation de la cible `survived` ;
- traitement des variables numeriques et categorielles ;
- encodage et normalisation des donnees ;
- conversion des donnees en tenseurs PyTorch ;
- creation d'un MLP avec `nn.Module` ;
- comparaison de plusieurs initialisations ;
- entrainement, validation et evaluation finale ;
- sauvegarde puis rechargement du meilleur modele.

Le notebook montre aussi les limites d'un MLP sur un petit dataset tabulaire : le modele peut apprendre, mais il faut surveiller le surapprentissage et bien preparer les variables.

### Partie 2 : CNN sur images

Cette partie compare un MLP et plusieurs CNN sur le dataset `digits` de `scikit-learn`.

Les etapes principales sont :

- chargement des images de chiffres manuscrits 8x8 ;
- preparation des tenseurs image ;
- entrainement d'un MLP de reference ;
- entrainement de plusieurs variantes de CNN ;
- comparaison de l'effet du padding, du stride, du pooling et des filtres ;
- evaluation avec accuracy et matrice de confusion ;
- visualisation simple de cartes de caracteristiques.

Architectures testees :

- CNN avec padding ;
- CNN sans padding ;
- CNN avec stride plus grand ;
- CNN avec max pooling ou average pooling ;
- CNN avec convolution `1x1`.

### Partie 3 : RNN, LSTM, GRU et Seq2Seq

Cette partie s'interesse aux donnees sequentielles et au texte.

Les etapes principales sont :

- chargement d'un sous-ensemble de 20 Newsgroups ;
- nettoyage et tokenisation simple du texte ;
- construction d'un vocabulaire ;
- entrainement de modeles recurrentiels ;
- comparaison entre RNN, LSTM et GRU ;
- demonstration du gradient clipping ;
- construction d'une mini experience Seq2Seq ;
- comparaison entre decodage glouton et beam search.

Cette partie montre pourquoi les architectures recurrentes sont adaptees aux sequences : elles prennent en compte l'ordre des tokens, contrairement aux modeles qui traitent les entrees comme de simples vecteurs fixes.

## Structure des fichiers

```text
.
|-- README.md
|-- README_machine_learning_sklearn.md
|-- README_deep_learning_pytorch.md
|-- projet_deep_learning_Titanic ,CNN.ipynb
|-- rapport_deep_learning_Titanic ,CNN.tex
|-- data/
|-- figures_dl/
`-- models_dl/
```

## Dependances

Le notebook utilise principalement :

```text
numpy
pandas
matplotlib
scikit-learn
torch
```

Installation possible avec :

```powershell
python -m pip install numpy pandas matplotlib scikit-learn torch jupyter
```

## Execution

Depuis le dossier du projet, lancer :

```powershell
jupyter notebook
```

Puis ouvrir :

```text
projet_deep_learning_Titanic ,CNN.ipynb
```

Le notebook doit etre execute depuis ce dossier pour que les chemins relatifs vers `data/`, `figures_dl/` et `models_dl/` fonctionnent correctement.

## Sorties generees

Le notebook peut generer :

- des figures dans `figures_dl/` ;
- un modele PyTorch sauvegarde dans `models_dl/` ;
- des tableaux de comparaison de performances ;
- des matrices de confusion et visualisations de caracteristiques.

## Rapport

Le rapport LaTeX associe au notebook est disponible ici :

```text
rapport_deep_learning_Titanic ,CNN.tex
```
