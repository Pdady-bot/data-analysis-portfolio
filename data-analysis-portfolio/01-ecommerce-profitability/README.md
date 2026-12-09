# E-commerce Profitability and Returns

Which channels generate contribution profit after discounts, returns and variable order costs?

This is an independent portfolio case study using synthetic records and fictional business conditions. The results illustrate the analysis workflow and the decisions it supports.

## Data dictionary

**Orders** includes order ID, order date, SKU, sales channel, unit count, discount fraction, return flag and outbound shipping in USD. **Products** maps SKU to category, unit price and unit cost in USD.

## Method

- Match each SKU to one catalog entry to avoid inflating order counts.
- Reverse revenue and product cost on refunds while retaining outbound shipping.
- Rank by returns per order to account for different sales volumes.

## Findings and next step

Marketplace had the lowest contribution margin at 23.1%. SKU-202 had the highest return rate at 18.7% across 299 orders. Review marketplace discount rules and audit SKU-202's return reasons before changing prices or promotions.

![Results](results.png)

[Open the notebook](analysis.ipynb) · [Source files](data/)
