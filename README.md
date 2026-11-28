# Hospital Patients Record Dashboard (Power BI)

## Overview
An interactive Power BI dashboard that analyzes hospital patient records. It helps answer questions such as: Which procedures cost the most? How satisfied are patients after each procedure? How long do patients stay, and how often are they readmitted?

## Tools Used
- **Power BI Desktop**: report and dashboard design
- **Power Query**: data cleaning and preparation
- **DAX**: measures for the KPI cards (Total Patients, Total Cost, Avg Age, Avg Cost, Avg Satisfaction)

## Dataset
A single table of hospital patient records with these fields: `Age`, `Gender`, `Condition`, `Procedure`, `Cost`, `Length_of_Stay`, `Readmission` and `Satisfaction`.

## Dashboard Features
| Visual | What it shows |
|---|---|
| KPI cards (5) | Total Patients, Total Cost, Avg Age, Avg Cost, Avg Satisfaction |
| Donut chart | Age by gender |
| Bar chart | Cost by procedure |
| Column chart | Length of stay by readmission (Yes / No) |
| Funnel chart | Satisfaction by procedure |
| Area chart | Length of stay by cost |
| Column chart | Patient count by condition and gender |
| Slicers | Filter the whole report by **Condition** and **Gender** |

The report uses a green healthcare colour theme with a hospital icon so it is easy to read at a glance.

## Key Insights
*(Based on the dashboard with the Gender slicer set to Male: 264 patients, total cost about 404K, average age 50.5, average cost about 1.53K, average satisfaction 4.13.)*
- **Cast and Physical Therapy** is the biggest cost driver at about 0.20M, nearly half of total cost. **Insulin Therapy** follows at about 0.13M, while **Epinephrine Injection** costs the least.
- Almost all patients were **not readmitted**, so readmissions are rare in this data.
- Patients are spread almost evenly across the four conditions (Fractured Leg, Allergic Reaction, Hypertension, Diabetes), with roughly 65-67 patients each.
- Average patient satisfaction is high at **4.13**.
- Use the Condition and Gender slicers to compare these numbers for other groups.

## Screenshot
![Dashboard](screenshots/dashboard.png)

## Files
- `hospital_project.pbix`: Power BI report (open with Power BI Desktop)
- `screenshots/dashboard.png`: dashboard preview

## How to Use
1. Download `hospital_project.pbix`.
2. Open it in Power BI Desktop (free).
3. Use the **Condition** and **Gender** slicers at the top right to filter all visuals.

## Author
**Mohammed Affan** | B.E. CSE (Data Science), VVIT, Bengaluru
[LinkedIn](https://www.linkedin.com/in/mohammed-affan-12aa76363/) | [GitHub](https://github.com/Mohammed-Affan07)
