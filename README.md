# Songs-Cohorts-ML
Songs Cohort ML Project - This project applies exploratory data analysis and unsupervised machine learning to Spotify audio features of Rolling Stones songs. By using PCA, t-SNE, and K-Means clustering, songs are grouped into meaningful cohorts based on musical similarity to support better music recommendations.

# 🎵 Creating Cohorts of Songs using Machine Learning (Spotify Data)

## 📌 Project Overview
Personalized recommendations are central to modern streaming platforms like Spotify. This project aims to create **cohorts (clusters) of similar songs** using audio features provided by Spotify’s API.  

Using all Rolling Stones songs available on Spotify, we apply **exploratory data analysis (EDA)** and **unsupervised machine learning techniques** to understand what factors define groups of similar songs and how popularity relates to musical characteristics.

---

## 🎯 Problem Objective
The objective of this project is to:
- Explore and understand Spotify audio features
- Identify patterns that influence song popularity
- Create meaningful clusters of songs based on musical similarity
- Interpret each cluster to support better song recommendations

---

## Files Uploaded 
- Problem Statement : Explains the problem statement of the project
- README.md : Gives the Detailed description of the project
- Song Cohorts.ipynb : The python code
- rolling_stones_spotify.csv : Dataset of the project

---

## 📂 Dataset Description
The dataset contains Spotify API information for Rolling Stones songs.  
Each song has a unique Spotify ID.

### Key Features
- **Audio Characteristics:**  
  `acousticness`, `danceability`, `energy`, `instrumentalness`, `liveness`,  
  `speechiness`, `tempo`, `valence`, `loudness`
- **Metadata:**  
  `name`, `album`, `release_date`, `track_number`, `duration_ms`
- **Popularity:**  
  `popularity` (0–100 scale)

---

## 🛠️ Tools & Libraries Used
- VS Code : Used for writing the Python program
- Pandas & NumPy – Data manipulation & analysis
- Matplotlib & Seaborn – Data visualization
- Scikit-learn – preprocessing, PCA, t-SNE, clustering

---

## 🔍 Step 1: Data Inspection & Cleaning
- Removed duplicate records
- Checked for duplicate Spotify IDs
- Handled missing values using **median imputation**
- Converted `release_date` to datetime format
- Treated outliers and validated ranges for tempo, loudness, and duration

---

## 🔧 Step 2: Feature Engineering
- Converted `duration_ms` → `duration_s`
- Extracted `release_year` from release date
- Created positive loudness (`loudness_pos`) for easier interpretation
- Bucketed popularity into:
  - Low
  - Medium
  - High
  - Top

---

## 📊 Step 3: Exploratory Data Analysis (EDA)

### Album Recommendation Analysis
- Identified **top two albums** with the highest number of popular songs
- Visualized album-wise popular track counts

### Feature Analysis
- Distribution analysis for danceability, energy, valence, acousticness, etc.
- Correlation heatmap to understand relationships between features
- Scatter plots to analyze how popularity relates to musical attributes

### Popularity Trends Over Time
- Studied average popularity by release year
- Observed how musical success evolved across decades

---

## 📉 Step 4: Dimensionality Reduction

### PCA (Principal Component Analysis)
- Reduced high-dimensional feature space
- Explained variance analysis showed most information captured in fewer components
- Helped remove multicollinearity and noise

### t-SNE
- Used for **2D visualization**
- Clearly displayed natural groupings of songs
- Colored by popularity buckets for better interpretability

> **Insight:**  
> Dimensionality reduction is crucial for clustering performance, visualization clarity, and computational efficiency.

---

## 🤖 Step 5: Cluster Analysis

### Determining Optimal Clusters
- **Elbow Method** (Inertia)
- **Silhouette Score**
- Optimal `k` chosen based on maximum silhouette score

### Clustering Algorithms Used
- **K-Means Clustering** (primary)
- **Agglomerative Hierarchical Clustering** (comparison)

---

## 🧩 Cluster Interpretation
Each cluster represents a distinct type of song profile:

Examples:
- **Cluster 0:** High-energy, fast-tempo, upbeat rock songs  
- **Cluster 1:** Acoustic, low-energy, emotionally calm tracks  
- **Cluster 2:** Moderately popular, balanced danceability and valence  
- **Cluster 3:** Live-performance songs with high liveness and loudness  

Cluster centroids were analyzed in the original feature space to clearly define each cohort.

---

## ⭐ Key Insights
- Popular songs tend to have **higher energy and danceability**
- Acoustic and instrumental tracks cluster separately
- Live recordings form distinct cohorts due to high liveness
- Popularity alone does not define similarity — audio features play a major role

---

## 🚀 Conclusion
This project demonstrates how unsupervised machine learning can uncover hidden structures in music data. By clustering songs based on audio features, we can:
- Improve recommendation systems
- Understand musical styles and evolution
- Enhance user engagement through personalization

---

## 📌 Future Enhancements
- Include multiple artists for broader insights
- Add lyrics-based NLP features
- Experiment with DBSCAN or Gaussian Mixture Models
- Integrate user listening behavior for hybrid recommendations

---

## 👤 Author
**Prakhar Srivastava**  
Aspiring Data Scientist & Business Analyst | Machine Learning, Deep Learning & Generative AI Enthusiast 
