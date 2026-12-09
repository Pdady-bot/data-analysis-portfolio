# Customer Cohorts and Repeat Purchases

Which acquisition channels bring customers back within 30 days, and how does repeat buying change across cohorts?

This is an independent portfolio case study using synthetic records and fictional business conditions. The results illustrate the analysis workflow and the decisions it supports.

## Data dictionary

**Customers** includes customer ID, date of first purchase and acquisition channel. **Transactions** includes purchase ID, customer ID, purchase date and order value in USD.

## Method

- Measure elapsed days from the first purchase for every transaction.
- Count each buyer once and require a full 30-day follow-up window.
- Count distinct buyers by month and mask future periods to distinguish them from zero demand.

## Findings and next step

Referral led 30-day repeat buying at 31.7%, versus 14.5% for Social. Test a post-purchase email for the lower-repeat channel and assess acquisition costs before reallocating spend. Channel comparisons are descriptive.

![Results](results.png)

[Open the notebook](analysis.ipynb) · [Source files](data/)
