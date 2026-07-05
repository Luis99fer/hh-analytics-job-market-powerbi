# HH Analytics Job Market Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-1F77B4?style=flat)
![Python](https://img.shields.io/badge/Python-Data%20Workflow-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)
![API](https://img.shields.io/badge/API-hh.ru-003366?style=flat)
![Platform](https://img.shields.io/badge/Platform-Power%20BI%20Desktop-yellow?style=flat)

![Project Banner](./assets/project_banner.png)

## Overview

This project is a Power BI business intelligence dashboard for analyzing analyst job market data from hh.ru.

The dashboard focuses on analyst-related vacancies across major Russian cities and provides insights into salary distribution, vacancy volume, qualification levels, analyst domains, required tools, professional skills, and work schedule types.

The project demonstrates an end-to-end analytical workflow: data collection documentation, data modeling, DAX transformations, dashboard design, and business intelligence reporting.

## Dashboard Preview

![Dashboard Preview](./assets/dashboard_preview.png)

The Power BI report is available in:

```text
reports/hh_analytics_job_market.pbix
```

## Project Objective

The main objective of this project is to analyze the structure of the analyst job market and answer practical business questions such as:

```text
Which cities have the highest analyst salary levels?
Which analyst specializations are most represented?
How are vacancies distributed by qualification level?
Which tools are most frequently required by employers?
Which business analysis skills are commonly mentioned?
How are vacancies distributed by work schedule type?
```

## Data Source

The data collection workflow is documented in the notebook:

```text
notebooks/hh_job_market_powerbi_workflow.ipynb
```

The original data source is the public hh.ru vacancy API.

The analysis focuses on the search query:

```text
Аналитик
```

The selected cities are:

```text
Moscow
Saint Petersburg
Yekaterinburg
Novosibirsk
```

The collected vacancy information was used to build the Power BI data model, calculated columns, measures, and dashboard visuals.

## Main Features

The dashboard includes:

```text
Salary distribution analysis
Salary comparison by city
Vacancy count by salary range
Vacancy count by work schedule
Analyst domain segmentation
Qualification-level classification
Tools and skills analysis
Interactive filters
Hierarchy-based vacancy table
KPI cards for salary and vacancy metrics
Geographic vacancy overview
```

## Analytical Dimensions

The report analyzes vacancies using the following dimensions:

```text
City
Salary
Salary range
Qualification level
Analyst domain
Required tools
Required skills
Work schedule
Vacancy title
```

## DAX Transformations

The Power BI model includes calculated columns and measures for:

```text
Adjusted salary
Qualification level
Analyst domain
Tools
Skills
Salary range
Average salary
Median salary
Vacancy count
```

The DAX logic is documented in:

```text
dax/calculated_columns_and_measures.md
```


## Documentation

Additional project documentation is available in the `docs/` directory:

```text
docs/project_overview.md
docs/data_source.md
docs/dashboard_walkthrough.md
```

DAX logic is documented separately in:

```text
dax/calculated_columns_and_measures.md
```

## Tools and Technologies

```text
Power BI
DAX
Python
Jupyter Notebook
pandas
requests
hh.ru API
Git
GitHub
```

## Project Value

This dashboard transforms vacancy-level job market data into a structured business intelligence report.

It allows users to explore salary patterns, compare cities, identify common analyst specializations, understand qualification requirements, and evaluate the demand for specific tools and professional skills.

The project is suitable as a portfolio case study for business intelligence, data analytics, Power BI reporting, and job market analysis.

## Author

Luis Fernando Avalos Guzman

GitHub: [Luis99fer](https://github.com/Luis99fer)

## License

This project is licensed under the MIT License.