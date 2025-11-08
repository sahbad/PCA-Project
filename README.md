# 🧠 PCA-Project — Module 5 Milestone Assignment 2 (Principal Component Analysis)

**Author:** Adebowale Saheed Badru
**Course:** BAN 6420 — Programming in R & Python
**Institution:** Nexford University
**Date:** November 2025

---

## 📘 Project Overview

This project demonstrates **Principal Component Analysis (PCA)** using the **Breast Cancer Wisconsin (Diagnostic)** dataset.
It aims to:

1. Identify and interpret key principal components.
2. Visualize data variance and dimensionality reduction results.
3. (Bonus) Use **Logistic Regression** on both the full dataset and PCA-reduced dataset for classification performance comparison.

---

## 🧩 Background

Modern datasets often contain dozens or even hundreds of variables, many of which are correlated or redundant.
This high dimensionality makes it difficult to visualize, interpret, or train predictive models efficiently — a challenge known as the **“curse of dimensionality.”**

**Principal Component Analysis (PCA)** is a mathematical technique that reduces the number of variables in a dataset while retaining most of its essential information.
It does this by transforming the original correlated features into a smaller set of uncorrelated variables called **principal components (PCs)**. Each component captures as much variance (information) as possible.

In this project, PCA is applied to the **Breast Cancer Wisconsin Diagnostic dataset**, which contains **30 quantitative features** derived from digitized images of breast mass samples.
Each observation represents one patient sample, described by features such as **radius, texture, perimeter, area, smoothness, and concavity** of the cell nuclei.
The dataset’s goal is to distinguish between **malignant (cancerous)** and **benign (non-cancerous)** tumors based on these measurable characteristics.

By applying PCA:

* We can identify which features (or combinations of them) explain most of the variance in the dataset.
* Simplify the data from 30 features to a smaller set (2–6 components) without losing significant information.
* Make visualization, pattern detection, and predictive modeling easier and faster.

This demonstrates how PCA supports **dimensionality reduction**, **feature interpretation**, and **model efficiency** — essential skills for data analytics and machine learning workflows.

---

## 🧠 Data Source

The dataset used in this project is the **Breast Cancer Wisconsin (Diagnostic)** dataset, originally provided by the **UCI Machine Learning Repository** and available in **Scikit-learn’s built-in datasets**.

* **Dataset name:** Breast Cancer Wisconsin (Diagnostic)
* **Original Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+%28Diagnostic%29)
* **Alternative Access:** `from sklearn.datasets import load_breast_cancer`
* **Attributes:** 30 numeric features + 1 target variable (`diagnosis`: M or B)
* **Target:** Classify whether a tumor is *malignant (M)* or *benign (B)*

---

## 📂 Folder Structure

```
PCA-Project/
├── data/
│   ├── raw/
│   │   └── breast_cancer_diagnostic.csv
│   └── processed/
├── notebooks/
│   └── pca_analysis.ipynb
├── reports/
│   ├── figures/
│   └── Badru_PCA_Report.pdf
├── README.md
└── environment.txt
```

---

## 🧰 Requirements

This project uses **Python 3.10+** with the following key packages:

```bash
pandas
numpy
matplotlib
seaborn
scikit-learn
plotly
```

To install all dependencies:

```bash
pip install -r environment.txt
```

---

## 🚀 How to Reproduce This Project

### 1️⃣ Set Up Your Environment

1. Install **Anaconda** or use an existing Python 3 environment.
2. Clone this repository or unzip the project folder:

   ```bash
   git clone https://github.com/sahbad/PCA-Project.git
   ```
3. Navigate to the project folder:

   ```bash
   cd PCA-Project
   ```

### 2️⃣ Load and Prepare the Dataset

* Ensure the file `wdbc.data` is renamed to **`breast_cancer_diagnostic.csv`** and placed under:

  ```
  data/raw/
  ```
* Open `wdbc.names` (metadata file) in a text editor. It contains feature descriptions.
  The dataset includes:

  * **ID**
  * **Diagnosis** (M = malignant, B = benign)
  * **30 numeric features** (e.g., radius_mean, texture_mean, concavity_worst, etc.)

### 3️⃣ Run the Notebook

1. Launch **Jupyter Notebook** from Anaconda Navigator.
2. Open:

   ```
   notebooks/pca_analysis.ipynb
   ```
3. Run all cells **top-to-bottom**.
4. Figures will be saved to:

   ```
   reports/figures/
   ```

---

## 📊 Key Results and Insights

### 🔹 PCA Results

* The **first 6 principal components** captured approximately **90–91% of total variance**.
* **PC1** (main driver): Concavity-related and perimeter/area features → represents **tumor shape complexity**.
* **PC2**: Size/scale features (radius, area, perimeter) → represents **overall tumor size**.
* PCA successfully reduced **30 features → 6** components with minimal loss of information.
* The **PC1 vs PC2 scatter plot** shows visible separation between benign (B) and malignant (M) samples.

### 🔹 Logistic Regression (Bonus)

| Model                       | Accuracy | ROC AUC | Notes                                                           |
| --------------------------- | -------- | ------- | --------------------------------------------------------------- |
| **Baseline (All Features)** | 0.965    | 0.996   | Excellent predictive performance.                               |
| **PCA (2 Components)**      | 0.937    | 0.997   | Slight drop in recall for malignant class but highly efficient. |

> ✅ PCA achieved strong dimensionality reduction with minimal performance loss, showing an effective trade-off between **simplicity** and **accuracy**.

---

## 🖼️ Figures

All charts are automatically generated under:

```
reports/figures/
```

Key visuals include:

1. **Scree Plot** — Explained variance by each principal component.
2. **Cumulative Explained Variance** — Shows 90% variance threshold (k ≈ 6).
3. **PC1 vs PC2 Scatter Plot** — Clustering of benign vs malignant samples.
4. **ROC Curves** — Logistic regression performance for both models.

---

## 🧩 Files Description

| File                                    | Description                                                                    |
| --------------------------------------- | ------------------------------------------------------------------------------ |
| `notebooks/pca_analysis.ipynb`          | Main analysis notebook containing all steps (EDA → PCA → Logistic Regression). |
| `data/raw/breast_cancer_diagnostic.csv` | Cleaned dataset renamed from `wdbc.data`.                                      |
| `reports/Badru_PCA_Report.pdf`          | Final 2–3 page report (exported from Jupyter or HTML).                         |
| `environment.txt`                       | List of installed Python packages for reproducibility.                         |
| `README.md`                             | Project documentation (this file).                                             |

---

## 🧪 Exporting the Report

If **File → Download as → PDF** fails due to Pandoc/LaTeX issues:

1. Use **File → Download as → HTML**.
2. Open the `.html` file in your browser.
3. Go to **Print → Save as PDF**.
4. Save it as:

   ```
   reports/Badru_PCA_Report.pdf
   ```

---

## 🧠 Reflection

> *This project helped me understand how PCA can simplify complex, high-dimensional data while preserving interpretability. By visualizing variance and using logistic regression on reduced components, I learned to balance model performance with efficiency and clarity.*

---

## 🏁 Submission Checklist

✅ Notebook runs top-to-bottom without errors
✅ Scree & cumulative plots are present
✅ `k` (number of components) justified with cumulative variance
✅ Logistic regression (optional) implemented successfully
✅ Report saved as `Badru_PCA_Report.pdf`
✅ Repository pushed to GitHub with README and environment file

---

## 🔗 GitHub Repository

[👉 View Project Repository](https://github.com/sahbad/PCA-Project)

---

**End of README**
