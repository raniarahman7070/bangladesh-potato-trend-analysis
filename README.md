# Trends in Potato Harvested Area, Yield, and Production in Bangladesh (1971–2024)

Bangladesh produced **10.60 million tonnes of potatoes in 2024**, up from **862,600 tonnes in 1971**. Over these 54 annual observations, production grew to 12.29 times its initial level. Harvested area expanded more than fivefold, while yield more than doubled.

[Download the Excel workbook](./bangladesh-potato-trends-1971-2024.xlsx) · [View all four figures](./figures/) · [Explore FAOSTAT](https://www.fao.org/faostat/en/#data/QCL)

## Research question

How did harvested area and yield change alongside potato production in Bangladesh, and how did the pattern differ between earlier and later periods?

## National trends

| Indicator | 1971 | 2024 | Total change | Compound annual growth |
|:--|--:|--:|--:|--:|
| Harvested area (ha) | 86,600 | 456,979 | +427.69% | 3.19% |
| Yield (kg/ha) | 9,960.7 | 23,198.4 | +132.90% | 1.61% |
| Production (tonnes) | 862,600 | 10,601,182 | +1,128.98% | 4.85% |

The relationship between area and output changed over time. In the 1970s and 1980s, area expanded while yield declined between the endpoints of each period. From 2011 to 2020, area changed by just 0.25%, while yield and production both increased by about 15%.

The years after the area peak illustrate this shift. **In 2024, Bangladesh harvested potatoes on 42,746 fewer hectares than in 2017 and produced 385,225 more tonnes.** Yield rose 13.48% over those seven years, more than offsetting the 8.55% decline in area.

## Figures and interpretation

### Figure 1. Harvested area

![Annual potato harvested area in Bangladesh, rising to a peak of 499,725 hectares in 2017](./figures/01-area.png)

Harvested area increased sharply from 136,277 ha in 1998 to 244,837 ha in 1999. It reached its highest recorded level in 2017 and ended the series at 456,979 ha.

### Figure 2. Yield

![Annual potato yield in Bangladesh, showing a dip in 2009 and a peak of 23,198.4 kg per hectare in 2024](./figures/02-yield.png)

Yield fell from 16,537.3 kg/ha in 2008 to 13,336.7 kg/ha in 2009, then rebounded to 18,229.9 kg/ha in 2010. The highest yield in the series occurred in 2024, equivalent to 23.20 tonnes/ha.

### Figure 3. Production

![Annual potato production in Bangladesh, first exceeding 10 million tonnes in 2017 and reaching 10.60 million in 2024](./figures/03-production.png)

Production first exceeded 10 million tonnes in 2017. It fell to 9.61 million tonnes in 2020, then increased in each of the next four years. The 2024 harvest was the largest in the series.

### Figure 4. Percentage change within each period

![Grouped bars comparing area, yield and production changes across six periods, with the largest production increase in 2001–2010](./figures/04-period-change.png)

| Period | Harvested area | Yield | Production |
|:--|--:|--:|--:|
| 1971–1980 | +11.41% | −4.57% | +6.32% |
| 1981–1990 | +14.15% | −6.54% | +6.68% |
| 1991–2000 | +96.39% | +20.75% | +137.14% |
| 2001–2010 | +74.71% | +41.14% | +146.58% |
| 2011–2020 | +0.25% | +15.08% | +15.37% |
| 2021–2024 | −2.50% | +9.97% | +7.22% |

Harvested area grew fastest in 1991–2000. The largest percentage gains in yield and production followed in 2001–2010. In 2021–2024, production rose despite a decrease in harvested area.

Each bar compares the first and last years of its own period. The final group covers four observations and three annual intervals. The preceding groups each cover ten observations and nine intervals. The percentages are cumulative and should be compared with the different durations in mind.

## Dataset metadata

| Field | Description |
|:--|:--|
| Project author | Rania Rahman Supti |
| Original data provider | Food and Agriculture Organization of the United Nations (FAO) |
| Database and domain | [FAOSTAT, Crops and livestock products (QCL)](https://www.fao.org/faostat/en/#data/QCL) |
| Geography | Bangladesh, national level |
| Item | Potatoes |
| Coverage | 1971–2024 inclusive, annual |
| Unit of observation | One country-year for a single crop |
| Records | 54 unique consecutive years, 162 populated indicator values |
| Formats | Excel workbook (.xlsx) and four PNG figures |
| Language | English |

### Workbook structure and variables

The original worksheet names are preserved. Open **Potato Anlysis Sheet** for the data and calculations, and **Graphs & Charts** for the four embedded charts.

| Range on the first worksheet | Contents | Unit |
|:--|:--|:--|
| A2:A55 | Observation year | Year |
| B2:B55 | Potato area harvested | Hectares (ha) |
| C2:C55 | Potato yield per hectare harvested | Kilograms per hectare (kg/ha) |
| D2:D55 | Total potato production | Metric tonnes |
| H2:H7 | Comparison period | Start and end years |
| I2:K7 | Changes in area, yield and production, respectively | Percent |

## Methods and reproducibility

1. In FAOSTAT, select **Crops and livestock products**, **Bangladesh**, **Potatoes**, and the elements **Area harvested**, **Yield**, and **Production**. Select 1971 through 2024 and check the units against the table above.
2. Sort the annual observations by year. Calculate yield in kg/ha as production in tonnes multiplied by 1,000 and divided by harvested area in hectares.
3. Calculate each period's percentage change as `100 × (end value / start value − 1)`. For example, `=(B11-B2)/B2*100` gives the change in area from 1971 to 1980. The workbook stores results in percentage units, so 11.41 means 11.41%.
4. For the full series, use rows 2 and 55. Calculate compound annual growth as `100 × ((2024 value / 1971 value)^(1/53) − 1)`. The 54 observations span 53 annual intervals. The full-series growth calculations are reported in this README.
5. To recreate Figures 1–3, plot column A against B, C and D separately. For Figure 4, create a grouped column chart from H1:K7.

**Data checks.** All 54 years are present once. Every recorded yield agrees with the value calculated from area and production to one decimal place. All 18 period changes agree with the corresponding annual endpoints.

**Limitations.** National totals conceal regional variation. The analysis describes observed changes and cannot establish their causes. The workbook does not record a FAOSTAT extraction date or observation flags. Later database revisions may differ from this snapshot.

## Source and citation

**Primary data** — Food and Agriculture Organization of the United Nations. [FAOSTAT. Crops and livestock products](https://www.fao.org/faostat/en/#data/QCL). Bangladesh, potatoes, 1971–2024. See the [FAO methodology](https://files-faostat.fao.org/production/QCL/QCL_methodology_e.pdf) for crop statistics.

**Suggested project citation** — Supti, R. R. *Trends in Potato Harvested Area, Yield, and Production in Bangladesh (1971–2024)* [Dataset and analysis]. GitHub. When citing this project, include the repository URL or the DOI of the release used and credit FAOSTAT for the underlying data.

## License

Copyright © 2026 Rania Rahman Supti. Original project materials are licensed under [CC BY 4.0](./LICENSE.txt). FAOSTAT data remain subject to [FAO’s database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/en/).
