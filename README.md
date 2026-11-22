# Blinkit Quick Commerce Analytics

**Data-Driven Analysis of Quick Commerce Retail Operations and Product
Performance**

Blinkit Quick Commerce Analytics is a Business Intelligence project
built using **Microsoft Power BI** to explore sales performance, product
categories, city and dark-store performance, delivery experience,
customer mix, payment preferences, discounts, and order outcomes.

The project transforms order-level retail data into an interactive
dashboard with key performance indicators (KPIs), visual comparisons,
and filters for business analysis.

## Project Overview

  -----------------------------------------------------------------------
  Item                                Details
  ----------------------------------- -----------------------------------
  Project name                        Blinkit Quick Commerce Analytics

  Domain                              Business Intelligence, Data
                                      Analytics, Retail Operations

  Platform                            Microsoft Power BI Desktop

  Data source                         Blinkit Quick Commerce Sales and
                                      Operations Excel workbook

  Main worksheet                      `Blinkit Sales Data`

  Supporting worksheets               `City Lookup`, `Category Lookup`

  Main worksheet size                 600 records and 22 columns

  Dashboard reporting period shown    01 January 2026 -- 12 August 2026
  -----------------------------------------------------------------------

> **Dataset note:** The supplied working Excel workbook contains 600
> records in the main sales worksheet. Dashboard figures reflect the
> selected date range and filter context; changing slicers can change
> the results.

## Objectives

-   Analyse overall sales and order performance using business KPIs.
-   Compare sales and discounts across product categories.
-   Identify high- and low-performing cities and dark stores.
-   Examine monthly sales trends.
-   Analyse delivery time and customer ratings.
-   Understand customer-type and payment-method distributions.
-   Monitor delivered, returned, and cancelled orders.
-   Present the analysis through an interactive Power BI dashboard.

## Tools and Technologies

-   **Microsoft Power BI Desktop** -- dashboard development and data
    visualization.
-   **Power Query** -- data preparation and transformation.
-   **DAX (Data Analysis Expressions)** -- KPI and business measure
    calculations.
-   **Microsoft Excel** -- source data and lookup worksheets.
-   **Data Modelling** -- organizing and relating analytical data.

## Dataset Description

The main worksheet, `Blinkit Sales Data`, contains order-level fields
used for the analysis, including:

-   Order ID and Order Date
-   City and Dark Store
-   Category and Product
-   Quantity and Unit Price
-   Discount Percentage and Discount Amount
-   Gross Sales and Net Sales
-   Delivery Time (Min)
-   Customer Rating
-   Payment Method
-   Customer Type
-   Order Status
-   Month, Month Number, Quarter, Day, and Weekday

The workbook also includes `City Lookup` and `Category Lookup`
worksheets.

## Data Preparation and Methodology

The project follows this workflow:

1.  **Data source:** Load the Excel workbook into Power BI.
2.  **Data preparation:** Use Power Query to inspect and prepare the
    source data and set appropriate data types.
3.  **Data modelling:** Use the available sales and lookup data to
    organize the model for analysis.
4.  **DAX calculations:** Create measures for sales, orders, quantity,
    average order value, delivery time, and customer rating.
5.  **Visualization:** Build KPI cards, bar charts, a line chart, a
    combination chart, and doughnut charts.
6.  **Analysis:** Use slicers to explore the dashboard by order date,
    city, and category.

**Workflow:**\
`Excel Workbook → Power Query → Data Preparation → Data Model → DAX Measures → Power BI Visualizations → Interactive Dashboard → Business Insights`

## Dashboard Features

The dashboard includes six KPI cards, three slicers, and nine analytical
visualizations.

### Key Performance Indicators

  KPI                           Dashboard value
  --------------------------- -----------------
  Total Sales                            238.5K
  Total Orders                              573
  Total Quantity                          1,732
  Average Order Value (AOV)                 416
  Average Delivery Time                    12.7
  Average Rating                            4.3

These values are from the dashboard screenshot for the selected
reporting period of **01 January 2026 to 12 August 2026**. Exact values
can vary with filter selections.

### Visualizations

1.  **Discount by Category** -- compares discount amounts across product
    categories.
2.  **Category Sales Performance** -- compares net sales by category.
3.  **Monthly Sales Performance** -- displays the monthly sales trend.
4.  **City-wise Sales Performance** -- compares sales across cities.
5.  **Dark Store Performance** -- compares sales across dark stores.
6.  **Delivery & Customer Experience** -- presents delivery-time and
    customer-rating measures by city.
7.  **Payment Method Split** -- shows the distribution of orders by
    payment method.
8.  **Customer Mix** -- compares new and returning customer orders.
9.  **Order Status Mix** -- displays delivered, returned, and cancelled
    order distribution.

### Interactive Filters

-   **Order Date** -- select a reporting date range.
-   **City** -- filter the dashboard by city.
-   **Category** -- filter the dashboard by product category.

## Selected Dashboard Insights

The following observations are based on the dashboard view shown for the
selected date range:

-   March is the highest month in the displayed monthly sales trend.
-   Pet Care is the leading category in the displayed category sales
    comparison.
-   Pune is the highest-performing city in the displayed city-wise sales
    comparison.
-   Dark Store A leads the five stores shown.
-   UPI is the most-used payment method in the displayed payment split.
-   Delivered orders make up the largest share of the displayed
    order-status distribution.
-   Returning-customer orders exceed new-customer orders in the
    displayed customer mix.

These are observations from the selected dashboard view, not fixed
results for every possible slicer selection.

## DAX Measures

The following examples represent the core KPI calculations used in the
dashboard. They assume the table and column names match the supplied
Power BI model.

### Total Sales

``` dax
Total Sales =
SUM('Blinkit Sales Data'[Net Sales])
```

### Total Orders

``` dax
Total Orders =
DISTINCTCOUNT('Blinkit Sales Data'[Order ID])
```

### Total Quantity

``` dax
Total Quantity =
SUM('Blinkit Sales Data'[Quantity])
```

### Average Order Value

``` dax
AOV =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)
```

### Average Rating

``` dax
Average Rating =
AVERAGE('Blinkit Sales Data'[Customer Rating])
```

### Average Delivery Time

``` dax
AVG DELIVERY =
AVERAGE('Blinkit Sales Data'[Delivery Time (Min)])
```

## How to View the Project

1.  Download or clone this repository.
2.  Open the `.pbix` report file using **Microsoft Power BI Desktop**.
3.  If the report prompts for a data source, locate the supplied Excel
    workbook and update the source path.
4.  Refresh the data if required.
5.  Use the Order Date, City, and Category slicers to interact with the
    dashboard.

## Future Enhancements

-   Connect a larger and regularly refreshed dataset.
-   Add inventory availability and stock-out analysis when the required
    data is available.
-   Extend product-level and store-level performance analysis.
-   Add drill-through pages and richer report tooltips.
-   Publish the report through Power BI Service with an appropriate
    refresh and access setup.

## Conclusion

Blinkit Quick Commerce Analytics demonstrates how Power BI, Power Query,
data modelling, and DAX can be used to turn retail order data into an
interactive Business Intelligence dashboard. It brings sales, product,
location, delivery, customer, payment, and order-status analysis into
one report to support data-driven business understanding.

------------------------------------------------------------------------

**Project:** Blinkit Quick Commerce Analytics\
**Platform:** Microsoft Power BI Desktop\
**Domain:** Business Intelligence and Retail Analytics
