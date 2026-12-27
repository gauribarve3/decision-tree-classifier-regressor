<div align="center">

# 🌳 Decision Trees: Classify, Regress, Prune, and Build One from Scratch

**From a perfectly drawn Iris tree to a house-price tree that memorises its data, and a Gini tree written by hand.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gauribarve3/decision-tree-classifier-regressor/blob/main/decision_tree.ipynb)

</div>

---

<p align="center"><img src="images/iris_tree.png" width="85%" alt="Decision tree trained on Iris"></p>

## ✨ Highlights

- **Decision tree classifier** on Iris, fully visualised with `plot_tree`
- **Overfitting made visible:** train vs test accuracy (Wine) and MSE (California Housing) as depth grows
- **Decision tree from scratch:** Gini impurity, best-split search, recursive building and prediction, in about 50 lines of NumPy
- **Extras:** Gini vs entropy, a random forest comparison, feature importance and cost-complexity pruning

## 🧪 What's inside

| # | Section | Dataset |
|:-:|---|---|
| 1 | Classifier with the Gini index + tree plot | Iris |
| 2 | Tree depth 1–20 vs train/test accuracy | Wine |
| 3 | Regressor, unpruned vs `max_depth = 5` | California Housing (20,640 districts) |
| 4 | Decision tree written from scratch | Iris |
| 5 | Gini vs entropy vs random forest, feature importance, `ccp_alpha` pruning | Wine |

## 📈 Results

| Model | Dataset | Train | Test |
|---|---|:-:|:-:|
| sklearn tree (Gini) | Iris | – | **100%** |
| **From-scratch tree** (depth 3) | Iris | – | **100%** |
| Tree, Gini | Wine | 100% | 94.4% |
| Tree, entropy | Wine | 100% | 91.7% |
| **Random forest** (100 trees) | Wine | 100% | **100%** |
| Regressor, no depth limit | California Housing | MSE **0** | MSE 4.77 × 10⁹ |
| Regressor, `max_depth = 5` | California Housing | MSE 4.78 × 10⁹ | MSE 5.11 × 10⁹ |

<p align="center">
  <img src="images/wine_depth_overfitting.png" width="45%" alt="Depth vs accuracy on Wine">
  <img src="images/regressor_depth_mse.png" width="45%" alt="Depth vs MSE on California Housing">
</p>

> 💡 A training MSE of exactly **0** means the regressor memorised every house. My hand-written tree matched scikit-learn's 100% on Iris with only 3 levels.

<p align="center"><img src="images/wine_feature_importance.png" width="55%" alt="Feature importance on Wine"></p>

## 🧠 Key ideas

- **Gini impurity:** G = 1 − Σ pᵢ². 0 means a pure node.
- **Best split:** try every feature and threshold, and keep the one with the lowest weighted child impurity.
- **Stopping rules:** pure node, or maximum depth reached. Without them the tree grows until it memorises.
- **Random forest:** many trees on random rows and features, voting together. That reduces the variance of a single tree.

## 🚀 Run it

```bash
git clone https://github.com/gauribarve3/decision-tree-classifier-regressor.git
cd decision-tree-classifier-regressor
pip install -r requirements.txt
jupyter notebook decision_tree.ipynb
```

## 📁 Data

Iris and Wine ship with scikit-learn. `california_housing.csv` (1990 California census, with `ocean_proximity`) is included; it comes from Aurélien Géron's *Hands-On Machine Learning* repository.

## 🛠️ Tech stack

`Python` · `NumPy` · `pandas` · `scikit-learn` · `Matplotlib`

## 📚 What I learned

- How a tree actually picks its questions, by coding the split search myself
- Depth is the main overfitting knob, and the train/test curves show where to stop
- Why one tree is fragile and a forest of trees is not

---

<sub>Part of my Machine Learning lab work.</sub>
