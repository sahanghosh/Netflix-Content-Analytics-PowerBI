# Netflix Content Analytics | Power BI

## Project Overview

This project explores a Netflix-themed content dataset using Microsoft Power BI. The interactive report analyzes content distribution, release patterns, content additions, genres, ratings, duration and geographical distribution across three report pages.

## Dashboard Pages

### 1. Netflix Overview Analytics

- Total titles, movies, TV shows, countries and genres
- Movie versus TV show distribution
- Content additions by year and release-year distribution
- Rating categories and average durations

![Overview](Screenshots/Overview.png)

### 2. Genre Analysis

- Titles by genre and genre distribution
- Movie and TV show comparison by genre
- Genre-level summary table

![Genre Analysis](Screenshots/Genre_Analysis.png)

### 3. Country Analysis

- Titles by country and country distribution
- Movie and TV show comparison by country
- Country-level summary table

![Country Analysis](Screenshots/Country_Analysis.png)

The report includes year, country and genre slicers, as well as page navigation.

## Project Objectives

- Compare the distribution of movies and TV shows.
- Analyze content additions over time and release-year patterns.
- Identify the most represented genres and countries.
- Explore rating categories and average content duration.
- Enable interactive exploration through slicers and report navigation.

## Dataset

| Attribute | Details |
|---|---|
| File | `Netflix_Analytics_DS.xlsx` |
| Total titles | 1,200 |
| Columns | 12 |
| Movies | 808 |
| TV shows | 392 |
| Known countries | 14 |
| Distinct genre labels | 16 |
| Content addition years | 2015–2025 |

The dataset contains `show_id`, `title`, `type`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in` and `description`.

**Data source:** Supplied Excel dataset; original source and redistribution permissions have not been confirmed. This is a Netflix-themed portfolio project, not an official Netflix analysis. Findings apply only to the supplied dataset.

## Tools and Technologies

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Data modelling and interactive data visualization

## Data Model

The report uses the following tables:

| Table | Purpose |
|---|---|
| `Netflix_Content` | Main content dataset |
| `Bridge_Country` | Country-level analysis |
| `Bridge_Genres` | Genre-level analysis |
| `Dim_date` | Date-based analysis |
| `All Measures` | Centralized analytical measures |

Bridge tables support analysis of content associated with multiple genres or countries.

<!-- Optional: add a model-view screenshot when available. -->

## DAX Measures

The report includes measures for total titles, movies, TV shows, countries, genres, movie and TV show percentages, average durations, content additions, titles by genre and titles by country.

## Key Insights

Based on the report and previously checked supplied Excel dataset:

- Movies account for 67.33% of titles (808), compared with 32.67% for TV shows (392).
- France is the most represented country label, associated with 121 titles.
- Action is the most represented genre label, associated with 163 titles.
- 2024 recorded the highest number of content additions, with 129 titles.
- TV-Y7 is the most frequent rating, appearing on 130 titles.

Country and genre counts are based on individual labels, so a title can contribute to more than one category. The 14 known countries exclude Unknown and missing country values. Genre and country distribution percentages represent category assignments rather than mutually exclusive shares of unique titles.

## Repository Structure

```text
Netflix-Content-Analytics-PowerBI/
├── Netflix_Analytics_DS.xlsx
├── Netflix_main.pbix
├── README.md
├── Netflix_main.pdf
└── Screenshots/
    ├── Overview.png
    ├── Genre_Analysis.png
    └── Country_Analysis.png
```

## How to Use

1. Download the Power BI report and Excel dataset.
2. Open `Netflix_main.pbix` in Power BI Desktop.
3. Explore the three report pages using the slicers and navigation controls.
4. If refreshing the report, update the Excel source path in Power Query to point to your local copy of the dataset.

## Validation and limitations

The headline counts and key findings were cross-checked against the Excel dataset. The dashboard previews are rendered from dsadsadsa.pdf, the latest supplied PDF export. All three previews have consistent layouts; only outer PDF margins are trimmed. The original PDF is retained unchanged. The release-year Top 10 chart displays 11 years because two displayed years share the cutoff count of 36. The PBIX is the latest supplied editable report; exact correspondence with the PDF export has not been independently verified. The screenshots are static exports; live slicer interactions and DAX calculations require testing in Power BI Desktop. The report is intended for portfolio demonstration.

## Conclusion

This project demonstrates how Power BI, DAX and data modelling can be used to transform a content dataset into an interactive analytical report. It highlights skills in KPI development, trend analysis, categorical analysis and dashboard design.
