# 🛍️ Mall Customer Segmentation

## 📌 Project Overview

This project performs **customer segmentation** using unsupervised
machine learning techniques on the Mall Customer dataset.\
The goal is to group customers into meaningful segments based on:

-   Annual Income
-   Spending Score

The segmentation helps businesses understand customer behavior and
design targeted marketing strategies.

------------------------------------------------------------------------

## 📂 Dataset

**Dataset:** Mall Customers Dataset (Kaggle)\
**Records:** 200 customers\
**Features Used for Clustering:** - Age - Annual Income (k\$) - Spending
Score (1--100)

------------------------------------------------------------------------

## 🛠 Tools & Libraries

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn

------------------------------------------------------------------------

# 🔎 Methodology

## 1. Data Understanding & Exploration

-   Loaded dataset using Pandas
-   Checked data types and missing values
-   Renamed columns for clarity
-   Performed descriptive statistics
-   Visualized:
    -   Gender distribution
    -   Age distribution
    -   Income distribution
    -   Spending score distribution
    -   Scatter plots for Income vs Spending Score

------------------------------------------------------------------------

## 2. Data Preprocessing

### Feature Scaling
Since clustering algorithms are distance-based, features were
standardized using:
-   StandardScaler
-   Converted features into z-scores
-   Scaled Features: Age, Income, Spending Score

------------------------------------------------------------------------

## 3. Clustering Approaches

### 🔹 K-Means Clustering
Applied K-Means to segment customers.
Steps: 
1. Selected Income and Spending Score 
2. Determined optimal number of clusters 
3. Visualized clusters in 2D

------------------------------------------------------------------------

### 🔹 Determining Optimal K
Two evaluation techniques were used:
#### 📉 Elbow Method
-   Plotted Within-Cluster Sum of Squares (WSS)
-   Identified elbow point at K = 5
#### 📊 Silhouette Score
-   Measured cluster cohesion & separation
-   Highest silhouette score observed at K = 5. 
-   Final Selection: **K = 5 clusters**

------------------------------------------------------------------------

### 🔹 Hierarchical Clustering
-   Applied Ward linkage method
-   Generated dendrogram
-   Compared grouping structure with K-Means

------------------------------------------------------------------------

### 🔹 DBSCAN (Density-Based Clustering)

-   Applied DBSCAN to detect density-based clusters
-   Identified noise points 
-   Compared performance with K-Means 

------------------------------------------------------------------------

## 4. PCA (Dimensionality Reduction)

To handle multi-dimensional visualization:

-   Applied Principal Component Analysis (PCA)
-   Reduced dimensions to 2 principal components
-   Explained variance ≈ 77%
-   Visualized clusters in PC1 vs PC2 space

------------------------------------------------------------------------

## 5. Evaluation

-   Silhouette score calculated on train and test split
-   Verified cluster stability
-   Compared K-Means, Hierarchical, and DBSCAN results, and K-Means outperformed both  
    Hierarchical and DBSCAN

------------------------------------------------------------------------

# 📊 Business Insights

-   High-income high-spending customers are ideal for loyalty programs.
-   High-income low-spending customers can be targeted with personalized
    offers.
-   Low-income high-spending customers respond well to discounts.
-   Segmentation enables strategic marketing and resource allocation.

------------------------------------------------------------------------

# 📈 Key Concepts Covered

-   Unsupervised Learning
-   Clustering
-   K-Means
-   Hierarchical Clustering
-   DBSCAN
-   Elbow Method
-   Silhouette Score
-   PCA
-   Data Scaling
-   Cluster Evaluation

------------------------------------------------------------------------

# 📌 Conclusion

The output of my project is customer segmentation into 5 behavioral clusters based on income and spending score. Each customer is assigned to a segment, and I analyzed the average profile of each cluster to generate actionable marketing strategies.”

From K = 5 clustering:

| Cluster | Segment Type                     | Business Meaning        |
|----------|----------------------------------|-------------------------|
| 0        | Medium Income, Medium Spend      | Regular customers       |
| 1        | High Income, Low Spend           | Upsell opportunity      |
| 2        | Low Income, Low Spend            | Budget customers        |
| 3        | Low Income, High Spend           | Discount-driven         |
| 4        | High Income, High Spend          | Premium customers       |
