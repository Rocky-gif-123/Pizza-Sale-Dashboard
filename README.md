# 🍕 Pizza Sales Dashboard

An interactive Power BI dashboard for exploring pizza sales by category, size, product and date.

**Author:** Bhaven Chaudhari

## Short Description

This dashboard turns pizza order data into clear KPIs, revenue breakdowns and product rankings. It helps managers and analysts see what sells, what earns the most and what lags behind.

## Tech Stack

- **Power BI Desktop:** report design and visualization
- **Power Query:** data cleaning and transformation
- **DAX:** calculated measures such as total revenue and total orders
- **File formats:** `.pbix` for the report, `.png` for previews

## Data Source

- **Source:** kaggel dataset
- **Data used:** pizza name, category, size, quantity, total price and order date. The screenshots show 2015 data.

## Features and Highlights

### Business Problem
Raw order records make it hard to see which pizzas and sizes drive revenue, and which products underperform.

### Goal
Provide one place to track sales performance and compare products, with filters for quick exploration.

### Key Pages and Visuals

| Page | What it shows |
|---|---|
| Home | Welcome message and navigation |
| Data Insights | Total revenue, total orders, average order figure and total pizzas sold |
| Total Revenue | Revenue by pizza size (pie chart) and by category (donut chart) |
| Performance | Top 5 and bottom 5 pizzas by revenue and by quantity |

**Navigation:** HOME, DATA, COMP and RANK buttons.

**Filters:** Category, Size, Pizza Name, Month and Order Date.

### Insights
These apply to **Classic pizzas, 3–15 March 2015**.

- Revenue was 7,893 from 380 orders and 543 pizzas.
- Small (34.95%) and Large (33.66%) sizes brought in the most revenue, followed by Medium (26.73%) and XL (4.2%).
- The Classic Deluxe Pizza led on revenue, while the Hawaiian Pizza led on quantity.
- The Greek Pizza ranked lowest on both revenue and quantity.

### Business Impact
- **Menu planning:** review weaker items such as the Greek Pizza.
- **Promotions:** feature strong sellers such as the Hawaiian and Classic Deluxe.
- **Inventory:** plan stock around the most popular sizes.

## Screenshots

### Home
![Home page](screenshots/Home_Page_of_Dashboard.png)

### Data Insights
![Data insights page](screenshots/Data_Insight_page.png)

### Total Revenue
![Total revenue page](screenshots/Total_Revenue_Page.png)

### Performance
![Performance page](screenshots/Performance_Page.png)
