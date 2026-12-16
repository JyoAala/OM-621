# OM 621 — Transportation Cost Estimation and Forecasting

## Executive Summary

This repository presents three connected OM 621 assignments that develop a transportation-cost estimation and forecasting project from a business story into an analytical dashboard. Assignment 1 defines the audience, business problem, data needs, 3-minute story, and storyboard. Assignment 2 uses a Python notebook to examine 208,799 transportation records, calculate invoice delay, refine visualizations, and identify patterns by site, region, mode, and time. Assignment 3 extends the work into Microsoft Power BI by transforming and modeling transportation, manufacturing-site, and division data and creating an interactive dashboard with cost, delay, and forecasting views.

Together, the assignments demonstrate how storytelling narratives, Python analysis, and Power BI dashboard demonstrations can translate delayed transportation invoices into clearer planning information for supply chain and finance teams.

## Business Problem

Transportation activity and financial processing do not always occur at the same time. A shipment may be completed before the carrier invoice reaches accounting. During that delay, supply chain can see that transportation activity occurred, while finance may not yet see its complete cost. This timing gap reduces visibility into monthly transportation expenses, complicates accruals and cost allocation, and makes planning more difficult.

The project develops an estimation and forecasting approach that helps decision-makers see transportation costs and invoice delays before all final invoices are available.

## Assignment 1 — Storytelling and Project Definition

Assignment 1 used Jayone Foods as the business case and applied the course's **Who, What, and How** framework.

- **Who:** The supply chain director is the primary audience. Finance management and the managers of the company's three business lines are secondary audiences.
- **What:** Estimate transportation costs before invoices are received and allocate the expenses to the appropriate business lines.
- **How:** Interview the intended users, observe the shipment-to-payment process, request and clean the necessary data, connect shipment and invoice records, and communicate cost, delay, and variance through appropriate visualizations.

### Data Priorities

Based on the instructor's feedback, the original data list was reorganized into two practical groups.

**Must-have features**

- Shipment or transaction identifier — connects the transportation activity to its financial record.
- Shipping date and invoice date — calculate invoice delay and support trend analysis.
- Invoice amount — measures the final transportation cost.
- Transportation mode — helps explain differences in cost and delay.
- Manufacturing site, division or business line — supports responsibility and cost allocation.
- Region and destination — provide geographic context for the analysis.

**Good-to-have features**

- Carrier and quoted rate — support comparisons between expected and invoiced costs.
- Shipment weight, volume, and distance — help explain cost variation.
- Service level and load type — distinguish expedited, parcel, truckload, and container activity.
- Fuel, duties, currency, insurance, and port charges — provide additional cost context.
- Transportation budget — allows estimated and actual costs to be compared with plan.

### 3-Minute Story

Jayone imports and distributes Korean foods, manufactures tofu in Paramount, and develops private-label products. These business activities require different transportation modes and routes. Imports move through the Port of Long Beach, while imported and locally manufactured products move from Jayone's facilities to customers.

The shipment and financial processes do not occur at the same time. A shipment may reach a warehouse or customer before the carrier invoice reaches accounting. Supply chain can see that the shipment has been completed, but finance may not yet see the full expense. This creates a visibility gap between two departments working with the same business activity.

The delay affects monthly reporting and planning. Invoice-based reports can omit transportation expenses that have already occurred. When the invoice eventually arrives, employees may need to retrieve earlier shipment records, determine the responsible business line, and reconcile the charge. This creates additional work and makes budgeting and accrual decisions more difficult.

A shipment-level estimation and forecasting system would provide earlier visibility. An estimated transportation cost could be recorded when a shipment is dispatched and replaced with the actual amount when the invoice arrives. Monthly time-series views would show invoiced and estimated costs, trends, and variances. The purpose is to give supply chain and finance clearer planning information—not to control the company's daily operations.

### Storyboard

The storyboard organizes the background, audience, current process, required data, analysis, and proposed recommendation.

![Assignment 1 storyboard](plots/om621_assignment1_storyboard.png)

## Assignment 2 — Python Exploratory and Explanatory Analysis

Assignment 2 moved from the planned business story to analysis of 208,799 transportation records in Python. The Jupyter notebook used pandas and plotnine to review the data, calculate invoice delay, compare sites and modes, and examine transportation costs over time.

### Main Steps

