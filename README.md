# Uber_Hotzones_NYC

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Machine Learning](https://img.shields.io/badge/ML-Clustering-orange.svg)
![Plotly](https://img.shields.io/badge/Visualization-Plotly-brightgreen.svg)

## 📌 Project Overview
Uber's research shows that users accept a waiting time of 5-7 minutes; beyond that, cancellation rates spike. A major pain point is the spatial mismatch between driver locations and real-time user demand.

This project leverages historical Uber pickup data in New York City to identify **"Hot-zones"**. By using unsupervised learning, we aim to recommend high-demand areas to drivers at any given time of the week, optimizing pickup efficiency.

## 🎯 Objectives
* **Data Processing:** Clean and feature-engineer temporal data from Uber trip records.
* **Clustering Analysis:** Compare **K-Means** (centroid-based) and **DBSCAN** (density-based) algorithms.
* **Interactive Dashboard:** Visualize dynamic hot-zones using Mapbox and Plotly.

## 📊 Comparative Analysis: K-Means vs. DBSCAN

| Feature | K-Means | DBSCAN |
| :--- | :--- | :--- |
| **Geometry** | Forces circular clusters around centroids. | Detects clusters of any shape based on density. |
| **Noise Handling** | Sensitive to outliers; forces every point into a cluster. | **Excellent.** Identifies and ignores isolated points (noise). |
| **Input** | Requires $k$ (number of clusters) to be predefined. | Automatically detects the number of clusters. |
| **Use Case** | General territory partitioning. | Precise identification of high-traffic urban hubs. |

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, Scikit-Learn, NumPy
* **Visualization:** Plotly Express (Mapbox API)

## 🚀 Getting Started
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/Uber_Hotzones_NYC.git](https://github.com/YOUR_USERNAME/Uber_Hotzones_NYC.git)
