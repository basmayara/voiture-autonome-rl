# 🚗 Voiture autonome : apprendre à conduire avec le Q-learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/basmayara/voiture-autonome-rl/blob/main/Voiture_Autonome_QLearning.ipynb)
[![Démo en ligne](https://img.shields.io/badge/D%C3%A9mo-en%20ligne-ff4d3d)](https://basmayara.github.io/voiture-autonome-rl/)
![Python](https://img.shields.io/badge/Python-3.10+-2a6f97)

Une petite voiture avec **5 capteurs** apprend seule à rouler sur un circuit sans sortir de la route, grâce au **Q-learning** (apprentissage par renforcement).
Aucune règle de conduite n'est écrite à la main : la voiture se trompe, apprend de ses erreurs, puis boucle les tours. Elle conduit ensuite sur **deux circuits qu'elle n'a jamais vus**.

![Avant / après l'entraînement](images/avant_apres.gif)

## 📊 Résultats

| | Conduite au hasard | Voiture Q-learning |
|---|---|---|
| Pas avant la sortie de route (moyenne sur 50 essais) | **28** | **1200** (limite, aucune sortie) |
| Circuit A (entraînement) | sortie de route | **3,9 tours** sans sortie |
| Circuit B (jamais vu) | – | **4,0 tours** sans sortie |
| Circuit C (jamais vu) | – | **3,9 tours** sans sortie |

![Courbes d'apprentissage](images/courbes_apprentissage.png)

## 🧭 L'apprentissage en images

À l'épisode 5, la voiture sort de la route dans le premier virage serré. Dès l'épisode 30, sa conduite sans exploration tient les 1200 pas.

![Évolution des trajectoires](images/evolution_trajectoires.png)

## 👀 Ce que la voiture voit

5 capteurs mesurent la distance au bord de la route. Chacun est classé **proche / moyen / loin** : 3⁵ = **243 états**. La voiture choisit entre **3 actions** : gauche, tout droit, droite.

![Capteurs](images/capteurs.png)

## 🧪 Test sur des circuits jamais vus

La voiture n'apprend pas le circuit A par cœur. Elle apprend quoi faire selon ce que voient ses capteurs (« bord proche à droite → tourner à gauche »), et cette règle marche sur n'importe quelle route.

| Circuit B | Circuit C |
|---|---|
| ![](images/circuit_B_jamais_vu.gif) | ![](images/circuit_C_jamais_vu.gif) |

![Généralisation](images/generalisation.png)

## 🎮 Démo interactive

La démo web fait tourner le Q-learning **en direct dans le navigateur** :
- entraîner la voiture et voir la courbe monter ;
- regarder le meilleur modèle conduire ;
- changer de circuit sans réentraîner ;
- **conduire soi-même** au clavier (← →) et se mesurer à l'IA.

👉 **[Ouvrir la démo](https://basmayara.github.io/voiture-autonome-rl/)**

| Avant l'entraînement | IA entraînée | Circuit jamais vu |
|---|---|---|
| ![](images/demo_web_avant.png) | ![](images/demo_web_ia.png) | ![](images/demo_web_circuit_C.png) |

## ⚙️ Le problème (MDP)

| Élément | Détail |
|---|---|
| **État** | 5 capteurs × 3 niveaux (proche < 18 px, moyen < 42 px, loin) = 243 états |
| **Actions** | gauche (−9°), tout droit, droite (+9°), à vitesse constante |
| **Récompense** | + l'avancement sur le circuit à chaque pas · **−100** en cas de sortie de route |
| **Fin** | sortie de route, ou 1200 pas |

**Règle du Q-learning :**

```
Q(s,a) ← Q(s,a) + α · [ r + γ · max Q(s',a') − Q(s,a) ]
```

**Hyperparamètres :** α = 0,1 · γ = 0,95 · ε de 1 à 0,01 (× 0,99 par épisode) · 700 épisodes.

**Garder le meilleur modèle.** Le Q-learning tabulaire n'est pas toujours stable : on voit des creux dans les courbes (vers les épisodes 450 et 640). Comme en deep learning, la voiture est testée tous les 25 épisodes sur le circuit A, et on garde le meilleur modèle. Les circuits B et C ne servent qu'au test final.

## 📁 Structure

```
voiture-autonome-rl/
├── src/
│   ├── circuit.py         # circuit, voiture, capteurs (l'environnement)
│   ├── agent.py           # agent Q-learning + entraînement
│   ├── visualisation.py   # dessins, GIF, graphiques
│   └── main.py            # entraîne et génère toutes les images
├── docs/index.html        # démo web interactive (GitHub Pages)
├── images/                # captures et GIF
├── Voiture_Autonome_QLearning.ipynb
└── requirements.txt
```

## ▶️ Lancer le projet

```bash
git clone https://github.com/basmayara/voiture-autonome-rl.git
cd voiture-autonome-rl
pip install -r requirements.txt
python src/main.py
```

Ou en un clic dans **Google Colab** avec le badge en haut de la page.

## 🚀 Pistes d'amélioration

- Capteurs continus et **Deep Q-Network (DQN)** à la place du tableau Q
- Vitesse variable (accélérer, freiner)
- Plusieurs voitures en course

---
Projet réalisé par **Basma Bouhraoua** · Génie Informatique, option IA · EHEIM
