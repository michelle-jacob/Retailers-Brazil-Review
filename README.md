# Retailers-Brazil-Review

Statistical analysis for the study **"Retailer Size and Characteristics of Meat Sold in a Developing Economy: Insights from the Brazilian Northeast"**.

Tests three hypotheses about the relationship between retailer size (`porte_loja`) and:

1. **Distance from origin** (`distancia_km`) — GLM (Gaussian, log-link after diagnostics).
2. **Processing level** (`processamento`) — Multinomial logistic regression.
3. **Sanitary performance** for beef (`est_desempenho_sanitario`) — Ordinal logistic regression.

In all three models, census-tract income (`renda_setor`) is included as a covariate.

## Structure

```
.
├── entrada/
│   └── 20240615_carnestotais_att_nonans.csv   # cleaned input data
├── notebooks/
│   └── 02-analise_estatistica.ipynb           # main analysis notebook
├── saida/                                     # generated figures, tables, model summaries
├── requirements.txt
└── README.md
```

## How to run

```bash
# 1. Create a virtual environment (optional but recommended)
python -m venv .venv
source .venv/bin/activate          # macOS / Linux
# .venv\Scripts\activate            # Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter
jupyter notebook notebooks/02-analise_estatistica.ipynb
```

Run the cells in order. Outputs (figures in 600 DPI PNG and SVG, HTML interactive charts, model-summary images) are written to `saida/`.

## Notes on the input data

`20240615_carnestotais_att_nonans.csv` contains 2 336 records collected via the *Do Pasto ao Prato* citizen-science platform between 15 March 2023 and 2 September 2023, for the state of Rio Grande do Norte. Numeric columns use a `.` decimal separator. Missing values are represented as empty cells (NaN on load).

## Optional: choropleth maps

The notebook includes choropleth maps of slaughterhouse origins (Figure 2 in the paper). These require a Brazil-states GeoJSON with a `sigla` (state abbreviation) property at `entrada/brazil-states.geojson`. If the file is missing those cells will fail; you can either provide the file or skip those cells.

## Hypothesis-by-hypothesis sample sizes

| Hypothesis | n | Notes |
|---|---|---|
| H1 (distance) | 2 194 | after dropping rows with missing `renda_setor` |
| H2 (processing) | 156 | requires non-null `porte_loja`, `renda_setor`, `processamento` |
| H3 (sanitary, beef only) | 949 | beef only, dropping missing critical vars |