1. Reviewed the dataset structure, variables, and missing values.
2. Converted shipping and invoice dates from text to datetime values.
3. Calculated invoice delay as invoice date minus shipping date.
4. Compared transportation-task frequency by manufacturing site, region, and mode.
5. Examined delay distributions with histograms and density plots.
6. Evaluated the relationship between delay and invoice amount.
7. Aggregated invoice amounts by month to reveal trends and seasonality.

### Selected Findings

- **US77** placed the most transportation tasks overall and within AMER, APAC, and EMEA.
- **Less Than Truck Load** was the most frequently used transportation mode.
- Invoice-delay distributions were generally right-skewed: most invoices arrived within the earlier part of the delay range, while fewer invoices had much longer delays.
- **Less Than Container Load** had the longest and widest delay distribution; parcel modes had shorter and more concentrated delays.
- Invoice delay and invoice amount showed a positive overall relationship, but the wide spread indicated that delay alone did not explain transportation cost.
- Monthly invoice totals showed repeating within-year patterns from 2022 through 2024. The patterns differed by transportation mode, supporting the use of both shipment month and mode in estimation or forecasting.

### Python Visual Demonstrations

**Transportation tasks by manufacturing site**

![Transportation tasks by manufacturing site](plots/site_frequency.png)

**Invoice-delay distributions by transportation mode**

![Invoice delay by transportation mode](plots/inv_delay_hist_mode.png)

**Monthly transportation costs by mode**

![Monthly transportation costs by mode](plots/monthly_invoice_amount_by_mode.png)

[View the complete Assignment 2 notebook](notebook/assignment_2.ipynb)

## Assignment 3 — Interactive Power BI Dashboard

Assignment 3 developed the Transportation Cost Estimation and Forecasting dashboard in Microsoft Power BI. The work used transportation invoice data together with manufacturing-site and division data.

### ETL and Data Modeling

- Extracted the three course-provided datasets.
- Replaced shortened transportation-mode values with readable descriptions.
- Validated the tables before loading them into Power BI.
- Created relationships among the transportation, site, and division tables.
- Created a **Delay** column representing the number of days between shipping and invoice dates.

### Dashboard Pages

1. **Transportation Cost Overview:** Transportation costs by mode and region, site-level costs and delays, and a year slicer.
2. **Transportation Delay Analysis:** Average delay with standard-deviation error bars, delay-distribution small multiples, and site, division, and year slicers.
3. **Transportation Cost Forecasting by Mode:** Historical monthly costs and a 12-month forecast with a 95% confidence interval and interactive slicers.
4. **Data, Terms, and Definitions:** Project purpose, data preparation, glossary, references, and contact information.

### Power BI Dashboard Demonstrations

**Transportation Cost Overview**

![Power BI transportation cost overview](plots/om621_dashboard_overview.png)

**Transportation Delay Analysis**

![Power BI transportation delay analysis](plots/om621_dashboard_delay_analysis.png)

**Transportation Cost Forecasting by Mode**

![Power BI transportation cost forecasting](plots/om621_dashboard_forecasting.png)

- [View the exported dashboard PDF](pbi/Transportation_Cost_Estimation_and_Forecasting_Dashboard.pdf)
- [Download the Power BI report](pbi/OM621-Assignment%203-TCEF.pbix)

## Accomplishments

Across the three assignments, I:

- translated a business timing problem into a structured analytics project;
- identified the intended audience and the decisions the analysis should support;
- developed and refined a 3-minute story and storyboard;
- used Python to clean, transform, aggregate, and visualize transportation data;
- evaluated invoice delay across regions, sites, and transportation modes;
- identified time-series patterns that can support cost estimation and forecasting;
- modeled related tables in Power BI; and
- created an interactive dashboard for cost monitoring, delay analysis, and a 12-month transportation-cost forecast.

## Repository Structure

```text
OM-621/
├── data/
│   ├── division_data.csv
│   ├── site_data.csv
│   └── tr_data_22_24.csv
├── notebook/
│   └── assignment_2.ipynb
├── plots/
│   ├── Assignment 1 storyboard
│   ├── Assignment 2 Python visualizations
│   └── Assignment 3 Power BI dashboard previews
├── pbi/
│   ├── OM621-Assignment 3-TCEF.pbix
│   └── Transportation_Cost_Estimation_and_Forecasting_Dashboard.pdf
├── LICENSE
└── README.md
```

## Tools Used

- Python
- pandas
- plotnine
- Jupyter Notebook
- Microsoft Power BI
- Power Query
- DAX

