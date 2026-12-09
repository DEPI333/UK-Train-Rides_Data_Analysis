## Project Planning Documentation:

**Project Overview & Problem Statement:** Analysis of 31,653 UK train journey records across 64 routes, covering how passengers book and pay, where delays and cancellations happen, and how disruption affects ticket revenue and refunds.

**Objectives & Scope:** Data cleaning and star schema design, TiDB Cloud database setup, Power BI modeling with DAX, five analysis dashboards, and what is included and excluded from the project.

**Tools, Team & Timeline:** Excel Power Query, TiDB Cloud and SQL, Power BI and DAX, GitHub, team responsibilities, and the four project stages from data audit to final documentation.

## Stakeholder Analysis Documentation:

**Stakeholder Identification:** Executive leadership, rail operations, commercial and sales, customer service and refunds, passengers, the data team, and project evaluators.

**Needs & Expectations:** What each group needs from the data and which of the five dashboards serves it best.

**Power-Interest Matrix & Engagement Strategy:** Each stakeholder placed by power and interest, with a plan to manage closely, keep satisfied, keep informed or monitor.

## Excel Power Query Cleaning Documentation:

Extraction & schema typing: Automated data ingestion with explicit type transformations.
Text standardization: Cleaning and consolidating journey status, delay reasons, and station names.
Data consistency fixes: Correcting delay logic when scheduled and actual arrival times matched.
Missing value handling: Imputing missing railcards (No Railcard), delay reasons (No Delay), and cancelled arrival times.
Surrogate key creation: Generating composite primary/foreign keys (Ticket_ID, Route_Key).
Star Schema dimensional modeling: Splitting the flat file into Fact_Journey, Dim_Ticket, Dim_Route, and Dim_Date.


## Cloud Database & Power BI Connection Documentation (TiDB Cloud):

**Data Pipeline:** Cleaned Excel file (4 sheets) exported to CSV, loaded into a TiDB Cloud database (`railway_db`), and connected to Power BI as the live source of the dashboards.

**Database Design (Star Schema):** One fact table, `Fact_Journey` (31,653 rows), and three dimension tables: `Dim_Date` (145), `Dim_Route` (64) and `Dim_Ticket` (24), with primary keys, data types and ENUM constraints defined in SQL.

**Data Loading & Validation:** Pre-load checks (key uniqueness, no empty values, no orphan rows), CSV import in dimension-first order, and row-count verification against the Excel file.

**Power BI Connection & Model:** MySQL connector setup, Power Query (M) code for each table, and one-to-many relationships from each dimension to the fact table, including an active journey-date and an inactive purchase-date relationship to `Dim_Date`.

**Troubleshooting Log:** Authentication, import and SQL Editor issues with their causes and fixes.



## Analytical Questions Documentation (Power BI Dashboards):

**Sales Performance & Ticket Revenue:** Total sales, transactions and average transaction value, daily sales and MoM growth, online vs. station share, payment methods, railcard usage and ticket type/class contribution.

**Trip Behavior Analysis:** Journeys by hour, day type and day of the week, busiest departure and arrival stations, price band distribution, and payment and booking channel mix.

**Route Performance Analysis:** Delayed and cancelled journey rates, average delay minutes, route-level disruption (Pareto view), hourly status patterns, and delay and cancellation reasons.

**Arrival & Delay Analysis:** On-time and late arrival rates, average and median delay, severe and over-2-hour delays, average delay by reason and arrival hour, delay severity mix by ticket type, and volume versus delay by route.

**Revenue at Risk & Refund Analysis:** Disrupted ticket value, refunded and unclaimed refund value, net revenue kept, critical routes, and refund rates by status, ticket type, channel, payment method and price band.

**Route Detail (Tooltip):** Per-route journeys, revenue share, disruption rate, top delay reason and refunded value.


## Power BI Technical & Analytical Documentation:

Technical reference for the full Power BI report. Each page is documented in the same nine parts: Dashboard Overview & Business Problem, KPI Architecture, Chart-by-Chart Breakdown, Filters & Slicer Panel, Bookmarks & Navigation, Interactive Features, DAX Measures, Data Fields & Model Tables, and End-to-End Workflow.

**Landing Page:** Cover design, the six navigation buttons and the seven-tab report structure.

**Trip Behavior Analysis:** Combined KPI cards, multi-state charts with AM/PM, arrival/departure, month/day and class/type bookmarks, the filter drawer, and the DAX for the payment, channel and day-type measures.

**Route Performance Analysis:** Delay and cancellation KPIs, the six route, hour and reason charts, seven slicers, and the DAX for delayed and cancelled journeys and ticket value.

**Arrival & Delay Analysis:** Arrival punctuality KPIs (late arrivals, on-time rate, average and median delay, severe journeys, longest delay), six charts, six slicers, and the DAX for the arrival measures and the Delay_Minutes column.

**Revenue at Risk & Refund Analysis:** Revenue at risk, refund and critical-route KPIs, eight charts, eight slicers, and the related DAX measures.

**Sales Performance & Ticket Revenue:** Sales, growth, channel and railcard KPIs, six charts, five slicers, and the related DAX measures.

## Final Dashboard Analysis Documentation:

Page-by-page analysis of the five Power BI analysis dashboards. Each page follows the same structure: Problem, Main Goal, KPIs & Cards, Charts, 5 Insights, 3 Recommendations and Conclusion.

**Trip Behavior Analysis:** Credit card and online booking dominance, 6 AM and 6 PM peak hours, Standard and Advance ticket concentration, and Birmingham New Street and Manchester Piccadilly as the busiest hubs.

**Route Performance Analysis:** Disruption concentrated in a few routes (top 10 = 85.87%), the longest average delays, weather as the main delay cause, and morning and evening disruption spikes.

**Arrival & Delay Analysis:** 92.36% on-time arrivals and 6.32% arriving 15+ minutes late, a 42.55-minute average delay (37-minute median) with a 180-minute worst case, Signal Failure and Staff Shortage as the longest-lasting causes, and Anytime tickets with the lowest on-time share.

**Revenue at Risk & Refund Analysis:** 23.1% of revenue at risk, 2 critical routes holding 68.68% of it, and a 73.28% refund gap.

**Sales Performance & Ticket Revenue:** 742K total sales, non-railcard travelers as the main revenue source, online and credit card leadership, and ticket type and class pricing patterns.
