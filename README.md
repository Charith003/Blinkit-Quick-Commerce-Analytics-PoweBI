# Blinkit – Quick Commerce Business Intelligence & Analytics

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Microsoft-Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Power%20Query-Data%20Transformation-5E5E5E?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DAX-Business%20Metrics-0078D4?style=for-the-badge" />
</p>

<p align="center">
  <b>Transforming Quick-Commerce Data into Actionable Business Intelligence</b>
  <br/>
  An interactive Power BI analytics solution exploring sales performance, customer behaviour, product categories, delivery efficiency, and retail operations.
</p>

<p align="center">
  <a href="#project-overview">Overview</a> •
  <a href="#key-performance-indicators">KPIs</a> •
  <a href="#dashboard-features">Features</a> •
  <a href="#business-insights">Insights</a> •
  <a href="#technical-implementation">Implementation</a> •
  <a href="#how-to-run-the-project">Get Started</a>
</p>

---

## Project Overview

**Blinkit Quick Commerce Analytics** is an interactive Business Intelligence project developed using Microsoft Power BI to analyse quick-commerce retail operations and business performance.

The project transforms raw order-level sales data into meaningful business insights through data preparation, data modelling, DAX calculations, and interactive visualizations.

It provides a consolidated analytical view of key business dimensions, including:

- Sales and revenue performance
- Product and category contribution
- City-wise and dark-store performance
- Monthly sales trends
- Delivery efficiency and customer satisfaction
- Customer segmentation and purchasing behaviour
- Payment preferences
- Order fulfilment and status distribution

The dashboard enables users to explore business performance through interactive filters and visual comparisons, supporting data-driven operational and strategic decisions.

### Business Problem

Quick-commerce businesses generate large volumes of transactional data across products, customers, locations, payments, and deliveries.

Without proper analysis, identifying revenue drivers, operational inefficiencies, customer preferences, and performance gaps becomes difficult.

**This project addresses that challenge by converting raw retail data into an interactive analytical dashboard.**

### Project Objectives

| Objective | Business Value |
|---|---|
| Sales Analysis | Understand revenue and order performance |
| Category Analysis | Identify high-performing product categories |
| Geographic Analysis | Compare city-wise sales performance |
| Store Analysis | Evaluate dark-store contribution |
| Delivery Analysis | Monitor delivery efficiency |
| Customer Analysis | Understand customer purchasing patterns |
| Payment Analysis | Identify preferred payment methods |
| Order Analysis | Monitor order fulfilment outcomes |

---

## Key Performance Indicators

The dashboard presents six primary KPIs to provide an overview of business performance.

<p align="center">
  <img src="https://img.shields.io/badge/Total%20Sales-238.5K-16A34A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Total%20Orders-573-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Total%20Quantity-1%2C732-7C3AED?style=for-the-badge" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Average%20Order%20Value-416-EA580C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Avg%20Delivery%20Time-12.7%20min-0891B2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Average%20Rating-4.3%2F5-D97706?style=for-the-badge" />
</p>

| KPI | Value | Description |
|---|---:|---|
| Total Sales | 238.5K | Total net sales generated |
| Total Orders | 573 | Distinct orders received |
| Total Quantity | 1,732 | Total products sold |
| Average Order Value | 416 | Average revenue per order |
| Average Delivery Time | 12.7 min | Average delivery duration |
| Average Rating | 4.3/5 | Average customer rating |

> **Note:** KPI values represent the documented dashboard view for the selected reporting period. They can change when interactive filters are applied.

---

## Dataset and Data Structure

The project uses an Excel-based Blinkit Quick Commerce Sales and Operations dataset.

### Dataset Information

| Attribute | Details |
|---|---|
| Source File | Blinkit_Dashboard_Raw_Data.xlsx |
| Main Worksheet | Blinkit Sales Data |
| Supporting Worksheets | City Lookup, Category Lookup |
| Main Dataset Size | 600 records |
| Number of Columns | 22 |
| Reporting Period | 01 January 2026 – 12 August 2026 |
| Data Format | Excel (.xlsx) |

### Key Data Attributes

<details>
<summary><b>View dataset columns and descriptions</b></summary>

| Data Category | Attributes |
|---|---|
| Order Information | Order ID, Order Date |
| Geographic Information | City, Dark Store |
| Product Information | Category, Product |
| Sales Information | Quantity, Unit Price, Gross Sales, Net Sales |
| Discount Information | Discount Percentage, Discount Amount |
| Delivery Information | Delivery Time (Min) |
| Customer Information | Customer Rating, Customer Type |
| Payment Information | Payment Method |
| Order Management | Order Status |
| Time Intelligence | Month, Month Number, Quarter, Day, Weekday |

</details>

---

## Dashboard Features

The dashboard includes six KPI cards, three interactive slicers, and nine analytical visualizations.

