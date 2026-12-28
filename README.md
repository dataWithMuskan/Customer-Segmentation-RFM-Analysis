# Customer Segmentation Using RFM Analysis

## Project objective
Analyze customer purchase behavior using Recency, Frequency and Monetary value, then visualize customer segments in Tableau Public.

## Dataset
- Source: cleaned sales dataset from the preceding sales analysis work.
- Records: 1,000
- Unique customers: 947
- Unique Order IDs: 992
- Date range: 2025-01-01 to 2026-01-01
- Snapshot date: 2026-01-02

## RFM definitions
- Recency: days since the customer's latest order.
- Frequency: count of distinct Order_ID values.
- Monetary: sum of Total_Sales.

Frequency uses rule-based scoring because most customers have one order and only three distinct frequency values occur.

## Core KPIs
- Total Revenue = SUM(Total_Sales)
- Unique Customers = COUNTD(Customer_ID)
- Repeat Customer Rate = customers with Frequency > 1 / unique customers × 100
- Average Revenue per Customer = total customer monetary value / unique customers
- At-Risk One-Time Customers = count of customers assigned to that segment

## Files
- `Task3_RFM_Analysis.ipynb`: reproducible Python workflow.
- `Customer_RFM_Analysis.csv`: customer-level data for Tableau.
- `RFM_Segment_Summary.csv`: aggregated segment summary.
- `Deep_Dive_Analysis_Report.pdf`: methodology, KPIs, results and recommendations.
- `Visualizations/`: charts generated from the analysis.

## Tableau Public dashboard
Connect Tableau Public to `Customer_RFM_Analysis.csv`. Suggested dashboard components:
1. KPI cards: Total Revenue, Unique Customers, Repeat Customer Rate, Average Revenue per Customer.
2. Bar chart: customer count by Customer_Segment.
3. Bar chart: revenue by Customer_Segment.
4. Scatter plot: Frequency vs Monetary, colored by Customer_Segment.
5. Customer detail table: Customer_ID, City, Recency, Frequency, Monetary, Customer_Segment.
6. Filters: Customer_Segment, City, Gender.

## Notes and limitations
The dataset has 1,000 sales records and 947 unique customers. Most customers have only one distinct order, so frequency-based insights are limited. Repeated Order_ID values were handled by counting distinct order IDs for Frequency. The analysis is descriptive and does not predict future customer behavior.
