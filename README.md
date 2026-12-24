# 🎬 IMDb Movie Sales & Trends Analysis Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

A comprehensive data analysis and visualization project focused on exploring revenue, ratings, runtime, and overall box office performance across the **IMDb Top 1,000 Movies (2006–2016)**. This project combines **Python (Pandas, Matplotlib)** for Exploratory Data Analysis (EDA) and data cleaning with an interactive **Power BI** dashboard for business intelligence storytelling.

---

## 📊 Dashboard Preview

![Movie Sales Analysis Dashboard](REPLACE_WITH_YOUR_DASHBOARD_IMAGE_LINK)

> **Tip:** Replace `REPLACE_WITH_YOUR_DASHBOARD_IMAGE_LINK` above with the direct link to your uploaded dashboard screenshot.

---

## 📌 Executive Summary & KPIs

From the processed dataset of 1,000 movies spanning 2006 to 2016, the dashboard highlights the following headline metrics:

| Metric | Value |
| :--- | :---: |
| **Total Movies Analyzed** | `1,000` |
| **Average Revenue (Millions)** | `$72.34M` |
| **Average Runtime** | `113.17 min` |
| **Average Metascore** | `55.21` |

---

## 🚀 Key Features

- **Revenue Analysis:** Tracks gross box office earnings, revenue distribution, and performance across genres and release years.
- **Rating Correlations:** Examines the relationship between IMDb ratings, Metascores, and commercial box office success.
- **Temporal Trends:** Analyzes year-over-year growth and release trends from 2006 through 2016.
- **Interactive Filtering:** Dynamic slicers for **Genre**, **Year**, and **Director** to drill down into specific segments.
- **Top-10 Progress Tracking:** Compares overall revenue contribution from all movies against top-performing titles.

---

## 💡 Key Insights

- **Budget vs. Ratings:** High-budget productions do not consistently translate into higher critical ratings or IMDb scores.
- **Genre Consistency:** Genres such as **Sci-Fi** and **Adventure** demonstrate **40% higher revenue consistency** compared to other categories.
- **Data Quality:** Handling missing values and outliers during pre-processing ensured **95%+ data accuracy** prior to visualization.

---

## 🗂️ Repository Structure

```text
Movies-Sales-Analysis-Dashboard/
├── IMDB-Movie-Data.csv              # Raw/processed IMDb dataset (2006–2016, 1,000 movies)
├── Movie Sales Analysis MN.pbix     # Interactive Power BI dashboard file
└── README.md                        # Project documentation
