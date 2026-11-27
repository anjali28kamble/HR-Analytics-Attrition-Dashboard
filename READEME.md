# HR Analytics: Employee Attrition Analysis

## Project Overview

This project analyzes employee attrition using Python and Power BI. It focuses on identifying workforce patterns, examining factors associated with attrition, checking data quality, and presenting business recommendations through an interactive dashboard.

The project follows a data analytics workflow, from data inspection and cleaning to exploratory data analysis and dashboard development.

## Business Objectives

- Measure overall employee attrition and attrition rate.
- Compare attrition across departments, job roles, age groups, and tenure groups.
- Explore the relationship between overtime and employee attrition.
- Examine job satisfaction and monthly income patterns.
- Identify data-quality issues and document appropriate handling.
- Communicate findings through actionable HR recommendations.

## Tools and Technologies

- **Python:** Data inspection, cleaning, and exploratory data analysis.
- **Pandas and NumPy:** Data manipulation and quality checks.
- **Matplotlib and Seaborn:** Data visualization.
- **Power BI:** Interactive dashboards, KPI cards, charts, and DAX measures.
- **Power Query:** Data transformation and cleaning.
- **GitHub:** Project documentation and version control.

## Project Structure

```text
HR-Analytics-Attrition-Dashboard/
├── data/
│   └── IBM_HR_Cleaned.csv
├── notebooks/
│   └── HR_Attrition_EDA.ipynb
├── powerbi/
│   └── HR_Analytics_Dashboard.pbix
├── screenshots/
│   ├── overview.png
│   ├── attrition_drivers.png
│   └── executive_insights.png
└── README.md
```

## Dashboard Pages

### 1. HR Attrition Overview
- Total records, attrition cases, and attrition rate.
- Department-wise attrition comparison.
- Attrition comparison by overtime status.
- Job satisfaction analysis.

### 2. Attrition Drivers
- Attrition rate by job role.
- Attrition patterns across age groups.
- Attrition patterns across tenure groups.
- Interactive department and overtime filters.

### 3. Executive Insights and Recommendations
- Executive KPI summary.
- Attrition status distribution.
- Comparison of attrition by overtime status.
- Average monthly income comparison by attrition status.
- Department-level summary and business recommendations.

## Key Findings

The analysis of 100,000 records produced the following observations:

- **Overall attrition rate:** Approximately 9.01%.
- **Overtime association:** Attrition was approximately 13.46% among records marked as overtime and 7.27% among records marked as non-overtime.
- **Department comparison:** HR and Research & Development each showed approximately 9.16% attrition, compared with 8.69% in Sales.
- **Job satisfaction:** Attrition rates were relatively similar across the four valid job satisfaction levels.
- **Monthly income:** Average monthly income was nearly identical between the attrition categories in this dataset.

These results describe observed patterns and associations. They do not establish that overtime or any other factor causes employee attrition.

## Data Quality and Preparation

The data-quality workflow included checks for:

- Missing values and blank text fields.
- Duplicate records and repeated employee identifiers.
- Negative income and tenure values.
- Invalid job satisfaction values.
- Appropriate data types and consistency of categorical fields.

Invalid values were reviewed and handled during cleaning. Missing values were assessed rather than automatically treated as zero.

The dataset contains repeated employee identifiers. Therefore, record-level results should not automatically be interpreted as unique-employee statistics without further validation.

## Business Recommendations

1. **Review overtime practices:** Investigate workload distribution, overtime frequency, and employee feedback to understand the higher attrition rate associated with overtime.
2. **Investigate job-role patterns:** Review role-specific working conditions, career development, and retention challenges before deciding on targeted actions.
3. **Monitor workforce trends:** Track attrition by department, age group, tenure, and job satisfaction over time.
4. **Improve data quality:** Validate employee identifiers, investigate missing values, and establish consistent data-entry rules.
5. **Evaluate actions using data:** Monitor future attrition rates to assess whether HR interventions are associated with improvements.

## Limitations

- Findings depend on the quality and representativeness of the available dataset.
- Repeated employee identifiers may affect interpretations of record-level metrics.
- Observed associations do not prove causation.
- The dataset's provenance and whether it represents real or synthetic employee records should be verified before making claims about real-world employees.

## How to Explore the Project

1. Review the Python notebook in `notebooks/`.
2. Inspect the cleaned CSV in `data/`, subject to dataset sharing permissions.
3. Open the Power BI file in `powerbi/` using Power BI Desktop.
4. Review the dashboard screenshots in `screenshots/`.

## Author

Data Analyst Portfolio Project
