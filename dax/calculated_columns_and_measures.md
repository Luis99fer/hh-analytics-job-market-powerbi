# DAX Calculated Columns and Measures

## Overview

This document describes the main calculated columns and measures used in the Power BI report.

The DAX logic was created to transform raw vacancy data into analytical categories for salary analysis, qualification segmentation, analyst domain classification, tool detection, skill detection, and vacancy aggregation.

The final Power BI report is available in:

```text
reports/hh_analytics_job_market.pbix
```

## Calculated Column: Salary

The salary column estimates the effective salary for each vacancy.

The logic uses the average between the lower and upper salary bounds. If the salary is marked as gross, the value is adjusted by applying a net salary coefficient.

```DAX
Salary =
VAR SalaryFrom = 'Vacancies'[salary.from]
VAR SalaryTo = 'Vacancies'[salary.to]
VAR BaseSalary =
    SWITCH(
        TRUE(),
        NOT ISBLANK(SalaryFrom) && NOT ISBLANK(SalaryTo), (SalaryFrom + SalaryTo) / 2,
        NOT ISBLANK(SalaryFrom), SalaryFrom,
        NOT ISBLANK(SalaryTo), SalaryTo,
        BLANK()
    )
VAR NetCoefficient =
    IF('Vacancies'[salary.gross] = TRUE(), 0.87, 1)
RETURN
    BaseSalary * NetCoefficient
```

## Calculated Column: Qualification Level

This column classifies vacancies by qualification level using experience information and vacancy title keywords.

```DAX
Qualification Level =
VAR VacancyName = LOWER('Vacancies'[name])
VAR ExperienceName = 'Vacancies'[experience.name]
RETURN
    SWITCH(
        TRUE(),
        ExperienceName = "Более 6 лет"
            || CONTAINSSTRING(VacancyName, "senior")
            || CONTAINSSTRING(VacancyName, "старший")
            || CONTAINSSTRING(VacancyName, "ведущий"), "Senior",

        ExperienceName = "От 3 до 6 лет"
            || ExperienceName = "От 1 года до 3 лет"
            || CONTAINSSTRING(VacancyName, "middle")
            || CONTAINSSTRING(VacancyName, "мидл")
            || CONTAINSSTRING(VacancyName, "миддл"), "Middle",

        ExperienceName = "Нет опыта"
            || CONTAINSSTRING(VacancyName, "junior")
            || CONTAINSSTRING(VacancyName, "стажер")
            || CONTAINSSTRING(VacancyName, "стажёр")
            || CONTAINSSTRING(VacancyName, "начинающий"), "Junior",

        "Other"
    )
```

## Calculated Column: Analyst Domain

This column classifies vacancies into analyst specializations based on the vacancy title.

```DAX
Analyst Domain =
VAR VacancyName = LOWER('Vacancies'[name])
RETURN
    SWITCH(
        TRUE(),
        CONTAINSSTRING(VacancyName, "data")
            || CONTAINSSTRING(VacancyName, "данных")
            || CONTAINSSTRING(VacancyName, "дата"), "Data Analyst",

        CONTAINSSTRING(VacancyName, "bi")
            || CONTAINSSTRING(VacancyName, "power bi"), "BI Analyst",

        CONTAINSSTRING(VacancyName, "систем"), "System Analyst",

        CONTAINSSTRING(VacancyName, "бизнес"), "Business Analyst",

        CONTAINSSTRING(VacancyName, "web")
            || CONTAINSSTRING(VacancyName, "веб"), "Web Analyst",

        CONTAINSSTRING(VacancyName, "финанс"), "Financial Analyst",

        "Other"
    )
```

## Calculated Column: Tools

This column detects analytical tools mentioned in the vacancy title, requirements, or responsibilities.

```DAX
Tools =
VAR TextValue =
    LOWER(
        COALESCE('Vacancies'[name], "") & " "
            & COALESCE('Vacancies'[snippet.requirement], "") & " "
            & COALESCE('Vacancies'[snippet.responsibility], "")
    )
RETURN
    SWITCH(
        TRUE(),
        CONTAINSSTRING(TextValue, "power bi"), "Power BI",
        CONTAINSSTRING(TextValue, "python"), "Python",
        CONTAINSSTRING(TextValue, "excel"), "Excel",
        CONTAINSSTRING(TextValue, "1c")
            || CONTAINSSTRING(TextValue, "1с"), "1C",
        CONTAINSSTRING(TextValue, "datalens"), "DataLens",
        CONTAINSSTRING(TextValue, "tableau"), "Tableau",
        CONTAINSSTRING(TextValue, "superset"), "Apache Superset",
        "Other"
    )
```

## Calculated Column: Skills

This column detects business analysis and modeling skills mentioned in the vacancy title, requirements, or responsibilities.

```DAX
Skills =
VAR TextValue =
    LOWER(
        COALESCE('Vacancies'[name], "") & " "
            & COALESCE('Vacancies'[snippet.requirement], "") & " "
            & COALESCE('Vacancies'[snippet.responsibility], "")
    )
RETURN
    SWITCH(
        TRUE(),
        CONTAINSSTRING(TextValue, "bpmn"), "BPMN",
        CONTAINSSTRING(TextValue, "uml"), "UML",
        CONTAINSSTRING(TextValue, "aris"), "ARIS",
        "Other"
    )
```

## Calculated Column: Salary Range

This column groups salary values into ranges for histogram and distribution analysis.

```DAX
Salary Range =
SWITCH(
    TRUE(),
    ISBLANK('Vacancies'[Salary]), "Unknown",
    'Vacancies'[Salary] < 20000, "< 20K",
    'Vacancies'[Salary] < 40000, "20K–40K",
    'Vacancies'[Salary] < 60000, "40K–60K",
    'Vacancies'[Salary] < 80000, "60K–80K",
    'Vacancies'[Salary] < 100000, "80K–100K",
    'Vacancies'[Salary] < 120000, "100K–120K",
    "120K+"
)
```

## Measure: Average Salary

This measure calculates the average adjusted salary.

```DAX
Average Salary =
AVERAGE('Vacancies'[Salary])
```

## Measure: Median Salary

This measure calculates the median adjusted salary.

```DAX
Median Salary =
MEDIAN('Vacancies'[Salary])
```

## Measure: Vacancy Count

This measure counts the total number of vacancies in the current filter context.

```DAX
Vacancy Count =
COUNTROWS('Vacancies')
```

## Measure: Unique Vacancy URLs

This measure counts unique vacancy URLs.

```DAX
Unique Vacancy URLs =
DISTINCTCOUNT('Vacancies'[alternate_url])
```

## Analytical Purpose

These calculated columns and measures support the main dashboard visuals:

```text
Salary distribution
Salary comparison by city
Vacancy count by work schedule
Analyst domain segmentation
Qualification-level analysis
Tools and skills analysis
Hierarchical vacancy table
KPI cards
Interactive filters
```
