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

## create postwar dataset (1947-1989)
```bash
Rscript scripts/create-postwar-dataset.R
```
- input: data_raw/merged-Demeter-and-IT-(books-only)-v4-2025-07-07.rds
- output: data_raw/postwar.rds

## create regional statistics
```bash
Rscript scripts/region.R
```
- input: data_raw/postwar.rds
- outputs: 
  - data_raw/postwar-with-regions.rds
  - data/authors-by-regions.csv
  - data/nr-of-regions-by-authors.csv
  - data/ratios-by-regions-`<suffix>`.csv
  - data/ratios-of-soviet-block-by-regions.csv
  - images/nr-of-authors-by-regions-in-soviet-block.png
  - images/intersections-of-authors-in-soviet-block-regions.png

## create ratios and authors by region
```bash
scripts/2024-06-conference/region-extended-v2.R
```
- input: data_raw/postwar-with-regions.rds
- output:
  - data/ratios-by-regions-`<suffix>`.csv'
  - data/author-region-pairs-`<suffix>`.csv'

## shiny
input files:
- data/regions.csv
- data/ratios-by-regions-`<world>`.csv
- data/author-region-pairs-`<world>`.csv
