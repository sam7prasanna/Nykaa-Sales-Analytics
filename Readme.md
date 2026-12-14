# Nykaa Sales Analytics – Customer Retention & Acquisition Analysis

## 1. Project Overview

An end-to-end sales and customer retention analytics project focused on understanding repeat purchase behaviour among newly acquired customers at Nykaa.

The project analyses customer acquisition channels, welcome offers, product categories, sales performance and repeat purchase patterns to identify factors influencing customer retention.

Using Python, SQL and Power BI, the analysis aims to identify where customer acquisition investments are underperforming and provide actionable insights to support the next acquisition budget allocation.

![Project Screenshot](<screenshots/Dashboard.png>)

## 2. Business Problem Statement

**Why aren't our new customers coming back?**

Between June and August, Nykaa invested approximately **₹6 lakh** in customer acquisition through Instagram influencers, Google Ads and welcome offers of up to 40% discount.

The campaign acquired approximately **2,000 new customers** in the sample. However, by 31st October, only **3 out of 10 customers (30%)** had placed a second order, falling short of the target repeat purchase rate of 40%.

With the January–March acquisition budget decision approaching, leadership wants to understand:

- Which acquisition channels bring customers who are more likely to return?
- Are high welcome discounts attracting one-time deal-seeking customers?
- Which product categories generate better repeat purchases?
- Where is the acquisition investment underperforming?
- How should the upcoming acquisition budget be allocated?

**Primary Business Goal:** Identify opportunities to improve customer retention from 30% to 40% and recommend where the January–March acquisition budget should be invested.

## 3. Requirement Gathering

Business requirements were gathered to define the scope and direction of the analysis.

| Requirement | Business Understanding |
|---|---|
| Primary problem | Customers not placing a second order |
| Main KPI | Repeat Purchase Rate |
| Current performance | 30% |
| Target performance | 40% |
| Analysis scope | New customers acquired between 1st June and 31st August |
| Customer eligibility | 2nd order placed on or before 31st October |
| Dataset | Customers, Orders, Products and Channels |
| Expected output | One-page interactive dashboard with actionable recommendations |
| Target audience | Chief Marketing Officer (CMO) |
| Business decision | January–March budget allocation across channels, categories and offers |

### Key Business Hypotheses

1. **Deal Hunters:** Customers acquired through high welcome discounts may purchase only once and may not return without another offer.
2. **Influencer Acquisition:** Influencer campaigns may generate initial customer interest without necessarily driving repeat purchases.
3. **Category-Based Retention:** Customers purchasing certain product categories may demonstrate stronger repeat purchase behaviour.

These hypotheses are explored through customer retention and sales analysis.

## 4. Folder Structure

```text
Nykaa-Sales-Analytics/
│
├── data/
│   ├── Customers.csv
│   ├── Orders.csv
│   ├── Products.csv
│   └── Channels.csv
│
├── docs/
│   └── Project Document.docx
│
├── powerbi/
│   └── Nykaa_Sales_Analytics.pbix
│
├── Screenshots/
│   └── Dashboard.png
│   └── Nykaa Logo Vector.svg .png
└── README.md
```

## 5. Dataset Information

The project uses four interconnected datasets:

| Dataset | Purpose |
|---|---|
| Customers | Customer details, acquisition channel and welcome offer |
| Orders | Customer transactions, order dates, order types and purchase details |
| Products | Product information, categories and pricing |
| Channels | Marketing channels and acquisition spending |

### Analysis Scope

- Approximately 2,000 newly acquired customers.
- First purchase between 1st June and 31st August.
- Repeat purchase tracking until 31st October.
- Approximately ₹6 lakh in acquisition spending.

## 6. Exploratory Data Analysis & Data Preparation

Performed data quality checks and transformation to prepare the datasets for analysis.

- Identified incorrect date data types and converted them into appropriate date formats.
- Standardized inconsistent city names, such as Bombay to Mumbai and Bangalore to Bengaluru.
- Removed unnecessary leading and trailing whitespaces across relevant columns.
- Converted price-related columns into decimal number formats to support accurate financial calculations.
- Created additional calculated columns for price and price after discount.
- Created a dedicated measures table to organize DAX calculations.
- Validated relevant customer, order and transaction attributes before developing the dashboard.

## 7. Key Performance Indicators (KPIs)

Developed DAX measures to evaluate customer acquisition, retention and sales performance.

| KPI | Business Definition |
|---|---|
| New Customers | Distinct count of customers acquired during the campaign period |
| Repeat Customers | Distinct count of eligible customers who placed at least one repeat order by 31st October |
| Repeat Purchase Rate | Repeat Customers / New Customers × 100 |
| Customer Acquisition Cost (CAC) | Acquisition Channel Spend / New Customers |
| Revenue | Total sales revenue generated from orders |
| Total Discount | Gross Sales − Net Sales |

### Important DAX Metrics

**1. New Customers:** 
Distinct count of eligible customer IDs.

