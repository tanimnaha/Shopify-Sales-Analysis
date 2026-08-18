# 🛍️ Shopify Sales Analytics Dashboard

An interactive **Shopify Sales Analytics Dashboard built in Tableau** to analyze revenue, orders, customers, products, payment methods, geographical performance, and customer purchasing behavior.

## 📊 Dashboard Overview

| KPI | Value |
|---|---:|
| **Revenue** | **$4.60M** |
| **Orders** | **7.43K** |
| **Customers** | **4.43K** |
| **Average Order Value (AOV)** | **$618.89** |
| **Repeat Purchase Rate** | **46.0%** |

![Dashboard](Shopify_Sales_Analysis_Tanim_Naha.png)

## 🎯 Objectives

The project focuses on questions such as:

- How much revenue is being generated?
- How many orders and customers does the store have?
- Which products generate the most revenue and orders?
- Which payment gateways are used most frequently?
- Which locations contribute the most revenue?
- When are sales at their highest during the day?
- Which days and hours show stronger sales activity?
- What is the distribution of customer purchase frequency?
- How large is the returning-customer base?
- How does revenue compare with tax collected?

## 📈 Key Visualizations

### 1. KPI Analysis

The dashboard includes Total Revenue, Total Orders, Total Customers, Average Order Value, and Repeat Purchase Rate.

### 2. Daily Revenue Trend

Shows changes in revenue across the available daily observations.

### 3. Hourly Revenue Trend

Analyzes revenue throughout the day and helps identify high-performing hours. The displayed trend reaches its highest point around **11 AM ($349K)**.

### 4. Revenue by Payment Gateway

| Payment Gateway | Revenue | Share |
|---|---:|---:|
| Shopify Payments | $2.69M | 58.5% |
| PayPal | $811K | 17.6% |
| Gift Card | $749K | 16.3% |
| Amazon Payments | $260K | 5.7% |
| Manual | $91K | 2.0% |

**Shopify Payments is the largest revenue-generating payment gateway.**

### 5. Orders by Payment Gateway

| Payment Gateway | Orders | Share |
|---|---:|---:|
| Shopify Payments | 4.30K | 57.8% |
| PayPal | 1.30K | 17.5% |
| Gift Card | 1.27K | 17.1% |
| Amazon Payments | 413 | 5.6% |
| Manual | 150 | 2.0% |

### 6. Product Performance

#### Revenue by Product Type

The leading displayed product categories are:

1. **Running Shoes — $1.62M**
2. **Tennis Shoes — $972K**
3. **Walking Shoes — $688K**
4. **Cycling Shoes — $529K**
5. **Climbing Shoes — $374K**

#### Orders by Product Type

The highest displayed order counts are:

1. **Running Shoes — 2.62K**
2. **Tennis Shoes — 1.59K**
3. **Walking Shoes — 1.10K**
4. **Cycling Shoes — 853**
5. **Climbing Shoes — 607**

### 7. Geographical Revenue Analysis

#### Top Cities by Revenue

- **Washington — $132K**
- **Houston — $100K**
- **New York City — $82K**
- **El Paso — $81K**
- **Dallas — $64K**

#### Revenue by Country

The dashboard includes a geographical map showing revenue by country. In the displayed view, the United States accounts for approximately **$4.60M**.

#### Revenue by Province/State

The displayed leading provinces/states include:

- **California — $535.79K**
- **Texas — $520.53K**
- **Florida — $400.84K**
- **New York — $258.71K**
- **Ohio — $167.65K**

### 8. Customer Analysis

#### Customer Retention

- **One-Time Customers — 2.39K**
- **Returning Customers — 2.04K**
- **Repeat Purchase Rate — 46.0%**

#### Customer Frequency Distribution

| Orders per Customer | Customers |
|---:|---:|
| 1 | 2,392 |
| 2 | 1,322 |
| 3 | 520 |
| 4 | 161 |
| 5 | 27 |
| 6 | 7 |
| 7 | 2 |

The majority of customers are concentrated in the one- and two-order groups.

#### Top Customers by Revenue

The dashboard identifies the highest-revenue customer IDs. Customer **1556** leads the displayed list at approximately **$7.63K**.

### 9. Customer Order Value Analysis

A separate view compares the Average Order Value associated with individual customers. The highest displayed value is approximately **$795.97** for customer ID **10**.

### 10. Tax Analysis

