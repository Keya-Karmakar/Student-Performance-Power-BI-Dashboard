# Student-Performance-Power-BI-Dashboard
# Student Dashboard -- Academic Performance Report

An interactive Power BI dashboard designed to summarize student
strength, academic performance, course distribution, and city-wise
results in one place. The report provides a high-level view of
institutional performance and helps users explore academic data across
different years.

![Student Dashboard -- Academic Performance Report](dashboard.png)

> **Note:** Add your dashboard screenshot to the GitHub repository and
> name it `dashboard.png`, or update the image path above to match your
> uploaded image filename.

## Project Overview

The Student Dashboard -- Academic Performance Report brings key academic
indicators together through KPI cards, filters, and visual comparisons.
Users can explore student distribution, marks, grades, and
course-related performance by year, city, gender, and course.

## Dashboard Highlights

### KPI Cards

The dashboard displays the following headline indicators:

-   **Total Students:** 60
-   **Total Courses:** 5
-   **Total Teachers:** 5
-   **Total Cities:** 11
-   **Maximum Ranking:** 8

The course summary cards show five course categories: Advanced Excel,
Python Data Analytics, Power BI, SQL Database, and Web Development.

### Interactive Year Filter

A year slicer allows users to filter the report by the available year
values shown in the dashboard: 2026, 2024, 2023, and 2022. A blank
category is also visible in the slicer.

### Visual Analysis

The report includes:

1.  **Gender-wise Total Students** -- compares the number of female and
    male students.
2.  **City-wise Percentage Marks** -- displays the city-level share of
    marks.
3.  **Year-wise Highest Marks** -- compares the highest marks across
    years.
4.  **City-wise Total Students** -- compares student counts across
    cities.
5.  **City-wise Gender-wise Grade** -- breaks down grade counts by city
    and gender.
6.  **Course-wise Grade Percentage** -- shows the distribution of grades
    across courses.

## Snapshot Insights

The following observations are based on the dashboard screenshot:

-   The dashboard reports **60 students**, with an equal split of **30
    female and 30 male students**.
-   **Delhi** has the highest visible city-wise student count at **8**,
    followed by **Hyderabad** at **7**.
-   The year-wise highest-marks visual shows **490 for 2024**, **482 for
    2022**, **482 for 2026**, and **455 for 2023**.
-   The report covers **five courses** and **eleven cities**.
-   Course-wise grade percentage is presented as a donut chart to make
    the course distribution easier to compare.

These are snapshot observations; the displayed values may change when
the year filter or other report filters are applied.

## Business / Academic Value

This dashboard can help an educational institution:

-   Monitor overall student strength and academic performance.
-   Compare student distribution across cities and gender groups.
-   Review yearly highest-mark trends.
-   Explore grade patterns across courses and cities.
-   Identify areas that may need closer academic review.
-   Present academic indicators in a compact, visual format for
    reporting.

## Tools and Technologies

-   **Microsoft Power BI** -- dashboard design and interactive data
    visualization.
-   **Data model and measures** -- used to organize and summarize the
    academic indicators represented in the report.

> Add the exact data source, transformation steps, and DAX measures here
> if you want the repository to document the implementation in detail.
> They cannot be identified reliably from the screenshot alone.

## Repository Structure

A suggested GitHub repository structure:

``` text
student-academic-performance-dashboard/
│
├── README.md
├── Dashboard.png
├── Student_Data.pbix
└── Dataset/
    ├── Student_Performance.xlsx
    ├── Course.xlsx
    └── Teacher.xlsx
```

Keep only the files you are actually sharing. Do not include private
student information or personally identifiable data in a public
repository.

## How to Use

1.  Download or clone this repository.
2.  Open `Student_Dashboard.pbix` in Microsoft Power BI Desktop.
3.  If the source dataset is included, update the data source path if
    required.
4.  Refresh the data.
5.  Use the year slicer and report visuals to explore the academic
    summary.

## Key Learning Outcomes

-   Designing KPI cards for academic reporting.
-   Building slicers and interactive report filters.
-   Comparing categorical data with bar and column charts.
-   Presenting percentage distributions with pie and donut charts.
-   Combining multiple visuals into a single academic performance
    report.

## Future Improvements

-   Add attendance, pass percentage, and average marks KPIs.
-   Include subject-wise performance and semester comparisons.
-   Add drill-through pages for individual courses or cities.
-   Include trend analysis for average marks and student enrollment.
-   Add data-quality checks and clear definitions for each KPI.

## Disclaimer

This project is intended for educational, portfolio, and demonstration
purposes. The figures and observations in this README describe the
dashboard screenshot and should not be treated as verified institutional
records.

## Author

**Keya Karmakar*\


------------------------------------------------------------------------

If you find this project useful, feel free to ⭐ the repository and
share your feedback.
