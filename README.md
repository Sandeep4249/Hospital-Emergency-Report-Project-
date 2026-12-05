# 🏥 Hospital Emergency Room Dashboard (Excel)

An interactive Excel dashboard that analyses Hospital Emergency Room patient data, covering patient volume, waiting time, patient satisfaction, admissions, demographics and department load. Built with **Power Query, the Excel Data Model, PivotTables, PivotCharts and Slicers**.

> 📁 **Files:** `First_Dashboard.xlsx` (dashboard) · `Hospital_Emergency_Room_Data.xlsx` (raw data)

---

## 📌 Project Overview

Emergency rooms need to know how many patients are coming in, how long they wait, and whether they leave satisfied. This dashboard turns raw ER records into a single, filterable view that answers those questions at a glance.

**Business questions answered**

- How many unique patients visited the ER, and how does daily volume change?
- What is the average patient waiting time, and how does it vary by day?
- How satisfied are patients, and does satisfaction move with waiting time?
- What share of patients are admitted vs. not admitted?
- What share of patients were seen on time vs. delayed?
- Which age groups, genders and departments account for the most visits?

---

## 🗃️ Dataset

**Source file:** `Hospital_Emergency_Room_Data.xlsx` — one row per ER visit.

| Detail | Value |
|---|---|
| Records | **9,216** patient visits (each Patient Id is unique) |
| Columns | 15 |
| Date range | **1 Apr 2023 – 30 Oct 2024** (2023: 4,338 visits, 2024: 4,878 visits) |
| Waiting time | 10 – 60 minutes |
| Satisfaction score | 0 – 10 (recorded for 2,517 of 9,216 visits; the rest are blank) |
| Department referral | Blank for 5,400 visits (no referral) |

### Data dictionary

| Column | Description |
|---|---|
| `Patient Id` | Unique patient identifier |
| `Patient Admission Date` | Date and time of ER visit |
| `Year`, `Month`, `PA months` | Year and month derived from the admission date |
| `Patient First Inital`, `Patient Last Name` | Patient name fields |
| `Patient Gender` | Gender (mixed labels in raw data: `M`, `F`, `Male`, `Female`) |
| `Patient Age` | Age in years (1 – 79) |
| `Patient Race` | Race / ethnicity (7 categories) |
| `Department Referral` | Department the patient was referred to (7 departments) |
| `Patient Admission Flag`, `Patient Admission Flag2` | Whether the patient was admitted (TRUE / FALSE); the two columns are identical |
| `Patient Satisfaction Score` | Patient rating, 0 – 10 |
| `Patient Waittime` | Waiting time in minutes |

### Data preparation notes

- **Gender labels** needed standardising (`M` → Male, `F` → Female), since the raw data uses both short and full forms.
- **Date hierarchy** (Year / Quarter / Month / Day) is created in the Data Model for the slicers and daily trend charts.
- **Delayed vs. on time:** the dashboard's counts (608 delayed / 383 on time) match a rule of waiting time **over 30 minutes = delayed**.
- **Missing values** in satisfaction score and department referral are left blank, so averages only use patients who gave a score.

---

## 📊 Key Metrics (from the dashboard)

> The dashboard is set to **June** (2023 and 2024 combined), so the figures below cover **991 of the 9,216 visits**. Use the Month and Year slicers to change the period.

| KPI | Value |
|---|---|
| Total unique patients | **991** |
| Average waiting time | **35.54 minutes** |
| Average patient satisfaction score | **4.95** |
| Admitted patients | 487 (49.1%) |
| Not admitted patients | 504 (50.9%) |
| Patients seen on time | 383 |
| Patients delayed | 608 |
| Female / Male patients | 472 / 519 |

**Other observations**

- Daily patient counts in June range from roughly **23 to 43 patients**.
- Age distribution (in 10-year bands) is fairly spread out, with the **20–29** group the largest (148 patients) and **0–9** the smallest (98).
- Of the 991 June patients, 596 had no department referral; among referred patients, **General Practice (174)** and **Orthopedics (113)** are the busiest.

---

## 🛠️ Tools & Techniques

| Area | Details |
|---|---|
| Tool | Microsoft Excel |
| Data loading & cleaning | Power Query |
| Data modelling | Excel Data Model (Power Pivot) |
| Analysis | 13 PivotTables using distinct count, average and count measures |
| Visuals | 11 charts: area, pie, doughnut, column and bar |
| Interactivity | Slicers: **Patient Admission Flag**, **Month**, **Year** |

---

## 📂 Workbook Structure

| Sheet | Purpose |
|---|---|
| `Dashboard` | Final dashboard with all charts, KPI visuals and slicers |
| `No. of patients` | Patient volume trend analysis |
| `Avg. waiting TIme(Min)` | Waiting time analysis |
| `Patient Satisfaction Score` | Satisfaction analysis |
| `Sheet1` | Supporting PivotTables that feed the charts |

---

## 🔄 Workflow

1. **Import** `Hospital_Emergency_Room_Data.xlsx` into Excel through Power Query.
2. **Clean & transform** the data (data types, date hierarchy for Year / Quarter / Month / Day).
3. **Load to the Data Model** so distinct counts of patients can be calculated correctly.
4. **Build PivotTables** for each metric (patients, wait time, satisfaction, admission, gender, age group, department).
5. **Create PivotCharts** and arrange them on the `Dashboard` sheet.
6. **Add slicers** (Admission Flag, Month, Year) so every chart filters together.

---

## 📸 Dashboard Preview

> Add a screenshot of your dashboard here.

```md
![Dashboard Preview](images/dashboard.png)
```

---

## ▶️ How to Use

1. Download `First_Dashboard.xlsx` (and `Hospital_Emergency_Room_Data.xlsx` if you want the raw data) from this repository.
2. Open it in **Microsoft Excel** (desktop version recommended, since slicers and the Data Model work best there).
3. Go to the `Dashboard` sheet and use the slicers to filter by admission status, month or year.
4. If prompted, enable content / refresh data connections.

---

## 💡 What I Learned

- Using **Power Query** to prepare data and the **Data Model** to calculate distinct counts that a normal PivotTable cannot.
- Designing a dashboard where multiple PivotCharts respond to shared **slicers**.
- Choosing the right chart type for each question (trend, share, comparison).
- Turning raw operational data into KPIs that a hospital manager can act on.

---

## 🚀 Possible Improvements

- Add DAX measures for metrics like % of patients delayed or average wait by department.
- Add a timeline slicer for easier date filtering.
- Rebuild the same dashboard in **Power BI** for a more interactive, shareable version.

---

## 👤 Author

**Sandeep Singh**
Marketing & Business Operations professional transitioning into Data Analytics
🔗 LinkedIn:https://www.linkedin.com/in/sandeep-singh-9885b123b/ · 💻 GitHub:https://github.com/Sandeep4249

---

⭐ If you found this project useful, feel free to star the repo!
