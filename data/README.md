# Data

Country level public statistics for 2017. No personal data.

## Raw files (`raw/`)

| File | Source | Content |
|---|---|---|
| `DisponibiliteAlimentaire_2017.csv.gz` | FAOSTAT, provided by OpenClassrooms | Food balance sheets: one row per country, product and element (production, imports, exports, supply per person) |
| `Population_2000_2018.csv` | FAOSTAT, provided by OpenClassrooms | Population by country and year, in thousands |
| `faostat_pays_regions.csv` | FAOSTAT, definitions and standards | FAO country codes to ISO3 codes |
| `bm_NY.GDP.PCAP.CD_2017.csv` | World Bank API | GDP per capita, current US dollars |
| `bm_GOV_WGI_PV.EST_2017.csv` | World Bank API (Worldwide Governance Indicators) | Political stability and absence of violence, about -2.5 to 2.5 |
| `bm_IT.NET.USER.ZS_2016.csv`, `_2017`, `_2018` | World Bank API | Share of the population using the Internet. 2016 fills three gaps in 2017 |
| `dist_cepii.xls` | [CEPII GeoDist](https://www.cepii.fr/CEPII/fr/bdd_modele/bdd_modele_item.asp?id=6), Etalab 2.0 licence | Distance in km between the main cities of each pair of countries |

The food balance file is only compressed (33 MB to 1.2 MB), its content is unchanged. pandas reads it directly.

The World Bank revises its series. The copies stored here freeze the values used in the study, so the notebooks always give the same results. Delete a `bm_` file to download the current version.

## Processed file (`processed/`)

`pays_2017.csv`, written by notebook 1 and read by notebook 2: 164 countries, one row each, no missing value.

| Column | Meaning | Unit |
|---|---|---|
| `iso3`, `Zone` | ISO3 code and French name of the country | |
| `pop_2017_k` | Population | thousands |
| `croissance_pop_pct` | Population growth, 2012 to 2017 (created) | % |
| `volaille_kg_hab` | Poultry supply per person | kg a year |
| `part_volaille_pct` | Share of poultry in the meat supply (created) | % |
| `imports_nets_kg_hab` | Net poultry imports per person: imports minus exports (created) | kg a year |
| `pib_hab_usd` | GDP per capita | current US dollars |
| `stabilite_politique` | Political stability | index |
| `distance_france_km` | Distance to France | km |

Source data remain under the terms of their publishers (FAO, World Bank, CEPII). The MIT licence of this repository covers the code only.
