# Hospital Operations, Cost and Patient Flow Intelligence

**Power BI + SQL dashboard on hospital encounters, costs, payer coverage and procedures**

AnalystLab Africa Experience Lab Internship, Week 3 (Batch F), Track A: Data Analytics
Author: Abdulsalam
Tools: MySQL (SQL), Power BI, Power Query, DAX, HTML Content visual, 
---

## 1. Project overview

A healthcare organisation wants to understand its hospital operations: how many encounters occur, what kinds, how much they cost, how much of that cost is covered by payers, which procedures dominate, and which patients return. This project turns five healthcare tables into a five-page interactive Power BI dashboard, with all data cleaning, analysis and validation done in SQL first.

| Item | Detail |
|---|---|
| Data period | 2 Jan 2011 to 5 Feb 2022 (2022 is a partial year) |
| Encounters | 27,891 |
| Patients | 974 |
| Procedures | 47,701 |
| Payers | 10 (including NO_INSURANCE) |
| Organisation | 1 hospital (Massachusetts General Hospital in the data) |
| Total claim cost | $101,514,375.52 |

The dataset appears to be synthetic, so the findings describe this dataset only and are not claims about a real hospital.

**Intended users:** hospital operations managers, finance and revenue-cycle leads, and executives.

---

## 2. Business questions

The dashboard answers the following questions from the brief:

| # | Business question | Dashboard page |
|---|---|---|
| 1 | How have encounter volumes changed over time? | Overview, Encounter Volume and Trends |
| 2 | Which encounter classes account for the largest proportion of encounters? | Encounter Class Analysis |
| 3 | What proportion of encounters lasted more than 24 hours? | Encounter Class Analysis |
| 4 | How do total claim costs vary across encounter classes? | Overview, Encounter Class Analysis |
| 5 | How much payer coverage is recorded, and how many encounters have zero coverage? | Cost and Payer Coverage |
| 6 | Which procedures occur most frequently? | Procedure Utilization |
| 7 | Which procedures have the highest average base cost, considering frequency and data limits? | Procedure Utilization |
| 8 | How do average total claim costs vary by payer? | Cost and Payer Coverage |

Patient-flow questions (unique patients per quarter, 30-day return visits and readmissions) were answered in SQL and are documented in section 5.

---

## 3. Procedure (how the project was built)

### Step 1: Inspect the data
Each file was profiled for row counts, columns, nulls, duplicates, data types, dates and keys before any change. Nothing was deleted and no blank values were filled in. Problems were flagged instead.

### Step 2: Import and clean in SQL (MySQL, database `hospital_db_2`)
The raw tables were imported unchanged. A single script then created new `clean_` tables:

- Timestamps like `2011-01-02T09:26:36Z` converted to proper DATETIME values (UTC clock time kept as written).
- Costs converted to DECIMAL, blanks converted to NULL, text trimmed, encounter class standardised to lower case.
- Hidden byte-order-mark characters in the first column name of each imported file (`ï»¿Id`) found and renamed.
- Patient names, addresses, coordinates and birth places left out of the clean patient table, with an anonymised label (`PT-xxxxxxxx`) added.
- Derived columns created: year, quarter, duration in hours, duration band (Under 24h, Exactly 24h, Over 24h), uncovered cost, zero-coverage flag and data-quality flags.
- A date table and two patient-flow tables (30-day returns and inpatient readmissions) built with window functions.

### Step 3: Check the cleaning
Thirteen built-in checks all returned PASS, including: 27,891 encounters, 974 patients, 47,701 procedures, 10 payers, no unparsed dates, no null costs, no stop-before-start timestamps, total claim cost of 101,514,375.52, no orphan keys, and 6 encounter classes.

### Step 4: Build KPI views in SQL
Fourteen SQL views reproduce each dashboard measure (for example KPI overview, class summary, payer summary, procedure summary, unique patients per quarter, readmission summary). They became the independent check on the dashboard.

