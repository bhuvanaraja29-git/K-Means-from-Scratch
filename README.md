# K-Means Clustering from Scratch

## Project Overview
This project implements the K-Means clustering algorithm from scratch using Python to understand its internal working without relying entirely on pre-built ML models.

## Dataset
A synthetic dataset is generated using sklearn's make_blobs function with well-separated clusters to ensure meaningful clustering.

## Methodology
1. Randomly initialize cluster centroids.
2. Assign each data point to the nearest centroid using Euclidean distance.
3. Recalculate centroids as the mean of assigned points.
4. Repeat the process until convergence.

## Evaluation
- Elbow Method is used to determine the optimal number of clusters.
- Silhouette Score is used to validate cluster quality.

## Tools & Libraries
- Python
- NumPy
- Matplotlib
- Scikit-learn (for dataset generation and evaluation only)

## Outcome
The project demonstrates a clear understanding of unsupervised learning and clustering concepts.
