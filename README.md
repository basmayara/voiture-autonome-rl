# 🚗 Voiture autonome (Q-learning)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/basmayara/voiture-autonome-rl/blob/develop/Jeu_Voiture_Autonome_Colab.ipynb)

Une voiture apprend toute seule à conduire sur un circuit grâce à l'apprentissage par renforcement, puis on joue contre elle.

![Démo](images/demo.svg)

## 🎮 Ce que fait le jeu

- La voiture s'entraîne seule : au début elle sort de la route, puis elle apprend à faire des tours complets.
- **Tu conduis** avec les boutons ⬅️ ⬆️ ➡️ et tu essaies de rester sur la route.
- **L'IA conduit** : la voiture entraînée fait 1200 pas sans jamais sortir de la route.
- À la fin, le jeu compare ton score avec celui de l'IA.

## 🛠️ Ce qu'il utilise

- **Python**
- **Q-learning** : 5 capteurs (243 états) et 3 actions (gauche, tout droit, droite)
- **NumPy** pour le circuit, **Pillow** pour le dessin
- **ipywidgets** pour les boutons du jeu
- **Google Colab** pour jouer dans le navigateur
