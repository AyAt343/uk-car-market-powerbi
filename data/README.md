# Data

## Source

**Vehicles registered for the first time by body type, make, generic model and model: Great
Britain** (`df_VEH0160_GB`), Department for Transport and Driver and Vehicle Licensing Agency.

- Page: https://www.gov.uk/government/statistical-data-sets/vehicle-licensing-statistics-data-files
- File: https://assets.publishing.service.gov.uk/media/6aad4b1d086ce7c57b8186f4/df_VEH0160_GB.csv
- Downloaded: 7 December 2026
- Licence: Open Government Licence v3.0 - https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

The licence allows copying, publishing, distributing and adapting the data, including
commercially, provided the source is acknowledged and the licence is linked. Attribution used
here: "Contains public sector information licensed under the Open Government Licence v3.0.
Source: Department for Transport and DVLA, vehicle licensing statistics."

## What the source contains

One row per body type, make, generic model, model and fuel type, with one column per quarter
from 2001 Q1 to 2026 Q2. Values are counts of vehicles registered for the first time in that
quarter. Scope is Great Britain: England, Scotland and Wales, not Northern Ireland.

106,802 rows in the published file, of which 60,662 are body type "Cars".

## Cleaning and shaping rules

Applied in this order, from the published file to `fact_registrations.csv`:

1. Keep only `BodyType = "Cars"`. Vans, motorcycles, HGVs and buses are out of scope.
2. Drop every quarter cell that is zero or empty. The published file is wide and sparse; a model
   or fuel combination with no registrations in a quarter carries a 0.
3. Reshape the remaining cells to long form: one row per quarter, make, generic model and fuel.
4. Aggregate to that grain (trim-level model names are kept out of the fact table; the generic
   model is the unit of analysis).
5. Add surrogate keys for brand, model and fuel, and a `DateKey` equal to the first day of the
   quarter, which is how the fact joins the daily date table.

Result: 109,692 rows, 56,651,699 registrations, 2001 Q1 to 2026 Q2.

## Derived columns

- `FuelGroup` (in `dim_fuel.csv`) groups the published fuel types into Petrol, Diesel, Hybrid,
  Plug-in hybrid, Battery electric and Other. Mapping:
  - Battery electric <- "Battery electric"
  - Plug-in hybrid <- "Plug-in hybrid electric (petrol)", "Plug-in hybrid electric (diesel)"
  - Hybrid <- "Hybrid electric (petrol)", "Hybrid electric (diesel)"
  - Petrol <- "Petrol"
  - Diesel <- "Diesel"
  - Other <- "Gas", "Other fuel types", "Fuel cell electric", "Range extended electric"
- `dim_model.csv` carries the brand for each generic model so the model table can be filtered
  and displayed without a second join.

Nothing else is derived or imputed. No values were invented, estimated or adjusted.

## Files

| File | Grain | Rows |
| --- | --- | --- |
| fact_registrations.csv | quarter x brand x model x fuel | 109,692 |
| dim_date.csv | one row per day, 2001-01-01 to 2026-06-30 | 9,312 |
| dim_brand.csv | one row per make | 498 |
| dim_model.csv | one row per generic model | 2,889 |
| dim_fuel.csv | one row per published fuel type | 11 |

## Limitations

- Great Britain only; Northern Ireland is not in this file.
- Quarterly, not monthly or daily. The date table is daily so time intelligence works, but only
  quarter-start dates carry data.
- The source has no price, CO2 or geography below country level, so the report shows volume
  only and has no map.
- Brand and model names are DVLA's own strings. They are not normalised beyond trimming spaces,
  so a rebadged model can appear under two makes.
