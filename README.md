# Datafrik Retail Sales Performance Project

[![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Power Query](https://img.shields.io/badge/Data%20preparation-Power%20Query-742774)](https://support.microsoft.com/excel)
[![Power Pivot](https://img.shields.io/badge/Data%20modeling-Power%20Pivot-217346)](https://support.microsoft.com/excel)
[![Dashboard](https://img.shields.io/badge/Deliverable-Interactive%20dashboard-1f6feb)](#dashboard)
[![Coverage](https://img.shields.io/badge/Coverage-2024--2025-6f42c1)](#dataset)

A Datafrik learning project that turns retail sales data into an interactive Excel dashboard covering 2024–2025. The workflow combines Excel fundamentals, Power Query, Power Pivot, Pivot Tables, KPIs, charts, and dashboard design.

The repository is based on the project documentation published in [“From Excel Fundamentals to an Interactive Dashboard: My Retail Sales Analytics Journey”](https://medium.com/@infolinkmuoki/from-excel-fundamentals-to-an-interactive-dashboard-my-retail-sales-analytics-journey-aa0ae9b0813d), written by [Dennis Muoki](https://medium.com/@infolinkmuoki).

> **Accuracy note:** The source article publishes screenshots and selected dashboard figures, but it does not publish the original `.xlsx` workbook or the complete row-level dataset. The included Excel file is therefore a documentation companion built only from information explicitly published in the article. It does not claim to be the original source workbook.

## Table of contents

- [Project overview](#project-overview)

- [Objectives](#objectives)

- [Dataset](#dataset)

- [Data cleaning](#data-cleaning)

- [Analysis](#analysis)

- [Pivot Tables](#pivot-tables)

- [Dashboard](#dashboard)

- [Key insights](#key-insights)

- [Recommendations](#recommendations)

- [Tools used](#tools-used)

- [Repository contents](#repository-contents)

- [Conclusion](#conclusion)

- [Source documentation](#source-documentation)

## [![Project overview](https://img.shields.io/badge/01-Project%20overview-0b7285)](#project-overview)

The project follows a practical path from raw retail sales information to a dashboard that supports performance monitoring and exploration. The dashboard brings together transaction activity, product categories, sales channels, payment methods, countries, monthly revenue, and year-over-year comparison.

The documented dashboard includes KPI cards, charts, slicers, and navigation sections for **Overview**, **Summary**, and **Analysis**.

## [![Objectives](https://img.shields.io/badge/02-Objectives-0b7285)](#objectives)

The analysis was shaped by these business questions:

- How much revenue is the business generating?

- How many transactions are being completed?

- What is the total quantity of products sold?

- How does revenue change from month to month?

- Which products generate the most revenue?

- Which countries contribute most to total revenue?

- How are customers paying for purchases?

- How does the current year compare with the previous year?

## [![Dataset](https://img.shields.io/badge/03-Dataset-0b7285)](#dataset)

The documented project uses retail sales information for **2024 and 2025**. The dashboard covers these dimensions:

- Sales revenue

- Transaction counts

- Quantity sold

- Product names

- Product categories

- Sales channels

- Payment methods

- Countries

- Monthly revenue

The published category values are **Beverages, Dairy, Food, Household, and Personal Care**. The published sales-channel values are **Distributor, Online, Retail, and Wholesale**.

The five countries shown in the dashboard are **India, South Africa, the United Kingdom, the United States, and Nigeria**.

## [![Data cleaning](https://img.shields.io/badge/04-Data%20cleaning-0b7285)](#data-cleaning)

Power Query was used to prepare the data. The documented preparation activities included:

- Transforming data into a more usable structure

- Replacing inconsistent values

- Creating conditional columns

- Removing duplicates

The purpose of these steps was to improve data quality and create a more organised, repeatable foundation for analysis.

![Power Query data preparation](https://private-us-east-1.manuscdn.com/sessionFile/637K55W8P5JyEkJKRDnxIp/sandbox/WYERpKsE8XpkIBTCLGeKxe-images_1797583555895_na1fn_L2hvbWUvdWJ1bnR1L2RhdGFmcmlrLXJldGFpbC1zYWxlcy1wZXJmb3JtYW5jZS1wcm9qZWN0L0ltYWdlcy8wMS1wb3dlci1xdWVyeS1kYXRhLXByZXBhcmF0aW9u.png?Expires=1797756357&Signature=MEUCIQDFWs4U77FxjjDIwb6Uk8LznL612EMQ~2EN7SuVivPRtQIgY583B91IjSRmMuix4au-~bJdjjWZc1lIg52HtdQkqR8_&Key-Pair-Id=K1K5N5YNBUUMMN)

*Power Query data preparation screenshot from the source article.*

## [![Analysis](https://img.shields.io/badge/05-Analysis-0b7285)](#analysis)

The analytical focus was on total revenue, transaction volume, quantity sold, product performance, payment methods, and revenue across countries.

The dashboard uses three primary KPIs:

- **Total Revenue:** revenue generated during the selected period

- **Total Transactions:** number of recorded transactions

- **Total Quantity:** total quantity of products sold

A **Year-over-Year (YoY) growth indicator** provides a comparison across years.

## [![Pivot Tables](https://img.shields.io/badge/06-Pivot%20Tables-0b7285)](#pivot-tables)

Pivot Tables were used to summarise information, compare categories, and examine performance without manually calculating every result. They support the transition from individual transaction records to aggregated views of revenue, transactions, quantity, products, payment methods, and countries.

Power Pivot supported the data-modeling and advanced-analysis part of the workflow.

![Excel foundations](https://private-us-east-1.manuscdn.com/sessionFile/637K55W8P5JyEkJKRDnxIp/sandbox/WYERpKsE8XpkIBTCLGeKxe-images_1797583555895_na1fn_L2hvbWUvdWJ1bnR1L2RhdGFmcmlrLXJldGFpbC1zYWxlcy1wZXJmb3JtYW5jZS1wcm9qZWN0L0ltYWdlcy8wMi1leGNlbC1mb3VuZGF0aW9ucw.png?Expires=1797756357&Signature=MEUCIQDDXVv7CoepIqtIvc~uR2~tuMCIxvRXbzp4rIHIx3c6FgIgSIxL3SeonobqQAlLautJbR2ztikttoQ9LI65tAZD72s_&Key-Pair-Id=K1K5N5YNBUUMMN)

*Excel foundations screenshot from the source article.*

## [![Dashboard](https://img.shields.io/badge/07-Dashboard-0b7285)](#dashboard)

The dashboard combines KPI cards, filters, navigation, and visuals in one interface.

### Revenue by month

A line chart shows monthly revenue trends from January to December. It supports review of fluctuations and periods of stronger or weaker performance.

### Top five products by revenue

A horizontal bar chart compares the five leading products by revenue. The documented top five are **Dangote Sugar 50kg, Bournvita 500g, Peak Milk 400g, Power Oil 5L, and Ariel Detergent 1kg**.

### Transactions by payment method

A doughnut chart presents transactions across **Cash, Credit, POS, and Transfer**.

### Revenue by country

A horizontal bar chart compares revenue across India, South Africa, the United Kingdom, the United States, and Nigeria.

### Interactive slicers and navigation

Slicers are available for **Year, Category, and Sales Channel**. Navigation is organised into **Overview, Summary, and Analysis** sections.

![Retail sales dashboard](https://private-us-east-1.manuscdn.com/sessionFile/637K55W8P5JyEkJKRDnxIp/sandbox/WYERpKsE8XpkIBTCLGeKxe-images_1797583555895_na1fn_L2hvbWUvdWJ1bnR1L2RhdGFmcmlrLXJldGFpbC1zYWxlcy1wZXJmb3JtYW5jZS1wcm9qZWN0L0ltYWdlcy8wMy1yZXRhaWwtc2FsZXMtZGFzaGJvYXJk.png?Expires=1797756357&Signature=MEQCIDFZWRK28wRyis5benBwhzi41yTdmFGnXnbDWlneEDMMAiBjDsEzEbwnbqnOUrDL43YGYxxxJzPo3CEfo7ZMs0fFLw__&Key-Pair-Id=K1K5N5YNBUUMMN)

*Retail sales dashboard screenshot from the source article.*

## [![Key insights](https://img.shields.io/badge/08-Key%20insights-0b7285)](#key-insights)

The published dashboard figures are:

| Indicator | Documented result |
| --- | --- |
| Total revenue | 49,134,250 |
| YoY growth | 110.5% |
| Total transactions | 250 |
| Total quantity | 4,805 |

### Revenue by country

| Country | Revenue |
| --- | --- |
| India | 13,856,125 |
| South Africa | 10,112,175 |
| United Kingdom | 8,634,000 |
| United States | 8,580,625 |
| Nigeria | 7,941,325 |

### Product performance

**Dangote Sugar 50kg** is the documented top product, with revenue of **11,528,250**. The other products shown in the documented top-five list are Bournvita 500g, Peak Milk 400g, Power Oil 5L, and Ariel Detergent 1kg.

### Payment methods

The documented transaction counts range from **57 to 68** across Cash, Credit, POS, and Transfer. The article describes the distribution as relatively balanced.

## [![Recommendations](https://img.shields.io/badge/09-Recommendations-0b7285)](#recommendations)

The source documentation identifies these follow-up opportunities:

1. Investigate what is driving performance in India and South Africa and whether similar opportunities exist in other markets.

1. Review demand, pricing, stock availability, and profitability for leading products. The article identifies margin analysis as a useful next step.

1. Monitor monthly revenue trends to identify demand changes, unusual fluctuations, and sales-planning needs.

1. Review payment preferences across Cash, Credit, POS, and Transfer.

1. Use the Year, Category, and Sales Channel slicers to examine segments that may be hidden in overall figures.

## [![Tools used](https://img.shields.io/badge/10-Tools%20used-0b7285)](#tools-used)

- Microsoft Excel

- Excel formulas and functions

- Power Query

- Power Pivot

- Pivot Tables

- Excel charts

- Excel slicers

- KPI and dashboard design

- GitHub for portfolio documentation

## [![Repository contents](https://img.shields.io/badge/11-Repository%20contents-0b7285)](#repository-contents)

```
.
├── Images/
│   ├── 01-power-query-data-preparation.png
│   ├── 02-excel-foundations.png
│   └── 03-retail-sales-dashboard.png
├── Datafrik_Retail_Sales_Performance_Project.xlsx
├── ATTRIBUTION.md
└── README.md
```

The Excel companion contains documentation sheets for the published dashboard metrics, country revenue, documented product names, payment-method scope, dataset dimensions, and source attribution. It intentionally does not create unpublished transaction rows or unpublished breakdowns.

## [![Conclusion](https://img.shields.io/badge/12-Conclusion-0b7285)](#conclusion)

This project demonstrates how Excel fundamentals, data preparation, data modeling, Pivot Tables, charts, KPIs, and dashboard design can work together to communicate retail performance. The documented workflow moves from raw information to a filterable dashboard that gives users both a high-level position and supporting detail.

## [![Source documentation](https://img.shields.io/badge/Source-documentation-6f42c1)](#source-documentation)

- [Original Medium article](https://medium.com/@infolinkmuoki/from-excel-fundamentals-to-an-interactive-dashboard-my-retail-sales-analytics-journey-aa0ae9b0813d)

- [Dennis Muoki on Medium](https://medium.com/@infolinkmuoki)

The screenshots in `Images/` were downloaded from the image URLs embedded in the original article. See [`ATTRIBUTION.md`](ATTRIBUTION.md) for the asset mapping.
