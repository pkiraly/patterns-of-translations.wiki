1. export TSV/CSV from OpenRefine

a. click on `id` column > Edit column > Split into several columns...

b. Add column based on column 

column name: `flagged`, expression: `row.flagged`

c. click on `flagged` column > Edit column > Move column left

d. Export > Tab separated values

e. click on `flagged` column > Edit column > Remove this column
 

2. transform TSV/CSV to Rds (R data file)
```
scripts/csv-to-rds.R
```
