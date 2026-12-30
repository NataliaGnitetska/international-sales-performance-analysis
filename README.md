# International Sales Performance Analysis

[Українська](README.uk.md) | [English](README.md)

Google Sheets • Data Cleaning • Data Validation • VLOOKUP • Pivot Tables • KPI Calculation • ABC Analysis • Data Analysis • Data Visualization • Dashboard

## 📌 Project Overview

This project focuses on analyzing the performance of an international company operating in both online and offline sales channels across global markets. The analysis covers product categories, countries and regions, sales channels, sales trends, logistics metrics, and ABC product assortment analysis.

**Objective:** To evaluate international sales performance, identify key trends and patterns, and develop business recommendations to improve the company's profitability and operational efficiency.

## 📌 Dashboard Preview

![Dashboard Preview](screenshots/dashboard_preview.png)

## 📌 Google Sheets Workbook

[Google Sheets — International Sales Analysis](https://docs.google.com/spreadsheets/d/1a-SHFM4ze5ofRFAghmYz9vO7yZkemjJRqV_E1aJWoh0/edit?usp=sharing)

The workbook contains the source data, cleaned datasets, calculations, analytical tables, and visualizations.

## 📌 Data Structure

The analysis is based on three source tables:

- **Events** — 1,328 records containing order details, dates, products, sales volumes, prices, costs, and sales channels.
- **Products** — 12 records containing product IDs and their corresponding categories.
- **Countries** — 248 records containing country names, codes, regions, and sub-regions.

The tables are linked using product and country codes. During data preparation, the Events table was enriched with calculated metrics and geographical information.

## 📌 Data Preparation and Validation

Data quality and integrity checks were performed on the source tables, including identifier uniqueness, missing values, duplicates, numerical data validity, date consistency, and relationships between tables.

The Events table contained 82 records with undefined geographical information (`Unknown`). These records were excluded from the geographical analysis. The other validated data and calculated formulas were consistent with the expected logic.

## 📌 Tools and Skills

**Google Sheets:**

- Working with multiple tables and data lookup and matching (`VLOOKUP`, `MATCH`).
- Data quality checks: identifying duplicates, missing values, invalid entries, and validating relationships between tables.
- Using `COUNTA`, `COUNTUNIQUE`, `COUNTBLANK`, `COUNTIF`, `SUMPRODUCT`, `ISNA`, `UNIQUE`, and `FILTER`.
- Calculating KPIs and additional metrics using `SUM`, `AVERAGE`, `YEAR`, `TEXT`, `IFS`, and arithmetic operations.
- Data analysis using pivot tables, sorting, and conditional formatting.
- ABC analysis of products based on units sold, revenue, and profit.
- Creating various chart types and a dashboard featuring KPIs and five charts.

## 📌 Analysis Performed

The project includes a comprehensive analysis of international sales across the following areas:

1. **Key Business Metrics:** number of orders, sales volume, revenue, costs, profit, profit margin, and geographical coverage.
2. **Product Category Analysis:** category popularity, sales volume, revenue, costs, profit, and profit margin.
3. **Geographical Analysis:** sales performance by country, region, and sub-region.
4. **Sales Channel Analysis:** comparison of online and offline sales performance.
5. **Logistics Analysis:** analysis of the time between order placement and shipment across product categories, countries, and regions, as well as the relationship between shipping time and profit.
6. **Sales Dynamics Analysis:** annual and monthly sales trends by product category, country, and region.
7. **Sales by Day of the Week:** identification of the days with the highest and lowest sales figures.
8. **ABC Analysis:** product classification based on units sold, revenue, and profit for the most recent year.
9. **Data Visualization:** creating charts to present key findings and a separate mini-dashboard featuring KPIs and five charts.

## 📌 Key Findings and Business Recommendations

### 1. Key Business Metrics

Over the entire period, the company processed 1,328 orders and sold 6.58 million units. Total revenue amounted to 1.70 billion, while profit reached 501.43 million, with a profit margin of 29.46%. Sales covered 45 countries, demonstrating the company's broad geographical reach.

### 2. Product Category Analysis

Office Supplies leads in units sold and revenue but has a relatively low profit margin of 19.39%. Clothes has the highest margin at 67.20%, while Meat has the lowest at 13.56%. It is advisable to review pricing, costs, and discounts for Office Supplies and Meat to improve their margins, while using the factors behind Clothes' high profitability as a benchmark for other categories.

### 3. Geographical Analysis

Europe is the company's key market, generating 1.51 billion in revenue and 448.56 million in profit, with a profit margin of 29.79%. Southern Europe leads in revenue and profit, while Northern Europe has the highest profit margin at 30.77%. It is advisable to maintain sales growth in Southern Europe and further investigate pricing, product assortment, and discounts in Northern Europe to identify the factors driving its high margin and opportunities to apply them in other markets.

### 4. Sales Channel Analysis

Offline sales generate slightly higher revenue (872M) and profit (253M), while Online sales have a slightly higher profit margin (29.9% compared to 29.1%). Since the performance indicators are relatively close, both channels should be maintained while monitoring their efficiency.

### 5. Logistics Analysis

The average time from order placement to shipment is 24.79 days. Cereal (27.18 days) and Office Supplies (26.71 days) have the longest average shipping times. No strong linear relationship between shipping time and profit was observed, as the trendline is nearly horizontal. Therefore, longer shipping times should be monitored from an operational efficiency perspective.

### 6. Sales Dynamics Analysis

Sales show considerable fluctuations. Office Supplies remains the leading category, while Meat, Baby Food, and Cereal show a declining trend. Some countries and months also demonstrate sharp peaks and drops. It is advisable to monitor these categories and unstable markets separately, investigate recurring monthly peaks for potential seasonality, and consider these patterns when planning inventory.

### 7. Sales by Day of the Week

Monday generates the highest revenue at 275.47 million, while Tuesday has the lowest at 213.52 million. No significant difference between weekdays and weekends was observed. Therefore, there is no reason to make substantial changes to sales planning based solely on the day of the week; this factor should be considered as an additional indicator.

### 8. ABC Analysis

Products 8293 and 8681 are classified as Category A across all three metrics. Their availability should be ensured and inventory levels carefully monitored, as they make a significant contribution to units sold, revenue, and profit. Product 2103 is classified as Category C across all three metrics, so its role in the product assortment, associated support costs, and future sales potential should be reviewed.
