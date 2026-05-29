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
│   ├── 20240615_carnestotais_att_nonans.csv   # cleaned input data
│   └── brazil-states.geojson                  # Brazil states GeoJSON (Figure 2 maps)
├── notebooks/
│   └── Retailers.ipynb                        # main analysis notebook
├── saida/                                     # generated figures (matching manuscript Figure 2A-D, 3, 4, S1-S4)
├── docs/
│   └── Carta_Resposta_Revisor_Valores.docx    # reviewer response letter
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
jupyter notebook notebooks/Retailers.ipynb
```

Run the cells in order. Outputs (figures in 600 DPI PNG and SVG, HTML interactive charts, model-summary images) are written to `saida/`.

## Notes on the input data

`20240615_carnestotais_att_nonans.csv` contains 2 336 records collected via the *Do Pasto ao Prato* citizen-science platform between 15 March 2023 and 2 September 2023, for the state of Rio Grande do Norte. Numeric columns use a `.` decimal separator. Missing values are represented as empty cells (NaN on load).

## Choropleth maps (Figure 2)

The notebook produces the choropleth maps of slaughterhouse origin states (Figure 2 in the manuscript) using `entrada/brazil-states.geojson`, which is included in the repository. The notebook also includes a download fallback that fetches the file on first run if it is missing.

## Hypothesis-by-hypothesis sample sizes

| Hypothesis | n | Notes |
|---|---|---|
| H1 (distance) | 2,194 | after dropping rows with missing `renda_setor` |
| H2 (processing) | 156 / **155** | 156 records meet the filter (non-null `porte_loja`, `renda_setor`, `processamento`); the multinomial logit is fit on **n = 155** after excluding the Convenience store category (n = 1, perfect separation) |
| H3 (sanitary, beef only) | 949 | beef only, dropping missing critical vars |
