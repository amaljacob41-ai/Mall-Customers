Mall Customers Segmentation Using Unsupervised Learning
Project Overview

This project focuses on analyzing customer purchasing behavior using the Mall Customers dataset and applying unsupervised machine learning techniques to identify customer segments.

The project uses DBSCAN (Density-Based Spatial Clustering of Applications with Noise) to group customers based on their Annual Income and Spending Score. It also explores core points, border points, and noise points to understand customer distribution and density.

Dataset
Dataset: Mall Customers
Source: Mall Customers CSV dataset
Number of records: 200
Features used:
Annual Income (k$)
Spending Score (1-100)
Technologies Used
Python
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
Google Colab
Machine Learning Techniques
Exploratory Data Analysis (EDA)
Data Visualization
Feature Scaling using StandardScaler
DBSCAN Clustering
Core, Border, and Noise Point Identification
Epsilon (eps) Parameter Analysis
K-Distance Plot for Optimal Epsilon Selection
Project Workflow
Load and explore the Mall Customers dataset.
Select Annual Income and Spending Score features.
Visualize customer distribution.
Standardize the selected features.
Apply DBSCAN clustering.
Identify core, border, and noise points.
Compare clustering results using different epsilon values.
Generate a K-distance plot to estimate the optimal epsilon.
Objective

The main objective is to identify meaningful customer groups based on income and spending behavior. This analysis can help businesses understand customer patterns and support data-driven marketing strategies.

Conclusion

This project demonstrates how DBSCAN can be applied to real-world customer segmentation problems. It also provides practical experience with density-based clustering, parameter selection, and visualization of unsupervised learning results.
