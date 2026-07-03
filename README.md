# CS771: Introduction to Machine Learning — Project Portfolio

This repository contains three end-to-end algorithmic implementations developed for the **CS771: Introduction to Machine Learning** course at the Indian Institute of Technology (IIT) Kanpur (2025–26). The portfolio covers supervised linear margin classification, probabilistic generative modeling, and unsupervised mixture regression.

## Core Assignments & Methodologies

### 1. SVM Hyperparameter Sensitivity Analysis (`Assignment-1`)
An empirical investigation into the geometric properties and tuning dynamics of linear margin classifiers.

* **Geometric Separability Proof:** Demonstrated via geometric margin analysis that synthetically generated multi-class data is strictly linearly separable.
* **Systematic Evaluation:** Analyzed `LinearSVC` stability across low, medium, and high difficulty regimes by shifting the regularization penalty C, stopping tolerances, maximum iterations, and loss criteria.
* **Bias-Variance Quantification:** Established the monotonic scaling relationship between model hyperparameter sensitivity and inter-class margin width.
* **Key Topics:** Linear SVMs, Regularization Dynamics, Mathematical Optimization, Bias-Variance Tradeoff.

### 2. Bayesian MNIST Image Reconstruction (`Assignment-2`)
A probabilistic modeling framework developed to classify digits and reconstruct missing pixels using per-class Gaussian generative models.

* **Single-Step Joint MAP Inference:** Formulated a Maximum A Posteriori (MAP) estimator that unifies classification objectives and pixel imputation into a single joint optimization step.
* **Schur Complement Decomposition:** Applied Schur complement decomposition to the covariance matrix to derive a closed-form classification objective penalized by reconstruction uncertainty.
* **Numerical Stabilization:** Implemented naive and numerically stabilized (Tikhonov regularization + eigenvalue clipping) variants. Under light pixel censoring (2% to 8%), the naive single-step model achieved a 0.44% accuracy improvement over standard two-step baselines.
* **Key Topics:** Gaussian Generative Models, MAP Inference, Bayes' Rule, Schur Complements, Numerical Matrix Stability.

### 3. EM Mixture Regression for Air Quality Forecasting (`Assignment-3`)
An unsupervised mixture modeling approach implemented to forecast ground-level ozone concentrations from IoT environmental sensor data.

* **Mixture of Ridge Regressors:** Derived and implemented the Expectation-Maximization (EM) algorithm from scratch to fit an underlying finite mixture of Ridge regression models.
* **Complexity Selection & Ablation:** Evaluated algorithm convergence to identify an optimal model complexity of K = 4 components; feature ablation established ambient temperature as the dominant predictor (+5.42 Mean Absolute Error impact).
* **Baseline Comparison:** Achieved an overall MAE of ≈ 10.69, performing competitively against `DecisionTreeRegressor` baselines while isolating distinct component specializations across localized pollution regimes.
* **Key Topics:** Expectation-Maximization Algorithm, Mixture Models, Ridge Regression, Feature Importance, Decision Trees.

---

## Academic Documentation

Each project directory (`Assignment-1`, `Assignment-2`, `Assignment-3`) contains the complete Python implementation accompanied by a formal **NeurIPS-style LaTeX conference report** detailing mathematical derivations, experimental setups, and error analyses.

---

## Authors

**Group:** Lost In Data  
**Course:** CS771: Introduction to Machine Learning  
**Institution:** Indian Institute of Technology (IIT) Kanpur (2025–26)