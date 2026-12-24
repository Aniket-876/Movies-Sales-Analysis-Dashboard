# 🎬 IMDb Movie Sales & Trends Analysis Dashboard

<p align="center">
  <strong>Turning movie data into box-office, genre, rating and time-trend insights</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/IMDb-Movie%20Analytics-F5C518?style=for-the-badge&logo=imdb&logoColor=black" alt="IMDb Movie Analytics">
  <img src="https://img.shields.io/badge/Dataset-1%2C000%20Movies-2E8B57?style=for-the-badge" alt="1,000 movies">
</p>

## 📌 Project Overview

The **IMDb Movie Sales & Trends Analysis Dashboard** is an interactive Power BI project built to explore movie performance across revenue, genre, IMDb ratings, Metascore, runtime, votes, directors and release years.

The report uses a movie dataset covering **2006–2016** and brings key measures into a set of connected dashboard pages. It helps users compare commercial performance with audience and critic ratings, identify high-revenue titles and genres, and understand how movie releases and performance changed over time.

The dashboard is designed for exploratory analysis: users can filter the report by year, genre and rating-related fields to investigate different segments of the movie dataset.

---

## 🎯 Business Objectives

- Measure overall movie performance using revenue, ratings, runtime and vote-related KPIs.
- Identify genres contributing the most box-office revenue.
- Compare average IMDb ratings and Metascores across genres.
- Find high-revenue movies and examine their IMDb ratings.
- Track yearly changes in revenue, movie releases, runtime and audience ratings.
- Explore relationships between revenue, runtime, rating and audience votes.
- Present the results in an interactive report that supports data-driven exploration.

## 📊 Dashboard at a Glance

The KPI cards in the supplied dashboard screenshots display the following values:

| KPI | Displayed value |
|---|---:|
| Total movies | **1,000** |
| Average IMDb rating | **6.72** |
| Average runtime | **113.17 minutes** |
| Average Metascore | **55.21** |
| Average revenue | **72.34 million** |
| Highest movie revenue | **936.63 million** |
| Unique actors | **996** |
| Total votes cast | **170 million** |
| Total revenue | **72.34K** (as displayed in the report) |

> **Metric note:** The report labels revenue visuals in millions. The total-revenue card is displayed as `72.34K`, while average revenue is displayed as `72.34`. Keep the original report formatting in mind when interpreting these values; confirm the underlying Power BI measure format and currency before using the figures in external financial comparisons.

### Selected observations shown in the dashboard

- **2016** is highlighted as the year with the highest total revenue in the report.
- **Action** is the leading genre by total revenue in the genre comparison.
- **Star Wars: Episode VII – The Force Awakens** is the highest-revenue movie shown, with displayed revenue of **936.63 million**.
- The highest average IMDb rating by genre is approximately **7.3**, shown for Animation and Biography.
- The average runtime varies across release years, with the displayed yearly values ranging roughly from **107 to 121 minutes**.

These are descriptive observations from the displayed dashboard, not causal conclusions.

---

## 🖼️ Dashboard Preview

The screenshots below are included in the `screenshots/` folder of this README pack. Keep that folder next to this README when uploading the project to GitHub.

### 1. Movie Sales Analysis – Main Dashboard

![Movie Sales Analysis Dashboard](screenshots/01-movie-sales-dashboard.png)

The main dashboard presents headline KPIs, highest movie revenue, revenue by genre, genres with high average IMDb ratings, runtime trends, revenue-by-rating analysis, yearly performance and a table of leading movies.

### 2. Movie Overview & Time Trends

![Movie Overview and Time Trends](screenshots/02-movie-overview-time-trends.png)

This page focuses on average IMDb rating over time, yearly runtime patterns, box-office revenue trends, average votes received, annual movie releases and the years with the most releases.

### 3. Main Dashboard – Alternate View

![Movie Sales Dashboard Alternate View](screenshots/03-movie-sales-dashboard-alternate.png)

An additional view of the overview page, showing the KPI layout, year and genre filters, revenue distribution and top-revenue movie table.

### 4. Correlation & Advanced Metrics

![Correlation and Advanced Metrics](screenshots/04-correlation-advanced-metrics.png)

This page compares revenue, average runtime and average rating by year, shows a genre-level scatter plot, explores revenue distribution by rating and compares revenue by year and genre.

### 5. Top Performers & Box Office Insights

![Top Performers and Box Office Insights](screenshots/05-top-performers-box-office.png)

This page highlights top-revenue movies with IMDb ratings, revenue progression across leading titles, directors by total revenue, movies with the most votes and additional summary KPIs.

### 6. Genre & Rating Analysis

![Genre and Rating Analysis](screenshots/06-genre-rating-analysis.webp)

This page explores movie distribution by genre, votes and revenue by genre, average IMDb ratings by genre and average Metascore by genre. Genre filters support focused comparisons.

---

## 🔍 Analysis Areas

