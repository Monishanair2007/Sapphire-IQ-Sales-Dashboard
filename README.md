# Sapphire-IQ-Sales-Dashboard
# 📊 Amazon India Sales & Business Intelligence Dashboard | Sapphire IQ

<p align="center">

### Turning Sales Data into Meaningful Business Insights

**An Interactive Excel-Based Business Intelligence Project**

</p>

---

## 📌 1. Project Overview

The **Amazon India Sales & Business Intelligence Dashboard** is an interactive data analytics project developed using Microsoft Excel / WPS Spreadsheet.

The main objective is to create a simple, visually appealing and easy-to-understand management dashboard that provides a comprehensive overview of Amazon India's business performance.

The dashboard helps analyse sales, profitability, products, orders, customer order status, payment methods, fulfilment channels and geographical performance through KPI cards, Pivot Tables, Pivot Charts and interactive slicers.

It is designed to help business managers understand performance and make informed, data-driven decisions without requiring technical knowledge.

## 🎯 2. Project Objectives

- To analyse overall sales, profit, order volume and average order value.
- To identify high-performing product categories and top 10 products based on sales.
- To examine monthly sales and profit trends over the analysis period.
- To evaluate delivered, shipped, returned and cancelled orders.
- To compare different payment methods based on sales and profitability.
- To analyse fulfilment channels and their contribution to sales and profit.
- To examine state-wise sales, profit and order distribution.
- To develop an interactive dashboard using Pivot Tables, Pivot Charts and slicers.
- To identify business trends, performance gaps and opportunities for improvement.
- To provide actionable recommendations to support business decision-making.

## 📂 3. Dataset Description

**Dataset Name:** Amazon India Sales Data

**Analysis Period:** January 2024 – August 2026

**Total Records:** 10,000 orders

**Total Columns:** 13

The dataset contains the following fields:

| Field | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Date of the order |
| Category | Product category |
| Product | Product name |
| Quantity | Number of units ordered |
| Unit_Price_INR | Product unit price |
| Discount_Pct | Discount percentage |
| Total_Sales_INR | Total sales amount |
| Profit_INR | Profit generated |
| Payment_Method | Customer payment method |
| Fulfillment | Order fulfilment channel |
| Order_Status | Current order status |
| Ship_State | Shipping state |

## 🛠️ 4. Tools & Technologies Used

- Microsoft Excel / WPS Spreadsheet
- Pivot Tables
- Pivot Charts
- Interactive Slicers
- Excel Formulas
- KPI Calculations
- Data Cleaning and Formatting
- Data Visualisation

## ⚙️ 5. Data Preparation & Methodology

The project follows a structured data analysis process.

**Step 1 – Data Collection**

Imported the original Amazon India sales dataset into the spreadsheet workbook.

**Step 2 – Data Cleaning**

Prepared a separate cleaned-data sheet and reviewed the dataset for:
- Missing or blank values.
- Data consistency.
- Date and numerical formats.
- Column headings and data organisation.

The original dataset was retained separately.

**Step 3 – Data Preparation**

Created additional date-related fields to support time-based analysis:

- Year
- Month Number
- Month-Year

These fields were used for monthly and yearly performance analysis.

**Step 4 – Data Analysis**

Created eight Pivot Tables to analyse:
- Category-wise sales, profit and units sold.
- Top 10 products by sales.
- Monthly sales and profit trends.
- Order status performance.
- Category-wise returns and cancellations.
- Payment method performance.
- Fulfilment method performance.
- State-wise sales, profit and orders.

**Step 5 – KPI Calculation**

Calculated important business performance indicators using spreadsheet formulas.

**Step 6 – Dashboard Development**

Designed an interactive dashboard with KPI cards, charts, slicers and business insights.

**Step 7 – Business Interpretation**

Evaluated the results and prepared business findings, recommendations and a conclusion.

## 📈 6. Key Performance Indicators (KPIs)

The following KPIs were calculated using the sales dataset.

| KPI | Formula / Calculation | Result |
|---|---|---:|
| Total Sales | SUM(Total_Sales_INR) | ₹15,57,89,893.89 |
| Total Profit | SUM(Profit_INR) | ₹3,31,67,008.49 |
| Total Orders | COUNT(Order_ID) | 10,000 |
| Total Units Sold | SUM(Quantity) | 24,926 |
| Average Order Value | Total Sales / Total Orders | ₹15,578.99 |
| Profit Margin | (Total Profit / Total Sales) × 100 | 21.29% |
| Return Rate | (Returned Orders / Total Orders) × 100 | 4.85% |
| Cancellation Rate | (Cancelled Orders / Total Orders) × 100 | 5.00% |
| Delivery Rate | (Delivered Orders / Total Orders) × 100 | 81.47% |

