# 🎬 Netflix Data Analysis Project

A complete data analysis project on Netflix shows and movies using Python. This project explores trends in content, ratings, genres, and more — visualized using Matplotlib and Seaborn. It's perfect for learning how to clean real-world datasets and extract actionable insights.

---

## 📌 Project Overview

Netflix is one of the largest content platforms globally, offering a massive library of shows and movies. This project aims to analyze Netflix's content dataset to find patterns in:

- Release year trends
- Content type distribution
- Popular genres
- Duration of shows/movies
- Country-wise content availability

---

## 📂 Dataset

- **Source:** [Netflix Dataset on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Content:** Over 6,000 titles including TV Shows and Movies with attributes like:
  - Title
  - Type (Movie/TV Show)
  - Director
  - Cast
  - Country
  - Date added
  - Release year
  - Rating
  - Duration
  - Genre

---

## 🛠️ Tools & Technologies

- **Python 3.x**
- **Jupyter Notebook**
- **Pandas**
- **Matplotlib**
- **Seaborn**

---

## 🧹 Data Cleaning

- Removed duplicates and null values
- Converted date columns to datetime format
- Split and cleaned multiple entries in genre and country fields
- Standardized column formats

---

## 📊 Exploratory Data Analysis (EDA)

### ✅ 1. Content Type Distribution

- Pie chart comparing number of **Movies vs TV Shows**

### 📈 2. Content Added Over the Years

- Line plot of content added by year
- Identify growth trends in content library

### 🌍 3. Top Countries Producing Netflix Content

- Bar plot showing countries with most content
- Highlights U.S., India, U.K., and more

### 🎭 4. Genre Analysis

- Count plot of most common genres
- Word cloud for visual representation (optional)

### ⏱️ 5. Duration Distribution

- Movies: Histogram of duration in minutes
- TV Shows: Number of seasons distribution

---

## 🔍 Insights Generated

- 📌 Netflix has more movies than TV shows
- 📌 Majority of content was added post-2015
- 📌 U.S. dominates content production
- 📌 Drama and Comedy are the most common genres
- 📌 Most movies are 80–120 minutes long

---

## 📈 Sample Visualizations

### Content Type Distribution

![Sample Chart](download.png)

*(Replace with actual graph image if available)*

---

## 🎯 Purpose of the Project

- To practice real-world data cleaning and EDA
- To develop storytelling using data
- To show skills relevant to data analysis freelancing

---

## 🚀 How to Run

1. Clone this repository
2. Open the Jupyter Notebook
3. Run each cell step-by-step
4. Install required libraries if not already installed:
   ```bash
   pip install pandas matplotlib seaborn
