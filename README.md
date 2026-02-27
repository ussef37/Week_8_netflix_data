# 🎬 Netflix Catalogue Analysis: Trends & Insights

## 📌 Project Overview
This project was conducted as a **Data Analyst** for a major streaming platform. The goal was to perform a deep dive into the Netflix dataset to understand content performance, production trends, and audience segmentation.

This analysis covers the entire analytical pipeline: **Exploration (EDA), Cleaning, Transformation, Visualization, and Insight Generation.** The final dataset is prepared for integration into an interactive **Power BI dashboard.**

---

## 🎯 Project Objectives
* **Explore & Analyze:** Understand the dataset structure and identify patterns using Python and Pandas.
* **Data Quality:** Clean and handle missing values to ensure reliable reporting.
* **Business Insights:** Answer key stakeholder questions regarding content types, ratings, and production countries.
* **Trend Identification:** Analyze the evolution of the catalogue over the last decade (2011–2021).
* **Dashboard Readiness:** Export a structured dataset for future Power BI visualization.

---

## 🛠️ Technical Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

---

## 🗂️ Analytical Workflow

### 1. Exploration (EDA)
Initial assessment of the raw data to identify data types, missing values, and anomalies.
* Check structure (`info()`, `describe()`).
* Identify missing values in critical columns like `director`, `country`, and `rating`.
* Analyze the baseline distribution of Movies vs. TV Shows.

### 2. Cleaning & Preparation
Transformation of raw data into an analysis-ready format:
* **Handling Nulls:** Replaced missing countries/cast with "Unknown".
* **Feature Engineering:** Extracted `year_added`, `month_added`, and `day_added` from the date column.
* **Standardization:** Harmonized duration formats (minutes for movies, seasons for series).
* **Handling Multi-values:** Processed the `country` and `listed_in` columns to allow for per-country and per-genre analysis.

### 3. Business Analysis & Visualizations
Using `Seaborn` and `Matplotlib` to answer business-critical questions:
* **Content Mix:** Proportion of Movies vs. TV Shows.
* **Age Ratings:** Distribution of content by maturity level (`rating`).
* **Geography:** Identification of the top 10 producing countries.
* **Growth Trends:** Year-over-year analysis of content additions from 2011 to 2021.
* **Genre Deep-dive:** Breakdown of the most popular categories on the platform.

---

## 📈 Key Insights
* **Market Strategy:** A clear shift/growth in TV Shows added between 2011 and 2021 was identified.
* **Target Audience:** The majority of Netflix content is geared towards "TV-MA" (Mature Audiences) and "TV-14" (Teens).
* **Global Leaders:** While the US remains the primary producer, India and the UK show significant catalogue presence.

---

## 📂 Project Structure
* `netflix.csv`: The raw dataset.
* `week8_project.ipynb`: The primary Jupyter Notebook containing the Python code and visualizations.
* `README.md`: Project documentation.

---

## 🚀 How to Run
1.  Clone this repository.
2.  Ensure you have Python installed with the necessary libraries:
    ```bash
    pip install pandas matplotlib seaborn
    ```
3.  Open `week8_project.ipynb` in Jupyter or VS Code and run all cells.

---
*Developed as part of the Data Analyst training program.*