### Step 5: Load into Power BI
The clean tables were exported as CSV and loaded into Power BI. A star schema was built: encounters at the centre, linked to patients, payers, organisations and the date table, with procedures linked through the encounter key, and the patient-flow tables linked through patient and date.

### Step 6: Write the DAX measures
Measures were written for encounters, unique patients, claim cost, payer coverage, uncovered cost, average and median claim cost, coverage rate, zero coverage, duration bands, class share, year-on-year growth and procedure statistics.

### Step 7: Design the dashboard
- Five pages with a navigation panel, synced Year, Encounter and Payer slicers on every page.
- HTML KPI cards (Total Encounters, Unique Patients, Total Claim Cost, Uncovered Cost) with sparklines and a year-on-year change badge. Green means improvement and red means risk.
- A single navy and grey palette: `#06141B`, `#11212D`, `#253745`, `#4A5C6A`, `#9BA8AB`, `#CCD0CF`.

### Step 8: Validate
Dashboard figures were compared with SQL results 
---

## 4. Dashboard pages and insights

### Page 1: Hospital Operations Executive Overview
![Hospital Operations Executive Overview](/01_Hospital_Operations_Overview.png)

**What it shows:** the four headline KPIs, encounters and average cost by year, unique patients by year, encounter class mix, and claim cost against payer coverage by class.

**Insights**
- The hospital recorded **27,891 encounters** for **974 patients** and **$101.5M** in claim cost. **$70.4M (about 69%)** of that cost is not covered by payers.
- 2021 compared with 2020: encounters rose **40.1%** and unique patients rose **25.0%**, but total claim cost fell **10.8%** and uncovered cost fell **13.1%**. The extra 2021 activity was low-cost, so the average claim cost dropped from about $4,087 to $2,600.
- Ambulatory encounters are the largest group (about 45% of all encounters across the six classes; the donut on this page shows only the three largest classes, so its percentages are shares of those three).
- Ambulatory care carries the largest claim cost ($36M) but only $13M of it is covered. Urgent care shows the widest gap: $23M in cost against about $3M covered.

### Page 2: Encounter Volume and Trends
![Encounter Volume and Trends](/02_Encounter_Volume_and_Trends.png)

**What it shows:** encounters by year, unique patients by year, the same encounters ranked by year, and a year-on-year table of encounters, claim cost and payer coverage.

**Insights**
- Yearly volume sits between about 2,100 and 2,500 encounters, with two clear spikes: **2014 (3,885)** and **2021 (3,530)**.
- The 2014 spike is driven by a surge of ambulatory "Patient encounter procedure" records. The 2021 spike is driven by about 1,000 vaccine-administration encounters in outpatient care.
- Unique patients stay between about 510 and 650 per year, so the spikes come from more visits per patient and not from many more patients.
- **2022 is incomplete** (220 encounters, data stops on 5 Feb 2022), so it should not be read as a decline.
- Payer coverage recorded against claim cost has fallen from about 47% of claim cost in 2011 to roughly 23% to 34% in later years.

### Page 3: Encounter Class Analysis
![Encounter Class Analysis](/03_Encounter_Class_Analysis.png)

**What it shows:** encounters by class, average against median claim cost, encounter length bands, and a class summary table.

**Insights**
- Class volumes: ambulatory **12,537**, outpatient **6,300**, urgent care **3,666**, emergency **2,322**, wellness **1,931** and inpatient **1,135**. Inpatient is only about 4% of encounters.
- Inpatient has the highest median cost (**$2,356**), followed by wellness (**$1,231**) and ambulatory ($574).
- For urgent care and emergency the average is far above the median (urgent care about $6,369 against a $143 median; emergency about $4,630 against $146). A small number of very expensive claims pull the averages up, so **the median is the better "typical cost"** for these classes.
- About **96% of encounters last under 24 hours**. About 4% last exactly 24 hours (all inpatient), and only 0.27% (75 encounters) last more than 24 hours. "Over 24 hours" is therefore very small if exactly-24-hour stays are not counted.

