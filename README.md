# E-Commerce Sales Trends Dashboard

## Description
This repository contains an **Excel-based E-Commerce Sales Trends Dashboard** designed to analyze and visualize online retail sales data. The dashboard helps identify **sales trends, profitability, regional performance, and customer behavior**, enabling businesses to make **data-driven decisions**.

The dashboard is built using the **Global Superstore dataset** (2011–2014, United States) and covers three major product categories: **Furniture, Office Supplies, and Technology**.

---

## Dataset Overview
The dataset includes:  
- **Order Details:** Order date, ship date, shipping mode  
- **Customer Information:** Customer ID, name, segment, location  
- **Product Details:** Category, sub-category, product name  
- **Transaction Data:** Sales, quantity sold, discount applied, profit  

---

## Data Cleaning
- Extracted **year** from the Order Date column.  
- Removed **duplicates** and handled **missing values**.  
- Ensured dataset accuracy for analysis.  

---

## Key Analyses & Insights

### 1. Sales & Profit Trends
- Created a **pivot table** (Month × Sales & Profit) and visualized using a **combo chart**.  
- Observed months with **high sales but lower profit**, indicating possible discounts or promotions impacting margins.

### 2. Profit by Product Category
- Visualized with a **waterfall chart**:  
  - Technology: $144.45K → highest contributor  
  - Office Supplies: $122.49K  
  - Furniture: $18.45K → lowest  
- Insight: **Furniture has low profitability despite high sales**, while **Technology drives most profit**.

### 3. Sales Distribution by Category
- Visualized using a **donut chart**:  
  - Furniture: 32.43%  
  - Office Supplies: 32.67%  
  - Technology: 34.90%  
- Insight: **Sales share is balanced**, but **profit contribution is uneven**.

### 4. Regional Sales
- Map chart highlights top-performing states: **California, New York, Texas**.  
- Insight: Opportunity to **target underperforming regions** with marketing campaigns.

### 5. Top 5 Sub-Categories by Sales
- Horizontal bar chart: **Phones, Chairs, Storage, Tables, Binders**  
- Insight: Chairs and Phones are **key revenue drivers**, but profitability evaluation is needed.

---

## Dashboard Features
- **KPI Cards:**  
  - Sales: $706,146.37 → +20.62% YOY  
  - Profit: $91,979.13 → +14.41% YOY  
  - Quantity: 11,608 units → +27.45%  
  - Orders: 3,020 → +28.64%  
  - Profit Margin: 13.03% → YOY dropped 5.15%  
- **Filters:** Year, Region, Segment for customized analysis.  
- Insight: While **sales and orders are increasing**, margins are **tightening**, indicating rising costs or discounts.

---

## Conclusion
This dashboard provides a **holistic view of e-commerce performance**, combining high-level KPIs with detailed drill-downs.  
It helps decision-makers:  
- Identify **growth opportunities**  
- Spot **weaknesses in margins**  
- Focus on **profitable categories and regions**  

By continuously tracking these trends, businesses can make **data-driven decisions** to boost revenue and optimize profitability.

---

## How to Use
1. Download the Excel file (`Dashboard.xlsx`) from this repository.  
2. Open in **Microsoft Excel**.  
3. Explore **interactive charts, pivot tables, and KPI cards** to analyze sales trends.  

---

## License
This project is **open-source** and available for personal or educational use.
