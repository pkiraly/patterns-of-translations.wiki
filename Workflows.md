## export TSV/CSV from OpenRefine

a. click on `id` column > Edit column > Split into several columns...

b. Add column based on column 

column name: `flagged`, expression: `row.flagged`

c. click on `flagged` column > Edit column > Move column left

d. Export > Tab separated values

e. click on `flagged` column > Edit column > Remove this column
 

## transform TSV/CSV to Rds (R data file)
```bash
scripts/csv-to-rds.R
```
– input: data_raw/merged-Demeter-and-IT-(books-only)-v4-2025-07-07.tsv
- output: data_raw/merged-Demeter-and-IT-(books-only)-v4-2025-07-07.rds

## Create postwar dataset (1947-1989)
```bash
Rscript scripts/create-postwar-dataset.R
```
- input: data_raw/merged-Demeter-and-IT-(books-only)-v4-2025-07-07.rds
- output: data_raw/postwar.rds