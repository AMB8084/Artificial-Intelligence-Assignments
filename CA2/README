# 🧠 AI Project – Genetic Algorithm & Minimax (Pentago)

## 📌 Overview

This project is part of an Artificial Intelligence course and consists of two main components:

1. **Genetic Algorithm for Fourier Series Approximation**
2. **Minimax Algorithm for the Pentago Game**

The goal is to explore both **evolutionary optimization** and **adversarial search** techniques through practical implementations.

---

# 🧬 Part 1: Genetic Algorithm – Fourier Series Approximation

## 🎯 Objective

Given sampled data points from an unknown function, the goal is to approximate the function using a **Fourier series** by optimizing its coefficients with a **Genetic Algorithm (GA)**.

---

## 📊 Problem Description

* You are given **100 sampled points** from an unknown function.
* The task is to estimate the Fourier coefficients:

  * ( a_0, a_1, ..., a_{20} )
  * ( b_1, b_2, ..., b_{20} )
* The approximation uses the first **20 terms** of the Fourier series.

---

## 🧬 Genetic Algorithm Design

### 🧩 Chromosome Representation

Each chromosome represents a candidate solution:

* A vector of **41 coefficients**:

  * 21 cosine coefficients
  * 20 sine coefficients

---

### 🌱 Initial Population

* Randomly generated chromosomes within a bounded range:

  * ([ -A, A ])

---

### 📏 Fitness Function

The quality of each solution is evaluated using:

* **RMSE (Root Mean Square Error)** ✅ (required)
* Additional metrics for comparison

Lower error → Better fitness

---

### 🔄 Genetic Operators

#### 🔀 Crossover

* Combines two parent chromosomes
* Produces offspring inheriting features from both

#### 🧬 Mutation

* Randomly alters genes
* Helps maintain diversity and avoid local optima

#### 🏆 Selection Strategy

* Selects best individuals for next generation
* May include elitism (keeping top solutions)

---

## ⚡ Goal

Evolve coefficients such that:

* The reconstructed function closely matches the original data
* Error is minimized
* Convergence happens efficiently

---

## 📈 Analysis

* Fitness vs. generations plotted
* Comparison across different population sizes
* Evaluation of convergence behavior

---

# ♟️ Part 2: Pentago Game – Minimax Algorithm

## 🎮 About the Game

**Pentago** is a 2-player strategy game played on a **6×6 board**, divided into four **3×3 blocks**.

### Rules:

* Players alternately:

  1. Place a piece (black/white)
  2. Rotate one block (90° left or right)
* Goal: Create a line of **5 pieces** (horizontal, vertical, or diagonal)

---

## 🤖 Objective

Implement an AI agent using:

* **Minimax Algorithm**
* Optional optimization: **Alpha-Beta Pruning**

---

## ⚙️ Implementation Details

### 🔍 Minimax

* Recursively explores game states
* Maximizes AI score while minimizing opponent score

### ✂️ Alpha-Beta Pruning

* Eliminates unnecessary branches
* Improves performance significantly

---

### 🧠 Heuristic Function

Evaluates board states based on:

* Number of aligned pieces
* Potential winning opportunities
* Blocking opponent moves

---

## 📊 Evaluation

* Tested with different depths
* Metrics:

  * Execution time
  * Nodes explored
  * Win rate against random opponent

---

## 🔍 Key Learnings

* Designing effective chromosome representations
* Balancing exploration vs. exploitation in GA
* Importance of fitness function choice
* Game tree search and adversarial reasoning
* Performance gains from alpha-beta pruning

---

## ❓ Concepts Covered

* Genetic Algorithms (GA)
* Fourier Series Approximation
* RMSE & Error Metrics
* Minimax Algorithm
* Alpha-Beta Pruning
* Heuristic Design

---

## 📌 Notes

* Results are reproducible
* Multiple parameter configurations tested
* Performance depends on:

  * Population size
  * Mutation rate
  * Search depth

---

## 📄 License

This project is for educational purposes.
