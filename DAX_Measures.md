# Example Power BI DAX measures

These are reproducible example measures based on the provided workforce CSV, not an extraction of the original report's DAX. Rename the table reference to match your imported workforce table. Import only authorized data in a private environment.

```dax
Total Employees = DISTINCTCOUNT('Workforce'[Employee ID])

Total Attrition =
CALCULATE([Total Employees], 'Workforce'[Attrition] = "Yes")

Active Employees =
CALCULATE([Total Employees], 'Workforce'[Attrition] = "No")

Attrition Rate =
DIVIDE([Total Attrition], [Total Employees], 0)
```

Format Attrition Rate as a percentage with two decimal places. Apply department or job role as chart axes; filter context supplies the group-level denominator when attrition itself is not filtered. Blank employee IDs should be excluded before loading.

Expected full CSV totals: 1,470 employees, 237 departures, 1,233 active and 16.12% attrition. These measures are documentation examples; the source PBIX is not available for testing.
