## Introduction and Overview
<img src="https://github.com/NASA-PDS/web-analytics/blob/main/images/pds_web_analytics_arch.drawio.png" width="500">

These analytics dashboards primarily use Athena and QuickSight.


## Data Pipeline and Backend

### SQL Queries in Athena
```
.
├── atm
├── geo
├── img
├── naif
├── ppi
├── rings
└── sbn
```

For NoSQL database backend in Athena/Presto, a fairly simple database design is used based on a central raw table that contains all log entries for PDS nodes. The the data is stored in S3 by node and this directory structure creates the partition structure for Athena for performance reasons. Aggregated views for per node have been created that allow for identification of requests for tools or specific features of nodes.

## Dashboard and Data Visualization Layer

## Troubleshooting