The dashboard compares:

- **Total Price USD — $4.60M**
- **Total Tax — $418.09K**

### 11. Peak Sales Heatmap

The heatmap analyzes sales intensity across Sunday through Saturday and across the 24 hourly periods. Darker/larger squares indicate higher sales activity.

## 🔎 Interactive Filters

The dashboard provides filters for:

- **Billing Address Province**
- **Product Type**
- **Gateway**
- **Customer Type**
- **State**

These filters allow the same dashboard to be used for different geographical, product, customer, and payment analyses.

## 🛠️ Tools & Technologies

- **Tableau Desktop**
- Tableau Calculated Fields
- Tableau Filters
- Tableau Maps
- KPI Cards
- Bar Charts
- Line/Area Charts
- Pie Chart
- Heatmap
- Geographical Analysis
- Customer Segmentation

## 🗂️ Dashboard Worksheets

The Tableau workbook contains analytical sheets including:

- KPI - Revenue
- KPI - Orders
- KPI - Customers
- KPI - AOV
- KPI - Repeat Purchase Rate
- Daily Revenue Trend
- Hourly Revenue Trend
- Revenue by Payment Gateway
- Orders by Payment Gateway
- Revenue by Country
- Top 10 Products by Revenue
- Top 10 Products by Orders
- Top 10 Provinces by Revenue
- Top 10 Cities by Revenue
- Top 10 Customers by Revenue
- Customer Order Value Analysis
- Customer Retention Analysis
- Customer Frequency Distribution
- Tax Analysis
- Peak Sales Heatmap
- Shopify Sales Analytics Dashboard

## 💡 Key Business Insights

- The store generated approximately **$4.60M in revenue** from **7.43K orders**.
- **Running Shoes** are the strongest displayed product category by both revenue and order volume.
- **Shopify Payments** accounts for about **58% of orders** and **58.5% of revenue**.
- The dashboard contains **4.43K customers**, including **2.04K returning customers**.
- The displayed **46.0% repeat purchase rate** indicates a substantial returning-customer segment.
- **California and Texas** are the leading displayed provinces/states by revenue.
- **Washington and Houston** are among the highest-revenue cities in the displayed city analysis.
- Sales activity is concentrated during daytime hours, with the displayed hourly trend reaching its highest point around **11 AM**.
- Customer frequency is heavily concentrated around one and two orders per customer.

## 🖼️ Dashboard Screenshots

Recommended repository structure:

```text
screenshots/
├── dashboard.png
├── top-products-revenue.png
├── top-products-orders.png
└── top-provinces-revenue.png
```

Then reference them in GitHub:

```markdown
![Shopify Sales Analytics Dashboard](screenshots/dashboard.png)
![Top Products by Revenue](screenshots/top-products-revenue.png)
![Top Products by Orders](screenshots/top-products-orders.png)
![Top Provinces by Revenue](screenshots/top-provinces-revenue.png)
```

## 📁 Suggested Repository Structure

```text
Shopify-Sales-Analytics/
│
├── README.md
├── Shopify Sales Analytics.twbx
│
├── screenshots/
│   ├── dashboard.png
│   ├── top-products-revenue.png
│   ├── top-products-orders.png
│   └── top-provinces-revenue.png
│
└── data/
    └── shopify_sales_data.csv
```

> Replace the workbook and dataset filenames above with the exact filenames you upload to GitHub.

## 🚀 How to Use

1. Clone or download this repository.
2. Open the Tableau workbook (`.twb` or `.twbx`) in **Tableau Desktop**.
3. Connect the workbook to the required data source if necessary.
4. Open the **SHOPIFY SALES ANALYTICS** dashboard.
5. Use the filters to explore sales performance by product, location, gateway, and customer type.
6. Interact with the individual worksheets for detailed analysis.

## 📌 Project Information

**Project Type:** Data Visualization & Business Analytics  
**Domain:** E-commerce / Sales Analytics  
**Primary Tool:** Tableau

## 👤 Author

**Tanim Naha**  
B.Tech CSE | Amity University Kolkata

GitHub: [tanimnaha](https://github.com/tanimnaha)

## ⭐ Project Highlights

This project demonstrates practical use of Tableau for:

- Business intelligence
- E-commerce analytics
- KPI development
- Customer analysis
- Product performance analysis
- Payment analytics
- Geographical visualization
- Time-series analysis
- Interactive dashboard design
