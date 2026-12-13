# Design of Experiments for Enzymatic Separation of Wool/Polyester Blends

A worked example of a statistics-led approach to optimising an enzyme-based process that removes wool from wool/polyester blended textile waste, so the polyester can be recovered for recycling.

> **All data in this repository are simulated.** They were generated from an assumed model to demonstrate the analysis workflow. They are not experimental results and say nothing about how any real enzyme or fabric behaves.

## Why this matters

Blended fabrics are hard to recycle because their fibres are intimately mixed. Proteases (enzymes that digest proteins) can selectively break down the wool, which is keratin, and leave the polyester intact. Finding good process conditions one factor at a time is slow and misses interactions between factors, so this project shows a staged, statistics-led alternative.

## The approach

| Stage | Method | Question answered | Runs |
| --- | --- | --- | --- |
| 1. Screening | 2⁴ full factorial design with centre-point repeats, ANOVA, Pareto chart of effects, curvature check | Which factors (enzyme dose, pH, temperature, pre-treatment) and interactions matter? | 19 |
| 2. Optimisation | Face-centred central composite design, quadratic response-surface models, constrained optimum | Which settings give the most wool removal while keeping polyester strength retention at or above 95 %? | 13 |
| 3. Kinetics | Time course fitted with a first-order model (non-linear least squares) | What is the shortest effective treatment time? | 16 |

The staged approach answers these questions in about 48 runs, compared with 81 for testing every combination of three levels of four factors, and it quantifies uncertainty at each step.

## Key figures (simulated data)

**Which factors matter (Stage 1)**

![Pareto chart of standardised effects](figures/03_pareto_effects.png)

**Balancing wool removal against fibre damage (Stage 2).** The best condition (star) is not simply the strongest treatment, because that would damage the recovered polyester (hatched region).

![Response surface with strength constraint](figures/04_response_surface.png)

**Shortest effective treatment time (Stage 3)**

![First-order kinetic fit](figures/05_time_course.png)

## Files

| File | Contents |
| --- | --- |
| `enzymatic_separation_doe.ipynb` | Full analysis with all outputs |
| `figures/` | Charts exported from the notebook |
| `requirements.txt` | Python packages needed to run the notebook |

## Run it yourself

```bash
pip install -r requirements.txt
jupyter notebook enzymatic_separation_doe.ipynb
```

The random seed is fixed, so the notebook reproduces the same results every time.

## Skills demonstrated

Design of experiments · ANOVA and regression (statsmodels) · response-surface methodology · constrained optimisation · non-linear curve fitting (SciPy) · reproducible analysis (fixed random seed, randomised run order, unique sample IDs) · scientific visualisation (Matplotlib)

## Author

**Kazi Md Hasanul Hoque**, MSc Textile Science & Engineering. Textile scientist working at the intersection of laboratory research, textile circularity and data science.