**2. Repeat Purchase Rate:** 
Repeat Purchase Rate = (Repeat Customers / New Customers) × 100

**3. Customer Acquisition Cost (CAC):**
CAC = Total Acquisition Spend / New Customers

**4. Repeat Customers**: 
Distinct count of customers whose order type is classified as a repeat order.

**5. Revenue**: 
Sum of order values.

**6. Total Discount**: 
Gross Sales − Net Sales.

## 8. Power BI Dashboard & Visualizations

Developed an interactive Power BI dashboard to provide a consolidated view of customer acquisition, repeat purchase behaviour and sales performance.

### Key Visualizations

| Visualization | Business Objective |
|---|---|
| Total Sales by City & Order Type | Compare sales performance across cities and distinguish new versus repeat orders |
| Repeat Rate by Acquisition Channel | Identify channels bringing customers with stronger retention |
| Discount by Acquisition Channel | Understand discount distribution across marketing channels |
| Repeat Rate by Welcome Offer | Evaluate the relationship between welcome discounts and repeat purchases |
| Repeat Rate by Product Category | Identify product categories associated with stronger customer retention |

### Dashboard Focus Areas

- Customer acquisition performance.
- Channel-wise customer retention.
- Welcome offer effectiveness.
- Category-wise repeat purchase behaviour.
- City-wise sales distribution.
- New versus repeat order performance.

## 9. Business Value & Expected Outcomes

The analysis is designed to support the CMO in making data-driven acquisition and retention decisions.

Key business outcomes include:

- Identify acquisition channels associated with stronger repeat purchase rates.
- Evaluate whether higher welcome discounts are associated with weaker customer retention.
- Identify product categories with stronger repeat purchase behaviour.
- Compare acquisition costs across marketing channels.
- Highlight opportunities to improve the current 30% repeat purchase rate towards the 40% target.
- Support January–March budget allocation based on acquisition efficiency and customer retention performance.

**Business Deliverable:** A one-page Power BI dashboard with actionable insights to guide customer acquisition strategy and marketing budget allocation.

## 10. Skills Demonstrated

- Business Requirement Gathering
- Data Cleaning and Validation
- Exploratory Data Analysis (EDA)
- Customer Segmentation
- Customer Retention Analysis
- Repeat Purchase Analysis
- Customer Acquisition Cost (CAC)
- Sales and Revenue Analysis
- DAX Measures and Calculations
- Power BI Dashboard Development
- Data Visualization
- Business Intelligence and Decision Support

## 11. Conclusion

The NYKAA sales and retention analysis supports all three core business hypotheses, showing that acquisition discounts, channel economics, and product replenishment cycles strongly shape long-term customer value:

- **Deal Hunters:** Welcome discounts show an inverse relationship with repeat purchasing—customers onboarded without an offer retain best (~45%), whereas heavy 40% welcome discounts see the steepest drop-off (~15%), indicating that deep upfront promotions tend to attract single-order bargain hunters rather than loyal buyers.

- **Influencer Acquisition:** Instagram Influencer campaigns absorb the largest share of promotional discounts (41.15%) while delivering lower repeat rates (~31%) than Referral (~40%) and Organic (~35%) channels—and Google Ads faces a similar discount-to-retention gap (~21% repeat rate at 37.17% discount share)—confirming that creator-led reach alone does not guarantee repeat orders.

- **Category-Based Retention:** Retention is heavily concentrated in routine, consumable categories such as Skincare (~18.5%) and Haircare (~10.5%) compared with Makeup (~6.5%), Bath & Body (~4.5%), and Fragrance (~1.5%).

## 12. Key Recommendation

- **Restructure Promotional Incentives:** Phase out steep 40% welcome discounts that drive high initial churn (~15% repeat rate) and reallocate promotional spend toward second-order loyalty offers to protect gross margins while lifting overall retention above the 30.15% baseline.

- **Optimize Creator & Paid Acquisition ROI:** Pair high-spend acquisition channels like Instagram Influencers (41.15% discount share) and Google Ads (37.17% discount share) with replenishment-driven product bundles and post-purchase cross-sell campaigns to convert one-time buyers into repeat customers.

- **Scale High-Retention Channels:** Prioritize low-discount Referral (~40% repeat rate) and Organic (~35% repeat rate) acquisition funnels, as they generate the highest customer lifetime value at a fraction of the promotional cost.

- **Focus Retention on Core Consumables:** Anchor customer retention campaigns around high-repeat categories like Skincare (~18.5%) and Haircare (~10.5%), while introducing sample cross-sells for lower-repeat categories such as Fragrance (~1.5%) and Bath & Body (~4.5%).

---

**Project Category:** Sales Analytics & Customer Retention

**Tools:** Python | Pandas | Power BI | DAX

**Dataset:** Customers | Orders | Products | Channels

**Business Focus:** Customer Retention | Repeat Purchase Rate | CAC | Marketing Budget Optimization