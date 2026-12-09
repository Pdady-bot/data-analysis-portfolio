# Excel Field-Service Operations Scorecard

Are service teams meeting the on-time target, and where are missed visits and direct labor costs concentrated?

This is an independent portfolio case study using synthetic records and fictional business conditions. The results illustrate the analysis workflow and the decisions it supports.

## Data dictionary

**Operations** includes month, service team, scheduled visits, completed visits, on-time completed visits, billings in USD and direct labor cost in USD.

## Method

- Check monthly team coverage and validate the sequence of visit counts.
- Divide monthly totals to weight each team by its service volume.
- Subtract the target from the actual rate and express the difference in percentage points.

## Findings and next step

In December 2025, the combined on-time rate was 92.4% against a 90% target. Maintenance had the lowest rate at 88.9%. Review route and appointment records for that team and use the workbook to track the following month.

![Results](results.png)

[Open the notebook](analysis.ipynb) · [Source files](data/)

## Excel dashboard

![Preview drawn from saved workbook values](dashboard.png)

[Download the workbook](operations-kpi.xlsx). Choose the month in Dashboard C5 and set the target in C6. Negative gaps flag teams below target. The preview uses saved workbook values. The source range covers 36 team-month records.
