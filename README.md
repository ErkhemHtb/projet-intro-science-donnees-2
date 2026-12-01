# Être ou ne pas être ? — prédiction de survie à l'hôpital

Projet d'intro à la science des données, fait avec Gabriel Maille et Paul-Louis Lavoine.

Classification binaire : prédire si un patient survit pendant son séjour à l'hôpital, à partir de données médicales synthétiques de type MIMIC (80 000 patients, 342 variables).

Dans `Projet.ipynb` :

- exploration et préparation des données (standardisation, PCA)
- gestion du déséquilibre des classes avec SMOTE
- comparaison de plusieurs modèles : régression logistique, KNN, SVM, random forest, gradient boosting
- réglage des hyperparamètres (`RandomizedSearchCV`) et évaluation avec l'AUC ROC

Le notebook est aussi exporté en `Projet.html` et `Projet format PDF.pdf`.
