# ShipSense – Supply Chain Late-Delivery Risk Dashboard

A Power BI dashboard analysing which shipping modes, regions, and categories
drive late deliveries, built on the DataCo Smart Supply Chain dataset.

**Status: work in progress (1 of 3 pages complete)**

## Problem
Late deliveries cause refunds, bad reviews, and lost customers. Which shipping
modes and regions are most at risk, and where should sellers focus first?

## Dataset
DataCo Smart Supply Chain (Kaggle):
https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis
About 181K order-item records. This is a public Kaggle dataset, so findings
apply to this data only.

## Tools
Power BI, Power Query, DAX

## Progress
- [x] Data cleaning in Power Query (removed personal columns, fixed data types,
      added delay gap and delay bucket columns)
- [x] DAX measures (late %, average delay, sales on late orders)
- [x] Overview page
- [ ] Shipping Mode page
- [ ] Geography page
- [ ] Excel cross-check of results
- [ ] Insights brief

## Overview page
![Overview](1_overview.png)

## Early findings
- Late % overall: 54.8% of order items
- Shipping mode is the strongest driver: First Class is late far more often
  than Standard Class
- Late rate is flat month to month, so the issue is not seasonal

## Late definition
A record counts as late when Late_delivery_risk = 1.

## Files
- `ShipSense.pbix`: the dashboard (in progress)
- `screenshots/`: page screenshots
- `theme/`: Power BI colour theme
- `docs/findings_log.md`: running notes
