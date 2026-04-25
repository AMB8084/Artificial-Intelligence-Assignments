# 🤖 AI Project – Text Clustering of Song Lyrics

## 📌 Overview

This project is part of an Artificial Intelligence course and focuses on implementing and analyzing **Clustering Algorithms** for textual data.

The main goal is to group English song lyrics into meaningful clusters based on their **semantic similarity**, using modern **NLP techniques and embedding models**.

The project combines both:

- **Theoretical understanding** of clustering methods  
- **Practical implementation** using real-world text data  

The project is divided into multiple phases:

1. **Text Preprocessing & Feature Extraction**  
2. **Clustering Implementation**  
3. **Dimensionality Reduction & Visualization**  
4. **Evaluation & Analysis**  

---

## 🎯 Objective

To cluster song lyrics into meaningful groups such that lyrics within the same cluster are **semantically similar**, using unsupervised learning techniques.

---

## 📊 Dataset Description

The dataset consists of **English song lyrics** from various music genres.

### 🖼️ Dataset Characteristics

- Text-based dataset (song lyrics)  
- Multiple genres  
- Unlabeled data (unsupervised learning)  
- Rich semantic and linguistic diversity  

---

## 🧹 Phase 1: Data Preparation & Preprocessing

### 🔧 Steps Performed

- Cleaning raw text data  
- Removing punctuation and special characters  
- Removing **stop words** (common non-informative words)  
- Applying:
  - Stemming *(reducing words to root form)*  
  - Lemmatization *(converting words to base form)*  
- Experimenting with different preprocessing combinations  

### 💡 Why Preprocessing?

- Reduces noise in text  
- Improves model performance  
- Standardizes input for feature extraction  

---

## 🧠 Phase 2: Feature Extraction

### 🔍 Method Used

- Sentence embeddings using:
  - **SentenceTransformers**
  - **all-MiniLM-L6-v2 model**

### ✨ Why Embeddings?

- Converts text into numerical vectors  
- Captures **semantic meaning**, not just word frequency  
- Enables effective clustering  

---

## 🤖 Phase 3: Clustering Algorithms

### 🏗️ Models Implemented

#### 🔹 1. K-Means

- Partition-based clustering  
- Requires choosing number of clusters (K)  
- **Elbow Method** used to find optimal K  

---

#### 🔹 2. DBSCAN

- Density-based clustering  
- Detects noise and outliers  
- No need to predefine number of clusters  

---

#### 🔹 3. Hierarchical Clustering

- Builds a tree of clusters  
- Useful for understanding data structure  
- Supports dendrogram visualization  

---

### ⚖️ Supervised vs Unsupervised Learning

- **Supervised Learning**: Uses labeled data  
- **Unsupervised Learning (this project)**:
  - No labels  
  - Finds hidden structure in data  

---

## 📉 Phase 4: Dimensionality Reduction

### 🔧 Technique Used

- **PCA (Principal Component Analysis)**

### 🎯 Purpose

- Reduce high-dimensional embeddings  
- Enable 2D/3D visualization  
- Improve interpretability  

---

## 📊 Phase 5: Evaluation & Analysis

### 📏 Metrics Used

- ✅ Silhouette Score  
- ✅ Homogeneity Score  

### 📈 Analysis Includes

- Comparing clustering performance across methods  
- Visualizing clusters  
- Inspecting sample lyrics from each cluster  
- Evaluating semantic similarity within clusters  

---

## 🏆 Results & Comparison

- Performance comparison between:
  - K-Means  
  - DBSCAN  
  - Hierarchical Clustering  

- Identification of the **best-performing method** based on:
  - Cluster quality  
  - Metric scores  
  - Semantic coherence  

---

## 🔍 Key Learnings

- Importance of preprocessing in NLP tasks  
- Power of embedding models for semantic understanding  
- Differences between clustering algorithms  
- Role of dimensionality reduction in visualization  
- Challenges of working with unstructured text data  

---

## 💡 Insights

- Embedding-based representations outperform traditional methods  
- K-Means performs well with proper K selection  
- DBSCAN is effective for detecting noise  
- PCA helps visualize high-dimensional data effectively  
- Preprocessing choices significantly impact results  

---

## 📌 Notes

- Implemented using **Python & Jupyter Notebook**  
- Utilizes:
  - SentenceTransformers  
  - Scikit-learn  
- Results are reproducible  
- Designed for both **educational and practical understanding**  

---

## 📄 License

This project is for educational purposes.