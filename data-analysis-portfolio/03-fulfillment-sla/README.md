# Delivery SLA and Carrier Performance

Which carrier–zone combinations account for the most late deliveries, and where should an operations manager intervene?

This is an independent portfolio case study using synthetic records and fictional business conditions. The results illustrate the analysis workflow and the decisions it supports.

## Data dictionary

**Shipments** includes shipment ID, dispatch date, carrier, shipping zone, promised transit days and actual transit days. An empty actual duration indicates an open shipment.

## Method

- Report open shipments separately because final transit times are unknown.
- Clip early deliveries at zero to prevent them from offsetting delays.
- Require 20 completed shipments per lane before ranking late rates.

## Findings and next step

Northline in the remote zone had the highest eligible late rate (73.6%, 39 late out of 53). It accounted for 31.5% of all measured late shipments. Review dispatch and carrier handoff timestamps before testing a routing change. Account for open shipments separately when evaluating the change.

![Results](results.png)

[Open the notebook](analysis.ipynb) · [Source files](data/)
