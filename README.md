# Amazon Sales Performance Analysis Using Microsoft Excel

## 1. Project Overview

The **Amazon Sales Performance Analysis** project focuses on analyzing e-commerce sales data using Microsoft Excel. The main objective is to understand sales performance, product performance, customer purchasing behaviour, payment methods and order status through data analysis and interactive dashboards.

This project demonstrates how raw sales data can be transformed into meaningful business insights using Excel features such as Data Cleaning, Data Preprocessing, PivotTables, Pivot Charts and Slicers.

The analysis helps identify high-performing products and categories, understand customer locations, evaluate payment methods and examine order fulfilment performance.

## 2. Business Problem Statement

An Amazon seller has provided one month of order-level sales data and wants to understand the overall business performance.

The seller wants answers to the following business questions:

1. Which products generate the highest total sales?
2. Which product categories perform best?
3. Which customer locations show strong or weak sales performance?
4. How do different payment methods influence customer orders?
5. What percentage of orders are completed, cancelled or pending?

The main goal is to analyze the available sales data, identify important patterns and provide useful recommendations to improve business performance and support data-driven decision-making.

## 3. Project Objectives

The major objectives of this project are:

- Load and understand the Amazon sales dataset.
- Clean and preprocess the data to improve accuracy.
- Identify product-wise and category-wise sales performance.
- Analyze customer purchasing patterns across different locations.
- Understand the usage of different payment methods.
- Analyze completed, cancelled and pending orders.
- Create PivotTables and Pivot Charts for data analysis.
- Develop interactive Excel dashboards using slicers.
- Extract meaningful business insights.
- Provide recommendations based on the analysis.

## 4. Dataset Description

**Dataset Name:** Amazon Dataset

The dataset contains order-level sales information for an Amazon seller.

The dataset includes the following columns:

| Column Name | Description |
|---|---|
| Order ID | Unique identification number for each order |
| Date | Date of the order |
| Product | Name of the purchased product |
| Category | Product category |
| Price | Price per unit |
| Quantity | Number of units ordered |
| Total Sales | Total sales amount (Price × Quantity) |
| Customer Name | Name of the customer |
| Customer Location | City or location of the customer |
| Payment Method | Method used to make the payment |
| Order Status | Current status of the order |

## 5. Tools and Technologies Used

The following tools and Excel features were used:

- **Microsoft Excel:** Main tool for data cleaning, analysis and dashboard development.
- **Excel PivotTables:** Used to summarize and analyze sales information.
- **Pivot Charts:** Used to represent analytical results visually.
- **Excel Slicers:** Used to filter and interact with dashboard data.
- **Data Cleaning:** Used to remove duplicates and correct inconsistent values.
- **Data Visualization:** Used to present business insights through charts and graphs.

## 6. Project Methodology

### 6.1 Data Loading

- Imported the Amazon sales dataset into Microsoft Excel.
- Examined the dataset structure and column names.
- Checked data types and formatting.

### 6.2 Data Cleaning

The following data-cleaning activities were performed:

- Removed duplicate records.
- Checked for missing and inconsistent values.
- Standardized date formats.
- Converted Price, Quantity and Total Sales into appropriate numerical formats.
- Cleaned text fields using TRIM and PROPER functions.
- Corrected inconsistent category and customer location names.
- Validated Total Sales using Price × Quantity.

### 6.3 Data Preprocessing

Calculated fields were prepared where required for analysis:

- **Month:** Extracted the month from the Date column using the TEXT function.
- **Day of Week:** Optionally extracted the day of the week.
- **Order Status:** Used order status information to analyze completed, cancelled and pending orders.

Since the dataset already contains Total Sales, no additional Revenue column was required.

### 6.4 Data Analysis Using PivotTables

PivotTables were created to analyze:

- Category-wise total sales.
- Product-wise total sales.
- City-wise total sales.
- Payment method distribution.
- Order status distribution.
- Customer-wise total spending.
- Monthly sales performance.

### 6.5 Dashboard Development

Two interactive dashboards were developed using Excel PivotTables, Pivot Charts and Slicers.

## 7. Dashboard Overview

### Dashboard 1: Amazon Sales Performance Dashboard

This dashboard provides an overview of the overall sales performance of the business.

**Key Performance Indicators (KPIs):**

- Total Sales: 243,845
- Total Orders: 250
- Average Order Value: 975.38

**Visualizations included:**

- Total Sales by Category.
- Total Sales by Product.
- Total Sales by Customer Location.
- Monthly Sales Trend.
- Monthly Category-wise Sales.

**Interactive Filters:**

- Customer Location.
- Month.
- Category.

**Dashboard Screenshot:**

![Amazon Sales Performance Dashboard](Dashboard_Screenshots/Sales_Performance_Dashboard.png)

### Dashboard 2: Customer & Order Dashboard

This dashboard focuses on customer spending patterns, payment methods and order status analysis.

**Key Performance Indicators (KPIs):**

- Completed Orders: 88
- Cancelled Orders: 77
- Pending Orders: 85

**Visualizations included:**

- Top Customers by Total Sales.
- Order Count by Payment Method and Status.
- Product-wise Sales Performance.
- Order Status Distribution.
- Category-wise Order Status.
- Payment Method Distribution.

