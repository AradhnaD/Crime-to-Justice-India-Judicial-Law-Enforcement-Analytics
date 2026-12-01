⚖️ India Crime & Justice System Dashboard | Power BI

An interactive, multi-page Power BI report that follows crime in India from reporting → police investigation → trial → conviction, and then asks why the system stalls: are there too few judges, too few police, or too many cases per court?

It covers both the IPC/BNS (Indian Penal Code / Bharatiya Nyaya Sanhita) and SLL (Special & Local Laws) case categories, and can be filtered by state/UT, region, zone, year, and law regime.

Tools: Power BI Desktop, DAX, Power Query, Data Modeling

📄 Report Pages
1. Crime Report Overview (Justice_Dashboard)

A high-level view of crime volume and trends.

KPI cards: Total Reported Cases (IPC/BNS + SLL), Crime Rate per Lakh Population, IPC/BNS Share %, Jurisdiction Coverage, and a YoY change label
Crime Trajectory: IPC/BNS vs SLL cases by year
Geographic Hotspots: top States/UTs, with a metric toggle
Top Crime Categories and a region-wise share donut chart
Slicers: Region, Law Regime, Year
2. Justice Funnel & Delay Chokepoints

Shows where cases drop out of the pipeline.

Justice Funnel: from reported cases to chargesheet, trial, and conviction
Police Investigation Outcome by Region: Chargesheet % vs Final Report % vs Pending Investigation % (100% stacked bar)
Where do cases for trial stand?: Convicted, Acquitted/Discharged, Pending Trial
Funnel Rates Over the Years: Chargesheeting Rate, Court Pendency %, and Conviction Rate trends
Backlog vs Disposal: pending vs completed trials (area chart)
Cohort, Region, State/UT, and Year slicers
3. Institutional Capacity & Systemic Stress

Links outcomes to the resources behind them.

KPI cards: Judge Vacancy Rate %, Police Vacancy Rate %, Population per Judge, Lower Court Clearance %
Population per judge vs court clearance by State/UT (combo chart)
Police vs judge vacancy by zone
Scatter plot: judge vacancy vs lower court clearance, one point per State/UT
4. Justice Efficiency Scorecard

A composite score to rank states.

Justice Efficiency (JE) Index built from four components, weighted 25% each: Adequacy, Clearance, Conviction, and Chargesheet
Gauge for the selected state's JE score, with a tier label and description
Root-cause decomposition cards for each component
Scatter chart of combined vacancy vs clearance rate, sized by population
Ranked table of States/UTs with Region, Conviction Rate, Clearance Rate, Combined Vacancy, and JE Index

🧱 Data Model

Star-schema style model with dimension, fact, and helper tables.

Table	Purpose
Dim_State	State/UT, Region, Zone
Dim_Year	Year, Law Regime (IPC vs BNS)
Fact_Crime_Head	Cases by crime category
Yearly_Crime_Summary	Year-level crime totals
Funnel_Stages	Stage order for the justice funnel
Cohort	Cohort selector and funnel labels
Hotspot Toggle	Disconnected table for the hotspot metric switch
Measures	All DAX measures

🧮 DAX Highlights

The report uses a dedicated measures table with dozens of measures, including:

KPIs: Total Cases (Lakh), Crime Rate per Lakh, IPC/BNS Share %, YoY change
Funnel metrics: Chargesheeting Rate, Court Pendency %, Conviction Rate
Capacity metrics: Judge Vacancy Rate %, Police Vacancy Rate %, Population per Judge, Lower Court Clearance %
Composite index: Justice Efficiency Index with ranking and tier labels
Dynamic text: headline and subtitle measures that change with the filter selection
Field switching: a toggle table that changes the hotspot chart's metric

✨ Features
Cross-page navigation with action buttons
Dynamic titles and headlines driven by DAX
Custom dark theme with consistent colour coding
Tooltips on funnel and donut visuals
Slicers for region, zone, state/UT, year, and law regime
🚀 How to Use
Download my_project_NEW.pbix.
Open it in Power BI Desktop (free).
Use the slicers and navigation buttons to explore each page.

📊 Data Source
NCRB website

🎯 Skills Demonstrated
Data modeling (star schema, disconnected tables)
DAX measures, dynamic labels, and a weighted composite index
Storytelling across a multi-page dashboard
KPI design and conditional insight text
Dashboard UX: slicers, buttons, tooltips, theming

👤 Author
ARADHANA DESHMUKH| LinkedIn | https://github.com/AradhnaD | Email:aradhna074@gmail.com
