# Ozone Pollution Data Analysis and Clustering

This project investigates an ozone dataset containing 300 observations of atmospheric and pollutant measurements, such as sulfur dioxide, nitrogen oxides, wind speed, temperature, humidity, and particulate matter. The goal of this project is to explore the data, reduce its dimensionality, and identify underlying patterns that distinguish high vs. low ozone levels.

## Key Features
- **Data Preprocessing**
  - Cleaned and standardized environmental variables
  - Removed irrelevant features (e.g., precipitation)
- **Exploratory Data Analysis (EDA)**
  - Visualized pollutant distributions and relationships
  - Examined ozone level frequencies
- **Principal Component Analysis (PCA)**
  - Reduced feature space while preserving variance
  - Interpreted eigenvalues and variance explained by components
- **Clustering (K-Means)**
  - Applied unsupervised clustering (k=2) to separate high vs. low ozone groups
  - Compared cluster assignments with actual ozone levels

## Technologies
- Python
- Jupyter Notebook
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## Results
- PCA successfully reduced data dimensionality while retaining key variance.
- K-Means clustering captured meaningful separation between high and low ozone categories, demonstrating the potential for unsupervised techniques in air quality analysis.

## How to Run
1. Clone this repository and open the notebook:
   ```bash
   jupyter notebook Ozone_Pollution_Classification_Project.ipynb
