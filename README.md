# College-town home sales analysis

An interactive report on **35,442 completed home sales across 18 cities and towns near 11 university campuses**. The dataset was collected in March 2026.

The report answers Q1–Q10 about sale prices, market timing, property taxes, monthly sales, and distance to campus. **Insights** explains how extreme recorded prices affect city means and describes the analysis workflow. **Explore** lets visitors filter sales by location, year, bedrooms, price, campus distance, and reported features; compare two cities or campus areas; browse city markers on a Leaflet map; and sort the matching sales table.

## Live site

[Open the College-town Home Sales Analysis](https://hantian04.github.io/campustown-home-sales-site/)

## Data and methods

The site computes its charts, summaries, and interactive results in the browser from [`data/college_town_home_sales.csv`](data/college_town_home_sales.csv). The [data description sheet](docs/data_description_sheet.md) documents the source, fields, missing values, and known data limitations. Analyses use a stated sale-price scope where applicable; questions that intentionally use all prices or all dated sales are identified in the report.

## Built with

Built iteratively with GitHub Copilot across multiple pull requests using HTML, CSS, and JavaScript. Charts are rendered as SVG, and the Explore map uses Leaflet with OpenStreetMap tiles.

## Dataset citation

> College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