### 1. Discount by Category

- Evaluates discount distribution across product categories.
- Helps identify categories receiving higher discounts.
- Supports promotional performance analysis.

### 2. Category Sales Performance

- Compares net sales across product categories.
- Identifies leading and underperforming categories.
- Supports product portfolio analysis.

### 3. Monthly Sales Performance

- Tracks monthly revenue trends.
- Highlights seasonal patterns and sales fluctuations.
- Helps identify high-performing periods.

### 4. City-wise Sales Performance

- Compares sales contribution across cities.
- Identifies geographically strong markets.
- Supports location-based performance analysis.

### 5. Dark Store Performance

- Evaluates revenue contribution across dark stores.
- Identifies high-performing and low-performing locations.
- Supports operational comparisons.

### 6. Delivery and Customer Experience

- Analyses average delivery time and customer ratings.
- Helps evaluate delivery efficiency.
- Connects operational performance with customer experience.

### 7. Payment Method Split

- Analyses payment preferences.
- Compares transaction distribution across payment methods.
- Helps understand customer payment behaviour.

### 8. Customer Mix

- Compares new and returning customer orders.
- Provides visibility into customer composition.
- Supports customer retention analysis.

### 9. Order Status Mix

- Analyses delivered, returned, and cancelled orders.
- Provides visibility into fulfilment outcomes.
- Helps identify potential operational issues.

---

## Interactive Dashboard Controls

The dashboard includes three interactive slicers.

| Filter | Function |
|---|---|
| Order Date | Analyse performance across selected date ranges |
| City | Explore city-specific business performance |
| Category | Compare individual product categories |

### Interactive Capabilities

- Dynamic KPI updates.
- Cross-filtering between visualizations.
- Date-based performance exploration.
- Geographic and category-level comparisons.
- Context-sensitive business analysis.

---

## Business Insights

Based on the documented dashboard view:

| Analytical Area | Observation |
|---|---|
| Monthly Sales | March recorded the highest displayed monthly sales |
| Product Category | Pet Care was the leading category |
| City Performance | Pune recorded the highest displayed sales |
| Dark Store Performance | Dark Store A led the five stores shown |
| Payment Preferences | UPI was the most-used payment method |
| Order Fulfilment | Delivered orders represented the largest share |
| Customer Mix | Returning-customer orders exceeded new-customer orders |

### Business Interpretation

1. **Revenue Optimization:** Category-level sales analysis can help identify opportunities to optimize product assortment.

2. **Geographic Expansion:** City-wise comparisons can help identify stronger markets and potential expansion opportunities.

3. **Store Performance:** Dark-store comparisons provide visibility into differences in location-level performance.

4. **Customer Retention:** Returning-customer order analysis helps understand the importance of repeat purchasing.

5. **Operational Efficiency:** Delivery-time and order-status metrics provide insights into fulfilment performance.

6. **Payment Experience:** Payment distribution helps understand customer transaction preferences.

> These findings describe the selected dashboard state, not universal conclusions for every filter selection.

---

## Technical Implementation

### Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and business measures |
| Microsoft Excel | Data source and lookup tables |
| Data Modelling | Organizing analytical data |

### Data Analytics Workflow

```mermaid
flowchart TD
    A["Excel Source Dataset"] --> B["Power BI Data Import"]
    B --> C["Power Query"]
    C --> D["Data Cleaning & Transformation"]
    D --> E["Data Modelling"]
    E --> F["DAX Measures"]
    F --> G["Interactive Visualizations"]
    G --> H["Business Intelligence Dashboard"]
    H --> I["Business Insights & Decisions"]

    style A fill:#217346,color:#fff
    style C fill:#5E5E5E,color:#fff
    style F fill:#0078D4,color:#fff
    style H fill:#F2C811,color:#000
    style I fill:#16A34A,color:#fff
```

### Data Preparation

The project follows a structured data preparation process:

1. Import the Excel workbook into Power BI.
2. Inspect the source data and column structure.
3. Prepare data using Power Query.
4. Set appropriate data types.
5. Organize sales and lookup data for analysis.
6. Create DAX measures for business KPIs.
7. Develop visualizations and interactive slicers.
8. Validate dashboard outputs against the selected dataset and filter context.

---

## DAX Measures

The following DAX measures represent the core calculations documented for the dashboard.

<details>
<summary><b>1. Total Sales</b></summary>

```dax
Total Sales =
SUM('Blinkit Sales Data'[Net Sales])
```

Calculates total net sales.

</details>

<details>
<summary><b>2. Total Orders</b></summary>

```dax
Total Orders =
DISTINCTCOUNT('Blinkit Sales Data'[Order ID])
```

Calculates the number of unique orders.

</details>

<details>
<summary><b>3. Total Quantity</b></summary>

```dax
Total Quantity =
SUM('Blinkit Sales Data'[Quantity])
```

