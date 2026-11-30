# Finance-Data-Analysis Dashboard – Power BI

A two-page, interactive Power BI dashboard for analyzing financial transaction data — built to help business and finance teams track transaction volume, fees, tax, and performance trends across time, geography, and customer segments.

## Overview

The dashboard answers a common finance-ops question: *where is transaction volume and value coming from, and how is it trending?* It consolidates 50K+ transaction records into a single view covering amount, fees, tax, transaction type, customer segment, state, and gender — with year-over-year comparisons and dynamic filtering.

**Goal:** To monitor transaction health (volume, value, fees, tax) and spot patterns by time, geography, and customer segment, without needing to query raw data.

## Tech Stack

- Power BI (Desktop)
- DAX (measures and calculations)
- Data Visualization & Dashboard Design
- Financial Data Analysis

## Data Source

Transaction-level financial dataset (Transaction ID, customer name, transaction date, type, status, gender, customer segment, state, amount, fees, and tax) — ~50,000 records.

## Features & Highlights

**Page 1 – Overview Analysis**
- KPI cards for Total Amount (₹455.53M), Total Transactions (50.00K), Avg Transaction Value (₹9.11K), Total Fees (₹726.24K), and Total Tax (₹130.74K), each with YoY % change
- Total Amount by State (bar chart)
- Total Amount by Transaction Type (donut chart)
- Total Amount by Gender and by Month (trend view)
- Dynamic slicers for Year (multi-select), Occupation, and Category
- A metric-toggle slicer letting users switch the chart metric on the fly

**Page 2 – Transactions**
- Full transaction-level table with Transaction ID, Customer Name, Date, Type, Status, Gender, Customer Segment, State, Total Amount, Total Fees, and Total Tax
- Sortable and filterable using the same global slicers as Page 1

**DAX Measures**
- Total Amount, Average Transaction Value, Total Fees, Total Tax — each with year-over-year comparison logic
- Transaction-type breakdown across 10 categories, aggregating Amount, Fees, Tax, and Volume

## Business Impact & Insights

- Surfaces top-performing states by transaction value (e.g., Maharashtra, Karnataka, Gujarat lead in total amount)
- Breaks down revenue drivers by transaction type (Investment, Transfer, Withdrawal, Deposit, Loan EMI, etc.), helping identify which categories contribute most to fees and tax
- YoY KPI tracking (e.g., +43% Total Amount, +42.71% Total Transactions) enables quick health checks on growth
- Segment and gender-level views support more targeted business and marketing decisions

## How to Use

1. Clone this repository
2. Open the `.pbix` file in Power BI Desktop
3. Use the Year, Occupation, Category, and Dynamic Metric slicers to filter the view
4. Switch between the **Overview Analysis** and **Transactions** pages via the left navigation

## Screenshots

See the `screenshots/` folder for dashboard previews of both pages.
https://github.com/Suryamk04/Finance-Data-Analysis/blob/main/Snapshot%20of%20the%20Overview%20Analysis%20Dashboard.png
https://github.com/Suryamk04/Finance-Data-Analysis/blob/main/Snapshot%20of%20the%20Transactions%20Dashboard.png

