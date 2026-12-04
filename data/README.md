# Data

The raw data isn't stored in this repository. Download it from the original sources and save it in this folder under these file names:

| File name | Source |
|---|---|
| `annual-co2-emissions-per-country.csv` | Our World in Data: [Annual CO₂ emissions](https://ourworldindata.org/grapher/annual-co2-emissions-per-country) (Download → full data CSV) |
| `renewable-share-energy_till_2024.csv` | Our World in Data: [Share of primary energy from renewable sources](https://ourworldindata.org/grapher/renewable-share-energy) |
| `IEA Global EV Data 2024.csv` | IEA: [Global EV Data Explorer](https://www.iea.org/data-and-statistics/data-tools/global-ev-data-explorer) (Global EV Outlook 2024 data) |

Running `notebooks/01_data_merge.ipynb` creates the merged panel `panel_ev_co2_renewables_2010_2024.csv` in this folder.

`notebooks/02_climate_analytics.ipynb` reads a tidy EV table (`ev_standardized_tidy.csv`) and the merged panel (`Merged_data.xls`), exported from the merge step during the project.
