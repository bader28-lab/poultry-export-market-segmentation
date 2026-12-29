# Poultry Export Market Segmentation: 164 Countries, 5 Candidates

**Where should a French organic chicken company export without losing money?** A market study in Python: 164 countries grouped with PCA, hierarchical clustering and k-means, then filtered down to five markets with business thresholds that are stress tested.

[![Presentation preview](images/01_title.png)](https://bader.page/poultry-export-market-segmentation/)

| You have | Start here | What you will find |
|---|---|---|
| **2 minutes** | [Key results](#key-results) | The answer, and how solid it is |
| **5 minutes** | [Interactive presentation](https://bader.page/poultry-export-market-segmentation/) | 23 slides for a non technical board (arrow keys to move) |
| **More, and you code** | [Notebook 1: data preparation](https://bader.page/poultry-export-market-segmentation/web/notebook-1.html) · [Notebook 2: clustering](https://bader.page/poultry-export-market-segmentation/web/notebook-2.html) | Full method, with interactive charts, a table of contents and a button to hide the code |

Project 11 of the OpenClassrooms Data Analyst program · Deliverables (notebooks, presentation) are in French.

## Business context

*La poule qui chante* (case study) sells organic chicken in France and wants to go international. The CEO has no target country in mind and asks for groups of countries to focus on. The brief requires:

1. FAO data, enriched with other sources chosen with a PESTEL framework.
2. At least 8 variables and 100 countries covering 60% of the world population.
3. A PCA, a hierarchical clustering and a k-means, compared with each other.
4. A recommendation that a non technical board can act on.

## Key results

- **The United Arab Emirates stand out.** Both clustering methods class them as importers, they pass all 15 threshold settings, and they are the richest (43,734 dollars per capita) and most stable of the Gulf countries selected.
- **From 164 countries to 5**: 38 with an importer profile, 29 that really are net importers, 11 with at least 50,000 tonnes, 5 with a GDP per capita of 10,000 dollars or more: the Emirates, Saudi Arabia, Hong Kong, Kuwait and Oman.
- **Four of the five never depend on my thresholds**: they pass all 15 combinations of volume and GDP. Oman passes 12.
- **The biggest market is not the first choice.** Saudi Arabia imports twice as much as the Emirates (712,000 against 339,000 tonnes) but supports its local producers.
- **Clustering alone would have misled the client.** 9 of the 38 countries with an importer profile are not net importers: Brazil and the United States are among the world's largest poultry exporters.

![From 164 countries to 5](images/05_selection_funnel.png)

## Data

| Source | Content | Year |
|---|---|---|
| FAOSTAT food balance sheets (provided) | Poultry production, trade and supply by country | 2017 |
| FAOSTAT population (provided) | Population by country | 2000 to 2018 |
| World Bank API | GDP per capita, political stability, Internet users | 2017 |
| CEPII GeoDist | Distance between countries | Fixed |

The final table has 164 countries, 96.4% of the world population, 8 variables and no missing value. Files, licences and column definitions are described in [`data/README.md`](data/README.md).

## Approach

| Decision | Why |
|---|---|
| Missing exports set to 0 only after a check | The FAO balance (production + imports - exports - stock change = supply) holds with exports at 0 for 35 of the 37 countries concerned. The two others have no volume at all and are removed |
| Net imports per person instead of the import dependency ratio | The usual ratio makes the Netherlands look like a customer, while they sell more than they buy |
| 8 variables kept out of 21 | One variable per highly correlated pair (Spearman of 0.8 or more). Internet use repeats GDP (0.92), so distance to France takes its place |
| Logarithm on population and GDP, then standardization | Without it, China and India form a group of their own |
| PCA to see, not to cluster | Three components keep 73% of the information. Clustering on them creates a catch-all group of 70 countries, so the groups use the 8 variables |
| 5 groups, although the elbow suggests 4 | With 4 groups, importers are merged with large self-sufficient countries. The silhouette does not settle it (0.249 against 0.253) |
| Two methods, one vote each | Hierarchical clustering and k-means agree on 77% of countries. One vote is enough to be a candidate, so borderline countries are not lost |
| Business thresholds after the clustering | A group describes a profile. A recommendation needs the country's own figures: volume, purchasing power, stability |

![Five groups of countries](images/02_country_groups.png)

![Countries and group centres for both methods](images/04_two_methods.png)

### Is the answer solid?

I chose the thresholds myself, so I tried to break the result:

- **15 threshold settings** (3 volumes × 5 GDP levels): four countries always pass.
- **164 runs, each without one country**: the same four are selected in every run where they are present.
- **16 runs, each without one variable**: here the groups move. The five countries stay with the importers in 9 to 13 runs, which is why each one is checked on its own figures.

![Selection frequency over 15 threshold settings](images/07_robustness.png)

## Skills

- Audit and clean a large file, and prove an assumption before filling missing values
- Join four sources on ISO3 codes, with controls at each join
- Select variables with a correlation matrix and a business reason for each
- Run and compare PCA, hierarchical clustering and k-means, and read their quality measures
- Turn clusters into a decision, then test how much it depends on my own choices
- Present a technical study to a non technical board

## Tech stack

| Tool | Use |
|---|---|
| Python, pandas, NumPy | Data preparation and analysis |
| scikit-learn | Scaling, PCA, k-means, silhouette, HDBSCAN |
| SciPy | Hierarchical clustering (Ward), dendrogram |
| Plotly, Matplotlib | Interactive charts and maps, dendrogram |
| World Bank API, requests | Economic and political indicators |
| Jupyter | Analysis notebooks |
| HTML, CSS, JavaScript | Presentation (GitHub Pages) |

## Repository structure

```
├── index.html                          Interactive presentation, served by GitHub Pages
├── notebooks/
│   ├── 1_data_preparation_2017.ipynb   Audit, cleaning, joins, choice of variables
│   └── 2_clustering_2017.ipynb         PCA, clustering, selection, robustness tests
├── data/
│   ├── raw/                            Source files
│   ├── processed/pays_2017.csv         164 countries × 8 variables
│   └── README.md                       Sources and column definitions
├── web/                                Web version of the notebooks
├── scripts/build_html.py               Builds the web version
├── images/                             Slides of the presentation
└── requirements.txt
```

GitHub does not display the interactive charts of the notebooks: read them in their [web version](https://bader.page/poultry-export-market-segmentation/web/notebook-2.html).

## How to reproduce

```bash
git clone https://github.com/bader28-lab/poultry-export-market-segmentation.git
cd poultry-export-market-segmentation
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Run notebook 1, then notebook 2. All the data is included, no account or API key is needed.

## Limitations

- **2017 data.** Markets have changed since. The study must be redone on recent data before investing.
- **Organic is not measured.** FAO counts all poultry, so the volumes describe the poultry market, not the demand for organic chicken.
- **No prices, customs duties or competitors.** They have to be studied country by country.
- **Halal and the EU organic logo can conflict.** The logo is not allowed on meat from animals slaughtered without stunning, which matters for the Gulf.
- **Group borders are blurred.** The silhouette is low (0.253) and the importer group is the least compact.
- **Missing markets.** Qatar and Bahrain have no balance sheet in the FAO file provided.

## Privacy

Country level public statistics only: no personal data at any step.

## Author

**Bader B.**, Data Analyst in training at OpenClassrooms · [bader.page](https://bader.page) · [LinkedIn](https://www.linkedin.com/in/bader-b-2340a13b6/)
