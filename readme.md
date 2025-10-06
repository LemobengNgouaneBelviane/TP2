# Travaux Pratiques 2 : Amélioration des Réseaux de Neurones Profonds

Ce projet explore plusieurs techniques avancées pour améliorer les performances et la vitesse de convergence des réseaux de neurones profonds. En utilisant le jeu de données MNIST, ce notebook met en pratique les concepts suivants :

- Analyse de la performance (biais/variance).
- Application de la régularisation L2 pour combattre le surapprentissage.
- Comparaison de l'efficacité de différents optimiseurs (Adam, RMSprop, SGD).
- Utilisation de la normalisation par lots (Batch Normalization) pour accélérer et stabiliser l'entraînement.

---

## 📋 Expériences Menées

Le notebook est structuré en plusieurs étapes, chacune correspondant à un exercice du TP.

### 1. Analyse Biais/Variance et Régularisation L2 (Exercices 1 & 2)

- Un premier modèle de base (fully-connected) est défini et entraîné sur le jeu de données MNIST.
- Un second modèle, identique au premier mais avec une **régularisation L2** ajoutée sur la couche dense principale, est également entraîné.
- Le script génère ensuite un graphique comparatif des **courbes d'apprentissage** (précision et perte de validation) pour visualiser l'effet de la régularisation.

### 2. Comparaison des Optimiseurs (Exercice 3)

- Le modèle de base est entraîné à plusieurs reprises en utilisant trois optimiseurs différents :
  - **Adam** (avec ses paramètres par défaut)
  - **RMSprop**
  - **SGD avec momentum**
- Les courbes de précision de validation sont tracées sur un même graphique pour comparer visuellement leur **vitesse de convergence**.
- Le suivi des expériences est prévu pour être réalisé avec **MLflow**.

### 3. Effet de la Normalisation par Lots (Batch Normalization - Exercice 4)

- Une couche de **Batch Normalization** est ajoutée au modèle de base, entre la première couche dense et la couche de Dropout.
- Ce nouveau modèle est entraîné, et ses courbes d'apprentissage sont comparées à celles du modèle de base pour démontrer l'impact de la normalisation par lots sur la stabilité et la rapidité de l'entraînement.

---

## ⚙️ Prérequis

Pour exécuter ce projet, vous aurez besoin des bibliothèques Python suivantes :

- `tensorflow`
- `matplotlib`
- `numpy`
- `mlflow`

---

## 🚀 Installation et Utilisation

1.  **Clonez le dépôt :**

    ```bash
    git clone https://github.com/votre-utilisateur/votre-repo.git
    cd votre-repo
    ```

2.  **Installez les dépendances :**
    Il est recommandé d'utiliser un environnement virtuel.

    ```bash
    pip install -r requirements.txt
    ```

    Si vous n'avez pas de fichier `requirements.txt`, créez-en un avec le contenu suivant ou installez les paquets manuellement :

    ```
    tensorflow
    matplotlib
    numpy
    mlflow
    ```

3.  **Exécutez le notebook :**
    Lancez Jupyter Notebook ou JupyterLab :

    ```bash
    jupyter notebook train_model_2.ipynb
    ```

    Exécutez ensuite les cellules dans l'ordre.

4.  **(Pour l'Exercice 3) Visualisez les expériences avec MLflow :**
    Après avoir exécuté la cellule correspondante, ouvrez un nouveau terminal dans le répertoire du projet et lancez l'interface utilisateur de MLflow :
    ```bash
    mlflow ui
    ```
    Ouvrez votre navigateur à l'adresse `http://127.0.0.1:5000` pour comparer les résultats des différents optimiseurs.

---

## 📊 Résultats

Le notebook génère automatiquement les graphiques suivants pour l'analyse comparative :

1.  **Comparaison Base vs. Régularisation L2 :** Affiche la précision et la perte de validation pour les deux modèles.
2.  **Comparaison des Optimiseurs :** Superpose les courbes de précision de validation pour Adam, RMSprop et SGD.
3.  **Comparaison Base vs. Batch Normalization :** Met en évidence l'accélération de la convergence grâce à la normalisation par lots.
