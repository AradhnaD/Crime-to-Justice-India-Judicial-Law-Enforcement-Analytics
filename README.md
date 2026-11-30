# Crime to Justice: India Judicial & Law Enforcement Analytics

An end-to-end **Power BI** dashboard that follows India's criminal justice pipeline, from a crime being reported to police investigation, court trial and conviction. It also tests one question: **do staffing gaps in police and courts slow down justice?**

> Built with Power BI Desktop, DAX and Power Query. 5 report pages, 20+ tables, 36 States/UTs, years 2022 to 2024.

<!-- TODO: add a cover screenshot -->
<!-- ![Dashboard preview](assets/cover.png) -->

---

## Table of contents
1. [Business problem](#business-problem)
2. [Key questions answered](#key-questions-answered)
3. [Dashboard pages](#dashboard-pages)
4. [Justice Efficiency Index (custom DAX)](#justice-efficiency-index-custom-dax)
5. [Data model](#data-model)
6. [Data sources](#data-sources)
7. [Data cleaning and validation](#data-cleaning-and-validation)
8. [Key findings](#key-findings)
9. [Limitations](#limitations)
10. [Tech stack](#tech-stack)
11. [How to run](#how-to-run)
12. [Repository structure](#repository-structure)
13. [Future improvements](#future-improvements)
14. [Author](#author)

---

## Business problem
Crime statistics, police statistics and court statistics are published separately, so it is hard to see where a case gets stuck. This project joins them into one model so a policymaker or analyst can see:
- how much crime is reported,
- how many cases police chargesheet or close,
- how many trials finish and end in conviction,
- and whether weak institutional capacity (vacant judge and police posts) lines up with slow delivery.

## Key questions answered
- How many cases are reported each year, and how is the IPC to BNS transition affecting the split with SLL (Special and Local Laws)?
- Which states and regions have the highest crime rate per lakh population?
- Where does the pipeline leak: investigation, chargesheet, trial or conviction?
- Which states have the largest judge and police vacancies, and the heaviest workload per judge?
- Can one score rank states on investigation, conviction, clearance and resource adequacy?

## Dashboard pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | **Crime Report Overview** | Total reported cases with year-on-year change, crime rate per lakh, IPC/BNS share, crime trajectory (IPC/BNS vs SLL), geographic hotspots (rate or volume toggle), top crime heads, regional split |
| 2 | **Justice Funnel & Delay Chokepoints** | Investigation to chargesheet to trial to conviction funnel, police outcome by region, funnel rates over time, trial pendency, backlog vs disposal |
| 3 | **Justice Efficiency Scorecard** | Custom 0 to 100 index, strategic quadrant matrix, state root-cause decomposition, ranked leaderboard |
| 4 | **Institutional Capacity & Systemic Stress** | Judge and police vacancy, population per lower-court judge, clearance rate, capacity vs clearance scatter, workload pressure |
| 5 | **Key Insights** | Five takeaways for decision makers |

<!-- TODO: add one screenshot per page, for example assets/page1.png ... assets/page5.png -->

## Justice Efficiency Index (custom DAX)

Each state gets a score from 0 to 100, built from four equally weighted parts:

```
Justice Efficiency Index = 25% Chargesheet Rate
                         + 25% Conviction Rate
                         + 25% Case Clearance Rate
                         + 25% Resource Adequacy
```

| Component | Definition |
|-----------|------------|
| Chargesheet Rate | Chargesheeted cases / cases disposed by police |
| Conviction Rate | Convicted / (Convicted + Acquitted) |
| Case Clearance Rate | Trials disposed / cases up for trial |
| Resource Adequacy | 1 minus the average of judge vacancy and police vacancy (each floored at 0, so over-staffing in one cannot hide a shortage in the other) |

**Tiers:** Optimal (75 and above), Stable (60 to 74.9), Strained (50 to 59.9), Critical (below 50).

**Quadrant logic:** each state is compared with the national average for combined vacancy and clearance and placed in Q1 Model Performers, Q2 Resilient Systems, Q3 Process Lag or Q4 Critical Stress.

Example (simplified):
```DAX
JE Index =
100 * (
    0.25 * [JE Chargesheet Rate]
  + 0.25 * [JE Conviction Rate]
  + 0.25 * [JE Clearance Rate]
  + 0.25 * [JE Resource Adequacy]
)
```

DAX techniques used: `CALCULATE`, `DIVIDE`, `RANKX`, `TOPN`, `ALLSELECTED`, `SELECTEDVALUE`, `SWITCH(TRUE(), ...)`, variables, and measures that return text, so headlines, sub-headlines and colours update with the slicers.

## Data model
Star schema. Dimension tables filter the fact tables:

- **Dimensions:** `Dim_State`, `Dim_Year`, `Dim_Category`, `Dim_duration_Bucket`
- **Crime facts:** `Fact_Cases`, `Fact_Crime_Head`, `Yearly_Crime_Summary`
- **Police facts:** `Fact_IPC_police_disposal`, `Fact_Police_Strength`, `Fact_Women_police_disposal`
- **Court facts:** `Fact_IPC_court_disposal`, `Fact_Trial_Duration`, `Fact_Women_court_disposal`
- **Capacity facts:** `Fact_Judges_strength` (High Courts), `Fact_Lower_Courts_judges_Strength`, `Fact_Pendency_High_Courts`, `Fact_Pendency_Subordinate_Courts`, `Fact_Population`
- **Helper tables:** `Funnel_Stages`, `Cohort`, `Outcome_Types`, `Hotspot Toggle`, and a `Measures` table

<!-- TODO: add a model diagram screenshot: assets/data_model.png -->

## Data sources
<!-- TODO: fill in the real sources, links and download dates. Do not leave this blank. -->

| Dataset | Source | Year(s) | Link |
|---------|--------|---------|------|
| Crime (IPC/BNS, SLL, crime heads) | _add source_ | 2022 to 2024 | _add link_ |
| Police strength and disposal | _add source_ | _add_ | _add link_ |
| Judges strength and pendency | _add source_ | _add_ | _add link_ |
| Population | _add source_ | 2022 to 2024 | _add link_ |

## Data cleaning and validation
- Standardised state and UT names across tables (for example `Manipur *`, `Jammu & Kashmir` vs `Jammu and Kashmir`, merged vs separate Dadra and Nagar Haveli / Daman and Diu).
- Checked that the tables reconcile before building rates:
  - Police: `Disposed_off` = `Chargesheeted` + `FR_Total`
  - Courts: `Cases_For_Trial` = `Disposed_off` + `Pending_Trial`
  - Courts: `Trials_Completed` = `Convicted` + `Acquitted` + `Discharged`
- Recomputed vacancy % from sanctioned and working strength instead of averaging the source percentage column.
- Checked for repeated blocks of rows in the police table so that sums do not double-count.
- Kept High Court data (by court) separate from state-level visuals, because High Courts do not map one-to-one to states.

## Key findings
Figures are for 2024 as shown in the dashboard.

- **Lower-court judge vacancy is 19.0%** (4,809 vacant posts), and **police vacancy is 28.1%** of sanctioned strength.
- **One lower-court judge serves about 68,700 people** on average. Small states such as Nagaland have the heaviest load per judge.
- **Trial clearance is low (about 9.6%)**: most cases up for trial stay pending.
- **Judge vacancy is highest in small states and UTs** such as Ladakh, Meghalaya and Mizoram.
- **Staffing and delay move together:** states with higher judge vacancy tend to show lower clearance, which the capacity vs clearance scatter shows.

<!-- TODO: after the final data check, confirm each number above matches the dashboard. -->

## Limitations
- **Association, not causation.** The index shows that vacancy and weak clearance appear together. It does not prove that vacancy causes delay.
- **Stages are not one cohort.** Investigation, chargesheet and trial counts come from separate datasets and include backlog from earlier years, so the funnel is an approximation, not a true case-by-case flow.
- **Staffing and pendency tables carry no year.** The Year slicer only changes crime and disposal measures, not the vacancy figures.
- **Equal 25% weights are a modelling choice**, not a statistically derived result.
- **Small states are volatile.** A few vacant posts can swing a rate sharply (for example in Ladakh, Sikkim or Nagaland).
- **Negative vacancy** appears where working strength exceeds sanctioned strength (for example Sikkim and Ladakh police).
- **Court-tier coverage:** only subordinate (lower) court clearance can be calculated, because no High Court disposal table is available.
- **Region mapping:** states that do not match `Dim_State` appear as Blank or Other until names are fixed.
- **Reporting differences between states** (for example registration practices) can distort crime rates.

## Tech stack
- Power BI Desktop (data model, DAX, visuals, bookmarks, page navigation)
- Power Query (cleaning and name standardisation)
- DAX

## How to run
1. Clone this repository.
2. Open `my_project_NEW.pbix` in **Power BI Desktop** (latest version).
3. If prompted, update the data source paths: **Home, Transform data, Data source settings**.
4. Click **Refresh**.

## Repository structure
```
├── my_project_NEW.pbix        # Power BI report
├── README.md
├── data/                      # source / cleaned files (if shareable)
├── docs/
│   └── Project_Report.pdf     # full project report
└── assets/                    # dashboard screenshots
```

## Future improvements
- Add a year column to the judge, police and pendency tables so the Year slicer works on capacity measures.
- Add a High Court disposal table to compare appellate and trial court clearance.
- Add women-safety measures from `Fact_Women_court_disposal` and `Fact_Women_police_disposal` as a fifth score component.
- Test other weights (for example PCA or user-selected weights with a what-if parameter).
- Add case-duration analysis from `Fact_Trial_Duration`.

## Author
**Aradhna D** <!-- TODO: confirm name, add LinkedIn and GitHub links -->
