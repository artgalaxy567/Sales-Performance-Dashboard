# Sales Performance Dashboard

A Power BI dashboard built on the Sample Superstore dataset.

![Dashboard](Sales Performance dashboard.png)

## What it shows
- Total sales (2.30M), profit (286.40K), profit margin (12.47%), orders and quantity
- Monthly sales trend
- Sales by category and segment
- Profit by region and sub-category
- Top 5 products by sales
- Slicers for region, year and category

## Findings
- West is the most profitable region (about 108K)
- Copiers earn the most profit
- Tables, Bookcases and Supplies are making losses

## Tools
Power BI Desktop, DAX

## DAX measure
    Profit Margin = DIVIDE(SUM('Sample - Superstore'[Profit]), SUM('Sample - Superstore'[Sales]))

## How to open
Download the .pbix file and open it in Power BI Desktop.