### 1. Movie Performance Overview
- Total movie count and average IMDb rating.
- Average runtime and average Metascore.
- Average and total revenue indicators.
- Highest-revenue movie and top-performing titles.

### 2. Genre Analysis
- Total revenue by genre.
- Distribution of movies across genres.
- Audience votes by genre.
- Average IMDb rating by genre.
- Average Metascore by genre.

### 3. Year-wise Trends
- Total box-office revenue by release year.
- Average IMDb rating by year.
- Average runtime by year.
- Number of movies released each year.
- Average number of votes received per year.
- Identification of years with the highest movie releases and revenue.

### 4. Revenue & Rating Analysis
- Revenue distribution across IMDb ratings.
- Top-revenue movies alongside their IMDb ratings.
- Comparison of high-revenue titles and audience ratings.
- Revenue progression among selected top movies.

### 5. Director & Actor Analysis
- Directors ranked by total movie revenue.
- Movies ranked by audience votes.
- Unique actor count as a portfolio-level KPI.

### 6. Correlation & Advanced Metrics
- Genre-level comparison of runtime and revenue.
- Comparison of yearly revenue, runtime and rating.
- Revenue trends split by genre and year.

---

## 🧰 Tools & Technologies

| Tool / Technology | Usage |
|---|---|
| **Microsoft Power BI** | Interactive dashboard development and report navigation |
| **Power Query** | Data import and transformation |
| **DAX** | KPI and analytical measure calculations |
| **Microsoft Excel / CSV** | Dataset inspection and data handling |
| **Python (Pandas)** | Data cleaning / preparation, as documented for the project |

---

## 🔄 Project Workflow

```text
IMDb Movie Dataset (CSV)
          |
          v
Data Understanding & Inspection
          |
          v
Data Cleaning and Preparation
          |
          v
Load Data into Power BI
          |
          v
Create Measures and KPI Cards
          |
          v
Build Genre, Rating and Time-Trend Visuals
          |
          v
Add Filters and Interactive Report Pages
          |
          v
Explore Movie Performance and Business Insights
```

## 🗂️ Dataset

**Dataset file:** `IMDB-Movie-Data.csv`

The repository includes the movie dataset used for the analysis. The project explores fields commonly represented in the file, including:

| Field | Description |
|---|---|
| `Title` | Movie title |
| `Genre` | Genre classification |
| `Director` | Movie director |
| `Actors` | Cast information |
| `Year` | Release year |
| `Runtime (Minutes)` | Movie runtime |
| `Rating` | IMDb user rating |
| `Votes` | Number of audience votes |
| `Revenue (Millions)` | Revenue value in millions, as represented in the dataset |
| `Metascore` | Critic score |

The dataset also contains descriptive movie information. Check the original dataset documentation and licensing terms before redistributing the raw data.

---

## ⚙️ How to Use the Dashboard

1. Download or clone this repository.
2. Open `Movie Sales Analysis MN.pbix` using **Microsoft Power BI Desktop**.
3. Allow Power BI to locate the `IMDB-Movie-Data.csv` source file. If prompted, update the file path through **Transform Data → Data source settings**.
4. Refresh the data if required.
5. Use the Year and Genre filters, chart selections and report interactions to explore the results.
6. Navigate between report pages to compare movie, genre and time-based performance.

### Clone the repository

```bash
git clone https://github.com/Aniket-876/Movies-Sales-Analysis-Dashboard.git
cd Movies-Sales-Analysis-Dashboard
```

## 💡 Key Takeaways

- Revenue, ratings, runtime and votes provide complementary perspectives on movie performance.
- Action contributes the largest total revenue among the genres shown in the report.
- High revenue and high IMDb rating are different performance dimensions; a movie's commercial success should not be treated as a direct measure of audience rating.
- Year-wise analysis makes changes in movie releases, revenue, ratings and runtime easier to compare.
- Genre-level comparisons help reveal differences in audience engagement and commercial performance.

---

## 🚀 Future Enhancements

- Add a clearly documented revenue currency and consistent unit formatting across all KPI cards.
- Include tooltips with movie, genre and year details.
- Add a dedicated analysis of budget, profit and return on investment if reliable budget data is available.
- Include data-quality checks for missing revenue, rating and Metascore values.
- Add a documented data dictionary and refresh instructions.
- Publish a view-only dashboard link, if an appropriate hosting option is available.

## 👨‍💻 Author

**Aniket Chaudhari**  
B.Tech – Computer Science and Engineering  
Data Analytics | Power BI | SQL | Python

- **GitHub:** [Aniket-876](https://github.com/Aniket-876)
- **Project Repository:** [Movies-Sales-Analysis-Dashboard](https://github.com/Aniket-876/Movies-Sales-Analysis-Dashboard)
- **Email:** [aniketchaudhari6985@gmail.com](mailto:aniketchaudhari6985@gmail.com)

---

<p align="center">
  <strong>Exploring Movie Data · Understanding Box Office Trends · Turning Data into Insights</strong>
</p>
