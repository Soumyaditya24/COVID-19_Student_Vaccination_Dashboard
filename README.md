# COVID-19_Student_Vaccination_Dashboard
An interactive Power BI project analyzing the vaccination status of 5,000 students across departments, genders, and age groups. The dashboard tracks uptake of Dose 1 & Dose 2, highlights coverage gaps, and surfaces key KPIs for quick decision-making.

🔗 **Interactive Dashboard Access:** Download the `COVID19_Vaccination_Dashboard.pbix` file and open it in **Power BI Desktop** to explore all interactive features.

## 📂 Repository Contents  

| File Name                          | Description                                                                 |
|------------------------------------|-----------------------------------------------------------------------------|
| `covid_vaccination_status.csv`        | Synthetic dataset of 5,000 students (Student ID, Age, Gender, Dept, Doses). |
| `COVID Vaccination Status Dashboard (Power BI).pbix` | Power BI project file with all visuals, KPIs, and slicers.                  |
| `Dashboard PDF.pdf`             | Exported PDF of the final dashboard.                                        |
| `Project Presentation PPT.pptx`        | 15-slide PowerPoint presentation explaining the project.                    |
| `Project Presentation PDF.pdf`         | PDF version of the presentation for easy viewing.                           |
| `README.md`                        | Documentation file (this one).                                             |

🎯 Objectives

Quantify Fully / Partially / Not Vaccinated students

Track Dose 1 and Dose 2 trends by month

Compare coverage by Department, Gender, and Age Group

Provide interactive slicers for focused analysis

Surface key KPIs for quick status checks

🧩 Key Features

KPIs: Total Students, Fully Vaccinated Count, % Fully Vaccinated, Avg Days Between Doses

Visuals:

Line charts — Dose 1 & Dose 2 trends

Stacked/clustered bars — Department & Age Group comparisons

Donut/Pie — Vaccination status distribution

Area — Days between doses distribution

Slicers: Gender, Department, Age (range), Status

Calculated columns/measures: Days between doses, flags for status, % fully vaccinated

🗂️ Data Overview

Rows: 5,000 students

Columns: Student_ID, Gender, Department, Age, Dose1, Dose2, Status (+ derived fields)

Notes: Dates may contain blanks for un/partially vaccinated students. Measures handle these cases for reporting.

🔧 How to Use

Clone or download this repo.

Open COVID19_Vaccination_Dashboard.pbix in Power BI Desktop.

If prompted, update the dataset path to covid_vaccination_status.csv.

Refresh to load visuals and interact with slicers.
