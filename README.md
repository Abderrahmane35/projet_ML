# Prédire le défaut de paiement de clients de cartes de crédit

Projet tutoré de Machine Learning, Université de Rennes, 2026-2027
Abderrahmane Mamoun

## Le sujet

Une banque taïwanaise veut repérer, parmi les titulaires de ses cartes de crédit, ceux qui ne paieront pas leur prochaine échéance.
C'est un problème de **classification binaire** : la cible vaut 1 si le client fait défaut en octobre 2005, 0 sinon.

**Données :** [Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) (UCI, Yeh & Lien, 2009), version CSV.
30 000 clients, 23 variables explicatives, 6 mois d'historique (avril à septembre 2005), environ 22 % de défauts.

## Lancer le projet

```bash
git clone https://github.com/Abderrahmane35/projet_ML
cd projet_ML
pip install -r requirements.txt
```

Les notebooks s'exécutent dans l'ordre. `02_preparation` enregistre les jeux d'entraînement et de test dans `data/`, que `03_modeles` réutilise.

**Pour lire l'analyse sans le code**, télécharger les fichiers `.html` et les ouvrir dans un navigateur (GitHub n'affiche pas les pages HTML).

## Organisation du dépôt

```
data/
  UCI_Credit_Card.csv   données d'origine
  train.csv             entraînement (80 %), créé par 02_preparation
  test.csv              test (20 %), créé par 02_preparation
01_exploration.ipynb / .html
02_preparation.ipynb
requirements.txt
```

## Démarche et avancement

| Notebook | Contenu |
|---|---|
| `01_exploration` | qualité des données, cible, profil des clients, codes non documentés, statuts de paiement, montants |
| `02_preparation` | suppression des codes non documentés, one-hot, 7 nouvelles variables, découpage entraînement / test stratifié |
| `03_modeles` | *en cours* : régression logistique, forêt aléatoire et XGBoost, évalués en validation croisée (ROC-AUC) |

## Principaux résultats

- **Préparation** : 399 clients aux codes non documentés supprimés (1,3 %), sans effet sur le taux de défaut.
- **7 nouvelles variables** résument l'historique de paiement et les montants (nombre de mois en retard, pire retard, utilisation moyenne du plafond…).
