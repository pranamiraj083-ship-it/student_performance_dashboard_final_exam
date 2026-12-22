<div align="center">

<img src="icons/logo_0_main.png" width="110" alt="Logo">

# Student Performance Dashboard

An interactive Power BI report that tracks student scores and behaviour across subjects, classes, sections and terms.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![CSV](https://img.shields.io/badge/Data-CSV-14263F?style=for-the-badge)
![Pages](https://img.shields.io/badge/Report%20pages-4-7E6BC4?style=for-the-badge)

| <img src="icons/kpi_1_total_students.png" width="60" align="center" alt=""> | <img src="icons/kpi_2_average_score.png" width="60" align="center" alt=""> | <img src="icons/kpi_3_male.png" width="60" align="center" alt=""> | <img src="icons/kpi_4_female.png" width="60" align="center" alt=""> |
|:---:|:---:|:---:|:---:|
| **1,000**<br>Students | **49.87**<br>Average score | **525**<br>Male | **475**<br>Female |

</div>

## Table of contents

- [Screenshots](#-screenshots)
- [Objective](#-objective)
- [Dataset](#️-dataset)
- [Methodology](#️-methodology)
- [Report pages](#-report-pages)
- [Key insights](#-key-insights)
- [Getting started](#-getting-started)
- [Limitations and next steps](#-limitations-and-next-steps)

## 📸 Screenshots

### <img src="icons/logo_1_dashboard.png" width="28" align="center" alt=""> Student Dashboard

![Student Dashboard](images/student-dashboard.png)

### <img src="icons/logo_2_performance.png" width="28" align="center" alt=""> Performance Details

![Performance Details](images/performance-details.png)

### <img src="icons/logo_3_profile.png" width="28" align="center" alt=""> Student Profile

![Student Profile](images/student-profile.png)

### <img src="icons/logo_4_tooltips.png" width="28" align="center" alt=""> Tooltip

![Tooltip](images/tooltip.png)

## 🎯 Objective

Give teachers and school staff one place to answer:

- How do average scores differ by subject, class and term?
- Which behaviour types are recorded, and how often?
- How has an individual student performed in each exam?

## 🗂️ Dataset

| File | Rows | Columns |
|---|---|---|
| `Students_-_Students_csv.csv` | 1,000 | StudentID, Name, Gender, Class, Section |
| `Scores_-_Scores_csv.csv` | 30,000 | StudentID, Subject, ExamType, Score, MaxScore, Term |
| `Behavior_-_Behavior_csv.csv` | 6,500 | StudentID, Date, BehaviorType, Notes |
| `Attendance_-_Attendance_csv.csv` | 100,000 | StudentID, Date, Status, Reason |

`StudentID` is the common key across the four files.

## ⚙️ Methodology

1. **Data collection.** Four CSV files cover student details, exam scores, behaviour records and attendance.
2. **Data profiling.** Row counts, value ranges, category distributions, blanks and repeated rows were checked. Scores range from 0 to 100, and every `MaxScore` is 100.
3. **Data modelling.** Tables are analysed around `StudentID`, with Students as the descriptive table.
4. **Measures.** The report calculates total, male and female students, average score, and behaviour count per type.
5. **Visualisation.** KPI cards, bar charts, a line chart, a donut chart and detail tables present the results.
6. **Interactivity.** Slicers, page navigation buttons, bookmarks, a drill-through page and a tooltip page let users explore.
7. **Design.** A custom navy and gold canvas background with lavender KPI icons.

## 📑 Report pages

### 1. Student Dashboard

KPI cards, slicers for Subject, Section, Class and Term, average score by subject, class and term, behaviour split, and a key insight panel. Bookmarks switch between academic, behaviour and normal views.

### 2. Performance Details

Exam-level table for every student, with colour shading on scores.

### 3. Student Profile

Drill-through page filtered by `StudentID`, with a back button.

### 4. Tooltip

A compact view of behaviour count by type and average score.

## 💡 Key insights

- The dataset has **1,000 students**: 525 male and 475 female.
- The overall average score is **49.87 out of 100**.
- **Math** has the highest subject average (50.78) and **Geography** the lowest (49.24). The gap is small.
- Behaviour types are evenly spread. **Disruptive** is the most frequent, with 1,333 of 6,500 records (20.5%).

## 🚀 Getting started

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
2. Clone or download this repository.
3. Open `students_performance_dashboard.pbix`.
4. If a refresh fails, go to **Transform data → Data source settings** and point each source to your local CSV files.

**Tool used:** Power BI Desktop

## 🔭 Limitations and next steps

- Attendance data is not yet shown in the report. In the raw file, 90.0% of records are marked Present.
- The raw files contain repeated rows (10,100 in Attendance and 96 in Scores). These need checking to confirm whether they are true duplicates.
- Possible additions: an attendance page, pass/fail rates, and a list of students who need support.
