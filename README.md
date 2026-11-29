# London Fire Brigade - Operational Performance Dashboard

**Incident volume, mobilization, response time and cost analysis (2021-2025), built with Power BI, Power Query and DAX**

---

## Project Overview

This project analyzes five years of London Fire Brigade (LFB) operational data to understand how incident demand, response performance and operating cost have changed between 2021 and 2025.

The report is designed for an operations or finance audience. It answers three practical questions: where demand is coming from, whether response times are holding up as demand grows, and what that demand costs.

| Scope | Detail |
|---|---|
| Period | 2021-2025 |
| Incidents | 633K |
| Mobilizations | 936K |
| Report pages | 3 (Overview, Response Analysis, Cost & Resource Analysis) |
| Interactivity | Year and Borough slicers on every page; KPI cards compare with the prior year when a single year is selected |

---

## Business Questions

| # | Theme | Question | Report page |
|---|---|---|---|
| 1 | Demand | How has incident volume changed over time, and which incident types, property categories, boroughs and hours of the day drive it? | Overview |
| 2 | Response | How long does it take for the first appliance to arrive, which part of the response (turnout or travel) is changing, and where is response slowest? | Response Analysis |
| 3 | Cost | What is the notional cost of the service, how is it split across incident types, and how efficiently are pump hours being used? | Cost & Resource Analysis |

---

## Tools

| Tool | Used for |
|---|---|
| Power Query | Data import, cleaning, type setting and building dimension tables |
| Power BI Desktop | Data modeling, relationships, report design, interactive slicers |
| DAX | KPI measures, prior-year (PY) comparisons, YoY % and display labels, color measures |

---

## Data Sources

| Dataset | Description | Source |
|---|---|---|
| LFB Incident Records | One row per incident: date and time, incident group, property category, borough, pump count, pump hours, notional cost | London Fire Brigade / London Datastore |
| LFB Mobilisation Records | One row per appliance mobilization: station, pump order, turnout, travel and attendance time, delay reason | London Fire Brigade / London Datastore |

> Both datasets are published by the London Fire Brigade as open data. This repository does not redistribute the raw files.

---

## Data Preparation

The project was built end to end in **Power BI Desktop**, with data preparation in **Power Query**:

| Step | Stage | Work done |
|---|---|---|
| 1 | Import | Loaded the LFB incident and mobilization records for 2021-2025 in Power Query |
| 2 | Clean | Cleaned the data and set field types (dates, times, numeric cost and time fields) |
| 3 | Model | Split descriptive attributes into dimension tables (date, location, station, incident type, delay reason) |
| 4 | Relate | Defined relationships between the two fact tables and the shared dimensions |
| 5 | Measure | Wrote DAX measures for KPIs, prior-year comparisons, display labels and colors |
| 6 | Design | Built and tested the three report pages under All, single-year and borough filters |

---

## Data Model

The report uses a **star schema** with two fact tables sharing conformed dimensions.

| Table | Type | Grain / Purpose |
|---|---|---|
| `FactIncident` | Fact | One row per incident: volume, pumps, pump hours, notional cost |
| `FactMobilisation` | Fact | One row per mobilization: turnout, travel, attendance time, pump order |
| `DimDate` | Dimension | Calendar attributes (year, month, hour) |
| `DimLocation` | Dimension | Borough and geography of the incident |
| `DimStation` | Dimension | Station the appliance was deployed from |
| `DimIncidentType` | Dimension | Incident group (Fire, Special Service, False Alarm) |
| `DimDelay` | Dimension | Recorded delay reason for each mobilization |

### Key DAX measures

| Category | Measures |
|---|---|
| Volume | Total Incidents, Total Mobilisations, Avg Mobilisations per Incident, Avg Incidents per Borough |
| Response | Avg Attendance Time, Avg Turnout Time, Avg Travel Time, Avg Time On Scene (minutes) |
| Cost and resources | Total Notional Cost, Avg Cost per Incident, Total Pump Hours, Cost per Pump Hour, Avg Pumps per Incident |
| Trend | Prior-year (PY) version of each KPI, YoY % change, formatted YoY display and PY labels |
| Formatting | Color measures that show response-time increases in red and decreases in green |

---

## Report Design

| Feature | How it works | Why it matters |
|---|---|---|
| Context-aware KPI cards | Prior-year comparisons are calculated only when a single year is selected (`HASONEVALUE`). All years show "2021-2025"; 2021 shows "No prior-year data". | Avoids comparing a five-year total with a four-year total |
| Direction-aware colors | For attendance, turnout and travel time, an increase is red and a decrease is green | A longer response time is never flagged as good news |
| Full-timeline trend charts | Trend charts ignore the Year slicer (edited visual interactions) but still respond to Borough | Readers always see the 2021–2025 trend, even when filtering a year |
| Focused highlighting | White-to-blue conditional formatting in the cost and resource matrix | Only high cost and high resource-intensity rows stand out |

---

## Key Findings

### Headline metrics