**Formula explanation:**

- **Total Sales:** Sum of all values in the Total_Sales_INR column.
- **Total Profit:** Sum of all values in the Profit_INR column.
- **Total Orders:** Count of order records using Order_ID.
- **Total Units Sold:** Sum of all quantities ordered.
- **Average Order Value:** Total Sales divided by Total Orders.
- **Profit Margin:** Total Profit divided by Total Sales, multiplied by 100.
- **Return Rate:** Number of returned orders divided by total orders, multiplied by 100.
- **Cancellation Rate:** Number of cancelled orders divided by total orders, multiplied by 100.
- **Delivery Rate:** Number of delivered orders divided by total orders, multiplied by 100.

Order-status rates use total orders as their denominator. Sales and profit totals are reported as recorded in the dataset; returned and cancelled transactions have not been independently adjusted unless reflected in the source values.

## 🖥️ 7. Dashboard Preview

The dashboard provides an interactive visual summary of Amazon India sales and business performance.

![Amazon India Sales Dashboard](screenshots/dashboard.png)

### Dashboard Components

**KPI Cards**
- Total Sales
- Total Profit
- Total Orders
- Units Sold
- Average Order Value
- Profit Margin
- Return Rate
- Cancellation Rate

**Charts & Visualisations**

1. Monthly Sales & Profit Trend
2. Category-wise Sales & Profit Analysis
3. Top 10 Products by Sales
4. Order Status Distribution
5. Category-wise Returns & Cancellations
6. Payment Method Contribution
7. Fulfilment Performance Analysis
8. State-wise Sales Performance

**Interactive Filters**

- Year
- Category
- Order Status
- Payment Method
- Fulfilment
- Shipping State

## 🔍 8. Key Business Findings

1. **Overall Performance:** Total sales reached ₹15.58 crore, generating approximately ₹3.32 crore in profit, with a profit margin of 21.29%.

2. **Order Delivery:** 8,147 orders were delivered successfully, representing 81.47% of total orders.

3. **Returns & Cancellations:** 485 orders were returned (4.85%), while 500 orders were cancelled (5%).

4. **Payment Performance:** UPI generated approximately ₹7.85 crore in sales across 4,972 orders, making it the leading payment method by sales.

5. **Fulfilment Performance:** Amazon FBA generated approximately ₹10.75 crore in sales across 7,054 orders, contributing the highest fulfilment sales.

## 💡 9. Business Recommendations

1. **Improve Order Management:** Analyse returned and cancelled orders to identify their causes and introduce measures to reduce preventable order losses.

2. **Strengthen High-Performing Categories:** Monitor inventory and promotional strategies for high-revenue categories, particularly Electronics & Mobiles.

3. **Optimise Fulfilment and Regional Performance:** Monitor fulfilment efficiency and state-wise sales trends to identify opportunities for better operational performance and regional growth.

## 🎛️ 10. How to Use the Dashboard

The dashboard includes interactive slicers that allow users to filter business performance.

1. Open the `Amazon_India_Dashboard.xlsx` workbook.
2. Navigate to the **Dashboard** sheet.
3. Select a year to view performance for a particular period.
4. Select a product category to analyse category-specific performance.
5. Use Order Status to examine order distribution.
6. Select a payment method to compare payment performance.
7. Select a fulfilment channel to analyse fulfilment results.
8. Select a shipping state to examine geographical performance.

The connected Pivot Charts and KPI calculations can be used to explore the available business data interactively.

## ⚠️ 11. Project Limitations

- The analysis is limited to the fields and records available in the supplied dataset.
- Customer-level demographic and behavioural information is not available.
- The dashboard does not provide real-time sales updates.
- Future sales forecasting and predictive modelling are outside the scope of this project.
- The accuracy of business findings depends on the quality and completeness of the source dataset.

## 🏁 12. Project Conclusion

The Amazon India Sales & Business Intelligence Dashboard successfully presents an interactive overview of business performance through sales, profitability, products, orders, payment methods, fulfilment channels and geographical analysis.

By combining data preparation, KPI calculations, Pivot Tables, Pivot Charts and interactive slicers, the project transforms raw sales data into meaningful business information.

The findings highlight key business strengths and areas requiring improvement, supporting better performance monitoring and informed, data-driven decision-making.

---

## 📁 13. Project Repository Structure

```text
amazon-india-sales-dashboard/
│
├── README.md
│
├── data/
│   └── Amazon_Sales_Data_India.xlsx
│
├── dashboard/
│   └── Amazon_India_Dashboard.xlsx
│
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```

---

<p align="center">

**SAPPHIRE IQ**

*Sales & Business Intelligence Project*

**Tools:** Excel / WPS Spreadsheet

</p>
