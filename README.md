# Excel Data Analytics Portfolio

A curated collection of three end-to-end Microsoft Excel projects demonstrating data auditing, cleaning, standardization, PivotTable aggregation, and dashboard reporting.

| # | Project | Workbook | Cleaned Rows | Core Focus |
|---|---|---|---|---|
| 1 | Retail Sales Performance Analysis | `Data_Analyst_junior_proj.xlsx` | 808 (from 820 raw) | Multi-issue data quality log, revenue & anomaly auditing |
| 2 | Bike Sales Customer Analysis | `Practice Excel for Data Analytics.xlsx` | 1,000 (from 1,026 raw) | Deduplication, demographic segmentation, purchase rates |
| 3 | Travel Details Overview | `Travel Details.xlsx` | 137 (from 139 raw) | Date/location parsing, country extraction, trip profiling |

## Core Skills Exercised
* **Data Hygiene & Auditing:** Duplicate detection, missing-value triage, text-to-number conversion, date standardization, and outlier/invalid-entry flagging.
* **Modeling & Analysis:** Calculated metrics (`Sales Amount NGN`, `Age Bracket`, `Destination Country`), PivotTables, and cross-tabulations.
* **Reporting & Documentation:** Executive dashboards, data quality logs, and decision-backed recommendations.

---

## Project 1: Retail Sales Performance Analysis
* **Workbook:** `Data_Analyst_junior_proj.xlsx`
* **Structure:** `START_HERE`, `Field_Guide`, `Raw_Data` (820 × 15), `Cleaned Data (2)` (808 × 16), `Data Quality Log`, `Pivot Table`, `Dashboard`

### Project Overview
A Nigerian retail transaction dataset audited to produce a reliable sales performance report across regions, categories, fulfillment timelines, and order anomalies.

### Key Analysis & Data Quality Findings
* **Total Cleaned Revenue (`Sales Amount NGN`):** **₦355,261,720** across **775** priced records inside the **808-row** `Cleaned Data (2)` dataset. The **33 rows** with missing `Unit Price` or `Quantity` **remain in the cleaned dataset** with `Sales Amount NGN` left blank and are therefore excluded from revenue totals.
* **Category Revenue Leaders:** **Electronics** (₦196,374,750), **Appliances** (₦82,020,230), **Furniture** (₦71,130,050), and **Stationery** (₦5,736,690).
* **Regional Revenue Spread:** **North-Central** leads at **₦85,839,540**, followed by **South-West** (₦70,550,235), **North-West** (₦68,287,765), **South-East** (₦67,662,475), and **Lagos** (₦62,921,705).
* **Issues Logged & Handled:** Removed 12 identical duplicate `Order_ID` rows; flagged 8 conflicting `Order_ID` records with conditional formatting; standardized casing/spacing and mixed/invalid dates (such as `31/02/2026`); converted text-stored prices/discounts; blanked invalid negative delivery days and extreme/zero quantities while retaining 146 missing `Delivery_Days` values for investigation.
#### Project 1 Visuals
![Project 1 Data Quality Log]<img width="1792" height="557" alt="Screenshot 2026-12-31 003240" src="https://github.com/user-attachments/assets/9bfc6c91-5c2c-41d4-ad59-d4cf056af8c0" />
![Project 1 Pivot Table and Regional/Product Charts]<img width="1197" height="802" alt="Screenshot 2026-12-31 003447" src="https://github.com/user-attachments/assets/71db0edb-c9d4-4b9f-a4a1-b074905e0973" />

### Recommendations
1. **Enforce input validation at entry:** Restrict dates to valid calendar values, block negative delivery days/quantities, and lock numeric formatting on price and discount fields.
2. **Resolve duplicate order conflicts:** Add a source-of-truth reconciliation step for conflicting `Sales_Rep` entries on repeated `Order_ID` values.
3. **Audit Lagos & fulfillment SLAs:** Investigate why Lagos trails other regions in total revenue despite strong commercial activity, and separate unfulfilled/missing delivery records from SLA averages.

---

## Project 2: Bike Sales Customer Analysis
* **Workbook:** `Practice Excel for Data Analytics.xlsx`
* **Structure:** `Bike Buyer` (1,026 × 13), `Working Sheet` (1,000 × 14), `Pivot Table`, `Dashboard`

