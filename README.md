# NIFTY Options IV Surface Reconstruction

A quantitative finance project focused on reconstructing missing implied volatility surfaces from sparse NIFTY options data using statistical modeling, interpolation techniques, and SVI-based volatility parameterization.

---

# Project Overview

Implied Volatility (IV) surfaces are fundamental components in derivatives pricing, volatility trading, and risk management.

Real market option chains often suffer from:

* Missing IV observations
* Sparse strike coverage
* Incomplete maturity structures
* Noisy market data

This project aims to reconstruct missing regions of the volatility surface and generate smooth, realistic IV structures suitable for quantitative analysis.

---

# Objectives

* Analyze NIFTY option market data
* Explore missing structures in IV surfaces
* Build baseline reconstruction methods
* Implement volatility surface interpolation
* Evaluate reconstruction quality

---

# Repository Structure

```text
NIFTY-IV-Surface-Reconstruction/

├── data/
│   ├── dataset.csv
│   ├── filled_dataset.csv
│   └── submission.csv
│
├── generated_images/
│   ├── atm_iv_time_series.png
│   ├── correlation_matrix.png
│   ├── iv_distribution.png
│   ├── missingness_heatmap.png
│   └── volatility_smile.png
│
├── notebooks/
│   ├── 00_eda.ipynb
│   └── 01_baseline_modeling.ipynb
│
├── src/
│   └── export_submission.py
│
├── requirements.txt
├── README.md
└── .gitignore

```

---

# Dataset Description

The dataset contains NIFTY options market observations across multiple strikes and maturities.

Important components include:

* Strike Prices
* Expiry Information
* Implied Volatility
* Option Characteristics
* Missing IV Regions

Files:

### dataset.csv

Raw dataset used for modeling and reconstruction.

### filled_dataset.csv

Processed dataset after missing value handling and reconstruction pipeline.

### submission.csv

Final generated output.

---

# Exploratory Data Analysis

EDA investigates:

* Missing value structure
* IV distributions
* Correlation patterns
* Time-series behavior
* Volatility smiles

Generated visualizations include:

### Missingness Heatmap

Visual inspection of missing IV regions.

### Volatility Smile

Examines strike-wise IV structures.

### ATM IV Time Series

Tracks temporal movement of implied volatility.

### Correlation Matrix

Investigates relationships between variables.

### IV Distribution

Studies distributional properties of implied volatility.

---

# Methodology

## Step 1: Data Cleaning

* Missing value inspection
* Feature preprocessing
* Surface alignment

## Step 2: Baseline Modeling

Reconstruction techniques include:

* Cross-sectional interpolation
* Time interpolation
* Surface completion

## Step 3: Volatility Surface Reconstruction

The project reconstructs missing regions of the implied volatility surface while attempting to preserve:

* Smoothness
* Stability
* Market realism


# Results

Example evaluation:

```text

Strike-wise 1D Interpolation:
MSE:          0.000042
RMSE:         0.006474
Mean IV:      0.178645
RMSE % Mean:  3.62%

```

The reconstruction pipeline produces:

* Smooth IV surfaces
* Stable interpolation performance
* Low reconstruction error
* Realistic volatility smiles

---

# Installation

Clone repository:

```bash
git clone https://github.com/yourusername/NIFTY-IV-Surface-Reconstruction.git

cd NIFTY-IV-Surface-Reconstruction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Usage

Run exploratory analysis:

```bash
jupyter notebook notebooks/00_eda.ipynb
```

Run baseline modeling:

```bash
jupyter notebook notebooks/01_baseline_modeling.ipynb
```

Export predictions:

```bash
python src/export_submission.py
```

---

# Applications

Potential applications:

* Options Pricing
* Volatility Modeling
* Quantitative Research
* Risk Management
* Volatility Trading
* Surface Construction

---

# Future Improvements

Potential extensions:

* Arbitrage-free constraints
* SABR calibration
* Neural volatility surfaces
* Real-time calibration
* Dynamic surface modeling

---

# Technologies Used

* Python
* NumPy
* Pandas
* SciPy
* Scikit-Learn
* Matplotlib
* Plotly
* Jupyter

---

# Author

Quantitative finance project focused on implied volatility surface reconstruction and derivatives modeling.
