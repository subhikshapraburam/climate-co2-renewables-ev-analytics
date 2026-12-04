# 🌍 Climate Analytics: CO₂, Renewables & EV Adoption

> **Do countries that adopt electric vehicles and renewable energy faster see slower CO₂ growth?**
> A country-year panel analysis that combines Our World in Data and IEA data. It covers data harmonisation, exploratory analysis, country segmentation and fixed-effects-style panel regressions.

Group project · RWTH Aachen University

---

## Research question

EVs and renewables are central to climate policy, but **can their effect be seen in national emissions yet?** This project merges three public datasets into one panel and tests whether higher EV adoption and a higher renewables share are linked to slower CO₂ growth the following year.

## Data

| Dataset | Source | Coverage |
|---|---|---|
| Annual CO₂ emissions | Our World in Data | 215 countries, 1750–2024 |
| Renewable share of primary energy | Our World in Data | 79 countries, 1965–2024 |
| EV sales share & EV stock share (passenger cars) | IEA Global EV Data 2024 | 48 countries, 2010–2023 |

**Final merged panel:** **46 countries, 530 country-years (2010–2023)** with complete data for CO₂, EV sales share and renewables share.

See [`data/README.md`](data/README.md) for download links.

## What I did

### 1 · Data merging & harmonisation (`01_data_merge.ipynb`)
- Kept only real **ISO-3 countries** and removed regional totals (OWID codes, "World", "EU27", "Europe", "Rest of the world")
- **Matched country names** between IEA and OWID (e.g. *USA → United States*, *Korea → South Korea*, *Türkiye → Turkey*)
- Filtered the IEA data to **historical values for passenger-car EVs** only (no projections, no hybrids)
- Reshaped the EV indicators from long to wide format and attached ISO-3 codes; the end result has **0 unmatched countries**
- Added **ln(CO₂)** for growth-rate analysis and merged everything into one country-year panel

### 2 · Analysis (`02_climate_analytics.ipynb`)
1. **Data quality checks:** missing values, duplicates, summary statistics
2. **Global trends:** correlations, CO₂ over time, top emitters
3. **Country deep-dive: Germany:** CO₂ compared with renewables and EV metrics (normalised)
4. **Europe focus:** biggest European emitters and their trends
5. **Segmentation:** a CO₂ trend slope for each country, then four groups based on the renewables and EV medians
6. **Panel regressions:** year-on-year Δ ln(CO₂) regressed on **renewables and EVs lagged by 1–2 years**, with **country fixed effects** and **two-way (country + year) fixed effects** (via demeaning)

## Key findings

**Segmentation: countries that are high on EV adoption cut CO₂ fastest**

| Segment | Countries | Avg. CO₂ change (first → last year, 2011–2024) |
|---|---|---|
| Low renewables / **high EV** | 6 | **−17.4 %** |
| High renewables / **high EV** | 13 | **−16.4 %** |
| High renewables / low EV | 6 | ±0 % |
| Low renewables / low EV | 13 | **+7.7 %** |

Norway (≈ 47 % EV sales share) and Iceland (≈ 82 % renewables) are clear outliers at the top of both measures.

**Regressions: the effects are real but small**
- **EV adoption** shows a **small negative link** with next-year CO₂ growth, and this holds across all model versions.
- **Renewables share** shows **no consistent negative link** with CO₂ growth.
- Together they explain only **about 2–5 % of year-to-year CO₂ changes** (R²). **Wider economic and sector factors drive most of the change in national emissions.**

**Takeaway:** at country level, transport electrification goes with lower emissions. Still, EVs and renewables alone can't explain short-term emission changes, so a policy assessment has to look at the wider energy and economic system.

## Repository structure

```
climate-co2-renewables-ev-analytics/
├── data/
│   └── README.md                    # data sources & download links
├── notebooks/
│   ├── 01_data_merge.ipynb          # cleaning, harmonisation, panel construction
│   └── 02_climate_analytics.ipynb   # EDA, segmentation, panel regressions
├── requirements.txt
└── README.md
```

## Run it

```bash
git clone https://github.com/subhikshapraburam/climate-co2-renewables-ev-analytics.git
cd climate-co2-renewables-ev-analytics
pip install -r requirements.txt
# download the three datasets into data/ (see data/README.md)
jupyter notebook notebooks/
```

## Tech stack

`Python` · `pandas` · `NumPy` · `matplotlib` · `seaborn` · `scikit-learn` (linear regression, scaling)

## Team

- Subhiksha Arcot Praburam: *[your role, e.g. data merging & harmonisation, panel regressions]*
- Gurusaran Sivakumar
- Keerthana Karunanithi
- Priya Bhamidipati

## Data sources

- Our World in Data: *CO₂ emissions* and *Energy mix* (based on the Global Carbon Project and the Energy Institute Statistical Review of World Energy). CC BY 4.0
- International Energy Agency (2024): *Global EV Data Explorer / Global EV Outlook 2024*
