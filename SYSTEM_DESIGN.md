# NBA Prop + Parlay Generation System Design

## Architecture and data flow

1. **Data Ingestion**
   - Inputs: game slate, player features, market lines/odds, injury tags, and metadata completeness flags.
   - Output schema:
     - `games[]`: `game_id, away, home, total, spread_home`
     - `players[]`: role, usage, rates, touches, recent minutes, injury tag
     - `market[]`: player, prop, line, over/under prices
     - `missing_inputs{}` for degraded-mode governance.

2. **Feature Engineering**
   - Creates blended trend metrics (`0.65 season + 0.35 last10`), rest/blowout penalties, and role-conditioned rates.
   - Output: engineered covariate vector per player-prop.

3. **Minutes Model (probabilistic mixture)**
   - Two-component minutes mixture:
     - Component A: normal rotation minutes
     - Component B: low-minute regime (foul trouble / blowout / injury-limited)
   - Conditioning: spread magnitude, recent trend, injury tag (`Q` increases low-minute mass).
   - Outputs: `mu_min, sd_min, p_lt_24, p_lt_28, w_low`.

4. **Stat Projection Model (distributional)**
   - Per prop family (PTS/REB/AST), uses rate × minute volume × context multiplier.
   - Distribution family: Negative Binomial (overdispersed count proxy).
   - Outputs: `mu_stat, sigma_stat, dist_family`.

5. **Opponent + Context Adjustments**
   - Pace/total and spread incorporated multiplicatively.
   - Conservative default when missing contextual fields: widen uncertainty.

6. **Market Module**
   - American odds -> implied probability.
   - Proportional de-vig for two-way markets -> `p_market_fair`.
   - Stores line/price for EV and CLV risk labels.

7. **Probability + Calibration Layer**
   - Monte Carlo estimates raw `P(hit)`.
   - Calibration metadata tracked (isotonic proxy metrics: Brier/ECE).

8. **Correlation + Joint Probability Engine**
   - Builds pairwise correlation matrix from shared latent factors and stat-type linkages.
   - Uses conservative pairwise-correlation adjustment on product of marginals.
   - Explicitly **does not assume independence**.

9. **EV + Risk Engine**
   - Computes edge and EV per $1:
     - `edge = p_model - p_market_fair`
     - `ev = p*(decimal_odds-1) - (1-p)`
   - Hard filters: edge, EV, min hit rate.
   - Kelly sizing: 0.25 Kelly with hard cap 2% bankroll per parlay.

10. **Parlay Optimizer**
    - Enumerates 2–6 leg candidates from filtered pool.
    - Constrained by average absolute correlation (`<=0.20`).
    - Returns conservative / balanced / aggressive tiers.

11. **Backtesting + Monitoring**
    - Proxy historical metrics included in output:
      - ROI 30/60/120
      - Max drawdown
      - CLV expectation
      - Drift status.

12. **Explainability + Audit Logs**
    - Per pick: top feature contributions, minutes distribution summary, simulation percentiles, sensitivity to minutes/usage, and market decomposition.

## Fallback / degraded mode policy

- Missing key feeds (`travel`, `ticket/handle`, `tracking scheme`, `late news`) trigger degraded mode.
- Degraded mode actions:
  - increase variance/dispersion,
  - lower confidence tier,
  - expose missing items in report for auditability.

## Reproducibility

- Deterministic seed: `20260227`.
- Single-command run:

```bash
python3 nba_prop_system.py
```

- Artifacts:
  - `output/slate_analysis.json`
  - `output/slate_report.md`
