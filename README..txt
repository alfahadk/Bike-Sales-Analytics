# Bike Sales Analytics Dashboard | Power BI

An interactive Business Intelligence project developed using **Microsoft Power BI** to analyze bike sales performance and generate meaningful business insights through data visualization.

## Project Overview

This project focuses on analyzing bike sales data to understand business performance across different dimensions, including revenue, orders, products, customers, stores, and staff.

The dashboard transforms raw sales data into interactive visual reports, helping users monitor key performance indicators (KPIs), identify sales trends, compare performance, and explore customer and store-level insights.

## Project Objectives

- Analyze overall sales and revenue performance.
- Monitor total orders and product quantities sold.
- Identify top-performing brands and product categories.
- Understand customer distribution across states and cities.
- Compare revenue performance across different stores.
- Evaluate staff performance based on orders handled.
- Build interactive dashboards for business decision-making.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculated columns |
| Data Modeling | Relationships between tables |
| Microsoft Excel / CSV | Data storage and preparation |

## Dashboard Pages

### 1. Sales Overview

Provides a high-level view of business performance.

Key components:
- Total Revenue
- Total Orders
- Total Quantity Sold
- Average Order Value
- Monthly Revenue Trend
- Revenue by Brand
- Sales by Product Category
- Revenue by State

### 2. Customer & Store Analytics

Focuses on customer distribution and operational performance.

Key components:
- Total Customers
- Total Stores
- Total Staff
- Revenue per Customer
- Customers by State
- Top 10 Cities by Customers
- Revenue by Store
- Orders Handled by Staff

## Key Performance Indicators (KPIs)

| KPI | Description |
|---|---|
| Total Revenue | Total sales value generated |
| Total Orders | Number of unique orders |
| Total Quantity | Total quantity of products sold |
| Average Order Value | Revenue divided by total orders |
| Total Customers | Number of unique customers |
| Total Stores | Number of unique stores |
| Total Staff | Number of unique staff members |
| Revenue per Customer | Revenue divided by total customers |

## DAX Measures

Examples of DAX calculations used in this project:

**Total Revenue**
```dax
Total Revenue =
SUMX(
    'Order Items',
    'Order Items'[list_price] *
    'Order Items'[quantity]
)
```

**Total Orders**
```dax
Total Orders =
DISTINCTCOUNT(Orders[order_id])
```

**Total Quantity**
```dax
Total Quantity =
SUM('Order Items'[quantity])
```

**Average Order Value**
```dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders],
    0
)
```

**Revenue per Customer**
```dax
Revenue per Customer =
DIVIDE(
    [Total Revenue],
    [Total Customers],
    0
)
```

## Interactive Features

- Date-based filtering
- State, brand, and category slicers
- Store and staff filters
- Top 10 city analysis
- Dynamic KPI cards
- Interactive charts and cross-filtering

## Project Structure

```text
Bike-Sales-Analytics/
│
├── Dashboard/
│   └── Bike_Sales_Analytics.pbix
│
├── Screenshots/
│   ├── sales_overview.png
│   └── customer_store_analysis.png
│
├── Dataset/
│   └── dataset.csv
│
└── README.md
```

## Business Value

This dashboard demonstrates how business data can be transformed into actionable information.

It supports:
- Sales performance monitoring
- Customer segmentation and geographic analysis
- Product and brand performance evaluation
- Store-level performance comparison
- Operational performance monitoring

## Future Improvements

- Add year-over-year revenue analysis.
- Develop profit and discount analysis.
- Implement advanced customer segmentation.
- Add sales forecasting.
- Enhance drill-through and tooltip functionality.

## How to Use

1. Clone or download this repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. If required, update the dataset source path.
4. Refresh the data.
5. Explore the dashboard using the interactive slicers and visuals.

## Author

**Alfahad K**

Data Science & Analytics Graduate | Aspiring Data Analyst

- GitHub: https://github.com/alfahadk
- LinkedIn: https://www.linkedin.com/in/alfahadk/

---

*This project was developed as part of my practical learning in Business Intelligence, data analytics, and dashboard development.*