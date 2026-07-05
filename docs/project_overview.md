# Project Overview

## Project Name

HH Analytics Job Market Power BI Dashboard

## Overview

This project is a Power BI business intelligence dashboard designed to analyze the analyst job market using vacancy data from hh.ru.

The report focuses on analyst-related roles across major Russian cities and transforms raw vacancy information into an interactive dashboard for salary analysis, qualification segmentation, tool demand, skill requirements, and work schedule distribution.

The main goal is not only to visualize job market data, but to structure it into analytical dimensions that support comparison and decision-making.

## Business Objective

The project aims to answer practical questions about the analyst job market:

```text
Which analyst specializations are most represented?
Which cities show stronger salary levels?
How are vacancies distributed by qualification level?
Which tools are most frequently required by employers?
Which modeling and documentation skills appear most often?
How does work schedule type affect vacancy distribution?
```

## Analytical Focus

The dashboard is built around several analytical dimensions:

```text
City
Salary
Qualification level
Analyst domain
Tools
Skills
Work schedule
Vacancy count
```

These dimensions allow the user to compare vacancies not only by salary, but also by role type, required experience, technical tools, and professional skills.

## Dashboard Scope

The Power BI report includes:

```text
Salary distribution analysis
Salary comparison by city
Vacancy distribution by work schedule
Qualification-level segmentation
Analyst domain classification
Tools and skills analysis
Hierarchical table with salary measures
Interactive filters
```

## Data Modeling Approach

The raw vacancy data was enriched inside Power BI using calculated columns and measures.

Calculated columns were used to classify vacancies into business-friendly categories such as:

```text
Qualification level
Analyst domain
Tools
Skills
Salary range
Adjusted salary
```

Measures were used to calculate aggregated indicators such as:

```text
Average salary
Median salary
Vacancy count
```

This approach makes the dashboard easier to interpret and allows the user to analyze the job market at different levels of detail.

## Power BI Report

The final Power BI report is stored in:

```text
reports/hh_analytics_job_market.pbix
```

The report contains the completed dashboard, data model, calculated columns, measures, and visuals.

## Skills Demonstrated

This project demonstrates practical experience with:

```text
Power BI dashboard development
DAX calculated columns
DAX measures
Data modeling
Salary analytics
Job market analysis
Business intelligence reporting
Interactive filtering
Analytical storytelling
```

## Repository Purpose

This repository presents the project as a complete business intelligence case study.

It includes the Power BI report, the data collection workflow notebook, DAX documentation, and supporting project documentation. The goal is to make the analysis understandable, reproducible, and portfolio-ready.