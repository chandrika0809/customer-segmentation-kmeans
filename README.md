# 🛒 Customer Segmentation Using K-Means Clustering

## Overview

Customer Segmentation Using K-Means Clustering is an unsupervised machine learning project that groups wholesale customers into distinct clusters based on their annual spending behavior across multiple product categories.

The project applies data preprocessing, exploratory data analysis (EDA), feature scaling, clustering techniques, and cluster evaluation methods to identify meaningful customer segments that can help businesses improve marketing strategies, inventory planning, and customer relationship management.

The core algorithm used in this project is K-Means Clustering, one of the most widely used unsupervised learning algorithms for pattern discovery and customer analytics.

---

#  Problem Statement

Businesses often struggle to understand customer purchasing behavior due to large volumes of transactional data and varying spending patterns.

Without proper segmentation, companies face challenges such as:

* Ineffective marketing campaigns
* Poor customer targeting
* Inventory mismanagement
* Reduced customer retention
* Lack of personalized business strategies

This project addresses these challenges by building a machine learning-based customer segmentation system capable of grouping customers with similar purchasing behaviors into meaningful clusters.

---

#  Project Workflow

Wholesale Customer Dataset
↓
Data Cleaning & Preprocessing
↓
Exploratory Data Analysis (EDA)
↓
Feature Scaling using StandardScaler
↓
Optimal Cluster Detection (Elbow Method)
↓
K-Means Clustering Model
↓
Cluster Evaluation (Silhouette Score)
↓
Customer Segment Visualization & Insights

---

#  Machine Learning Technique

## K-Means Clustering

K-Means is an unsupervised learning algorithm that partitions data into K distinct clusters based on similarity.

The algorithm works by:

1. Selecting K initial centroids
2. Assigning data points to the nearest centroid
3. Updating centroid positions iteratively
4. Repeating the process until convergence

The model groups customers with similar purchasing behavior.

---

#  Dataset Features

The dataset contains annual spending information of wholesale customers across various product categories.

| Feature          | Description                                      |
| ---------------- | ------------------------------------------------ |
| Channel          | Customer channel type                            |
| Region           | Geographic region                                |
| Fresh            | Annual spending on fresh products                |
| Milk             | Annual spending on milk products                 |
| Grocery          | Annual spending on grocery products              |
| Frozen           | Annual spending on frozen products               |
| Detergents_Paper | Annual spending on detergents and paper products |
| Delicassen       | Annual spending on delicatessen products         |

---

#  Data Preprocessing Pipeline

Before clustering, the dataset undergoes several preprocessing steps:

## 1. Data Cleaning

* Checked for missing values
* Verified dataset consistency
* Removed unnecessary formatting issues

## 2. Exploratory Data Analysis (EDA)

* Distribution analysis
* Correlation heatmaps
* Feature relationship visualization
* Spending pattern analysis

## 3. Feature Scaling

Standardization was applied using `StandardScaler` to normalize feature ranges and improve clustering performance.

---

#  Optimal Cluster Selection

## Elbow Method

The Elbow Method was used to determine the optimal number of clusters by analyzing Within-Cluster Sum of Squares (WCSS).

The optimal value of K was selected where the curve showed a noticeable elbow point.

---

#  Cluster Evaluation

## Silhouette Score

The clustering performance was evaluated using the Silhouette Score.

The model achieved a moderate silhouette score, indicating reasonably well-separated customer clusters with some overlap in purchasing behavior.

---

#  Customer Segments

The K-Means algorithm segmented customers into multiple meaningful groups based on purchasing patterns.

### Example Segment Insights

* Cluster 0 → Customers with balanced purchasing behavior
* Cluster 1 → High grocery and detergent spending customers
* Cluster 2 → Low-volume customers with minimal spending
* Cluster 3 → High-value wholesale buyers with bulk purchasing patterns

These segments can help businesses:

 Improve targeted marketing
 Personalize customer engagement
 Optimize inventory planning
 Identify high-value customer groups
 Improve business decision-making

---

#  Installation

## Clone the Repository

```bash
git clone <your-github-repo-link>
cd <project-folder>
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

#  Run the Project

## Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook file and run all cells sequentially.

---

#  Requirements

```txt
pandas
numpy
matplotlib
seaborn
plotly
scikit-learn
```

---

#  Results

| Method             | Purpose                             |
| ------------------ | ----------------------------------- |
| Elbow Method       | Determined optimal cluster count    |
| K-Means Clustering | Grouped customers into segments     |
| Silhouette Score   | Evaluated cluster quality           |
| Data Visualization | Analyzed customer behavior patterns |

The project successfully identified meaningful customer groups based on spending behavior across product categories.

---

# Key Findings

* Feature scaling significantly improved clustering performance.
* The Elbow Method effectively identified the optimal number of customer clusters.
* Silhouette Score confirmed moderate cluster separation.
* Customer spending behavior showed clear purchasing patterns across product categories.
* K-Means clustering successfully segmented customers into actionable business groups.

---

#  Future Scope

* Deploy the project as an interactive dashboard using Streamlit
* Apply PCA for advanced cluster visualization
* Compare clustering algorithms such as DBSCAN and Hierarchical Clustering
* Integrate real-world transactional datasets
* Build recommendation systems based on customer segments
* Add automated business insight generation
* Use deep learning-based clustering approaches for large-scale customer analytics

