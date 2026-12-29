# Discovering Hidden Groups in Palestinian Food Markets

### A Clustering Analysis of WFP Food Price Data

**Course:** Knowledge Discovery II  
**Instructor:** Dr. Esraa Ahmed Ferwana

## Project Overview

This project aims to discover natural groups of food commodities and markets in Palestine based on their price levels, price volatility, and price changes over time.

We use publicly available food price data from the World Food Programme (WFP), published through the Humanitarian Data Exchange (HDX).

The goal is to identify stable and fragile price behavior patterns that may help humanitarian organizations and policymakers better understand market conditions.

## Dataset

- Source: WFP Food Prices for State of Palestine.
- Platform: Humanitarian Data Exchange (HDX).
- Number of objects: 1,074.
- Number of columns: 25.
- Unit of analysis: Commodity × Market × 3-year period.

## Methodology

1. Data cleaning and feature engineering.
2. Feature selection, transformation, and scaling.
3. Principal Component Analysis (PCA).
4. Clustering using K-Means, Hierarchical Clustering, and DBSCAN.
5. Validation using Silhouette Score and Davies-Bouldin Index.
6. Cluster interpretation and visualization.

## Repository Structure

- `data/`: Processed dataset.
- `notebooks/`: Project Jupyter notebooks.
- `figures/`: Visualizations and plots.
- `reports/`: Final report and data card.

## Team Members

- Faten J. A. Safi
- Hala E. H. Alrantisi


## How to Run

1. Clone this repository.
2. Install the required dependencies using `requirements.txt`.
3. Open the notebooks in Jupyter.
4. Run the notebooks in numerical order.

## Data Source

World Food Programme – Food Prices for State of Palestine, available through HDX.

## Ethics

Only clean aggregated data is shared in this repository. Raw downloaded data is not published.
