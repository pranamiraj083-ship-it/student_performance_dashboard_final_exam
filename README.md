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

![Student Dashboard](screenshots/student_dashboard.png)

### <img src="icons/logo_2_performance.png" width="28" align="center" alt=""> Performance Details

![Performance Details](screenshots/student_performance.png)

### <img src="icons/logo_3_profile.png" width="28" align="center" alt=""> Student Profile

![Student Profile](screenshots/student_profile.png)

### <img src="icons/logo_4_tooltips.png" width="28" align="center" alt=""> Tooltip

![Tooltip](screenshots/tooltips.png)

![tooltip_on_table.png](screenshots/tooltip_on_table.png)
### Tooltip Page: Student Behaviour Summary

![Tooltip on the Performance Details table](screenshots/tooltip_on_table.png)
**What the tooltip shows (example: student S0003)**

| Visual | Purpose | Value in the example |
|---|---|---|
| Behavior count by type (column chart) | Shows how many times each behaviour was recorded | Disruptive 2, Late 2, Absent without notice 1, Participative 1 |
| Behavior Count (card) | Total behaviour records for the student | 6 |
| Average score (card) | Student's average exam score | 93.00 |

**How it works**

1. A separate report page is created for the tooltip and its page size is set to **Tooltip**.
2. In **Page information**, **Allow use as tooltip** is turned on.
3. The behaviour chart and the two cards (behaviour count and average score) are placed on that page.
4. On the table visual, under **Format > General > Tooltips**, the type is set to **Report page** and the tooltip page is selected.
5. Power BI passes the hovered row's context (the `StudentID`) to the tooltip page, so every visual recalculates for that one student.

**Why it is useful**

- Teachers can see a student's behaviour pattern next to the marks in one hover.
- It keeps the main table clean, because the extra detail appears only when needed.
- The behaviour counts match the total (2 + 2 + 1 + 1 = 6), so the chart and the card agree.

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

🧮 DAX measures

Method: each measure aggregates a column (AVERAGE, SUM, COUNTROWS, DISTINCTCOUNT), changes the filter with CALCULATE, or builds on other measures. All of them respond to slicer selections.

% Score

Marks obtained as a share of maximum marks; DIVIDE avoids divide-by-zero errors.

dax
% Score =
DIVIDE(
    SUM('Scores - Scores csv'[Score]),
    SUM('Scores - Scores csv'[MaxScore]),
    0
)
Average Score per Subject

Average score, used in the KPI card.

dax
Average Score per Subject =
AVERAGE('Scores - Scores csv'[Score])
Behavior Count per Type

Counts behaviour records.

dax
Behavior Count per Type =
COUNTROWS('Behavior - Behavior csv')
Performance Category

Labels performance High (80% and above), Medium (40% to below 80%) or Low.

### Average Attendance %

Average Attendance % shows the overall attendance level of students. It is calculated as the total number of days present divided by the total number of working days, across all selected students.

**DAX measure**

```DAX
Average Attendance % =
DIVIDE ( SUM ( Attendance[DaysPresent] ), SUM ( Attendance[TotalWorkingDays] ), 0 )
```

**Result:** [90.05]% across all students.

This KPI responds to the slicers on the dashboard, so it can be viewed by class, section or individual student, and it helps identify students with low attendance.

dax
Performance Category =
SWITCH(
    TRUE(),
    [% Score] >= 0.80, "High",
    [% Score] >= 0.40, "Medium",
    "Low"
)
total students

Counts unique students.

dax
total students =
DISTINCTCOUNT('Students - Students csv'[StudentID])
total absent

Counts absent attendance records.

dax
total absent =
CALCULATE(COUNTROWS('Attendance'),Attendance[Status]="absent")
total male

Counts students filtered to male.

dax
total male =
CALCULATE(DISTINCTCOUNT('Students - Students csv'[StudentID]),'Students - Students csv'[Gender]="male")
total female

Total students minus male students.

dax
total female =
[total students]-[total male]
avrage score

Average score, used in charts.

dax
avrage score =
AVERAGE('Scores - Scores csv'[Score])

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

👤 Author

Raj Kumar Pranami

GitHub: [pranamiraj083-ship-it ](https://github.com/pranamiraj083-ship-it)

Project repository: [student_performance_dashboard_final_exam
](https://github.com/pranamiraj083-ship-it/student_performance_dashboard_final_exam)