### Page 4: Cost and Payer Coverage
![Cost and Payer Coverage](/04_Cost_and_Payer_Coverage.png)

**What it shows:** claim cost against payer coverage by payer, average claim cost by payer, cost by payer type, and average cost by payer and class.

**Insights**
- **Uninsured patients account for about half of all claim cost** (about $49M) and have zero recorded coverage. Government payers account for about a third and commercial payers for about 17%.
- Government payers cover most of what they are billed: Medicare covered about **$19.2M of $24.6M** and Medicaid about **$8.4M of $9.0M**.
- Average claim cost per encounter is highest for **Medicaid ($6.21K)** and **uninsured ($5.59K)**, and lowest for **Dual Eligible ($1.70K)** and **Medicare ($2.17K)**.
- Five commercial payers (Anthem, Cigna, Humana, Aetna and UnitedHealthcare) record almost no payer coverage, even though they are insured. This looks more like a recording gap than real non-payment, and it needs checking.
- 13,586 encounters (**48.7%**) have zero payer coverage: 8,807 are uninsured and 4,779 are insured-payer encounters.

### Page 5: Procedure Utilization
![Procedure Utilization](/05_Procedure_Utilization.png)

**What it shows:** the 10 most frequent procedures, the top 5 by average base cost, the share of the top 3 procedures, and a procedure summary table.

**Insights**
- The most frequent procedures are routine and low-cost (about $431 each): **assessment of health and social care needs (4,596)**, **hospice care (4,098)**, **depression screening (3,804 and 3,614 across two descriptions)**, and **renal dialysis (2,746)**.
- Among the top three, assessments make up about 37%, hospice care about 33% and depression screening about 30%.
- The highest average base costs are specialised procedures: **electrical cardioversion (about $26K)** and **percutaneous mechanical thrombectomy (about $20K)**, followed by colonoscopy, subcutaneous immunoglobulin and combined chemotherapy (about $12K each).
- Average cost must be read together with frequency. Some procedures with a high average were performed only a handful of times, so the top-cost ranking uses a minimum of 30 cases.
- Recurring services such as dialysis and hospice care point to a group of patients with repeated, ongoing needs.

---

## 5. Patient flow findings (from SQL)

These analyses were done in SQL and are available in the data model.

| Measure | Result |
|---|---|
| Unique patients per quarter | About 100 to 420 per quarter, peaking in the 2014 and 2021 quarters |
| Return encounter within 30 days of the same patient's previous encounter ending | 16,786 encounters from 770 patients |
| Inpatient stay within 30 days of a previous inpatient stay ending | 409 stays from 29 of 153 inpatients |
| Inpatient returns concentrated in six patients | 242 of the 409 (about 59%) |

"Readmission" here is a time-gap definition. It does not say whether a return was planned or clinically related.

---

## 6. Recommendations

| # | Recommendation | Supporting finding | Proposed action | Intended benefit | Limitation |
|---|---|---|---|---|---|
| 1 | **Audit how coverage is recorded for the five commercial payers** | 4,779 insured-payer encounters show zero coverage (Anthem 704 of 704) | Review a sample of claims for these payers to see whether payments are missing, denied or simply not recorded | More accurate payer reporting and possible recovery of unrecorded payments | No payment or denial status in the data |
| 2 | **Introduce eligibility screening and financial counselling for uninsured patients** | Uninsured patients account for about half of claim cost (about $49M) with no coverage | Screen at registration for Medicaid, Medicare or assistance programmes, starting with high-cost classes | A larger share of cost covered by payers | No income, eligibility or collection data |
| 3 | **Report median alongside average and review the highest-cost claims** | Median encounter cost is $279 against a $3,640 average; the top 10% of encounters carry about 67% of cost | Add median cost to reports and run a regular review of outlier claims | Budgets and targets based on typical costs, and attention on the claims that matter most | No clinical detail to judge whether high costs were appropriate |
| 4 | **Use case management for repeat-stay patients** | Six patients account for about 59% of inpatient returns within 30 days | Review care pathways for repeat inpatients, including recurring services such as dialysis and hospice care | Fewer avoidable returns and smoother patient flow | Planned and unplanned returns cannot be separated |
| 5 | **Improve data capture for timestamps and costs** | Durations of 24 hours exactly for all inpatient stays, a few multi-year durations, 89 zero-cost claims | Add validation at the source for stop-before-start, plausible durations and zero-cost claims | Reliable length-of-stay and cost KPIs | Cannot tell whether errors come from the source system or the extract |