**Interactive Filters:**

- Category.
- Payment Method.
- Order Status.

**Dashboard Screenshot:**

![Customer and Order Dashboard](Dashboard_Screenshots/Customer_Order_Dashboard.png)

## 8. Key Business Insights and Findings

Based on the analysis performed through the Excel dashboards, the following observations were identified.

### 8.1 Overall Sales Performance

- Total sales recorded: 243,845.
- Total orders recorded: 250.
- Average order value: 975.38.

The business generated 243,845 in total sales across 250 orders during the analyzed period.

### 8.2 Product Performance

- Refrigerator generated the highest sales among the displayed products, with 78,000.
- Laptop was another major contributor, generating 58,400.
- Washing Machine generated 27,000.
- Smartphone generated 48,500.

The results indicate that certain products contribute significantly more to overall sales than others.

### 8.3 Category Performance

The category-wise sales analysis showed:

| Category | Total Sales |
|---|---:|
| Electronics | 129,950 |
| Home Appliances | 105,000 |
| Footwear | 4,320 |
| Clothing | 3,540 |
| Books | 1,035 |

Electronics is the highest-performing category, followed by Home Appliances.

### 8.4 Customer Location Analysis

- Miami recorded the highest sales among the displayed customer locations.
- Denver, Houston, Dallas and Seattle also showed strong sales contributions.
- Sales varied across different customer locations.

This analysis helps identify locations that contribute more to the business.

### 8.5 Payment Method Analysis

The payment method distribution showed the following approximate shares:

| Payment Method | Order Share |
|---|---:|
| PayPal | 24% |
| Credit Card | 22% |
| Debit Card | 21% |
| Gift Card | 17% |
| Amazon Pay | 16% |

PayPal is the most commonly used payment method in the displayed distribution, followed by Credit Card.

### 8.6 Order Status Analysis

The order status analysis showed:

| Order Status | Number of Orders | Percentage |
|---|---:|---:|
| Completed | 88 | 35.2% |
| Cancelled | 77 | 30.8% |
| Pending | 85 | 34% |
| **Total** | **250** | **100%** |

The analysis indicates that 88 orders were completed, while 77 were cancelled and 85 remained pending.

This highlights the importance of improving order fulfilment and reducing cancellations.

## 9. Business Solutions and Recommendations

Based on the findings, the following recommendations can help improve business performance.

### 9.1 Improve Product Management

Maintain sufficient inventory for high-performing products such as Refrigerators and Laptops to meet customer demand and avoid stock shortages.

### 9.2 Focus on High-Performing Categories

Electronics and Home Appliances contribute significantly to total sales. The seller should focus on maintaining their performance while exploring promotional strategies for lower-performing categories.

### 9.3 Improve Location-Based Marketing

Focus marketing campaigns on locations with strong sales performance. Investigate customer demand and potential growth opportunities in locations with comparatively lower sales.

### 9.4 Provide Convenient Payment Options

Continue supporting popular payment methods such as PayPal and Credit Card. Maintain a smooth payment experience and monitor the usage of other payment options.

### 9.5 Reduce Order Cancellations

Investigate the possible reasons behind cancelled orders, such as payment issues, product availability or customer-related concerns. Improving the ordering process and customer communication may help reduce cancellations.

### 9.6 Improve Pending Order Management

Monitor pending orders regularly and improve order processing and delivery coordination to increase the number of successfully completed orders.

## 10. Overall Conclusion

The Amazon Sales Performance Analysis project demonstrates how Microsoft Excel can be used to transform raw e-commerce sales data into meaningful business insights.

Through data cleaning, preprocessing, PivotTables, Pivot Charts and interactive dashboards, the project provides a clear understanding of product performance, category-wise sales, customer locations, payment methods and order statuses.

The analysis recorded total sales of 243,845 across 250 orders, with an average order value of 975.38. Electronics and Home Appliances emerged as the leading sales categories, while Refrigerators and Laptops were among the major product contributors.

The order status analysis identified an opportunity to improve order fulfilment by reducing cancellations and managing pending orders more effectively.

The two interactive dashboards make it easier to explore the data, compare business performance and identify areas that require attention.

**Overall, this project highlights the importance of data analysis and visualization in understanding business performance and supporting better, data-driven decisions.**

## 11. Project Structure

The project repository is organized as follows:

```text
Amazon-Sales-Performance-Analysis/
│
├── README.md
│
├── Amazon_Sales_Performance_Analysis.xlsx
│
└── Dashboard_Screenshots/
    ├── Sales_Performance_Dashboard.png
    └── Customer_Order_Dashboard.png
```

The Excel workbook contains four worksheets:

1. Dataset
2. Pivot Tables
3. Amazon Sales Performance Dashboard
4. Customer & Order Dashboard

## 12. Author

**M. Yamini Rao**

**Project Title:** Amazon Sales Performance Analysis

**Domain:** Data Analytics

**Tool Used:** Microsoft Excel

---

*This project was developed as a practical Excel data analytics case study to demonstrate data cleaning, data analysis, PivotTables and interactive dashboard development.*
