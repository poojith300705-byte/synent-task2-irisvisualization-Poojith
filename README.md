# 🌸 Synent Task 2 — Iris Data Visualization

**Synent Technologies — Data Science Internship Program**
**Level:** Basic | **Task:** 2 — Data Visualization

## 📌 Problem Statement
Explore the classic Iris flower dataset and build clear, meaningful visualizations
(bar charts, histograms, scatter plots, and feature comparisons) that reveal how
the three species — *setosa*, *versicolor*, and *virginica* — differ across four
measurements: sepal length, sepal width, petal length, and petal width.

## 📂 Dataset Details
- **Name:** Iris Dataset
- **Source:** Bundled with `scikit-learn` (`sklearn.datasets.load_iris`) — the same
  150-row, 3-species dataset commonly distributed on Kaggle and UCI.
- **Rows:** 150 | **Features:** 4 numeric + species label
- A clean CSV copy is included at `data/iris.csv`.

## 🛠️ Approach
1. Loaded the dataset and saved a clean CSV copy.
2. Checked for missing values, duplicates, and data types (none found — clean reference dataset).
3. Computed summary statistics and class balance.
4. Built visualizations:
   - Bar chart of average feature values per species
   - Histograms of each feature's distribution, split by species
   - Scatter plot of petal length vs. petal width
   - Pairplot and correlation heatmap for full feature comparison
   - Boxplots showing spread and outliers per species

## 📊 Results / Key Insights
- Petal length and petal width are by far the most discriminative features —
  *setosa* separates cleanly from the other two species on petal length alone.
- Petal length and petal width are strongly correlated (~0.96).
- *Versicolor* and *virginica* overlap somewhat on sepal measurements but remain
  largely separable once petal features are included.
- Sepal width is the weakest standalone predictor of species.

## 🚀 How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook notebooks/iris_visualization.ipynb
```
Or open directly in VS Code with the Jupyter / Python extension installed.

## 📁 Project Structure
```
task2_iris_visualization/
├── data/
│   └── iris.csv
├── notebooks/
│   └── iris_visualization.ipynb
├── requirements.txt
└── README.md
```

---
*Submitted as part of the Synent Technologies Data Science Internship.*
