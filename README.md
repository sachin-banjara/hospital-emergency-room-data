# 🏥 Hospital Emergency Room Dashboard (Excel Project)

An interactive Excel dashboard that tracks emergency room activity (patient volume, wait times, satisfaction, admissions and department referrals) on a single screen, filtered by year and month.

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue)
![Power Pivot](https://img.shields.io/badge/Power%20Pivot-Data%20Model-orange)

![Hospital ER Dashboard](hospital-er-dashboard.png)

*Preview: 2024, all available months (January to October).*

## 📌 Table of Contents

- [Project Purpose](#-project-purpose)
- [Dataset Information](#-dataset-information)
- [Tools Used](#-tools-used)
- [Data Cleaning Steps](#-data-cleaning-steps)
- [Analysis](#-analysis)
- [Key Findings](#-key-findings)
- [How to Use](#-how-to-use)
- [Known Limitations](#-known-limitations)

## 🎯 Project Purpose

Emergency room teams need a quick view of how busy the department is and how patients experience it. This dashboard answers:

- How many patients visit the ER each day?
- How long do patients wait before being attended?
- How satisfied are patients?
- What share of patients is admitted?
- What share is attended within 30 minutes?
- How are patients distributed by age and gender?
- Which departments receive the most referrals?

## 📊 Dataset Information

| Property | Detail |
|---|---|
| File | `hospital-emergency-room-data.csv` |
| Records | 9,216 patient visits |
| Period | April 2023 to October 2024 (19 months) |
| Raw columns | 12 |

| Column | Description |
|---|---|
| `Patient Id` | Unique identifier for each record |
| `Patient Admission Date` | Date and time of the visit (`DD-MM-YYYY HH:MM`) |
| `Patient First Inital`, `Patient Last Name` | Patient name |
| `Patient Gender` | Recorded as `M`, `F`, `Male` or `Female` |
| `Patient Age` | Age in years |
| `Patient Race` | Race category |
| `Department Referral` | Referred department; blank means no referral |
| `Patient Admission Flag` | `TRUE` if admitted (the column appears twice with identical values) |
| `Patient Satisfaction Score` | 0 to 10; blank for most visits |
| `Patient Waittime` | Wait time in minutes |

## 🛠 Tools Used

- **Microsoft Excel**: dashboard design and reporting
- **Power Query**: data import, cleaning and the calendar table
- **Power Pivot (Data Model)**: data modelling and calculated fields
- **PivotTables and PivotCharts**: aggregation and visuals, including daily trend area charts
- **Slicers**: year and month filtering

## 🧹 Data Cleaning Steps

All steps are performed in Power Query, so they can be re-applied on refresh. The source file location is set through a `FilePath` parameter.

1. Imported the CSV file and promoted the first row to headers.
2. Merged first initial and last name into `Patient Full Name`.
3. Standardised gender values (`M` → `Male`, `F` → `Female`).
4. Converted the admission flag from `TRUE` / `FALSE` to `Admitted` / `Not Admitted`.
5. Removed the duplicate admission flag column.
6. Split the admission timestamp into separate date and time columns.
7. Set the data types for all key columns.
8. Replaced blank satisfaction scores with `0` (see [Known Limitations](#-known-limitations)).
9. Sorted records by admission date.
10. Built a `Calendar_Table` covering 1 January 2023 to 31 December 2024.

Two fields are then added for analysis: **Age Group** (age bands) and **Patient Attend Status** (`Ontime` for a wait of 30 minutes or less, otherwise `Delay`).

## 📈 Analysis

| Area | Metric | Visual |
|---|---|---|
| Patient volume | Distinct patient count with daily trend | KPI card and area chart |
| Wait time | Average minutes with daily trend | KPI card and area chart |
| Satisfaction | Average score with daily trend | KPI card and area chart |
| Admission status | Admitted vs. not admitted, count and % | Table with bars |
| Age distribution | Patients per age band | Column chart |
| Timeliness | On time vs. delayed | Pie chart |
| Gender | Male vs. female share | Doughnut chart |
| Referrals | Patients per department | Bar chart |

## 💡 Key Findings

Based on all 9,216 records.

| Metric | Overall | 2023 (Apr to Dec) | 2024 (Jan to Oct) |
|---|---|---|---|
| Patients | 9,216 | 4,338 | 4,878 |
| Average wait time (min) | 35.26 | 35.03 | 35.47 |
| Attended within 30 minutes | 40.7% | 42.0% | 39.5% |
| Admitted | 50.0% | 49.7% | 50.3% |
| Average satisfaction (rated visits only) | 4.99 | 5.03 | 4.96 |

*The two years cover different months, so compare their patient totals with care.*

- **Timeliness is the biggest gap.** About 59% of patients waited more than 30 minutes.
- **Wait times are steady.** Monthly averages stay between roughly 34 and 37 minutes, so delays are persistent rather than seasonal.
- **Most visits need no referral.** 58.6% have no department referral.
- **Referrals are concentrated.** General Practice (48%) and Orthopedics (26%) make up about three quarters of all referrals.
- **Demographics are balanced.** Patients are 51% male and 49% female, spread fairly evenly across age bands.
- **Satisfaction data is sparse.** Only 2,517 visits (27%) have a score, averaging about 5 out of 10.

### Suggested Actions

- Review staffing and triage flow to raise the share of patients seen within 30 minutes.
- Collect satisfaction feedback from more patients before drawing conclusions from the score.
- Plan coordination capacity with General Practice and Orthopedics, the two largest referral destinations.

## 🚀 How to Use

**Requirements:** Microsoft Excel for Windows with Power Query and Power Pivot (Microsoft 365 recommended).

1. Clone or download this repository.
2. Open `hhospital-emergency-room-dashboard.xlsx` and go to the **Dashboard** sheet.
3. Use the **Year** and **Month** slicers to filter the report.

**To refresh the data:** the CSV location is stored in a Power Query parameter named `FilePath`. Update it once to match your computer.

1. Go to **Data → Get Data → Launch Power Query Editor**.
2. In the editor, click **Home → Manage Parameters**.
3. Select `FilePath` and set **Current Value** to the full path of the CSV file, without quotes. For example:
   `E:\Excel Projects\hospital-emergency-room-data\hospital-emergency-room-data.csv`
4. Click **OK**, then **Home → Close & Load**.
5. Click **Data → Refresh All**.

### Repository Structure

```
├── README.md
├── hospital-er-dashboard.png
├── hospital-emergency-room-dashboard.xlsx
└── hospital-emergency-room-data.csv
```

## ⚠️ Known Limitations

- **Satisfaction score:** the workbook replaces blank scores with `0`. After this step, the dashboard average includes unrated visits and reads far lower (about 1.3 for 2024) than the average of rated visits (4.96, as shown in the preview image).
- **Age band labels:** the bands group ages as 0–10, 11–20, and so on up to 71–79, although they are labelled 0-09, 10-19, and so on.
- **Partial years:** 2023 data starts in April and 2024 data ends in October.
