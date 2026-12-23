# Sales Performance Dashboard

## Project Overview
This project analyzes retail sales data in Power BI to track sales and profit and to find which regions, categories and products perform best.

## Dataset
- Dataset: Sample Superstore
- Orders: 5,009
- Period: 2014 to 2017
- Main columns: Order Date, Region, State, Segment, Category, Sub-Category, Product Name, Sales, Quantity, Profit

## Technologies Used
- Power BI Desktop
- Power Query
- DAX

## Project Tasks
1. Load the dataset into Power BI.
2. Check and set the column data types.
3. Create a Profit Margin measure with DAX.
4. Calculate total sales, profit, quantity and orders.
5. Compare profit across regions.
6. Compare sales across categories and segments.
7. Find the top 5 products by sales.
8. Find the loss-making sub-categories.
9. Analyze the monthly sales trend.
10. Build an interactive dashboard with slicers.

## Key Findings
- Total sales are 2.30M and total profit is 286.40K.
- The profit margin is 12.47%.
- West is the most profitable region (about 108K).
- Technology has the highest sales.
- Copiers give the highest profit.
- Tables, Bookcases and Supplies make a loss.
- Sales rise in the last months of the year.

## Dashboard Preview
![Dashboard](dashboard.png)

## Dashboard Features
- KPI cards for sales, profit, profit margin, quantity and orders
- Monthly sales trend
- Sales by category and segment
- Profit by region and sub-category
- Top 5 products by sales
- Red bars for loss-making sub-categories
- Slicers for Year, Region and Category

## Learning Outcomes
- Loading and cleaning data in Power Query
- Writing DAX measures
- Using the Top N filter
- Conditional formatting
- Building an interactive dashboard

## Project Structure

```text
Sales-Performance-Dashboard/
├── data/
│   └── Sample - Superstore.csv
├── images/
│   └── Sales_Dashboard.png
├── Sales_Dashboard.pbix
└── README.md
```
