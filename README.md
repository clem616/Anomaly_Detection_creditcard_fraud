# Détection de fraude de carte bancaire avec XGBoost

## Description du Projet
Ce projet a pour objectif la détection de transactions frauduleuses par carte bancaire. Le jeu de données utilisé contient des transactions effectuées par des titulaires de cartes européennes en septembre 2013. Le dataset est fortement déséquilibré, avec seulement 492 fraudes sur 284 807 transactions, soit 0.172% des données.

Afin de traiter cet enjeu de déséquilibre de classe, une approche de **détection d'anomalies** est mise en œuvre en utilisant le modèle de machine learning **XGBoost**. Les caractéristiques des transactions, à l'exception du 'Time' et de l''Amount', ont été transformées par une analyse en composantes principales (PCA).

## Source des Données
Le jeu de données utilisé est le [Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) disponible sur Kaggle.

**Remerciements :**
Le jeu de données a été collecté et analysé dans le cadre d'une collaboration de recherche entre **Worldline** et le **Machine Learning Group (http://mlg.ulb.ac.be)** de l'Université Libre de Bruxelles (ULB) sur l'exploration de grandes quantités de données et la détection de fraude.

**Citation :**
Si vous utilisez ce jeu de données dans vos propres travaux de recherche, veuillez citer l'une des publications suivantes :

* Andrea Dal Pozzolo, Olivier Caelen, Reid A. Johnson and Gianluca Bontempi. Calibrating Probability with Undersampling for Unbalanced Classification. In Symposium on Computational Intelligence and Data Mining (CIDM), IEEE, 2015
* Dal Pozzolo, Andrea; Caelen, Olivier; Le Borgne, Yann-Ael; Waterschoot, Serge; Bontempi, Gianluca. Learned lessons in credit card fraud detection from a practitioner perspective, Expert systems with applications,41,10,4915-4928,2014, Pergamon
* Dal Pozzolo, Andrea; Boracchi, Giacomo; Caelen, Olivier; Alippi, Cesare; Bontempi, Gianluca. Credit card fraud detection: a realistic modeling and a novel learning strategy, IEEE transactions on neural networks and learning systems,29,8,3784-3797,2018,IEEE

## Installation
Pour utiliser ce notebook, vous devez installer les dépendances suivantes. Il est recommandé de créer un environnement virtuel.

`pip install -r requirements.txt`

## Utilisation
1.  **Cloner le dépôt GitHub**
    `git clone <URL_DU_DEPOT>`
2.  **Lancer le notebook**
    Ouvrez le fichier `Final_GPUed_notebook_anomaly_detection(1).ipynb` dans un environnement compatible (Jupyter Notebook, Google Colab, etc.).
3.  **Exécuter les cellules**
    Exécutez les cellules séquentiellement pour voir les étapes d'analyse des données, de formation du modèle et d'évaluation des performances.

## Résultats
Le modèle XGBoost s'est avéré particulièrement efficace pour ce cas de détection d'anomalies. Les résultats clés sont les suivants :

* **Courbe de précision-rappel (PR Curve) :** Le modèle maintient une précision élevée même pour des valeurs de rappel élevées.
* **AUPRC (Area Under the Precision-Recall Curve) :** La valeur AUPRC est de **0.897**. Cela indique que le modèle a une forte capacité à identifier correctement les fraudes.
* **Seuil Optimal :** Au seuil optimal, le modèle atteint une précision de **90 %** (prédictions de fraudes correctes) et un rappel de **90 %** (fraudes réelles détectées), ce qui démontre un excellent équilibre entre l'identification des fraudes et l'évitement des fausses alertes.
