# Data analysis portfolio

I use Python and Excel to investigate business performance, from the cost of a returned order to the reliability of a delivery partner. These independent case studies use synthetic data. Each includes source records, reproducible calculations and a recommendation.

## [E-commerce Profitability and Returns](01-ecommerce-profitability/)

Marketplace had the lowest contribution margin at 23.1%.

![E-commerce Profitability and Returns](01-ecommerce-profitability/results.png)

## [Customer Cohorts and Repeat Purchases](02-customer-retention/)

Referral led 30-day repeat buying at 31.7%, versus 14.5% for Social.

![Customer Cohorts and Repeat Purchases](02-customer-retention/results.png)

## [Delivery SLA and Carrier Performance](03-fulfillment-sla/)

Northline in the remote zone had the highest eligible late rate (73.6%, 39 late out of 53).

![Delivery SLA and Carrier Performance](03-fulfillment-sla/results.png)

## [Excel Field-Service Operations Scorecard](04-excel-operations-kpi/)

In December 2025, the combined on-time rate was 92.4% against a 90% target.

![Excel Field-Service Operations Scorecard](04-excel-operations-kpi/results.png)

## Run locally

Open this repository in VS Code with the Python and Jupyter extensions. In a Python 3.11 or newer environment, run `python -m pip install -r requirements.txt`. Select that environment as the notebook kernel and choose **Run All**. Charts save to each project directory. Open the Excel workbook in the fourth project to explore the reporting controls.
