# Superstore Data Dashboard

An interactive Power BI dashboard project I built on Superstore data to analyze **sales, product, and shipping performance** across markets, categories, customer segments, and time periods. I took guidance of some YouTube tutorials to complete this. 

## Overview

This project presents a multi-page business intelligence dashboard created using Superstore data. The dashboard is designed to help users explore key business metrics such as total sales, total profit, monthly sales trends, category-level performance, order priorities, shipping modes, and market-wise distribution.

The project includes three main analytical views:
- Sales Analysis Dashboard
- Product Analysis Dashboard
- Shipping Analysis Dashboard

## Dashboard Pages

### 1. Sales Analysis Dashboard
This page focuses on overall sales performance and profitability.

**Highlights:**
- Total Sales and Total Profit KPI cards
- Year and Quarter slicers for filtering
- Market sales by state
- Monthly sales trend by year
- Category sales by order priority
- Total profit by category
- Detailed transaction-level table with customer, market, state, sub-category, product name, and ship date

### 2. Product Analysis Dashboard
This page explores product behavior across regions, states, categories, and sub-categories.

**Highlights:**
- Year, Segment, and Order Priority filters
- Product flow analysis across Region → State → Category → Sub-Category
- Monthly sales by category
- Average discount by sub-category
- Category vs quantity ordered
- Order quantity by market

### 3. Shipping Analysis Dashboard
This page analyzes shipping behavior and shipping cost trends.

**Highlights:**
- Quarter, Segment, and Order Priority filters
- Monthly quantity shipped by category
- Shipping transaction detail table
- Total order quantity by ship mode
- Total shipping cost by ship mode
- Market-wise shipping cost by ship mode

## Features

- Interactive slicers for dynamic filtering
- KPI cards for quick performance tracking
- Multi-page dashboard design
- Combination of bar charts, line charts, pie charts, stacked visuals, and tabular reports
- Business-focused analysis for sales, products, and logistics

## Tools Used

- Power BI
- Superstore dataset
- Data visualization and dashboard design techniques

## Business Use Case

This dashboard can be used by analysts, managers, or decision-makers to:
- Track sales and profit performance
- Compare category and market trends
- Analyze product-level demand and discount patterns
- Monitor shipping volume and shipping cost behavior
- Identify operational and commercial insights from a single reporting interface

## Repository Structure

You can organize the repository like this:

```bash
Superstore-Data-Dashboard/
├── README.md
├── Superstoredata-dashboard_f.pptx
├── screenshots/
│   ├── sales-analysis-dashboard.png
│   ├── product-analysis-dashboard.png
│   └── shipping-analysis-dashboard.png
└── dataset/
    └── superstore-data.csv
```

## How to Use

1. Download or clone the repository.
2. Open the Power BI file if available, or review the dashboard presentation/screenshots.
3. Use filters such as Year, Quarter, Segment, and Order Priority to explore the visuals.
4. Analyze trends across sales, products, and shipping metrics.

## Insights Covered

- Revenue and profit tracking
- Category contribution analysis
- Market and region comparison
- Product demand and discount behavior
- Shipping mode performance and logistics cost distribution

## Future Improvements

- Add a dedicated customer analysis page
- Include DAX measures documentation
- Add drill-through pages for detailed root-cause analysis
- Publish the dashboard with a live Power BI service link
- Add the original `.pbix` file and dataset for reproducibility

## Author
Rajnarayan Pramanick

***

If you are uploading this to GitHub, save this file as `README.md` in the root of your repository.
