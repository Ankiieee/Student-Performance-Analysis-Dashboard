## Student Performance Dashboard

A Power BI dashboard for exploring student marks, attendance, and enrollment across academic years, departments, semesters, and genders.

## Dashboard overview

The dashboard summarizes the student dataset with five headline measures:

| Measure | Value shown |
| --- | ---: |
| Total students | 76 |
| Average marks | 76.52 |
| Average attendance | 84.70 |
| Highest marks | 99.00 |
| Lowest marks | 55.50 |

It also includes:

- **Students by Department** — student counts for CSE, AI, IT, ME, and ECE.
- **Gender Distribution** — student count split by gender.
- **Top 5 Student** — a table of student names, departments, semesters, and marks.
- **Average marks by Semester** — average marks across semesters 1–6.

## Filters and interaction

Use the dashboard controls to explore the data:

- Select an **Academic Year** (2023–24, 2024–25, or 2025–26).
- Select a **Department** (AI, CSE, ECE, IT, or ME).
- Adjust the **Semester** range (1–6).
- Select a **Gender** using the Female and Male tiles.

Selections filter the visuals on the report page. Choose a different value or clear a selection to return to a broader view.

## How to use

1. Open the `.pbix` report in Microsoft Power BI Desktop.
2. If prompted, refresh the data and resolve any source-path prompts.
3. Use the slicers to narrow the dashboard to the academic year, department, semester range, or gender you want to review.
4. Select chart elements to cross-filter or highlight related visuals. Clear selections to restore the full view.

## Data notes

The dashboard image shows summary values and field names, but does not identify the source file, refresh schedule, or exact calculation definitions. Confirm these in the Power BI model before publishing or using the figures for formal reporting. In particular, verify whether attendance is displayed as a percentage and how marks are aggregated when a student has multiple semester records.

## Screenshot

The dashboard preview supplied with this README is titled **Student Performance Dashboard**.
