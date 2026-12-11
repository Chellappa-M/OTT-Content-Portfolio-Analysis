# OTT Content Portfolio Analysis Dashboard (Power BI)

## Project Overview

This project explores an OTT content catalogue using Microsoft Power BI.
The dashboard summarizes movies and TV shows and allows viewers to
examine the catalogue by content rating, genre, country, content type,
and release year.

## Project Objectives

-   Understand the split between Movies and TV Shows.
-   Explore the distribution of titles across content ratings.
-   Examine genre combinations represented in the catalogue.
-   View the geographical distribution of titles by country.
-   Review the distribution of titles by release year.
-   Present key catalogue metrics in an interactive dashboard.

## Tools and Technologies

-   **Microsoft Power BI** --- dashboard development and data
    visualization
-   **Power Query** --- data preparation and transformation
-   **DAX** --- measures and calculations
-   **CSV** --- source dataset

## Dataset

This project uses the Netflix titles dataset included in this
repository.

  Attribute                     Value
  --------------------------- -------
  Records                       8,807
  Columns                          12
  First release year shown       1925
  Latest release year shown      2021

The dataset includes fields such as `show_id`, `type`, `title`,
`director`, `cast`, `country`, `date_added`, `release_year`, `rating`,
`duration`, `listed_in`, and `description`.

## Dashboard Highlights

-   **KPI cards:** total titles, rating categories, genre combinations,
    directors, first release year, and latest release year.
-   **Titles by Rating:** compares titles across content ratings.
-   **Titles by Genre:** displays the most represented genre
    combinations.
-   **Titles by Country:** maps the geographical distribution of
    catalogue titles.
-   **Movies vs. TV Shows:** compares the two content types.
-   **Titles by Release Year:** shows how the catalogue is distributed
    across release years.

## Key Observations

-   The dataset contains **8,807 titles**.
-   It includes **6,131 Movies** and **2,676 TV Shows**.
-   Movies make up approximately **69.62%** of the catalogue.
-   TV Shows make up approximately **30.38%** of the catalogue.

These observations describe the dataset used in this project and do not
represent current platform availability.

## Dashboard Preview

![OTT Content Portfolio Analysis
Dashboard](Screenshots/OTT_Content_Portfolio_Dashboard.png)

## Repository Structure

``` text
OTT-Content-Portfolio-Analysis/
├── Dashboard/
│   └── Netflix_dashboard.pbix
├── Dataset/
│   └── netflix_titles.csv
├── Screenshots/
│   └── OTT_Content_Portfolio_Dashboard.png
└── README.md
```

## Skills Demonstrated

-   Data preparation and transformation
-   Exploratory data analysis
-   Data visualization
-   DAX measures
-   KPI development
-   Power BI dashboard design

## How to Use

1.  Download or clone this repository.
2.  Open the `.pbix` file in Microsoft Power BI Desktop.
3.  If Power BI asks for the source file, point it to
    `Dataset/netflix_titles.csv` and refresh the data.
4.  Explore the report visuals and available filters.

## Conclusion

This project demonstrates the use of Power BI to turn an OTT catalogue
dataset into an interactive analytical dashboard. It provides a
high-level view of content composition and release trends.

------------------------------------------------------------------------

**Project:** OTT Content Portfolio Analysis Dashboard\
**Tool:** Microsoft Power BI\
**Domain:** Data Analytics / Business Intelligence
