# QA 4 (Unit 4): Clustering Implementation and Visualization

| | |
|---|---|
| **Name** | Monica R |
| **Class** | 2nd MSIC |
| **Reg No** | 25MSIC103 |
| **Topic** | K-Means & DBSCAN Clustering |
| **Dataset** | Synthetic Customer Data (350 records) |

---

## 📁 Repository Structure

```
qa4-clustering/
│
├── clustering_qa4.ipynb          # Jupyter Notebook (K-Means + DBSCAN + Visualization)
├── clustering_explanation.docx   # Word document explaining all steps & analysis
└── README.md                     # This file
```

---

## 📌 What is Clustering?

Clustering is an **unsupervised learning** technique that groups similar data points without using predefined labels. Two major algorithms are compared in this assignment:

| Algorithm | Type | Key Idea |
|---|---|---|
| **K-Means** | Centroid-based | Minimize distance from each point to its cluster centroid |
| **DBSCAN** | Density-based | Group points in dense regions; mark sparse points as noise |

---

## 🗂️ Dataset

Synthetic customer dataset with 350 records and 2 features:

| Feature | Description | Range |
|---|---|---|
| `Annual_Spend_K` | Annual spending in thousands of dollars | 10 – 100 K$ |
| `Visit_Frequency` | Number of store visits per year | 5 – 50 |

Dataset structure includes 3 dense blobs, 1 crescent-shaped cluster, and 20 noise points.

---

## 📓 Notebook Overview (`clustering_qa4.ipynb`)

### Step 1 — Dataset Generation & Exploration
- Synthetic customer data using `make_blobs` + crescent + noise
- Feature scaling to meaningful domain (spend, visits)
- Raw data visualization

### Step 2 — Preprocessing
- `StandardScaler` applied (required for distance-based algorithms)

### Step 3 — K-Means Clustering
```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

# Elbow Method to find optimal k
for k in range(2, 9):
    km = KMeans(n_clusters=k, random_state=42, n_init=10)
    labels = km.fit_predict(X_scaled)
    print(k, silhouette_score(X_scaled, labels))

# Fit with k=4
kmeans = KMeans(n_clusters=4, random_state=42, n_init=10)
km_labels = kmeans.fit_predict(X_scaled)
```

### Step 4 — DBSCAN Clustering
```python
from sklearn.cluster import DBSCAN

dbscan = DBSCAN(eps=0.4, min_samples=5)
db_labels = dbscan.fit_predict(X_scaled)
# Points labelled -1 are noise
```

### Step 5 — Side-by-Side Visualization
- 2D scatter plots with colour-coded clusters
- Centroids marked for K-Means
- Noise points marked with ✕ for DBSCAN

### Step 6 — Metrics Comparison
- Silhouette Score, Davies-Bouldin Score, Inertia
- Cluster size distribution bar charts

### Step 7 — Business Insights
- Customer segment profiles from K-Means clusters

---

## 📊 Results

### K-Means (k=4)

| Cluster | Segment | Size | Avg Spend | Avg Visits |
|---|---|---|---|---|
| 1 | Budget Visitors | 92 | ~22 K$ | ~10/yr |
| 2 | Mid Spenders | 93 | ~58 K$ | ~28/yr |
| 3 | High Frequency | 129 | ~48 K$ | ~45/yr |
| 4 | Premium | 36 | ~85 K$ | ~35/yr |

### DBSCAN (ε=0.4, min_samples=5)

| Label | Type | Size |
|---|---|---|
| Cluster 1 | Dense core | 90 |
| Cluster 2 | Dense core (merged) | 246 |
| -1 (Noise) | Outliers | 14 |

---

## 📈 Algorithm Comparison

| Metric | K-Means | DBSCAN |
|---|---|---|
| Clusters found | 4 | 2 |
| Silhouette Score ↑ | **0.6230 ✅** | 0.3469 |
| Davies-Bouldin ↓ | **0.5413 ✅** | 1.2847 |
| Noise detection | ❌ None | ✅ 14 outliers |
| Needs k upfront | YES | NO |
| Shape assumption | Spherical | Any shape |

### ✅ Winner: K-Means (for this dataset)
K-Means achieved a higher Silhouette Score (0.623 vs 0.347) because the data contains compact, roughly spherical blobs — the ideal shape for K-Means. DBSCAN merged multiple segments into one large cluster due to overlapping densities.

### When DBSCAN is better:
- Ring-shaped or crescent-shaped clusters
- Significant noise/outliers in data
- Unknown number of clusters
- Geospatial or irregularly distributed data

---

## ⚙️ How to Run

### Requirements

```bash
pip install scikit-learn matplotlib numpy pandas seaborn jupyter
```

### Run the Notebook

```bash
jupyter notebook clustering_qa4.ipynb
```

---

## 📄 Word Document

`clustering_explanation.docx` contains:

- Introduction to clustering concepts
- Step-by-step explanation of K-Means (with objective function)
- Step-by-step explanation of DBSCAN (core/border/noise concepts)
- Elbow method & parameter selection
- All 3 visualizations embedded
- Full metrics comparison table
- Business insights from cluster profiles
- Analysis: which algorithm performed better and why

---

*QA 4 — Unit 4  |  2nd MSIC  |  Monica R  |  Reg No: 25MSIC103*