### Project Overview
Customer demographic and purchasing dataset prepared to examine who buys bikes and how income, household profile, and demographics relate to conversions.

### Key Analysis & Data Quality Findings
* **Dataset Cleaning:** **26 duplicate rows** were removed from the raw `Bike Buyer` sheet to produce a clean **1,000-row** `Working Sheet` with zero nulls and an added `Age Bracket` field. *(The exact deduplication method/key is not documented inside the workbook.)*
* **Customer Profile:** Average income is **$56,360** and average age is **44.16** (range: 25–89).
* **Conversion Rate:** **481** customers (**48.1%**) purchased a bike.
* **Gender Split:** Purchase rates are nearly balanced—**48.9%** for Female customers vs. **47.4%** for Male customers.
#### Project 2 Visuals
![Project 2 Working Sheet with Age Bracket]<img width="1918" height="897" alt="Screenshot 2026-12-31 003627" src="https://github.com/user-attachments/assets/36a81117-1be1-4492-b5be-513dce55bcc0" />

### Recommendations
1. **Segment campaigns by `Age Bracket` and commute profile:** Pair income tiers with commute distance and car ownership rather than relying on gender alone.
2. **Test targeted offers on fence-sitters:** Run A/B promotions for middle-income households to lift conversion above the ~48% baseline.
3. **Document the deduplication rule:** Keep `Bike Buyer` untouched and add a short data quality note specifying the exact key/method used to drop the 26 duplicate rows.

---

## Project 3: Travel Details Overview
* **Workbook:** `Travel Details.xlsx`
* **Structure:** `Travel details dataset-selected` (139 × 10), `Working Sheet` (137 × 11), `Pivot Table`, `Dashboatd` *(workbook tab name as uploaded)*

### Project Overview
Trip-level travel dataset cleaned and enriched to summarize destinations, trip lengths, traveler demographics, and accommodation preferences.

### Key Analysis & Data Quality Findings
* **Dataset Cleaning:** Standardized **137** valid trip records (from 139 raw rows) with zero remaining nulls in the working sheet, splitting out `Destination Country` and standardizing `Age` and `Gender` headers.
* **Trip & Traveler Averages:** Average duration is **7.53 days** (5–14 days) and average traveler age is **33.18** (20–60).
* **Top Countries:** **France** (15 trips), **USA** (13), **Japan** (13), **Australia** (13), and **Thailand** (12).
* **Accommodation Mix:** **Hotel** (60), **Vacation Rental** (33), **Hostel** (24), **Resort** (14), **Villa** (4), and **Guesthouse** (2).

### Recommendations
1. **Explore 7-day package options based on observed averages:** Because the observed average trip duration in this dataset is **7.53 days**, testing 7-day itineraries for top destinations (France, USA, Japan, Australia, and Thailand) is recommended as a hypothesis to validate—not yet a proven commercial opportunity.
2. **Prioritize hotel & vacation-rental partnerships:** Focus inventory negotiations on Hotels and Vacation Rentals (67.9% of trips combined) while keeping budget Hostel options for younger travelers.
3. **Standardize destination entry:** Use a dropdown list for `Destination` and `Destination Country` to eliminate `"Unknown"` or unparsed location strings.

---

## Tools & Methods Used
* **Microsoft Excel:** Core spreadsheet environment used to maintain separate raw, working/cleaned, audit, PivotTable, and dashboard tabs across all three workbooks.
* **Excel Functions & Formulas:** Applied for calculated fields and derived attributes (such as `Sales Amount NGN`, `Age Bracket`, and `Destination Country`) and to support numerical verification without mutating source records.
* **Pivot Tables & Pivot Charts:** Used to aggregate multi-dimensional summaries (revenue by region and category, bike purchase rates by gender/income, and trip counts by country).
* **Conditional Formatting:** Used in Project 1 to highlight conflicting duplicate `Order_ID` records so potential rep/entry discrepancies stand out for review.
* **Data Cleaning & Standardization:** Covered deduplication, text-to-number conversion, date parsing/validation, casing and whitespace cleanup, and explicit missing-value triage logged in the Data Quality Log.
* **Dashboard Reporting (In Progress / Workbook Structure):** Dedicated `Dashboard` / `Dashboatd` tabs are set up in the workbooks to organize executive reporting; visual chart/widget exports can be added as final presentation polish.
