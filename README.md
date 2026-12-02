# 🏥 Hospital Waiting List Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Power Query](https://img.shields.io/badge/Power_Query-grey?style=flat-square)

## Overview
An interactive Power BI dashboard that tracks hospital **inpatient** and **outpatient** waiting lists over 4 years (2018–2021). Decision-makers can see where backlogs are growing and which specialties need capacity.

## Data
| File | Description |
|---|---|
| `IN_WL 2018–2021.csv` | Inpatient / day-case waiting lists by year |
| `Op_WL 2018–2021.csv` | Outpatient waiting lists by year |
| `Mapping_Specialty.csv` | Lookup that maps specialties to specialty groups |

## What I built
- **Data prep:** combined 8 yearly files (4 inpatient, 4 outpatient) and linked them to the specialty mapping
- **Data model:** relationships between the waiting-list tables and the specialty lookup
- **Dashboard:** waiting-list KPIs, year-over-year trends, and specialty breakdowns with interactive filters

## How to open
Download `Power bi dashboard.pbix` and open it in **Power BI Desktop** (free).

---
*Author: [Praveen](https://github.com/praveenprojectsgit). Data Analyst · Data Engineer · Full-Stack AI Engineer*
