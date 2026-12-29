# Egypt's Health Dashboard — Power BI

An interactive Power BI report on Egypt's health between 1990 and 2024, built from World Bank data.


![Page 1](page1.png)

## What it answers

Egyptians live about nine years longer than they did in 1990. Did the health system keep up?

The report is built around that question: outcomes first, then who pays for them.

## Key findings

| Finding | 1990 | 2024 |
|---|---|---|
| Life expectancy at birth | 62.5 years | 71.8 years |
| Under-5 mortality (per 1,000 live births) | 86.0 | 22.4 |
| Population | 58.4 M | 116.5 M |

- **Life expectancy gained 9.3 years**, with a clear dip in 2020–2021 that lines up with COVID-19.
- **Under-5 mortality fell by about three quarters**, from 86 to 22.4 per 1,000 live births.
- **Health spending stayed flat at roughly 4–5% of GDP** across the whole period. The outcomes improved much faster than the spending did.
- **Households carry most of the bill.** In 2023, out-of-pocket spending was 57.2% of total health expenditure and government accounted for 32.4%, leaving about 10% from insurance and other sources.

## Pages

| Page | What it shows |
|---|---|
| Egypt's health, 1990–2024 | Four headline indicators for a selected year, driven by a year slicer |
| Who pays? | The split between government, households and other payers for a selected year |
| Trends | Life expectancy, under-5 mortality, population and the out-of-pocket share over time |

![Page 2](page2.png)

![Page 3](page3.png)

## Data

Source: [World Bank Open Data](https://data.worldbank.org/country/egypt-arab-republic), Egypt, 1990–2024.

| Indicator | World Bank code |
|---|---|
| Life expectancy at birth | `SP.DYN.LE00.IN` |
| Mortality rate, under-5 | `SH.DYN.MORT` |
| Neonatal mortality rate | `SH.DYN.NMRT` |
| Current health expenditure (% of GDP) | `SH.XPD.CHEX.GD.ZS` |
| Current health expenditure per capita (US$) | `SH.XPD.CHEX.PC.CD` |
| Out-of-pocket expenditure (% of health expenditure) | `SH.XPD.OOPC.CH.ZS` |
| Domestic general government health expenditure (% of GDP) | `SH.XPD.GHED.GD.ZS` |
| Physicians per 1,000 people | `SH.MED.PHYS.ZS` |
| Population, total | `SP.POP.TOTL` |
| Fertility rate, total | `SP.DYN.TFRT.IN` |

The cleaned extract is in `egypt_health_1990_2024.csv`.

## Notes on the measures

Two DAX measures drive the "Who pays?" page:

```dax
Government share of health spending =
DIVIDE (
    SUM ( Health[govt_health_exp_pct_gdp] ),
    SUM ( Health[health_exp_pct_gdp] )
)

Household share =
AVERAGE ( Health[out_of_pocket_pct_of_health_exp] ) / 100

Other payers share = 1 - [Government share of health spending] - [Household share]
```

Government spending is published as a share of GDP while out-of-pocket spending is published as a share of health expenditure, so the two are not directly comparable. Dividing government spending by total health spending puts both on the same basis.

The shares do not add to 100% from government and households alone: a third payer (insurance, aid and other sources) accounts for the remainder.

## Caveats

- Spending indicators end in 2023; outcome indicators run to 2024.
- `physicians_per_1000` has only eight published points (2003–2020), so it is not used in the report.
- Population and fertility are included in the extract but not charted.
- The year slicer on the first two pages filters the cards, not the trend charts.

## Files

| File | Description |
|---|---|
| `egypt-health-dashboard.pbix` | The Power BI report |
| `egypt_health_1990_2024.csv` | Cleaned data extract |
| `page1.png`, `page2.png`, `page3.png` | Screenshots of the three pages |