| Metric | 2021-2025 | 2025 | Change vs 2024 |
|---|---|---|---|
| Incidents | 633.2K | 138.0K | ▲ 2.9% |
| Mobilizations | 935.8K | 208.0K | ▲ 4.4% |
| Avg attendance time (min) | 6.02 | 6.19 | ▲ 2.2% |
| Avg travel time (min) | 4.80 | 4.95 | ▲ 2.8% |
| Avg turnout time (min) | 1.24 | 1.26 | ▼ 0.3% |
| Total notional cost | £318.0M | £80.5M | ▲ 14.6% |
| Avg cost per incident | £502 | £583 | ▲ 11.4% |
| Cost per pump hour | £397 | £459 | ▲ 9.2% |

### 1. Demand is rising, and false alarms are the largest share
- Incidents grew from about **110K in 2021 to 138K in 2025**.
- **False alarms** account for **47.7%** of all incidents, ahead of special services (38.7%) and fires (13.6%).
- **Dwellings** are by far the largest property category (373K incidents).
- Demand follows a clear daily cycle: lowest around 5 AM and peaking in the early evening.
- **Westminster** records the highest incident volume of any borough (43K).

### 2. Response times are slowly lengthening, driven by travel time
- The average first-appliance **attendance time is 6.02 minutes** (turnout 1.24 min + travel 4.80 min).
- Between 2021 and 2025, **travel time rose from 4.61 to 4.95 minutes**, while turnout time stayed around 1.2 minutes. Slower response is therefore coming from getting to the incident, not from leaving the station.
- Outer boroughs are slowest: **Hillingdon averages 7.05 minutes**, followed by Havering (6.69) and Enfield (6.63).
- Among delays with a recorded cause, **traffic and roadworks** is the most common reason (52K mobilizations).
- Most incidents need only one or two appliances: 604K mobilizations were first pumps and 230K second pumps, falling sharply after that (about 1.5 mobilizations per incident).

### 3. False alarms carry a large share of cost, and cost per pump hour is climbing
- Total notional cost over the period is **£318.0M**, an average of **£502 per incident**.
- False alarms account for **£125.4M (39%)** of notional cost, more than fires (£81.1M).
- **Cost per pump hour rose from £351 in 2021 to £459 in 2025**.
- Fires are the most resource-intensive incident type: £942 per incident, 2.37 pump hours per incident and an average of **38.2 minutes on scene**, compared with 25.7 minutes for special services and 9.4 minutes for false alarms.

### 4. In 2025, cost grew much faster than demand
- Notional cost rose **14.6%** while incidents rose only **2.9%**, because average cost per incident increased **11.4%** to £583.
- Attendance time worsened **2.2%**, driven by travel time (**+2.8%**) while turnout time slightly improved.

> These findings are descriptive. They show where demand, delay and cost are concentrated; they do not on their own explain why.

---

## Dashboard Preview

The full report is also available as a PDF: [London Fire Brigade Performance Dashboard (PDF)](reports/London_Fire_Brigade_Performance_Dashboard.pdf)

### Page 1 - Overview
![Overview](powerbi/01_overview.png)

### Page 2 - Response & Mobilisation Analysis
![Response Analysis](powerbi/02_response_analysis.png)

### Page 3 - Cost & Resource Analysis
![Cost & Resource Analysis](powerbi/03_cost_resource_analysis.png)

---

## Repository Structure

```
london-fire-brigade-performance-dashboard/
├── .gitignore
├── README.md
├── powerbi/
│   ├── 01_overview.png
│   ├── 02_response_analysis.png
│   └── 03_cost_resource_analysis.png
└── reports/
    └── London_Fire_Brigade_Performance_Dashboard.pdf
```

> The `.pbix` file is not distributed in this repository.

---

## Project Status - Completed

- [x] Data import and cleaning in Power Query
- [x] Star-schema data model and relationships
- [x] DAX measures for KPIs, prior-year comparisons, labels and colors
- [x] Overview page: incident demand and volume trends
- [x] Response Analysis page: attendance, turnout and travel time
- [x] Cost & Resource Analysis page: notional cost and pump-hour efficiency
- [x] Testing under All, single-year and borough filters
- [x] Documentation, dashboard screenshots and PDF report

---

## Limitations

- **Notional cost** is LFB's own estimate of cost per incident, not actual spending.
- **Attendance time** reflects recorded timestamps and may be affected by data entry practices.
- Delay reasons are only recorded for part of the mobilizations, so delay analysis covers recorded causes only.
- The analysis is descriptive; it does not control for factors such as traffic volume, road network or station locations.

---

## Author

**Minh Khanh Trinh**<br>
Finance Data Analyst | Python · SQL · Power BI | Banking & Financial Analytics<br>
[LinkedIn](https://www.linkedin.com/in/trinh-minh-khanh/) · [GitHub](https://github.com/minhkhanh-trinh3196)

---

© 2026 Minh Khanh Trinh. All rights reserved. Source datasets remain subject to the London Fire Brigade's open data terms.
