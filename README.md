# Powerbi-Logistics-Executive-dashboard

## Project Overview

This project is an end-to-end Power BI solution built for a logistics and freight company to monitor executive-level KPIs and operational performance across their fleet. The dashboard spans two pages: an **Executive Summary** focused on revenue and trip-level metrics, and an **Operations Analytics** page focused on safety, efficiency, and facility-level performance.

---

## Business Problem

Logistics companies manage large, distributed fleets across multiple states and booking types. Without a centralized view, decision-makers struggle to:

- Track revenue performance by load type and booking channel
- Identify which facilities are creating the most operational delays
- Monitor fleet safety incidents and compliance violations
- Measure fuel efficiency and fleet utilization at scale

This dashboard was built to answer those questions in a single, interactive report.

---

## Dashboard Pages

### Page 1 — Logistics Executive Dashboard

Provides a high-level snapshot of overall business health.

| KPI | Value |
|-----|-------|
| Average MPG | 6.50 |
| Total Trips | 80K |
| Total Loads | 85K |
| Total Revenue | $262.5M |
| Maintenance Cost | $5.73M |

**Visuals included:**
- **Revenue by Load Type** — Donut chart comparing Refrigerated (49.73%, $130.56M) vs Dry Van (50.27%, $131.97M)
- **Revenue by Booking Type** — Horizontal bar chart showing Dedicated ($130M), Spot ($66M), and Contract ($66M)
- **Revenue by Destination City** — Geographic bubble map across the United States
- **Booking Type Slicer** — Interactive filter for Contract, Dedicated, and Spot

**Key Insight:** Dedicated bookings generate the highest operational revenue. Refrigerated freight contributes over 50% of total shipment revenue. Fleet operations exceeded 80K trips with stable fuel efficiency, while maintenance costs remain controlled relative to total revenue.

---

### Page 2 — Operations Analytics Dashboard

Drills into fleet operations, safety compliance, and facility-level efficiency.

| KPI | Value |
|-----|-------|
| Total Distance | 115M miles |
| Fuel Efficiency | 6.50 MPG |
| Average Trip Distance | 1.43K miles |
| Fleet Utilization | 83.04% |
| Average Detention Time | 92 minutes |

**Visuals included:**
- **Average Detention by Facility** — Ranked bar chart; Nashville Distribution leads at 1.26M minutes, followed by Atlanta Warehouse (0.94M) and Detroit Hub (0.93M)
- **Operational Efficiency by State** — Geographic heatmap of performance across US states
- **Accident Types** — Donut chart breaking down incident categories:
  - DOT Violation: 22.62%
  - Equipment Damage: 20.83%
  - Accident: 20.83%
  - Customer Complaint: 20.24%
  - Moving Violation: 16.07%

**Interactive Filters:** Location/State slicer and Incident type slicer for drill-down analysis.

---

## Data Model

The report is built on a relational data model with **13 tables**:

| Table | Description |
|-------|-------------|
| `customers` | Customer master data |
| `DateTable` | Calendar dimension for time intelligence |
| `delivery_events` | Individual delivery records |
| `driver_monthly_metrics` | Aggregated driver performance |
| `drivers` | Driver master data |
| `facilities` | Distribution center/hub information |
| `fuel_purchases` | Fuel transaction records |
| `loads` | Load-level shipment data |
| `maintenance_records` | Vehicle maintenance history |
| `routes` | Route definitions and distances |
| `safety_incidents` | Safety and compliance event log |
| `trailers` | Trailer asset data |
| `trips` | Trip-level records |
| `truck_utilization_metrics` | Fleet utilization aggregations |
| `trucks` | Truck asset master |

---

## Technical Skills Demonstrated

- **Data Modeling** — Star/snowflake schema design across 13+ related tables
- **DAX Measures** — Custom KPIs for revenue aggregation, efficiency ratios, utilization percentages, and cost metrics
- **Power Query (M)** — Data transformation and cleaning across multiple source tables
- **Report Design** — Multi-page layout with consistent visual hierarchy and executive-ready formatting
- **Geographic Visualization** — Bubble maps and state-level heatmaps using Bing Maps integration
- **Interactivity** — Cross-filtering, slicers, and drill-through configuration
- **Storytelling** — Insight-driven summary callouts connecting visual data to business narrative

---

## Tools & Technologies

- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Power Query / M Language**
- **Bing Maps (integrated visual)**
- **Microsoft Excel / CSV** (assumed data source)

---

## Key Takeaways

1. **Dedicated bookings dominate revenue** — at $130M, they outperform Spot and Contract combined on a per-channel basis.
2. **Nashville and Atlanta facilities drive the most detention delays** — flagging these for operational review could reduce cost significantly.
3. **Fleet utilization at 83%** is healthy but leaves headroom for optimization before adding capacity.
4. **DOT Violations are the leading accident type** — a compliance training initiative could directly reduce this figure.
5. **Fuel efficiency is consistent at 6.50 MPG** across the fleet, suggesting stable driver behavior and vehicle maintenance.

---

## Project Status

✅ Complete — 2 pages, fully interactive, production-ready layout.

---

*Built with Power BI Desktop | Data: Simulated logistics dataset*
