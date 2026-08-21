# 🏥 Hospital Emergency Room Dashboard

A simple Excel dashboard that gives a monthly view of emergency room activity — patient volume, wait times, admissions, and department referrals — all in one screen.

## Questions This Dashboard Answers

**Number of Patients**

- How many patients visited the ER each day?
- Shown as a daily trend using an area sparkline to spot busy days and seasonal patterns.

**Average Wait Time**

- How long do patients wait on average before seeing a medical professional?
- Shown as an area sparkline to track daily changes and highlight days with longer waits that may need attention.

**Patient Satisfaction Score**

- What is the average daily satisfaction score of patients?
- Shown as an area sparkline to spot drops in satisfaction and connect them to busy periods or other issues.

**Patient Admission Status**

- How many patients were admitted vs. not admitted?

**Patient Age Distribution**

- How are patients grouped by age?

**Timeliness**

- What percentage of patients were seen within 30 minutes?

**Gender Analysis**

- How many patients are male vs. female?

**Department Referrals**

- Which departments do patients get referred to the most?

## Dashboard Preview

![Hospital ER Dashboard](dashboard-preview-image.png)

## What It Shows

- **Patient Admission Status** – Admitted vs. Not Admitted patients
- **Patient Age Distribution** – Patients grouped by age bands
- **Timeliness** – % of patients attended within 30 minutes vs. delayed
- **Gender Analysis** – Patient count by gender
- **Department Referrals** – Which departments get the most referrals
- **Monthly Filter** – Switch between months to view trends over time

## Built With

- Microsoft Excel
- Pivot Tables & Pivot Charts
- Slicers (for Month/Year filtering)
- Conditional Formatting
- Sparklines (for daily trend lines)

## Excel Formulas Used

- `COUNTIFS()` – counting patients by category (gender, department, admission status)
- `AVERAGEIFS()` – calculating average wait time and satisfaction score
- `IF()` – flagging patients as Admitted/Not Admitted and Ontime/Delay
- `VLOOKUP()` – mapping age values to age group buckets
- Percentage formulas (`Count / Total`) – for the "% Status" and timeliness metrics
