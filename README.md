## London Knife Crime and Deprivation – Data

This pack contains cleaned, borough-level datasets used in my data visualisation project
*Knife Crime in London Investigation*. All data are aggregated to London borough
level and contain no personal information.

## Files

| File | Rows | Description |
|---|---|---|
| `knifeCrimeBorough.csv` | 1,536 | Monthly knife or sharp instrument offences for each of the 32 London boroughs policed by the Metropolitan Police Service, November 2022 – October 2026 |
| `population.csv` | 32 | ONS mid-year population estimates for each borough, mid-2021 to mid-2025, used to calculate rates per 100,000 residents |
| `deprivation.csv` | 32 | English Indices of Deprivation 2025 borough summaries: average score, rank of average score and proportion of neighbourhoods (LSOAs) in England's most deprived 10%, for each domain and the overall IMD |

All files can be joined using the borough GSS code (`code`, e.g. `E09000033` = Westminster).

## Columns for Each file

**knifeCrimeBorough.csv**
- `month_year` : first day of the month (`yyyy-mm-dd`)
- `borough` : borough name
- `code` : borough GSS code
- `count` : number of knife crime offences recorded that month
- `young_victims` : Met "Knife Injury Victims (1-24)", monthly per borough, with 0 where none were recorded


**population.csv**
- `code`, `name` : borough GSS code and name
- `mid2021` … `mid2025` : estimated resident population on 30 June of that year
- `age1to24_2025` : residents aged 1–24, mid-2025 (ONS), summed from single-year ages

**deprivation.csv**
- `code`, `borough` : borough GSS code and name
- For each domain (`income`, `employment`, `education`, `health`, `crime`, `barriers`, `living`) and the overall `imd`:
  - `_score` : average score (higher = more deprived)
  - `_rank` : rank of average score among England's 296 districts (1 = most deprived)
  - `_prop` : proportion of the borough's LSOAs in England's most deprived 10%
- The Crime domain is included for reference only and is not used in the analysis, as it overlaps with the knife crime measure.
- Values are rounded to 3 decimal places.

## How the data is prepared

- **Knife crime:** from the MPS Monthly Crime Dashboard Data (Knife Crime file). Rows and columns were cleaned up, but only rows where Area Type = Borough, Measure = Offences and Crime Subtype = Knife Crime. Aviation Security (SO18) was removed, only month, borough name, code and count were kept.
- **Population:** from ONS *Estimates of the population for England and Wales*, mid-2025 edition, sheet MYE4. Kept London boroughs (codes beginning `E09`).
- **Deprivation:** from English Indices of Deprivation 2025, File 10 (Local Authority District summaries, lower tier). Kept average score, rank of average score and proportion of LSOAs in the most deprived 10% for each domain.
- **City of London** is excluded from all files because it is policed by the City of London Police and does not appear in the MPS data.

## Sources

- Metropolitan Police Service (2026) *MPS monthly crime dashboard data*. London Datastore. https://data.london.gov.uk/dataset/mps-monthly-crime-dashboard-data-e5n6w
- Office for National Statistics (2026) *Estimates of the population for England and Wales*. https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/datasets/estimatesofthepopulationforenglandandwales
- Ministry of Housing, Communities and Local Government (2025) *English indices of deprivation 2025*. https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025

Source data are published under the Open Government Licence.
