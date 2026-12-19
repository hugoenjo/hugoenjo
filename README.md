# Hi, I'm Hugo Enjo 👋

**Aspiring Machine Learning Engineer** focused on understanding models from the math up — not just calling `.fit()`.

I like implementing algorithms from scratch, testing them properly and documenting what works, what doesn't, and why.

Every project below follows the same rules: the core algorithm is written by hand, with no library doing the real work, it is **checked against a reference** (scikit-learn, finite differences or a brute-force search), it has **unit tests running in CI**, and the README reports the numbers honestly, including when a difference is just noise.

🔍 **Currently looking for:** internships / junior roles in Machine Learning & AI
🌱 **Currently learning:** deep learning (neural networks, optimization, PyTorch)
🗣️ **Languages:** Spanish (native) · English (C1)

---

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## 🚀 Featured projects

### 🧠 [Neural Network from Scratch](https://github.com/hugoenjo/neural-network-from-scratch)
A neural-network library written **from scratch in NumPy** — no PyTorch or TensorFlow — trained on handwritten digits.
- Backpropagation, ReLU / tanh / sigmoid, softmax cross-entropy, L2 regularization
- SGD, Momentum and Adam optimizers implemented by hand
- Gradients **verified numerically** against finite differences
- **96.9 % test accuracy** (vs. 95.6 % for a logistic-regression baseline), 28 tests in CI

### 🏠 [Housing Price Predictor](https://github.com/hugoenjo/housing-price-predictor)
Regression on the California Housing dataset with **linear and Ridge regression implemented from scratch in NumPy**.
- Batch gradient descent, L2 regularization and a custom scaler
- Compared against polynomial features and a tuned Random Forest: **R² = 0.80 on the held-out test set**
- Leakage-free train / validation / test workflow with model selection
- Trained model served through a **FastAPI** REST API
- 47 unit tests running on GitHub Actions

### 🌳 [Decision Trees & Random Forests from Scratch](https://github.com/hugoenjo/decision-tree-from-scratch)
**CART trees and random forests implemented from scratch in NumPy**, for classification and regression.
- Vectorized split search (sorting + cumulative sums), Gini / entropy / variance, bootstrap, out-of-bag score
- Same predictions as scikit-learn's tree; forest at **96.5 % accuracy** on breast cancer (mean of 10 splits) vs. 96.1 % for scikit-learn
- Split finder verified against a brute-force search, 21 tests in CI

### 🔵 [K-means & PCA from Scratch](https://github.com/hugoenjo/kmeans-pca-from-scratch)
Unsupervised learning **from scratch in NumPy**: PCA via the SVD, k-means with k-means++, silhouette and adjusted Rand index.
- PCA matches scikit-learn to 1e-16; 21 of 64 components keep 90 % of the variance of handwritten digits
- K-means within 0.04 % of scikit-learn's inertia; honest study of when k-means++ helps (and when it doesn't)
- Colour quantization of a photo, 20 tests in CI

### ❌⭕ [Tic-Tac-Toe Minimax](https://github.com/hugoenjo/tic-tac-toe-minimax)
Terminal tic-tac-toe against an **unbeatable AI**, optimized with alpha-beta pruning, move ordering, a transposition table and board symmetries.
- **549,945 → 241 nodes** searched for the first move, with the same optimal result
- Verified against a reference Minimax on all 5,478 legal positions
- Pure Python, no dependencies, tested in CI

---

## 🎓 Certifications

Completion badges from **Claude Academy (Anthropic)**, November 2026 — each link verifies the badge:

| Course | Badge |
|---|---|
| Building with the Claude API | [Verify](https://academy.claude.com/badges/eaef8d07-2842-4794-9c00-4d3538944333) |
| Claude Code in Action | [Verify](https://academy.claude.com/badges/b45f49f2-c675-4d2b-8825-2a28b0e493db) |
| Claude with Amazon Bedrock | [Verify](https://academy.claude.com/badges/c9e735cb-4d0c-4625-b842-62a5acebe64f) |
| Claude on Google Cloud (Vertex AI) | [Verify](https://academy.claude.com/badges/4de21838-9c2c-4777-8104-2112d90036f4) |
| AI Fluency: Framework and Foundations | [Verify](https://academy.claude.com/badges/747f3f7b-54da-42d7-a1b3-2d3b44153312) |
| Claude Code 101 | [Verify](https://academy.claude.com/badges/0454063d-1a36-44ca-8bdc-3e0c1913bf80) |
| Claude 101 | [Verify](https://academy.claude.com/badges/34e764b7-4f71-49f1-ae19-6950ec954d9d) |

Also from **Santander Open Academy** (January 2026): *Domina la IA con Gemini* and *Prompting responsable*, both with certificate. In progress: *Business English: Listening and Communication Skills – Part 1*.

---

## 🤖 Background

- **Python course** at Algorithmics, since October 2025 (certificate expected in 2027).
- **Robotics** with LEGO Mindstorms at the Modelbot academy for about three years, including competitions.

---

## 📫 Contact

- LinkedIn: [Hugo Enjo Collar](https://www.linkedin.com/in/hugo-enjo-collar-9700ab454/)
- Email: [hugoenjo.ia@outlook.es](mailto:hugoenjo.ia@outlook.es)
