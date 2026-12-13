# Prédiction du churn télécom et plan de rétention rentable

Projet du module Analyse de données : prédire quels clients vont quitter
l'opérateur, comprendre pourquoi, et chiffrer le gain d'un plan de rétention.

Dataset : « Telco Customer Churn » (IBM, Kaggle), 7 043 clients, 21 colonnes.

## Avancement
- [x] Partie 1 : nettoyage, EDA, préparation des données (`notebooks/01_eda.ipynb`)
- [x] Partie 2 : modèles, validation croisée, SHAP (`notebooks/02_modeles.ipynb`)
- [ ] Partie 3 : segments, gain business, dashboard Power BI

## Structure
- `data/` : données brutes, nettoyées et jeux train/test
- `notebooks/` : analyses
- `reports/` : graphiques
- `models/` : modèle entraîné

## Partie 3 : Segments, gain business, dashboard

### Sensibilité au taux de réussite
Le gain maximal est d'environ 50 000, 82 000 et 115 000 pour un taux de réussite
de 20 %, 30 % et 40 %. Le seuil optimal reste dans une zone étroite (0,10 à 0,17),
bien en dessous du seuil par défaut de 0,5 : utiliser 0,5 ferait perdre environ 12 % du gain.
Avec un coût de contact faible (15), cibler rapporte peu de plus que contacter tous les
clients ; l'avantage du modèle apparaît lorsque le coût par contact augmente.

![Sensibilité](reports/17_sensibilite.png)