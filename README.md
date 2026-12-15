# TP 1 — Croissance bactérienne et température

**Auteure :** BOUTIBA ALIA IMÈNE — Master, USTO-MB

## Objectif
Étudier l'effet de la température (30 °C / 37 °C) sur la croissance
de E. coli, S. aureus et P. aeruginosa.

## Données
`data/raw/croissance.csv` : souche, temperature (°C), replicat,
temps_h (h), DO600 (densité optique à 600 nm).

## Reproduire l'analyse
conda env create -f environment.yml
conda activate tp1
jupyter lab   (ouvrir notebooks/analyse_croissance.ipynb)

## Licence
Code : MIT — Données : CC-BY 4.0
## Statistical Analysis Summary (Part D)

Growth rate parameters ($r$) estimated from logistic curve fitting were compared between **37°C** and **30°C** across bacterial strains using independent two-sample $t$-tests.

### Key Results
- **Strain 1:** mean $r$ at 37°C vs. 30°C, $t = <t_val>$, $p = <p_val>$
- **Strain 2:** mean $r$ at 37°C vs. 30°C, $t = <t_val>$, $p = <p_val>$
- **Strain 3:** mean $r$ at 37°C vs. 30°C, $t = <t_val>$, $p = <p_val>$

### Figures and Outputs
- Growth curve fits and statistical comparisons: `notebooks/analyse_croissance.ipynb`
- Interactive visualization: `results/croissance_interactive.html`
