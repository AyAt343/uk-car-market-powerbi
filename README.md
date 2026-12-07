# UK Car Market - Power BI project

A two-page Power BI report on new car registrations in Great Britain, built as a Power BI
Project (PBIP) so the semantic model, the DAX and the report definition are all readable as
text. Data covers 2001 Q1 to 2026 Q2.

## The business question

Which brands and models are winning the UK car market, and how fast is the market moving from
petrol and diesel to electrified cars? The report answers it at three levels: the whole market,
the fuel mix over time, and a single brand with its models.

## What is in the repo

```
UKCarMarket.pbip                     entry point - opens the project in Power BI Desktop
UKCarMarket.SemanticModel/           TMDL semantic model (tables, relationships, DAX, Power Query)
UKCarMarket.Report/                  PBIR report definition (pages, visuals, theme)
data/                                cleaned CSVs + data/README.md with source, licence, rules
docs/                                layout previews and a type specimen
```

## The data

Source: Department for Transport / DVLA, "Vehicles registered for the first time by body type,
make, generic model and model: Great Britain" (df_VEH0160_GB), published on GOV.UK under the
Open Government Licence v3.0.

- 102 quarters, 2001 Q1 to 2026 Q2
- 109,692 fact rows after cleaning, 56,651,699 first registrations
- 498 brands, 2,889 models, 11 fuel types grouped into 6
- Latest quarter (20260401) holds 526,047 registrations

Full source, licence and cleaning rules: [data/README.md](data/README.md).

## The model

A star schema. The fact table sits at one row per quarter, brand, model and fuel type.

```
                     Date                            Brand
              ------------------              ---------------------
              Date  (date table)             BrandKey
              Year                            Brand
              Quarter                         LogoUrl  (Image URL)
              YearQuarter
                    |                                 |
                    v                                 v
              +---------------------------------------------+
              |               Registrations                 |
              |  DateKey  BrandKey  ModelKey  FuelKey  Units|
              +---------------------------------------------+
                    ^                                 ^
                    |                                 |
                  Fuel                              Model
       ---------------------              ---------------------
       FuelKey              1..*          ModelKey
       Fuel                               Model
       FuelGroup                          BrandKey
```

Date is a daily calendar marked as the date table. Registration rows sit on the first day of
their quarter, which is what makes `SAMEPERIODLASTYEAR` work on quarterly data.

## DAX

| Measure | What it does |
| --- | --- |
| Registrations | Sum of units in the current filter context |
| Registrations LY | `SAMEPERIODLASTYEAR` on the date table |
| YoY Change / YoY % | Difference and percentage against the same period last year |
| Registrations 2024 / YoY 2025 vs 2024 % | Fixed 2025-against-2024 comparison, used in the brand table and the brand page |
| Average per Quarter | `AVERAGEX` over the quarters in view |
| Market Share % | Share of the total, ignoring the brand filter (`ALLSELECTED`) |
| Model Share % | Same idea at model level |
| Brand Rank | `RANKX` over brands by registrations |
| Battery Electric Registrations / Share % | BEV volume and its share |
| Electrified Registrations / Share % | BEV + plug-in hybrid + hybrid combined |
| Registrations 2025 | 2025 volume only, the last complete year in the data |
| Average per Year | `AVERAGEX` over the years in view |
| Top Brand Share % | `MAXX` of brand share, so a card can show the leader without a filter |
| Registrations (M) / 2025 (M) / Average per Year (M) | The same numbers scaled to millions with a custom format, so cards read 55.5M instead of 55,507,758 |

## The report

Page 1, **Market overview**: a hero band with the project title, four KPI cards (total
registrations, 2025 registrations, top brand share, average per year), registrations by year,
registrations by fuel type, and a brand table that carries brand logos through the Image URL
data category.
Page 2, **Brand focus**: the same layout for one brand, with its own hero strip, four KPI cards,
registrations by year, its fuel mix, and its models. It carries a drill-through binding, so a
brand is passed in from the brand table on page 1.

Design: dark automotive palette (background #0A0D11, panels #12171D), one accent pair - electric
blue #2F7BFF with amber #F5A524 for deltas - Segoe UI and Segoe UI Semibold only, a four-step
type scale (26 / 11 / 10 / 9 pt), uppercase micro-labels, numbers right aligned, and the same
26 px margins and 16 px gutters on both pages. Everything is a native visual: image, card, line
chart, bar chart, table. No custom visuals, so the project opens without installing anything.

## How to open it

1. Install Power BI Desktop (free, Windows 10 or later).
2. Open `UKCarMarket.pbip`.
3. Set the data folder: Transform data > Edit parameters > `DataFolder` and point it at the
   `data` folder in this repo (Windows path, ending in a backslash).
4. Refresh. The model has no cached data, so the first refresh loads the CSVs.

If you only want a single file to share, use File > Save as > `.pbix` in Desktop.

## What is not here

- No `.pbix` file. That format is written by Power BI Desktop only, and this project was
  produced on a machine without it, so the report has not been opened in Desktop yet.
- No screenshots of the report. `docs/` holds layout previews, which are drawings of the
  intended layout, not renders of the report.
- Brand logos are loaded by URL from this repository, so they appear only when the repo is
  public and the paths in `dim_brand.csv` resolve. Brands without a freely licensed logo show a
  blank cell.

## Attribution

Contains public sector information licensed under the Open Government Licence v3.0.
Source: Department for Transport and DVLA, vehicle licensing statistics data files.
