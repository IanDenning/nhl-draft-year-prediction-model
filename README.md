# Predicting NHL Offensive Production From Draft-Year Statistics

**Is a point a point?** NHL teams draft 18-year-olds largely on how much they score, but those points come from very different leagues. This project tests whether draft-year scoring predicts NHL success, and whether that relationship depends on the league a prospect played in.

*Ian Denning · Regression Analysis (SDS 324E), UT Austin · Fall 2026*

![Model 1 interaction plot](figures/Plot1_Model1_Interaction.png)

## Research questions

1. **How much does he score?** Among NHL-drafted skaters from 2014–2023 who played at least 50 NHL games, does draft-year points per game (PPG) predict career NHL PPG, and does that relationship differ by draft-year league?
2. **Does he make it?** Among all NHL-drafted skaters from 2014–2023, does draft-year PPG predict the probability of playing at least 50 NHL games, and does that relationship differ by draft-year league?

## Data

| Source | What it provides |
|---|---|
| [Puck Pipeline](https://puckpipeline.vercel.app/draft-seasons) (compiled by @rohksviz) | Draft-year statistics and league for each prospect |
| [Hockey Reference](https://www.hockey-reference.com) (Sports Reference LLC) | Draft position and NHL career statistics |

- **1,490** drafted skaters (2014–2023), of whom **460** reached 50+ NHL games.
- Draft-year leagues were grouped into four pipelines: **CHL** (OHL, WHL, QMJHL), **NCAA/NTDP**, **NA Tier 2** (USHL, NAHL, BCHL, AJHL, US high school) and **Europe** (Sweden, Finland, Russia, other European leagues).
- **Matching:** the two sources were joined on **draft year + pick number**, which is unique to each player. An earlier name-based join silently dropped players whose names were spelled differently in the two sources (e.g. "Sam" vs "Samuel" Bennett, transliterated Russian names).
- **Coverage:** Puck Pipeline includes 76% of all skaters drafted in this period (1,490 of 1,949). The missing players are mostly late-round picks.

## Methods

| | Model 1 | Model 2 |
|---|---|---|
| Type | Multiple linear regression | Multiple logistic regression |
| Sample | 460 players with 50+ NHL games | All 1,490 drafted skaters |
| Outcome | Career NHL points per game | Reached 50+ NHL games (yes/no) |
| Predictors | Draft-year PPG × league, position, draft round | Same, plus years since 2014 draft (control for career length) |

Reference groups are CHL and forwards. Assumption checks (residual plots, Q-Q plot, VIF, binned residuals, Cook's distance) are in `code/02_analysis_and_figures.Rmd`. Model 1's residuals are right-skewed because a few elite scorers stretch the upper tail; with n = 460 the coefficient tests are robust, and a log transform was not used so the coefficients stay interpretable.

## Key findings

- **Draft-year scoring predicts NHL scoring, for CHL players.** Each additional point per game in the draft year predicts about 0.30 more career NHL PPG (b = 0.296, p < .001), roughly 24 more points over an 82-game season.
- **The effect depends on the league.** The slope is significantly flatter for NA Tier 2 (difference from CHL: b = −0.224, p < .001) and Europe (b = −0.253, p < .001), close to flat. NCAA/NTDP does not differ significantly from the CHL (p = .173).
- **The same pattern holds for making the NHL.** For CHL players, each additional draft-year PPG multiplies the odds of reaching 50 games by 3.59 (p < .001). The effect is significantly weaker in NA Tier 2 (interaction OR = 0.42, p = .047) and Europe (OR = 0.19, p < .001).
- **Draft round matters most for making it.** Each later round roughly halves the odds of reaching 50 games (OR = 0.48, p < .001).
- **Position affects how much you score, not whether you make it.** Defensemen score about 0.07 fewer NHL PPG (p = .002) but are no less likely to reach 50 games (p = .709).

| Model 1: Career NHL PPG | Model 2: Reaching 50 NHL games |
|---|---|
| ![Table 2](figures/Table2_Model1.png) | ![Table 3](figures/Table3_Model2.png) |

![Model 2 interaction plot](figures/Plot2_Model2_Interaction.png)

**Takeaway:** where a prospect scores is just as important as how much he scores. CHL and NCAA/NTDP production is a real signal; point totals from Europe and North American Tier 2 leagues say much less about a prospect's NHL future.

## Limitations

- **Survivorship bias in Model 1:** it only includes players who reached 50 games (Model 2 covers the rest).
- **Incomplete coverage:** about 24% of drafted skaters are missing from Puck Pipeline, mostly late-round picks.
- **Broad league groups:** "Europe" mixes men's pro leagues (KHL, SHL, Liiga) with junior leagues, which likely explains its flat-to-negative relationship.
- **Unmeasured variables:** age at the draft, ice time and team quality.

**Future work:** model ~20 individual leagues with a mixed model (random intercepts and slopes by league), add draft-plus-one (D+1) statistics, and recover the missing players from a more complete data source.

## Repository structure

```
├── code/
│   ├── 01_data_cleaning.Rmd           # join sources, clean, build both datasets
│   └── 02_analysis_and_figures.Rmd    # descriptives, models, assumption checks, tables, plots
├── data/
│   └── clean/                         # analysis datasets (logistic: 1,490 rows; linear: 460 rows)
├── figures/                           # tables and plots used on the poster
└── poster/Poster.pdf                  # final 9-panel poster
```

## Reproducing

Requires R with `tidyverse`, `flextable`, `broom`, `car` and `arm` (for the binned residual plot). Open each `.Rmd` from the `code/` folder and knit or run it in order:

1. `01_data_cleaning.Rmd` reads the raw source exports from `data/raw/` and writes `data/clean/`. The raw exports aren't included in this repo; to rebuild the clean data, download the draft-year data from [Puck Pipeline](https://puckpipeline.vercel.app/draft-seasons) and the 2014–2023 draft data from [Hockey Reference](https://www.hockey-reference.com), and save them in `data/raw/` as `Draft_Year_Prospect_Data.csv` and `NHL_Draft_Selection_NHL_Stats.csv`.
2. `02_analysis_and_figures.Rmd` reads `data/clean/`, fits both models and writes the tables and plots to `figures/`. The cleaned datasets are included, so this step runs on its own.

## References

- Vollman, R., Awad, T., & Fyffe, I. (2016). *Hockey abstract presents… Stat shot: The ultimate guide to hockey analytics.* ECW Press.
- Puck Pipeline. (n.d.). *Draft year prospect data.* Data compiled by @rohksviz. https://puckpipeline.vercel.app/draft-seasons
- Sports Reference LLC. (n.d.). *Hockey Reference: NHL draft data.* https://www.hockey-reference.com

The underlying data belongs to its original sources. The cleaned datasets are derived from them and included for non-commercial, educational reproducibility only.
