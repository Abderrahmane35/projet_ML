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
jupyter notebook 01_exploration.ipynb
```

**Pour lire l'analyse sans le code, ouvrir `01_exploration.html`**

## Démarche et avancement

- [x] **1: Exploration** : qualité des données, variable cible, profil des clients, études des codes non documentés, historique de paiement, montants
- [ ] **2. Préparer** : nettoyage, traitement des codes non documentés, nouvelles variables

## Étape 1 : ce que l'on a exploré jusqu'ici

- Données complètes (aucune valeur manquante), 35 lignes identiques hors `ID`, cible déséquilibrée (22 % de défauts).
- Codes non documentés : `EDUCATION` 0, 5, 6 et `MARRIAGE` 0 concernent environ 1 % des clients et ne se comportent pas tout à fait comme la catégorie « autre ». Ils seront regroupés ou supprimés, par choix pratique.
- Statuts de paiement `PAY_x` : en comparant paiements et relevés, −2, −1 et 0 semblent correspondre à « pas de solde à rembourser », « payé en totalité » et « paiement minimum ». On remarque que le statut 1 semble codé différemment en septembre.
- Premiers éléments pour la suite : les retards de paiement sont le signal le plus important, un peu plus fort pour le dernier mois. Mais près de la moitié des défauts concernent des clients sans retard en septembre.
- **Montants** : très asymétriques et peu corrélés au défaut. La construction de ratios (utilisation du plafond, taux de remboursement) semblent plus pertinents.
