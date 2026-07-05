# Data Source

## Overview

This project analyzes analyst job vacancies collected from the public hh.ru API and transformed into a Power BI dashboard.

The data collection workflow is documented in the notebook:

```text
notebooks/hh_job_market_powerbi_workflow.ipynb
```

The collected vacancy data was used as the source table for the Power BI report.

## Data Collection Scope

The analysis focuses on vacancies related to the search query:

```text
Аналитик
```

The job market was analyzed across four Russian cities:

```text
Moscow
Saint Petersburg
Yekaterinburg
Novosibirsk
```

## Source System

The original data source is the public hh.ru vacancy API.

The notebook documents the process used to request vacancy data, extract relevant fields, and prepare the dataset for analytical modeling in Power BI.

## Dataset Fields

The dashboard is based on vacancy-level information such as:

```text
Vacancy title
Company
City
Salary from
Salary to
Gross salary flag
Experience level
Requirements
Responsibilities
Work schedule
Vacancy URL
```

These fields were used to create calculated columns, analytical measures, and dashboard visuals.

## Data Preparation Logic

The Power BI model includes calculated fields for:

```text
Adjusted salary
Qualification level
Analyst domain
Tools
Skills
Salary range
```

These transformations make it possible to analyze the analyst job market by:

```text
Salary distribution
City
Qualification level
Analyst specialization
Required tools
Required modeling skills
Work schedule
Vacancy count
```

## Analytical Use

The prepared data is used to answer questions such as:

```text
Which cities have the highest analyst salaries?
Which analyst roles are most common?
How are vacancies distributed by qualification level?
Which tools and skills are most frequently mentioned?
How do salaries differ by city, schedule, and role type?
```

## Power BI Report

The final interactive dashboard is available in:

```text
reports/hh_analytics_job_market.pbix
```

The Power BI file contains the completed dashboard, data model, calculated columns, measures, and visualizations used in the analysis.

## Notes

This repository focuses on the Power BI dashboard, the documented data collection workflow, and the analytical logic used to transform raw vacancy data into business insights.