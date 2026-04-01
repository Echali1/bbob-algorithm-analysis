# BBOB Algorithm Analysis

This project presents a comparative analysis of three black-box optimization algorithms:
- CMA-ES
- PSO (Particle Swarm Optimization)
- Random Search

The evaluation is performed on the BBOB (Black-Box Optimization Benchmark) using several functions (f1, f2, f8, f15) and different problem dimensions (10 and 40).

---

## 📊 Objectives

- Compare the performance of the algorithms
- Analyze convergence speed
- Study variability across multiple runs
- Evaluate the impact of problem dimension and function type

---

## 📁 Project Structure

bbob-algorithm-analysis/
│
├── data/ # Raw .dat files from BBOB benchmark
├── notebooks/ # Jupyter notebooks for analysis and visualization
├── README.md

## ⚙️ Requirements

The project requires:

- Python 3.x
- pandas
- matplotlib
- numpy

Install dependencies with:

pip install pandas matplotlib numpy


---

## ▶️ How to Run

1. Open the notebooks in Jupyter Notebook or VS Code
2. Run the cells to:
   - load data
   - process runs
   - generate convergence plots

Example notebooks:
- AnalyseF1_CMA_ES.ipynb
- AnalyseF1_PSO.ipynb
- AnalyseF1_Random_Search.ipynb

---

## 📈 Results

The results show that:

- CMA-ES provides the best performance
- PSO offers intermediate results
- Random Search is the least efficient
- Performance decreases as dimension increases
- Some functions are more difficult to optimize than others

---

## 🔁 Reproducibility

All data, code and scripts are provided to ensure full reproducibility of the experiments.

---

## 👩‍💻 Authors

- ECHALI Hiba  
- NOURI AHlam  

---

## 🔗 Repository

This repository contains all the materials needed to reproduce the results presented in the report.
