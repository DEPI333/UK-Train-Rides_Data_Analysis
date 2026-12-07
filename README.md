# 1. Project Name

**UK Train Rides Analysis**

# 2. Project Idea

This project focuses on analyzing UK train journey data to understand travel patterns, ticket sales, passenger demand, and railway performance. The goal is to extract useful insights from the data and present them through clear visualizations and reports to support better understanding and decision-making.

The analysis is delivered as an interactive **Power BI report** with a cover page and **five analytical dashboards**: Trip Behavior Analysis, Route Performance Analysis, Arrival & Delay Analysis, Revenue at Risk & Refund Analysis, and Sales Performance & Ticket Revenue.

# 3. Team Members

- Jana Gamal (Team Leader)
- Jana Ahmed
- Fatima Mahmoud
- Habiba Rasheed
- Moemena Magdy

# 4. Work Plan

1. **Data Collection:** Gather the train journey dataset and identify the available data fields.
2. **Data Cleaning:** Check for missing values, duplicate records, inconsistent formats, and data quality issues using Excel Power Query. The cleaned CSV files are imported into a SQL database.
3. **Exploratory Data Analysis:** Explore the dataset to identify trends, patterns, and relationships.
4. **KPI Analysis:** Calculate relevant metrics based on the available data. The cleaned tables are modeled in Power BI and the KPIs are built as DAX measures.
5. **Data Visualization:** Create charts, graphs, and dashboards to communicate the findings. The Power BI report contains:
   - **Cover:** project landing page with navigation.
   - **Sales Performance & Ticket Revenue:** sales over time, sales by ticket type and class, purchase channel, payment method, railcard usage.
   - **Trip Behavior Analysis:** journey volumes by day type (workday, weekend, holiday), departure hour, station and destination, payment methods, ticket type and class.
   - **Route Performance Analysis:** delays and cancellations by route, hour and delay reason.
   - **Arrival & Delay Analysis:** punctuality and delay severity of journeys that actually arrived (cancelled journeys excluded): late and on-time arrivals, average and longest delay, delay by reason, arrival hour, ticket type and route.
   - **Revenue at Risk & Refund Analysis:** disrupted ticket value, refunds, unclaimed refunds, critical routes (Pareto view).
   - **Route tooltip:** hover tooltip with route-level revenue, disruption rate, refunded value and top delay reason.
6. **Insights and Recommendations:** Summarize the main findings and suggest improvements where supported by the analysis.
7. **Final Documentation:** Organize the project files and prepare the final report and GitHub repository.

**Tools:** Excel (Power Query), SQL, Power BI, DAX, GitHub.

# 5. Roles & Responsibilities

| Member | Responsibility |
|---|---|
| Jana Gamal & Jana Ahmed | Data Cleaning (shared) |
| Jana Gamal | Route Performance Analysis Dashboard Page |
| Jana Ahmed | Arrival & Delay Analysis Dashboard Page |
| Fatima Mahmoud | Landing Page + Trip Behavior Analysis |
| Habiba Rasheed | SQL Database + Revenue at Risk & Refund Analysis |
| Moemena Magdy | Sales Performance & Ticket Revenue Dashboard Page |

# 6. KPIs (Key Performance Indicators)

The project analyzes the following indicators, all calculated as DAX measures in the Power BI report.

**Sales & ticket revenue**
- Total ticket sales, total transactions, average transaction value, average ticket price, average daily sales
- Month-over-month sales growth %
- Online sales share %, channel share %, railcard usage %
- Weekend travel share, peak hour, average booking lead time
- Sales contribution % by ticket type and class

**Journey volume & behavior**
- Total number of train journeys
- Average journeys on workdays, weekends and holidays
- Journey distribution by route, station and departure hour
- Online percentage and station percentage
- Transactions by payment method (contactless, credit card, debit card)

**Delays, cancellations & route risk**
- Delayed journeys, cancelled journeys, total disrupted journeys
- Delayed rate % and cancelled rate %
- Average delay minutes
- Delayed and cancelled ticket value (and % of total)
- Total routes and cumulative route share

**Arrival & delay analysis**
- Late arrivals (15+ minutes) and late arrival share %
- On-time arrival journeys and on-time arrival rate %
- Average and median delay minutes, longest delay, delays over 2 hours
- Severe journeys and severe delay rate %

**Revenue at risk & refunds**
- Total disrupted ticket value and %
- Journey disruption rate %
- Refunded value, refund rate %, refund rate of disrupted journeys %
- Estimated unclaimed refund value and unclaimed refund rate %
- Net revenue kept %
- Critical routes count, critical revenue share %, top 10 routes revenue share %

**Filters available in the dashboards:** date, month, day, ticket type, ticket class, purchase type, payment method, railcard, price band, journey status, reason for delay.

# 7. Instructor

**Instructor Name:** Mohamed Ahmed Saad

**GitHub Repository:** https://github.com/DEPI333/UK-Train-Rides

# 8. Project Files

- **Power BI report:** `DEPI_Project_New_Version_2.pbix`
- **Dataset:** https://drive.google.com/drive/folders/1FaBUFd3z6LyFLRIeLrd5yWVeJwPt7K-o?usp=sharing

This project was completed as part of the Digital Egypt Pioneers Initiative (DEPI).