---

## 7. Data quality and validation

### Key data-quality findings
| Issue | Detail | Treatment |
|---|---|---|
| Partial year | 2022 has 220 encounters (data ends 5 Feb 2022) | Flagged on dashboard; not read as a decline |
| Exactly 24-hour stays | 1,077 encounters last exactly 24 hours, all inpatient | "Over 24h" and "24h or more" are reported separately |
| Zero-cost claims | 89 encounters have a total claim cost of zero | Kept and flagged |
| Skewed cost | Mean $3,640 against median $279 | Median shown beside average |
| Dictionary mismatch | Data dictionary lists patient fields (middle name, FIPS county code) that are not in the CSV | Documented, not used |
| Lost leading zeros | ZIP codes lose leading zeros in the CSV | ZIP not used for analysis |
| Procedure descriptions | Four procedure codes have more than one description | Grouped by code and description |
| Join inflation | Joining encounters to procedures inflates cost from $101.5M to $396.2M | Encounter costs never summed across the procedure join |
| Procedure cost | Procedure base cost does not add up to encounter total claim cost | Procedure analysis kept separate from claim cost |

### Validation (independent SQL and Python checks)
| KPI | Independent value |
|---|---|
| Total encounters | 27,891 |
| Unique patients | 974 |
| Total claim cost | $101,514,375.52 |
| Average claim cost | $3,639.68 (median $278.58) |
| Payer coverage rate | 30.63% |
| Zero-coverage encounters | 13,586 (48.71%) |
| Encounters over 24 hours (strict) | 75 (0.27%) |
| Encounters of 24 hours or more | 1,152 (4.13%) |
| Year 2021 | 3,530 encounters, $9,177,232 claim cost, 649 unique patients |
| Inpatient class | 1,135 encounters, $8,809,134.34 claim cost, $7,761.35 average |

---

## 8. Limitations

- One hospital only, so no benchmarking against other organisations.
- The data appears synthetic, so conclusions apply to this dataset and not to a real hospital.
- Zero payer coverage cannot be separated into unpaid, denied or not recorded.
- Return visits are not clinical readmissions.
- No diagnosis, staffing or bed data, so nothing here measures quality of care or efficiency.
- No clinical claims or treatment recommendations are made.

## 9. Privacy and responsible data use

Patient names, addresses and coordinates were removed before the data reached Power BI. Only anonymised patient labels appear in the model. No screenshot or visual shows personal identifiers.

## 10. Project structure

```
Hospital_Dashboard/
  README.md
  images/
    01_Hospital_Operations_Overview.png
    02_Encounter_Volume_and_Trends.png
    03_Encounter_Class_Analysis.png
    04_Cost_and_Payer_Coverage.png
    05_Procedure_Utilization.png
  sql/        cleaning script, KPI views, analysis queries
  powerbi/    .pbix file, DAX measures
  python/     validation script
  docs/       data-quality report, KPI definitions, executive summary
```

## 11. How to reproduce

1. Import the five CSV files into MySQL (practice instance only; the supplied setup script drops and recreates `hospital_db`).
2. Run the cleaning script to create the `clean_` tables and checks, then the KPI views.
3. Export the clean tables as CSV and load them in Power BI.
4. Create the relationships, add the DAX measures, then build the five pages.
5. Compare dashboard cards with the SQL views 

## 12. Acknowledgements

Dataset and brief supplied by AnalystLab Africa.

#AnalystLabAfrica #PowerBI #SQL #HealthcareAnalytics #DataAnalytics
