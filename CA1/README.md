# 🧠 AI Search Algorithms Project – Warehouse Chaos Problem

## 📌 Overview

This project is part of an Artificial Intelligence course assignment focused on implementing and analyzing **uninformed and informed search algorithms**.

The problem is inspired by a warehouse scenario in which **Mike Wazowski** must organize scream canisters efficiently inside a chaotic storage system. The goal is to find the optimal sequence of moves to place all boxes in their designated positions.

---

## 🎯 Problem Description

The environment is a grid-based map representing a warehouse with:

* Walls blocking movement
* Boxes that must be pushed
* Goal positions for each box
* Portals that teleport objects
* A player (Mike) who moves and pushes boxes

⚠️ Constraint: Mike cannot push more than one box at a time.

The challenge is to compute a valid sequence of moves that leads from the **initial state** to the **goal state**.

---

## 🗺️ Input Format

The input is a grid map where each cell may contain:

| Symbol | Meaning                 |
| ------ | ----------------------- |
| `W`    | Wall                    |
| `.`    | Empty space             |
| `H`    | Player (Mike)           |
| `Bi`   | Box i                   |
| `Gi`   | Goal position for Box i |
| `Pi`   | Portal i                |

Cells can contain multiple elements using `/` (e.g., `G1/H`).

---

## 📤 Output

* A sequence of moves using:

  * `U` (Up)
  * `D` (Down)
  * `L` (Left)
  * `R` (Right)

Example:

```
LUDDUL
```

* If no solution exists:

```
No solution
```

---

## ⚙️ Implemented Algorithms

### 🔹 Uninformed Search

* Breadth-First Search (**BFS**)
* Depth-First Search (**DFS**)
* Iterative Deepening Search (**IDS**)

### 🔹 Informed Search

* A* Search
* Weighted A* Search

---

## 💡 Heuristics

A heuristic function was designed to guide informed search algorithms. One approach includes:

* Manhattan distance:

  * Player → Box
  * Box → Goal

Further improvements were applied to make the heuristic:

* More accurate
* Closer to real cost
* Efficient for A*

---

## ⚡ Weighted A*

Weighted A* modifies the evaluation function:

[
f(n) = g(n) + w \cdot h(n)
]

* `g(n)`: cost so far
* `h(n)`: heuristic estimate
* `w`: weight factor to speed up search

Different values of `w` were tested to balance:

* Speed
* Optimality

---

## 🧩 Game Engine

A provided `Game` class handles:

* State initialization
* Player movement
* Box interactions
* Portal mechanics
* Validity checking

### Key Methods:

* `apply_move()` / `apply_moves()`
* `is_solution_valid()`
* `is_game_won()`
* `display_map()`

---

## 🖥️ GUI

A graphical interface (`gui.py`) is available to visualize:

* Map state
* Algorithm execution
* Movement simulation

---

## 📊 Evaluation Metrics

Each algorithm was evaluated based on:

* Execution time
* Number of explored states
* Solution optimality

---

## 🔍 Key Learnings

* Trade-offs between uninformed and informed search
* Importance of heuristic design
* Performance impact of Weighted A*
* State space optimization techniques

---

## 📌 Notes

* Solutions are reproducible
* Multiple solutions may exist, but optimal ones are preferred for BFS and A*
* Performance depends heavily on heuristic quality

---

## 📄 License

This project is for educational purposes.
