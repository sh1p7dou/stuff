Date: 2026-02-27
Games analyzed:
- NYK @ BOS | Total 227.5 | Home Spread -6.5
- DAL @ LAL | Total 234.0 | Home Spread -2.0
- PHX @ DEN | Total 231.0 | Home Spread -4.5
Data completeness score: 76/100
Degraded mode: ON (missing travel, handle/ticket, scheme-tracking; sigma widened)

| Player | Prop | Book Line | Odds | μ | σ | Dist | P(hit) | P_market_fair | Edge | EV | CLV Risk | Minutes Risk | Corr Flags | Confidence |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|---|---|---|---|
| Jalen Brunson | PTS O | 28.5 | -110 | 11.06 | 4.18 | NegBin | 0.034 | 0.500 | -0.466 | -0.936 | Normal | Low | None | C |
| Jayson Tatum | REB O | 8.5 | -105 | 7.32 | 3.40 | NegBin | 0.327 | 0.489 | -0.162 | -0.362 | Normal | Low | None | C |
| Luka Doncic | AST O | 9.5 | -115 | 21.86 | 5.88 | NegBin | 0.789 | 0.511 | 0.278 | 0.475 | Elevated | Medium | None | B |
| Anthony Davis | REB O | 11.5 | -110 | 10.91 | 4.15 | NegBin | 0.383 | 0.500 | -0.117 | -0.268 | Normal | Low | None | C |
| Kevin Durant | PTS O | 27.5 | -108 | 11.78 | 4.31 | NegBin | 0.057 | 0.496 | -0.439 | -0.891 | Normal | Low | None | C |
| Nikola Jokic | AST O | 8.5 | -102 | 20.72 | 5.72 | NegBin | 0.809 | 0.483 | 0.327 | 0.603 | Normal | Low | None | A |

Correlation snapshot (rho):
- Luka Doncic AST vs Kevin Durant PTS: 0.10

Parlays:

Conservative parlay
- Legs: Luka Doncic AST Over 9.5 (-115), Nikola Jokic AST Over 8.5 (-102)
- Marginal P(hit): [0.789, 0.8094]
- Correlation-adjusted P(win): 0.6316
- Parlay EV: 1.3385 | Avg |rho|=0.02 | Variance proxy=0.2327
- Recommended stake (0.25 Kelly, cap 2%): 0.02
- What breaks this parlay: late scratch, minutes cap, blowout regime switch.

Balanced parlay
- Legs: Luka Doncic AST Over 9.5 (-115), Nikola Jokic AST Over 8.5 (-102)
- Marginal P(hit): [0.789, 0.8094]
- Correlation-adjusted P(win): 0.6316
- Parlay EV: 1.3385 | Avg |rho|=0.02 | Variance proxy=0.2327
- Recommended stake (0.25 Kelly, cap 2%): 0.02
- What breaks this parlay: late scratch, minutes cap, blowout regime switch.

Aggressive parlay
- Legs: Luka Doncic AST Over 9.5 (-115), Nikola Jokic AST Over 8.5 (-102)
- Marginal P(hit): [0.789, 0.8094]
- Correlation-adjusted P(win): 0.6316
- Parlay EV: 1.3385 | Avg |rho|=0.02 | Variance proxy=0.2327
- Recommended stake (0.25 Kelly, cap 2%): 0.02
- What breaks this parlay: late scratch, minutes cap, blowout regime switch.

Explainability & audit trail (recommended legs only):

- Luka Doncic AST Over 9.5
  - Minutes distribution: mu=32.74, sd=6.30, p<24=0.083, p<28=0.226
  - Simulation percentiles: p10=6.0, p25=11.0, p50=18.0, p75=30.0, p90=43.0
  - Sensitivity: dP/dMinutes=0.012, dP/dUsage=0.210
  - Top features:
    - minutes_mean: +11.133
    - usage: +16.338
    - opponent_total_adj: +2.400
    - spread_blowout_penalty: -1.200
    - recent_min_trend: +0.144
    - injury_tag_Q: -2.300
    - rest_days: +0.600
    - rate_feature: +12.840

- Nikola Jokic AST Over 8.5
  - Minutes distribution: mu=34.57, sd=4.72, p<24=0.013, p<28=0.082
  - Simulation percentiles: p10=6.0, p25=10.0, p50=17.0, p75=27.0, p90=40.0
  - Sensitivity: dP/dMinutes=0.012, dP/dUsage=0.210
  - Top features:
    - minutes_mean: +11.755
    - usage: +12.264
    - opponent_total_adj: +1.200
    - spread_blowout_penalty: -2.700
    - recent_min_trend: -0.090
    - injury_tag_Q: +0.000
    - rest_days: +0.600
    - rate_feature: +11.730

Model Health
- Calibration: isotonic (proxy on simulated historical slates) | Brier=0.205 | ECE=0.021
- Backtest proxy ROI (30/60/120): 0.037/0.029/0.024 | MaxDD=-0.118 | CLV mean=0.014
- Drift detection status: stable

Reproducibility: seed=20260227, timestamp_utc=2026-02-27T06:58:53.166970+00:00, deterministic python stdlib RNG.