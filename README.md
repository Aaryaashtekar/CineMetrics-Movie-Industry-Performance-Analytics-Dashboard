# CineMetrics – Movie Industry Performance & Analytics Dashboard

## Project Overview

CineMetrics is an interactive Power BI dashboard developed to analyse movie industry performance using the TMDB 5000 Movies dataset.

The project focuses on analysing movie revenue, budget, profitability, audience ratings, genres, production companies, directors and production countries through interactive visualisations.

## Project Objectives

- Analyse overall movie industry performance.
- Compare movie revenue and production budgets.
- Identify profitable and loss-making movies.
- Understand genre-wise movie performance.
- Analyse audience ratings and movie popularity.
- Evaluate production companies and directors based on revenue.
- Explore movie production trends across years and countries.

## Dataset

This project uses the **TMDB 5000 Movie Metadata dataset**.

The dataset contains two CSV files:

- `tmdb_5000_movies.csv` – Movie details, including budget, revenue, genres, popularity, ratings and release dates.
- `tmdb_5000_credits.csv` – Cast and crew information, including directors.

Source: [TMDB 5000 Movie Dataset – Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

## Dashboard Pages

### 1. Executive Overview

Provides an overview of movie industry performance through key performance indicators and visualisations.

**Key metrics:**
- Total Movies
- Total Revenue
- Total Budget
- Average Rating
- Total Estimated Profit
- Return on Investment (ROI %)

**Visualisations:**
- Revenue vs Budget by Year
- Top 10 Movies by Revenue
- Movie Releases by Year
- Movie Profitability Distribution

### 2. Genre & Audience Analysis

Explores movie genres and audience engagement.

**Visualisations:**
- Movies by Genre
- Revenue by Genre
- Average Rating by Genre
- Popularity vs Audience Rating
- Genre Trends Over Time
- Runtime Distribution

### 3. Production & Talent Analysis

Analyses the contribution of production companies, directors and countries.

**Visualisations:**
- Total Production Companies
- Total Directors
- Total Production Countries
- Top 10 Production Companies by Revenue
- Top 10 Directors by Revenue
- Production Country Analysis

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and data visualisation.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Measures, calculated columns and KPI calculations.
- **Data Modelling** – Fact, dimension and bridge tables.
- **CSV** – Source data format.

## Data Preparation & Modelling

The project involved:

1. Importing movie metadata and credits datasets.
2. Cleaning and transforming data using Power Query.
3. Handling missing values and treating zero budget/revenue values as missing for relevant financial calculations.
4. Extracting genres, production companies and countries from JSON-formatted columns.
5. Extracting director information from crew data.
6. Creating dimension and bridge tables to support analytical relationships.
7. Developing DAX measures for revenue, budget, estimated profit, ROI, movie counts and average ratings.

## Key DAX Measures

Some of the important calculations include:

- Total Movies
- Total Revenue
- Total Budget
- Average Rating
- Total Estimated Profit
- ROI %
- Movies by Genre
- Revenue by Genre
- Movies by Company
- Revenue by Company
- Movies by Director
- Revenue by Director

## Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and transformation.
- Working with JSON-formatted data in Power Query.
- Building relationships between fact, dimension and bridge tables.
- Writing DAX measures and calculated columns.
- Designing interactive dashboards.
- Analysing business metrics and presenting data-driven insights.

## Project Files

```text
CineMetrics-PowerBI-Dashboard/
│
├── Dashboard_Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Genre_Audience_Analysis.png
│   └── 03_Production_Talent_Analysis.png
│
├── CineMetrics.pbix
│
└── README.md
```

*The project files listed above should be uploaded to the repository as they become available.*

## Disclaimer

This project is created for educational and portfolio purposes using publicly available movie metadata. Revenue, budget and ROI calculations are based on the values provided in the dataset and should not be interpreted as audited financial information.

## Author

**Aarya Ashtekar**

Computer Engineering Graduate | Aspiring Data Analyst

**Skills:** Power BI | SQL | Python | Data Analytics | Data Visualization