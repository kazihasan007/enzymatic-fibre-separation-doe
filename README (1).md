# Design of Experiments for Enzymatic Separation of Wool/Polyester Blends

A worked example of a statistics-led approach to optimising an enzyme-based process for separating wool from polyester in blended textile waste, so that the polyester can be recovered for recycling.

> **All data in this repository are simulated.** They were generated from an assumed model to demonstrate the analysis workflow. They are not experimental results.

## What the notebook shows

| Stage | Method | Question answered |
| --- | --- | --- |
| 1. Screening | 2⁴ full factorial design with centre-point repeats, ANOVA, Pareto chart of effects, curvature check | Which factors (enzyme dose, pH, temperature, pre-treatment) and interactions matter? |
| 2. Optimisation | Face-centred central composite design, quadratic response-surface models, constrained optimum | Which settings give the most wool removal while keeping polyester strength retention at or above 95 %? |
| 3. Kinetics | Time course fitted with a first-order model (non-linear least squares) | What is the shortest effective treatment time? |

The staged approach answers these questions in about 48 runs, compared with 81 for testing every combination of three levels of four factors, and it quantifies uncertainty at each step.

## Files

- `enzymatic_separation_doe.ipynb`: the full analysis, with outputs.

## Run it yourself

```bash
pip install numpy pandas matplotlib scipy statsmodels jupyter
jupyter notebook enzymatic_separation_doe.ipynb
```

## Skills demonstrated

Design of experiments · ANOVA and regression (statsmodels) · response-surface methodology · constrained optimisation · non-linear curve fitting (SciPy) · reproducible analysis (fixed random seed, randomised run order, unique sample IDs) · scientific visualisation (Matplotlib)

## Author

Kazi Md Hasanul Hoque, MSc Textile Science & Engineering. Textile scientist with interests in textile circularity, laboratory research and data science.
