# Pinnacle Workforce Attrition Analytics

**Ifunanya Odogwu | Business Analyst | Power BI · HR Analytics**

An interactive workforce analytics case study examining patterns in employee attrition to help HR teams prioritize retention reviews.

[View interactive Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiOGIwNTI5NjgtNzdjNy00M2Q1LWI4MGUtNDJiN2E2ZjliNmJiIiwidCI6ImI3ZmE1MTQ0LTY0YzUtNDllZS1hMmU1LTBjYmYzNmQ2OTQ3OCIsImMiOjh9) · [Professional portfolio](https://ifunanyaodogwu.vercel.app/)

## Dashboard

![Pinnacle Workforce Power BI dashboard](assets/dashboard.webp)

## Business objective

- Monitor workforce headcount, active employees and recorded departures.
- Identify job roles and departments with higher attrition rates.
- Explore relationships with overtime, job satisfaction and other workforce characteristics.

## Key performance indicators

| Metric | Result |
| --- | ---: |
| Employee records | 1,470 |
| Employees marked active (Attrition = No) | 1,233 |
| Recorded departures (Attrition = Yes) | 237 |
| Attrition rate | 16.12% |

Attrition rate = departures / employee records × 100. This is the proportion in a supplied workforce snapshot, not an annualized turnover rate.

## Key findings

- Sales representatives had the highest role-level attrition rate: **39.76%** (33 of 83).
- Laboratory technicians recorded **23.94%** (62 of 259), and human resources specialists recorded **23.08%** (12 of 52).
- Sales had the highest department-level rate, **20.63%** (92 of 446), followed by HR at **19.05%** and R&D at **13.84%**.
- Additional validation of the supplied CSV finds **30.53%** attrition among people marked as working overtime versus **10.44%** among those not marked as working overtime. This is an association, not proof of causation.
- Job satisfaction score 1 had 22.84% attrition versus 11.33% at score 4.

## Methodology

1. Review workforce data and verify that employee identifiers are unique and attrition flags are valid.
2. Calculate headcount and attrition measures across the complete workforce CSV.
3. Compare department, job role, overtime and satisfaction groups using their respective employee counts as denominators.
4. Use the existing interactive Power BI report to explore job roles, age bands and organizational groups with education, department and hire-year filters.

The workbook's HR data sheet contains one extra row without an employee ID. Its Calc_Data tab shows a different headcount (999); the full CSV with 1,470 unique employees was used for the figures in this repository. The monthly dashboard is based on hire month if using the supplied hire dates; no departure dates are available to establish actual monthly exit timing. Department-level attrition rates should be compared directly, not interpreted as shares of all departures.

## Recommendations

- Review retention opportunities in sales representative and laboratory technician roles.
- Investigate workloads and overtime alongside compensation, satisfaction and exit feedback.
- Monitor cohort-level retention, and obtain departure dates before reporting period-specific turnover.

These are proposed actions, not measured business outcomes.

## Repository files

- [Dashboard screenshot](assets/dashboard.webp)
- [Department summary](data/attrition_by_department.csv)
- [Job role summary](data/attrition_by_job_role.csv)
- [Overtime summary](data/attrition_by_overtime.csv)
- [Job satisfaction summary](data/attrition_by_job_satisfaction.csv)
- [Example DAX measures](DAX_Measures.md)

The aggregate CSVs were calculated from the supplied workforce dataset. Individual-level employee records, original workbook, sales and R&D activity records, and employee identifiers are intentionally excluded from the public project. The PBIX source file was not supplied; the linked report and screenshot are the existing dashboard references. DAX examples are reconstructed for documentation and have not been verified in the original PBIX.