Calculates the total quantity of products sold.

</details>

<details>
<summary><b>4. Average Order Value</b></summary>

```dax
AOV =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)
```

Calculates average revenue generated per order.

</details>

<details>
<summary><b>5. Average Rating</b></summary>

```dax
Average Rating =
AVERAGE('Blinkit Sales Data'[Customer Rating])
```

Calculates the average customer rating.

</details>

<details>
<summary><b>6. Average Delivery Time</b></summary>

```dax
AVG DELIVERY =
AVERAGE('Blinkit Sales Data'[Delivery Time (Min)])
```

Calculates the average delivery duration in minutes.

</details>

---

## Repository Structure

```text
Blinkit-Quick-Commerce-Analytics-PoweBI/
│
├── Blinkit_Dashboard_Raw_Data.xlsx
│
├── Blinkit_Quick_Commerce_Analytics.pbix
│
└── README.md
```

### Project Resources

| Resource | Description |
|---|---|
| [Power BI Dashboard (.pbix)](Blinkit_Quick_Commerce_Analytics.pbix) | Download and explore the interactive dashboard |
| [Excel Dataset (.xlsx)](Blinkit_Dashboard_Raw_Data.xlsx) | Access the source sales and lookup data |
| [README Documentation](README.md) | Project overview and implementation details |

---

## How to Run the Project

Follow these steps to explore the dashboard on your local machine.

### Prerequisites

- Microsoft Power BI Desktop.
- Microsoft Excel or a compatible spreadsheet application.
- Windows operating system recommended for Power BI Desktop.

### Installation and Execution

**Step 1 – Clone the Repository**

```bash
git clone https://github.com/Charith003/Blinkit-Quick-Commerce-Analytics-PoweBI.git
```

**Step 2 – Navigate to the Project Directory**

```bash
cd Blinkit-Quick-Commerce-Analytics-PoweBI
```

**Step 3 – Open the Power BI File**

Open:

```text
Blinkit_Quick_Commerce_Analytics.pbix
```

using Microsoft Power BI Desktop.

**Step 4 – Configure the Data Source**

If Power BI requests the source file location, select:

```text
Blinkit_Dashboard_Raw_Data.xlsx
```

**Step 5 – Refresh the Dataset**

Refresh the data if required and verify that the report visuals load correctly.

**Step 6 – Explore the Dashboard**

Use the Order Date, City, and Category slicers to interact with the report and explore business performance.

---

## Future Enhancements

The project can be extended with additional analytical capabilities:

- [ ] Integrate larger and regularly refreshed sales datasets.
- [ ] Implement inventory and stock-out analysis.
- [ ] Develop advanced customer segmentation.
- [ ] Add customer lifetime value analysis.
- [ ] Introduce product-level profitability analysis.
- [ ] Add drill-through pages and advanced report tooltips.
- [ ] Implement delivery SLA and operational efficiency metrics.
- [ ] Integrate Power BI Service for online report publishing.
- [ ] Configure scheduled data refresh.
- [ ] Develop predictive sales forecasting.

---

## Skills Demonstrated

This project demonstrates practical application of:

### Business Intelligence

- Interactive dashboard development
- KPI monitoring
- Business performance analysis
- Data visualization

### Data Analytics

- Data preparation
- Data transformation
- Data modelling
- Exploratory data analysis

### Power BI

- Power Query
- DAX calculations
- Interactive slicers
- Analytical visualizations
- Business reporting

### Business Understanding

- Retail analytics
- Revenue analysis
- Customer behaviour analysis
- Operational performance monitoring
- Data-driven decision-making

---

## About the Developer

<p align="center">
  <b>Charith Mandhalapu</b>
  <br/>
  Aspiring Data Analyst | Business Intelligence Enthusiast | AI & ML Developer
  <br/><br/>
  <a href="https://github.com/Charith003">
    <img src="https://img.shields.io/badge/GitHub-Charith003-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://charith-ai-design-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-Visit-0A66C2?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
</p>

B.Tech Computer Science and Engineering (Artificial Intelligence & Machine Learning) student at SRM Institute of Science and Technology, Chennai.

Interested in building data-driven applications, Business Intelligence solutions, AI-powered systems, and scalable software products.

---

## Support

If you find this project useful or interesting:

- Star this repository.
- Fork the project.
- Share it with others interested in Data Analytics and Power BI.
- Suggest improvements and additional analytical features.

---

<p align="center">
  <b>Built with Microsoft Power BI, Excel, Power Query & DAX</b>
  <br/>
  Turning Data into Decisions. Driving Insights through Analytics.
  <br/><br/>
  <img src="https://img.shields.io/badge/Project-Blinkit%20Analytics-F2C811?style=flat-square" />
  <img src="https://img.shields.io/badge/Domain-Business%20Intelligence-217346?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square" />
</p>
