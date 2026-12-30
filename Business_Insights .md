# Retail-Business-Analytics
# Retail Business Analytics | Excel & Power BI

An end-to-end retail data analytics project focused on evaluating sales performance, product contribution, customer activity and negative-quantity transactions using Microsoft Excel and Power BI.

## Project Overview

This project analyses approximately **536,640 retail transaction records** covering the period from December 2010 to December 2011.
The objective is to transform raw retail transaction data into meaningful business insights through data cleaning, exploratory analysis, KPI development and interactive dashboard visualisation.
The project uses Microsoft Excel for data preparation and analytical exploration, followed by Power BI for interactive reporting and business performance monitoring.

## Tools & Technologies

- **Microsoft Excel:** Data cleaning, transformation, exploratory analysis, formulas and analytical reporting.
- **Microsoft Power BI:** Data modelling, DAX measures, KPI development and interactive dashboards.
- **Data Analytics:** Revenue analysis, product performance analysis, customer analysis and negative-quantity transaction analysis.

## Project Workflow

The project follows an end-to-end data analytics workflow:
1. **Data Understanding:** Examining the raw retail dataset and understanding its structure.
2. **Data Cleaning:** Handling missing values, inconsistent records and negative-quantity transactions.
3. **Exploratory Data Analysis:** Analysing transaction patterns, product contribution and customer activity.
4. **KPI Development:** Calculating key business metrics to evaluate overall retail performance.
5. **Dashboard Development:** Designing interactive Power BI dashboards to communicate business insights.
6. **Business Interpretation:** Translating analytical findings into meaningful business takeaways.

## Key Business Findings
### 1. Overall Sales Performance

- Gross Revenue generated approximately **$10.62 million**.
- Negative-quantity transactions accounted for approximately **$893,979.73** in transaction value.
- Net Transaction Value stood at approximately **$9.73 million**.
- This highlights the importance of considering both positive and negative transactions when evaluating overall business performance.

### 2. Product Category Contribution

- Physical Products generated approximately **$9.53 million** in Net Transaction Value.
- Non-Product / Exception records contributed approximately **$0.20 million**.
- Needs Review records had negligible contribution at the displayed scale.
Physical Products were the primary contributors to the business's transaction value.

### 3. Product-Level Performance

- **DOTCOM POSTAGE** and **REGENCY CAKESTAND 3 TIER** ranked among the leading products by Net Transaction Value.
- **PAPER CRAFT, LITTLE BIRDIE** and **MEDIUM CERAMIC TOP STORAGE JAR** were among the leading products by units sold.
The difference between revenue-leading and volume-leading products highlights the importance of evaluating both metrics.

### 4. Customer and Order Activity

- **22,064 distinct invoice numbers** were identified.
- **4,374 distinct customers** had non-missing customer IDs.
Invoice-level and customer-level analysis provides a foundation for understanding purchasing activity and customer contribution.

### 5. Negative-Quantity Transaction Analysis

- The dataset contained **10,587 negative-quantity records**.
- These represented approximately **482,517 negative-quantity units**.
- The United Kingdom accounted for approximately **468,000 negative-quantity units**.
- PAPER CRAFT, LITTLE BIRDIE and MEDIUM CERAMIC TOP STORAGE JAR were among the leading products by negative-quantity units.
- Monthly analysis revealed substantial fluctuations in negative-quantity activity.

### 6. Overall Business Takeaways

- Physical Products are the primary drivers of transaction value.
- Revenue contribution and sales volume do not necessarily identify the same leading products.
- Negative-quantity transactions represent a significant component of transaction activity and deserve separate monitoring.
- Country-level concentration, particularly in the United Kingdom, provides an important area for further investigation.

**Analytical Note:** Negative-quantity transactions are treated as negative-quantity activity and are not automatically classified as confirmed customer returns. All findings are interpreted within the December 2010–December 2011 reporting period.

## Power BI Dashboard

The Power BI report consists of three analytical pages designed to present retail business performance through interactive visualisations and KPIs.
### Dashboard Preview
**Page 1 – Executive Overview**
<img width="932" height="745" alt="Retail Sales Overview" src="https://github.com/user-attachments/assets/862dc351-3d6e-46b4-8907-c8ec976e7313" />

**Page 2 –   Product Performance**
<img width="1437" height="792" alt="Product Performance" src="https://github.com/user-attachments/assets/7b4dfcd6-1c5e-4b95-b34d-5adacd218ea0" />

**Page 3 – Negative-Quantity Analysis**
<img width="1076" height="792" alt="Negative-Quantity Analysis" src="https://github.com/user-attachments/assets/ea81bff7-3f2a-460c-9f8f-4b4301c59d10" />

## Project Files

| File                  | Description                                                                      |
|-----------------------|----------------------------------------------------------------------------------|
| Excel Analysis.xlsx   | Complete Excel workbook containing raw data, cleaned data and analytical sheets. |
| Power_BI_Dashboard.pbix | Interactive Power BI report.                                                     |
| Dashboard Screenshots | Visual previews of the three dashboard pages.                                    |

### Access the Excel Workbook
The complete Excel workbook is hosted externally because of its file size.

[Download Excel Analysis.xlsx](https://docs.google.com/spreadsheets/d/19JsYI8oGb6NRlZjaXi7W7qhGG58kbPOo/edit?usp=drive_link&ouid=104813572430686833186&rtpof=true&sd=true)
### Power BI Report
The `.pbix` file is available in the `PowerBI Analyis` folder of this repository.

## Repository Structure
Retail-Business-Analytics/
│
├── README.md
├── Business_Insights.md
│
├── PowerBI_Dashboard/
│   └── Power_BI_Dashboard.pbix
│
└── Dashboard_Screenshots/
    ├── Retail Sales Overview.png
    ├── Product Performance.png
    └── Negative-Quantity Analysis.png

## Conclusion

This project demonstrates the application of Excel and Power BI in transforming raw retail transaction data into structured analytical insights.
It highlights the importance of data cleaning, exploratory analysis, KPI development and effective data visualisation in understanding business performance and supporting data-driven decision-making.
**Project Category:** Data Analytics | Retail Analytics  
**Tools:** Microsoft Excel | Microsoft Power BI  
**Reporting Period:** December 2010 – December 2011
