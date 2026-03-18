# Bag Corp Sales Analysis — Business Intelligence Report

## Overview
This project presents a comprehensive business intelligence analysis of
Bag Corp's sales data covering 12 quarters from October 2014 to September
2017. The analysis covers domestic and international demand, revenue
performance, profit trends, profit margin analysis, and salesperson
performance. Insights and recommendations are provided to help Bag Corp
executives make informed strategic decisions.



---

## Objective
- Analyze domestic (USA) and international sales and revenue performance
- Identify top performing states, countries, and products
- Evaluate salesperson performance year over year
- Analyze profit trends and profit margin by region and product
- Provide actionable business recommendations based on data insights

---

## Dataset

- **Source:** Bag Corp internal sales records (provided in Excel format)
- **Time Period:** October 2014 to September 2017 (12 quarters)
- **Original size:** 37,610 rows x 48 columns
- **Final cleaned size:** 23,583 rows x 41 columns

---

## Data Preprocessing

### Columns Dropped
- Amount Sold Source — duplicate of Amount Sold Home
- Amount Cost Source — duplicate of Amount Cost Home
- Calendar Year-Month — redundant, individual columns available
- Fiscal Year-Period — redundant, individual columns available
- Transaction Type — single unique value (IN), no variance
- Document Number — duplicate of Invoice Number
- Source Code and Line Type — no variance

### Rows Dropped

| Reason                              | Records Removed |
|-------------------------------------|-----------------|
| Test Sales Order                    | 1               |
| Refunds, cancellations, freight     | 307             |
| Sales and Invoice Errors            | 21              |
| Credit transactions (CR type)       | 519             |
| Line Type M redundant rows          | 13,172          |
| Gaylord Boxes null value rows       | 8               |
| **Total Records Removed**           | **14,028**      |

### Standardization
- Country names standardized across bill-to and ship-to fields
- State names standardized for consistent aggregation
- Removed typographical inconsistencies in manual entries

---

## Methodology

Analysis was conducted in three stages:

1. **Data Cleaning and Preprocessing** — Python (Pandas) and Excel
2. **Data Analysis and Aggregation** — Python (Pandas)
3. **Visualization and Insight Creation** — Power BI and Tableau

---

## Analysis Summary

### Demand Analysis
- Global demand is highest in the United States by a significant margin
- Within the US, Texas has the highest demand followed by Alabama,
  Pennsylvania, and California
- Emerging international markets include Canada, Brazil, China,
  and Singapore

### Revenue Analysis
- Domestic US sales are the highest revenue generator for the company
- Top international revenue markets: Mexico, Canada, China, Switzerland
- State-level analysis shows consistent top performers across years

### Salesperson Performance
- Thed is the top performing salesperson across all three years
- 2015: Second best was Amy, followed by Ebon
- 2016: Second best was Aida, followed by Amy
- 2017: Second best was Amy, followed by JSanchez

### Profit Analysis

| Period    | Profit        |
|-----------|---------------|
| 2014 Q4   | $2.8 million  |
| 2015 Full | $13.94 million|
| 2016 Full | $13.15 million|
| 2017 Q1-Q3| $12.21 million|
| 2017 Projected | ~$15 million |

- Q2 is consistently the strongest quarter across all years
- A seasonal pattern was observed: profits rise Q1 to Q2 then
  dip in Q3 and Q4
- Yearly profit declined from $13.94M in 2015 to $13.15M in 2016,
  largely attributed to a drop in Tennessee performance
- 2017 shows a strong upward trend in revenue, profit, and profit
  margin percentage

### Profit Margin Analysis
- International sales have a higher profit margin percentage than
  domestic sales despite domestic revenue being higher
- Tennessee was the top profit margin state from Q4 2014 through
  Q3 2016, followed by Texas
- Tennessee profit margin dropped significantly from Q4 2016 onward
  suggesting possible customer churn or supplier change
- Texas became the top profit margin state in 2017
- Top 3 international profit margin countries: Canada, Mexico, China

---

## Key Findings
- Domestic US demand and revenue dominates but international markets
  offer higher profit margins and strong growth potential
- Texas is the most consistent and highest performing domestic state
  across both demand and revenue metrics
- Tennessee experienced a significant and unexplained profit margin
  decline after Q3 2016 requiring further investigation
- Q2 is consistently the peak profit quarter suggesting a seasonal
  sales cycle that should inform marketing and resource planning
- International sales strategy has strong upside given higher profit
  margins compared to domestic sales
- Data quality issues including typos, inconsistent entries, and
  verbose manual descriptions significantly impacted analysis and
  must be addressed for future business intelligence initiatives
- Products with high demand but low revenue may benefit from a
  unit price review to optimize revenue generation

---

## Recommendations

### Demand
- Focus marketing efforts on the Canadian market which is the second
  largest market globally and has strong growth potential
- Leverage Texas as the highest demand domestic state to drive
  further revenue growth

### Revenue
- Increase marketing investment in Mexico, Canada, China, and
  Switzerland which are the top international revenue markets

### Profit
- Develop and enhance an international sales strategy as profit
  margins are higher internationally than domestically
- Investigate the Tennessee profit margin decline starting Q4 2016
  to determine if customer churn or competitive pressure is the cause
  and take corrective action
- Review pricing for high-demand low-revenue products to improve
  revenue per unit

### Data Quality
- Implement a standardized data entry protocol across all sales
  systems to reduce typos, inconsistent country and state names,
  verbose descriptions, and missing values
- Poor data quality adds noise that limits the accuracy and value
  of business intelligence insights

---

## Tech Stack
- Python (Pandas) — data cleaning and preprocessing
- Excel — initial data exploration and cleaning
- Power BI — dashboard creation and visualization
- Tableau — advanced visualization and insight creation

---

## Disclaimer
This analysis was conducted as a business intelligence consulting
project for Bag Corp. All data is proprietary to Bag Corp and is
not included in this repository. This report is shared for
portfolio purposes only.

© 2025 Chaitali Bonke. All rights reserved.

This repository and its contents are the intellectual property of Chaitali Bonke. No part of this project, including code, data, analysis, or documentation, may be reproduced, distributed, transmitted, or used in any form without prior written permission from the author.

For permissions or inquiries, contact: chaitali.bonke@gmail.com
