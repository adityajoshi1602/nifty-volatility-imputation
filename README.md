# NIFTY Options Volatility Surface Imputation & Modeling

This repository contains a complete pipeline for analyzing, parameterizing, and reconstructing the Implied Volatility (IV) surface for NIFTY index options. Due to liquidity differences, market freezes, or non-synchronous trading, option chain datasets often contain significant blocks of missing values. This project explores the structural properties of these gaps and implements a robust baseline using strike-wise 1D interpolation to restore a complete, continuous volatility surface.

## 📌 Project Overview

Implied Volatility ($\text{IV}$) surfaces represent the multi-dimensional relationship between an option's strike price ($K$), its time-to-expiration ($T$), and its market-implied risk profile. This project is structured into four sequential phases:
- **Phase 1 & 2: Environment Setup & Exploratory Data Analysis (EDA):** Quantifying missingness patterns, inspecting volatility smiles/skews, assessing term structures, and understanding strike-to-strike correlation matrices.
- **Phase 3 & 4: Feature Engineering & Baseline Surface Reconstruction:** Creating safe validation masks (removing 10% of observed entries) and reconstructing missing data using safe strike-wise 1D linear and boundary-fill interpolation.

---

## 📂 Repository Structure

- `data/`: Directory containing raw and generated datasets.
  - `dataset.csv`: The initial option chain dataset containing missing entries.
  - `filled_dataset.csv`: The reconstructed dataset with zero missing data.
  - `submission.csv`: A flattened key-value map (`id` $\rightarrow$ `value`) containing only the missing targets, fully formatted for automated submission metrics.
- `notebooks/`:
  - `00_eda.ipynb`: Step-by-step descriptive analysis and surface feature visualizations.
  - `01_baseline_modeling.ipynb`: Modeling pipeline, out-of-sample validation scoring, and submission generator.
- `generated_images/`: Analytical visualization plots (heatmaps, histograms, smiles) exported directly from the pipeline.

---

## 📈 Methodology & Core Formulas

### 1. Missingness Pattern
The dataset is evaluated for non-random missing patterns across call option ($CE$) and put option ($PE$) matrix dimensions.

### 2. Interpolation Strategy
Missing elements within a given timestamp and expiry are resolved across the strike price dimension via a 1D piecewise linear function:
$$\text{IV}(K) = \text{IV}_1 + (K - K_1) \frac{\text{IV}_2 - \text{IV}_1}{K_2 - K_1}$$
For target strikes outside the observable grid boundaries, a flat boundary extrapolation is applied using the closest edge value to ensure model stability and avoid out-of-bounds evaluation artifacts.

### 3. Performance Metric
Validation performance is tracked by computing the Root Mean Squared Error ($\text{RMSE}$) across a randomly sampled 10% validation mask of known observations:
$$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (\text{IV}_{\text{observed}, i} - \text{IV}_{\text{predicted}, i})^2}$$

---

## 🚀 Getting Started

### Prerequisites
Ensure you have Python 3.8+ installed. 

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/nifty-volatility-imputation.git](https://github.com/your-username/nifty-volatility-imputation.git)
cd nifty-volatility-imputation