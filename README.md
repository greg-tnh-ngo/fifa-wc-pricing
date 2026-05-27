# World Cup Ticket Pricing Optimization

**The business question:** FIFA uses flat pricing for World Cup tickets — every group stage match costs the same regardless of teams, stadium, or demand. How much revenue does that leave on the table, and what would a data-driven pricing strategy look like?

**The answer:** For Brazil 2014, dynamic pricing would have generated approximately **$1.27B USD** in ticket revenue versus **$974M** under FIFA's flat strategy — a **30% lift** — using only data that was publicly available before the tournament began.

This was a group project for MGSC 416 (McGill University, Winter 2026). I designed the pipeline architecture and wrote all the code.

---

## The pipeline

The problem decomposes naturally into three stages, each feeding the next:

**Stage 1 — Predict match outcomes.**
Before the tournament, you don't know which teams will meet in the knockout rounds. To price those matches, you need win probabilities for every possible matchup. We train a logistic regression classifier on 26,742 international matches (1992–2022) to predict home win / draw / away win. Logistic regression was chosen over random forest specifically because it produces calibrated probabilities natively — meaning the 62% home win estimate it outputs is a meaningful input to Stage 2, not just a class label.

Leakage prevention: temporal train/test split (train 1992–2018, test 2019–Nov 2022), rolling form computed with `shift(1)` so only past matches inform each prediction, hard cutoff at Nov 19 2022 to exclude Qatar 2022.

**Stage 2 — Estimate baseline demand.**
With matchup quality signals from Stage 1, we estimate Q0 — baseline ticket demand per match — using historical World Cup attendance data. Features include stadium capacity, tournament stage, predicted matchup strength (win probability differential), and host country effects. This gives us a demand curve to optimize against.

**Stage 3 — Solve the pricing problem.**
Given Q0 and a price elasticity assumption (primary scenario: ε = 0.6, from Forrest & Simmons 2002), we solve a revenue-maximizing LP with Gurobi subject to three constraints:
- Price bounds per category (premium / standard)
- Capacity: Q(P) ≤ stadium seats
- Late price ≥ early price (no last-minute discounts)

Prices are solved for two periods (early sale, late sale) across two categories (premium, standard) for all 58 matches.

---

## Results

| Elasticity | Assumption | Total revenue | Lift vs flat |
|---|---|---|---|
| 0.4 | Fans barely respond to price | $1.41B | +45% |
| **0.6** | **Primary scenario (literature)** | **$1.27B** | **+30%** |
| 0.8 | Moderately price-sensitive | $1.14B | +17% |
| 1.0 | Unit elastic | $1.03B | +6% |

### Recommended prices at ε = 0.6

| Round | Premium early | Premium late | Standard early | Standard late |
|---|---|---|---|---|
| Group stage | $350 | $368 | $135 | $142 |
| Round of 16 | $440 | $462 | $170 | $187 |
| Quarter-finals | $525 | $551 | $200 | $220 |
| Semi-finals | $660 | $693 | $255 | $280 |
| Final | $1,100 | $1,210 | $500 | $550 |

Late prices are 5–10% above early prices. The larger late uplift applies to high-demand matches (Q0 > 30,000) where confirmed team information meaningfully increases willingness to pay.

---

## Limitations

Within-group-stage differentiation is limited — most group matches receive the same recommended price because Q0 variation across group matches is small. The main revenue driver is stage-based escalation and late-period premiums, not match-level differentiation within rounds.

The deeper constraint: our demand curve is assumed from the literature rather than estimated from data. FIFA does not release transaction-level ticket sales, and secondary market prices (StubHub, Viagogo) capture resale demand, not primary market behaviour. The natural extension of this work would be to access phase-level sales volumes by category from FIFA or an official ticketing partner — data that exists internally but is not public.

---

## Why 2014 and not 2022?

We initially targeted Qatar 2022 but its structural differences make it incompatible with historical training data: smallest stadiums ever built for a World Cup, highest host GDP by far, and artificial demand from FIFA's allocation system. Brazil 2014 sits within the training distribution and has complete, reliable data.

---

## Run it

**Data** — download these three files from Kaggle and place them in the same directory as the notebook:
- `results.csv` — [International football results 1872–2023](https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017)
- `fifa_ranking.csv` — [FIFA World Rankings 1992–2024](https://www.kaggle.com/datasets/cashncarry/fifaworldranking)
- `WorldCupMatches.csv` — [FIFA World Cup matches 1930–2014](https://www.kaggle.com/datasets/abecklas/fifa-world-cup)

**Dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels gurobipy
```

Gurobi requires a license. A free academic license is available at [gurobi.com/academia](https://www.gurobi.com/academia/academic-program-and-licenses/).

---

## Stack

- **Python** — pandas, numpy, scikit-learn, statsmodels
- **Gurobi** — LP solver for Stage 3 pricing optimization
- **Matplotlib / Seaborn** — visualization

---

*MGSC 416 — Group project, McGill University, Winter 2026. Pipeline architecture and implementation by greg-tnh-ngo.*
