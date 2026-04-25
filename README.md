# 🧠 Artificial Intelligence Course Projects

This repository contains my solutions for the practical assignments of the **Artificial Intelligence** course at the **University of Tehran**, instructed by **Dr. Fadaei** and **Dr. Yaghoubzadeh**.

The course covers fundamental and advanced AI topics, from classical search algorithms to modern deep learning architectures. Each project tackles a distinct subfield, providing hands-on experience with Python and popular ML/DL libraries.

---

## 📂 Projects Overview

| Project | Topic | Main Algorithms / Methods |
| :--- | :--- | :--- |
| **CA1** | Informed & Uninformed Search | BFS, DFS, IDS, A*, Weighted A* |
| **CA2** | Evolutionary Algorithms & Game Theory | Genetic Algorithm, Minimax with Alpha-Beta Pruning |
| **CA3** | Traditional Machine Learning | Naive Bayes, Decision Tree, Random Forest, XGBoost |
| **CA4** | Deep Learning & Computer Vision | Fully Connected Networks, Convolutional Neural Networks (CNN) |
| **CA5** | NLP & Unsupervised Learning | Text Preprocessing, TF-IDF, K-Means, DBSCAN, Hierarchical Clustering |

---

## 🗂️ Project Details

### 1. CA1: Smart Warehouse Simulation
- **Objective**: Help "Mike Wazowski" optimally arrange scream canisters in a warehouse using search algorithms.
- **Key Tasks**:
    - Modeled the warehouse environment with boxes, goals, portals, and walls.
    - Implemented uninformed search algorithms: **BFS**, **DFS**, and **IDS**.
    - Designed admissible and consistent **heuristics** and implemented the **A*** search algorithm.
    - Improved A* with the **Weighted A*** variant and compared its performance.
    - Analyzed the state space, action definitions, and investigated methods for state space optimization (e.g., deadlock detection).
- **Skills**: Search Algorithms, State Space Modeling, Heuristic Design, Admissibility & Consistency.

### 2. CA2: Fourier Series & Pentago Game
- **Objective (Part 1)**: Evolve coefficients for a Fourier Series to fit a target function.
- **Key Tasks (GA)**:
    - Defined a chromosome structure for the Fourier coefficients.
    - Implemented a complete **Genetic Algorithm** pipeline: initial population, fitness evaluation (e.g., RMSE), parent selection, crossover, and mutation.
    - Analyzed the impact of hyperparameters like population size and strategies to prevent premature convergence.
- **Objective (Part 2)**: Develop an intelligent agent to play the deterministic board game **Pentago**.
- **Key Tasks (Game)**:
    - Implemented the **Minimax** algorithm with configurable search depth.
    - Enhanced performance with **Alpha-Beta Pruning**.
    - Designed a heuristic evaluation function to assess non-terminal board states.
- **Skills**: Evolutionary Computation, Game Theory, Adversarial Search, Algorithm Optimization.

### 3. CA3: Student Grade Prediction
- **Objective**: Predict a student's final grade based on demographic, social, and academic features.
- **Key Tasks**:
    - Performed extensive **data preprocessing**: handling missing values, encoding categorical features, and normalizing numerical data.
    - Implemented and tuned multiple classification models:
        - **Naive Bayes**
        - **Decision Tree** (including an implementation **from scratch** with entropy-based splitting).
        - **Random Forest**
        - **XGBoost** (using `GridSearchCV` for hyperparameter tuning).
    - Evaluated models using confusion matrices, Accuracy, Precision, Recall, and F1-Score.
- **Skills**: Classical ML, Data Wrangling, Feature Engineering, Model Evaluation, Scikit-learn, XGBoost.

### 4. CA4: Image Classification with Neural Networks
- **Objective**: Classify images from the **CIFAR-10** dataset into 10 categories.
- **Key Tasks**:
    - Built and trained a **Fully Connected Network (FCN)** from scratch using PyTorch.
    - Designed and trained a **Convolutional Neural Network (CNN)** with comparable parameters.
    - Compared the performance, training time, and overfitting behavior of FCNs vs. CNNs.
    - Analyzed the CNN's learned feature space using **K-Nearest Neighbors (KNN)** and **t-SNE**.
    - Visualized **Feature Maps** from intermediate convolutional layers to understand what the network "sees".
- **Skills**: Deep Learning, PyTorch, CNN Architectures, Model Interpretability, Transfer Learning Concepts.

### 5. CA5: Song Lyrics Clustering
- **Objective**: Unsupervised grouping of English song lyrics into meaningful clusters based on their semantic content.
- **Key Tasks**:
    - Built a text preprocessing pipeline: tokenization, **stop word removal**, **stemming/lemmatization**, and punctuation removal.
    - Extracted semantic features using **Sentence-BERT** (`all-MiniLM-L6-v2`).
    - Applied clustering algorithms: **K-Means** (with the elbow method), **DBSCAN**, and **Hierarchical Clustering**.
    - Reduced dimensionality with **PCA** for 2D/3D visualization of the clusters.
    - Evaluated clustering quality using **Silhouette Score** and **Homogeneity** metrics.
- **Skills**: NLP, Text Vectorization (Sentence Transformers), Unsupervised Learning, Dimensionality Reduction.

---

*Note: Each subdirectory contains its own Jupyter Notebook, report, and necessary assets.*

## 🛠️ Technologies Used

- **Languages**: Python
- **Frameworks/Libraries**: PyTorch, Scikit-learn, NLTK, Sentence Transformers, Raylib
- **Tools**: Jupyter Notebook, Git

---

**Disclaimer**: These projects were submitted as part of the University of Tehran's Artificial Intelligence course (Spring 2025). The code is provided for portfolio purposes only. Plagiarism is strictly prohibited.
