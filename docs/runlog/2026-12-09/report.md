# Live book run — 2026-12-09

Run `2026-12-09-1796868907`. 8/8 legs diagnosed, 0 settled at expiry, 0 failed. `legs_narrated=7` `legs_silent=1` `llm_calls=9`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-09` | **Positions**: 8 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `-$327.0000`
* **Total Model PnL**: `-$375.1970`
* **Aggregate model vs mark gap**: `-$48.1970`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `AAPL 335C 2027-01-15` | `-$220.0000` |
| 2 | `JPM 340P 2026-12-18` | `-$198.1969` |
| 3 | `VZ 42C 2027-01-15` | `-$75.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `-$185.7949` |
| Gamma | `+$0.5994` |
| Vega | `-$156.3354` |
| Theta | `-$45.5675` |
| Residual | `+$11.9015` |

### Notable underlyings

* **JPM**: `-$208.1969` aggregate option PnL
* **AAPL**: `-$147.5000` aggregate option PnL
* **VZ**: `-$75.0000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-09` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$220.0000` (-8.8%)
* **Model ΔP**: `-$220.0000`
* **Primary drivers**: **Delta PnL** (-61.7%) and **Vega PnL** (-31.8%) and **Theta decay** (-7.0%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position was led by the stock’s move lower, so the call lost value primarily through delta exposure, with smaller additions from theta and a modest negative revaluation from the implied-vol move. The residual is negligible, so the Taylor decomposition is a clean fit and there is no separate news catalyst to add; with no retrieved headlines and observation marked unreliable, this is a model revaluation story rather than a tape-driven one. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The dominant driver is clear from the blotter and the residual is low, but observation reliability is false and no headlines were retrieved, so there is limited catalyst confirmation beyond the model inputs. Vega is explicitly suppressed in the narrative because the data quality flags do not support over-reading the vol move.

---

## 2. Observation Lock

* **As-of**: `2026-12-09` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 9.4%)
* **IV move**: -1.99 vol pts vs noise band ±3.09 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-08`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$220.0000`
* **Model ΔP (engine)**: `-$220.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$219.5316`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.4684` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.2%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$135.7313` | -61.7% | Stock moved from $354.05 to $352.27 (-1.7800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$1.5607` | +0.7% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$69.9481` | -31.8% | IV moved -1.98 vol pts (27.44% → 25.46%) |
| **Theta decay (Δt · Theta)** | `-$15.4130` | -7.0% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.4684` | -0.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$220.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.4684` (0.2% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$1.1497`
* Combined: `-$1.1497` | Residual after: `+$0.6814`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV nois
* Watch whether a larger spot swing or higher-order convexity begins to matter if the move gets more extreme than the current revaluation.
* Because the feed did not surface a catalyst, verify quote quality and any later headline/tape confirmation before attaching a news explanation.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-09` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$72.5000` (-9.1%)
* **Model ΔP**: `+$72.5000`
* **Primary drivers**: **Delta PnL** (+108.8%) and **Vega PnL** (-25.9%) and **Theta decay** (+20.2%).
* **Verdict**: The position’s model gain was driven primarily by the stock drifting lower, which benefited a short call through positive delta exposure. Gamma and the small rise in implied volatility trimmed the move, while theta added support; the residual was negligible, so the Taylor decomposition is a clean read on the model revaluation. With no relevant headlines retrieved, there is no separate catalyst layer to add beyond the tape move itself.
* **Confidence**: **Medium** — Confidence is medium because the attribution coverage is high and the residual is low, but the news feed is empty and the spot move is small, so the diagnosis should stay at a coarse factor level. The market feed is reliable and the American premium is negligible, which removes most structural ambiguity.

---

## 2. Observation Lock

* **As-of**: `2026-12-09` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 6.2%)
* **IV move**: +0.86 vol pts vs noise band ±0.51 pts (exceeds noise band)
* **Prior observation**: `2026-12-08`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$72.5000`
* **Model ΔP (engine)**: `+$72.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$72.2483`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.2517` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.3%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$78.8738` | +108.8% | Stock moved from $354.05 to $352.27 (-1.7800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$2.5020` | -3.5% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$18.7853` | -25.9% | IV moved +0.42 vol pts (21.88% → 22.30%) |
| **Theta decay (Δt · Theta)** | `+$14.6618` | +20.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.2517` | +0.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$72.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.2517` (0.3% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.1665`
* Combined: `+$0.1665` | Residual after: `+$0.0852`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Delta / spot move**._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

_No corroborating headlines retrieved for this window._

---

## 7. Risk Watchlist

* Second-order effects are modest here, but a larger spot move could make gamma and truncation more visible in the next revaluation.
* No relevant headline set was retrieved, so there is no confirmed catalyst, borrow, squeeze, or IV-crush angle to monitor from the news tape.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-09` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$10.0000` (-52.6%)
* **Model ΔP**: `-$10.0000`
* **Primary drivers**: **Vega PnL** (-108.0%) and **Theta decay** (-51.6%) and **Delta PnL** (+39.0%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position was primarily re-marked by lower implied volatility in the official model, with spot up slightly and delta/gamma only partially offsetting the move. The negative theta also weighed on the option, and the remaining gap is consistent with higher-order truncation and path effects rather than a separate catalyst. There are no retrieved headlines, so the run is a model revaluation story rather than a news-driven move. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The blotter cleanly identifies the dominant modeled factor, but observation is not reliable and the residual band is elevated, so the Taylor view is only a reference frame. With no headlines retrieved and no catalyst search performed, there is no independent Layer B confirmation beyond the model inputs.

---

## 2. Observation Lock

* **As-of**: `2026-12-09` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 88.9%)
* **IV move**: -3.17 vol pts vs noise band ±1.69 pts (exceeds noise band)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-08`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$10.0000`
* **Model ΔP (engine)**: `-$10.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$11.7158`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.7158` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (17.2%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$3.8992` | +39.0% | Stock moved from $311.53 to $312.69 (+1.1600) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.3444` | +3.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$10.7977` | -108.0% | IV moved -2.80 vol pts (28.32% → 25.51%) |
| **Theta decay (Δt · Theta)** | `-$5.1616` | -51.6% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.7158` | +17.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$10.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.7158` (17.2% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$1.9675` | Volga PnL: `+$1.8600`
* Combined: `-$0.1075` | Residual after: `+$1.8233`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$5.1585`
* **spot**: `+$3.4041`
* **vol**: `-$8.2461`
* **rate**: `-$0.0006`
* Step sum: `-$10.0011` | Model ΔP: `-$10.0000` | Audit residual: `+$0.0011`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV nois
* Check whether the residual remains stable if the position is repriced on the full surface, since truncation and path effects can distort the Taylor split.
* With no retrieved headlines, there is no separate borrow, squeeze, or IV-crush theme to verify; monitor whether implied volatility stays the main driver in subsequent marks.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-09` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$150.0000` (-6.6%)
* **Model ΔP**: `-$198.1969`
* **Primary drivers**: **Delta PnL** (-49.9%) and **Vega PnL** (-42.4%) and **Theta decay** (-13.7%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The modeled move is led by the put’s negative delta, with the small uptick in the stock working against the position while vega and theta also pressured the model price. However, the attribution does not explain this move in full: a meaningful slice remains unexplained, so the story needs human review rather than a single-factor explanation. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The dominant Taylor driver is clear from the blotter, but observation is not reliable and the terminal-break flag says the gap is still unexplained. Vega narration is suppressed, there are no relevant headlines to anchor a Layer B mechanism, and the playbook explicitly requires caution on the unresolved remainder.

---

## 2. Observation Lock

* **As-of**: `2026-12-09` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 10.4%)
* **IV move**: -7.10 vol pts vs noise band ±15.90 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-08`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$150.0000`
* **Model ΔP (engine)**: `-$198.1969`
* **Model vs Mark gap**: `-$48.1969` (+24.3% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$209.4691`

* **Method residual (ε_method)**: `+$11.2722` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$48.1969` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (5.7%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$98.9447` | -49.9% | Stock moved from $311.53 to $312.69 (+1.1600) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.6291` | +0.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$83.9885` | -42.4% | IV moved -7.10 vol pts (48.51% → 41.41%) |
| **Theta decay (Δt · Theta)** | `-$27.1650` | -13.7% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$11.2722` | +5.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$198.1969** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$11.2722` (5.7% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$4.4646` | Volga PnL: `+$7.4794`
* Combined: `+$3.0148` | Residual after: `+$8.2574`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$27.1579`
* **spot**: `-$99.9103`
* **vol**: `-$71.1254`
* **rate**: `+$0.0196`
* Step sum: `-$198.1740` | Model ΔP: `-$198.1969` | Audit residual: `-$0.0229`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `compare_to_official` — path_reprice selected for severity >10%
* **Playbook records** (selected by code for the narrator): `terminal-break` (`terminal_unexplained_break`)

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Escalate**: terminal unexplained break — pause model tuning; verify marks and data clock.
* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV nois
* Residual and higher-order effects remain material enough to warrant review of the full revaluation path and quote quality.
* No named catalyst or microstructure mechanism was retrieved, so the unexplained gap should be checked against marks, calibration limits, and any late tape changes.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-09` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$58.0000` (-16.3%)
* **Model ΔP**: `+$58.0000`
* **Primary drivers**: **Vega PnL** (+71.3%) and **Theta decay** (+25.7%) and **Delta PnL** (+7.5%).
* **Verdict**: The option’s one-day revaluation is dominated by the lower implied volatility mark, with theta also providing a meaningful carry tailwind and delta only a minor offset from the small spot move. The residual is small, which is consistent with a clean Taylor fit rather than a higher-order spot shock. There is no issuer-specific catalyst in the supplied headlines, so the move is best read as a model repricing driven by the vol and carry inputs rather than a news-led gap.
* **Confidence**: **Medium** — Confidence is moderate because the attribution coverage is strong, the residual is low, and the observation is reliable, but the news set contains no actionable catalyst for the ETF and the headline scan explicitly rules out a mechanism-based story. The American premium is negligible, so early exercise is not a material explanation.

---

## 2. Observation Lock

* **As-of**: `2026-12-09` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 10.1%)
* **IV move**: -0.59 vol pts vs noise band ±0.37 pts (exceeds noise band)
* **Prior observation**: `2026-12-08`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$58.0000`
* **Model ΔP (engine)**: `+$58.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$60.6272`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$2.6273` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (4.5%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$4.3775` | +7.5% | Stock moved from $724.36 to $724.75 (+0.3900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$0.0231` | -0.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$41.3405` | +71.3% | IV moved -0.93 vol pts (27.00% → 26.07%) |
| **Theta decay (Δt · Theta)** | `+$14.9324` | +25.7% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$2.6273` | -4.5% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$58.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$2.6273` (4.5% of |model|)

### Second-order Taylor (vanna, volga)
* Volga PnL: `-$0.9928` | other second-order: `-$0.2817`
* Combined: `-$1.2744` | Residual after: `-$1.3528`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Vega contraction**._

_Intel note: One item is a SPY entity reference with no actionable headline event, and one is a broad market-structure article that may serve as background only. No allowed mechanism is evidenced in the supplied headlines._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

1. **SPY** _(Source: tavily.com/knowledge/company/sJ56YmSJs0fG)_
   A company/entity page explicitly for SPY was provided, but the headline contains no event or catalyst detail.

_Peer / sector background (indirect context, not a required catalyst):_

2. **What 23/5 Trading Means for the Future of Stock Markets - SteadyOptions Trading Blog - SteadyOptions** _(Source: SteadyOptions)_
   General market-structure commentary on extended trading hours; not specific to SPY, but potentially relevant as broad market background.

---

## 7. Risk Watchlist

* Monitor whether the next close-to-close repricing remains dominated by implied volatility and carry rather than spot, since the current fit is clean but still model-based.
* No borrow, squeeze, or issuer-event narrative is supported by the supplied headlines; keep the tape framed as a vol and theta repricing unless a real catalyst appears.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.64 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-09` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$2.5000` (-0.2%)
* **Model ΔP**: `-$2.5000`
* **Primary drivers**: **Theta decay** (-52.4%) and **Delta PnL** (+41.5%) and **Vega PnL** (+5.8%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-09` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 4.4%)
* **IV move**: +0.35 vol pts vs noise band ±0.39 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-08`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$2.5000`
* **Model ΔP (engine)**: `-$2.5000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$2.4267`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0733` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (2.9%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$20.1927` | +41.5% | Stock moved from $724.36 to $724.75 (+0.3900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0753` | +0.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$2.8050` | +5.8% | IV moved +0.03 vol pts (17.26% → 17.29%) |
| **Theta decay (Δt · Theta)** | `-$25.4997` | -52.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0733` | -0.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$2.5000** | **-5.1%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0733` (2.9% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$0.0018`
* Combined: `-$0.0018` | Residual after: `-$0.0715`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Observation unreliable — event linkage suppressed; reconcile marks before catalyst stories._


---

## 7. Risk Watchlist

* No action needed; move is within theta/carry tolerance.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.12 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-09` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$75.0000` (-10.2%)
* **Model ΔP**: `-$75.0000`
* **Primary drivers**: **Delta PnL** (-77.7%) and **Vega PnL** (-23.3%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The run is dominated by the stock move feeding through the option’s directional exposure, with a smaller contribution from time decay and a meaningful revaluation from the implied-vol move in the model. Because the observation was locked and no relevant headlines were retrieved, there is no separate news catalyst to layer onto the blotter story; this is a model reprice driven by the tape and the surface move, not a cited event. The American structure still matters here, since the dividend schedule leaves early exercise economically relevant relative to remaining time value. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is moderate because the factor decomposition is clear, but observation reliability is flagged false and the residual is non-zero, so a coarse diagnosis is more appropriate than a fine-grained catalyst story. The vol move is large, yet Vega narration is suppressed by the data-quality and surface-context constraints, and there are no retrieved headlines to support a Layer B mechanism.

---

## 2. Observation Lock

* **As-of**: `2026-12-09` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 9.8%)
* **IV move**: -6.59 vol pts vs noise band ±23.57 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-08`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$75.0000`
* **Model ΔP (engine)**: `-$75.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$76.9050`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.9050` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (2.5%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$58.2904` | -77.7% | Stock moved from $49.03 to $48.40 (-0.6300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.5046` | +0.7% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$17.4934` | -23.3% | IV moved -8.11 vol pts (37.71% → 29.60%) |
| **Theta decay (Δt · Theta)** | `-$1.6258` | -2.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.9050` | +2.5% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$75.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.9050` (2.5% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$2.0869` | Volga PnL: `+$2.3281`
* Combined: `+$0.2412` | Residual after: `+$1.6638`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `-$0.6300` vs next cash dividend `+$0.7080` (gap `+$0.0780`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$6.6250` vs `+$6.4232` (gap `+$0.2018`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.5860` — material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.3844`
* **Dividend coverage** (dividend / time value): `3.15` — early exercise is economically relevant
* **Vol (Taylor Vega PnL)**: `-$17.4934`
* **Residual (Taylor ε)**: `+$1.9050`
* _Overlay only — not a trading edge. LSM/Heston stay diagnostic-only._

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small
  * `american_dividend_exercise_check` — budget exhausted or lower priority

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV nois
* Higher-order curvature and revaluation effects can still distort the Taylor split when the spot and implied-vol moves are both active, so the residual should be treated as a model-arithmetic gap rather than a separate cause.
* Early-exercise relevance should be monitored against the dividend schedule, since the American premium is material and could keep boundary effects inside the model.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 3.15 (dividend $0.7080 vs time value $0.2250); ex-div is 30d out, expiry 37d out — early exercise is economically relevant.

---

### Position 8 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-09` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$0.0000` (-0.0%)
* **Model ΔP**: `-$0.0000`
* **Primary drivers**: **Vega PnL** (+49.0%) and **Theta decay** (-27.3%) and **Delta PnL** (-15.8%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The Taylor blotter points to vega as the largest modeled contributor, with spot down and theta also pressuring the option while gamma partially offsets the move. That said, the diagnostic pass does not explain this move cleanly: observation is locked, the residual is material, and the attribution needs human review rather than a fully trusted catalyst story. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Low** — Confidence is low because the feed is observation-locked, the residual remains large relative to the modeled change, and the playbook explicitly says the attribution does not explain this move. The absence of retrieved headlines and the suppress-v gonna narrative flag mean there is no validated Layer B mechanism to anchor the gap; the unexplained break should be treated as unresolved.

---

## 2. Observation Lock

* **As-of**: `2026-12-09` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +0.00 vol pts vs noise band ±31.69 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-08`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$0.0000`
* **Model ΔP (engine)**: `-$0.0000`
* **Model vs Mark gap**: `-$0.0000` (+100.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$0.0742`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0742` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (>1000%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.1717` | -15.8% | Stock moved from $1.13 to $1.09 (-0.0400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0104` | +1.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$0.5321` | +49.0% | IV moved +31.18 vol pts (376.06% → 407.25%) |
| **Theta decay (Δt · Theta)** | `-$0.2966` | -27.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0742` | -6.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$0.0000** | **-0.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0742` (>1000% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.0713` | Volga PnL: `+$0.0884`
* Combined: `+$0.0170` | Residual after: `-$0.0913`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.2963`
* **spot**: `-$0.1220`
* **vol**: `+$0.4183`
* **rate**: `-$0.0000`
* Step sum: `-$0.0000` | Model ΔP: `-$0.0000` | Audit residual: `+$0.0000`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `compare_to_official` — path_reprice selected for severity >10%
* **Playbook records** (selected by code for the narrator): `terminal-break` (`terminal_unexplained_break`)

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Escalate**: terminal unexplained break — pause model tuning; verify marks and data clock.
* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* Layer A remains a reference view only: the residual suggests higher-order effects, quote noise, or a path-dependent revaluation not fully captured by the Taylor buckets.
* Layer B is empty here, so there is no validated IV crush, borrow, squeeze, or liquidity narrative to verify; human review should focus on whether the market feed or mark quality distorted the revaluation.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0787 | level_proxy(t) = 0.2223
* Δskew = -0.0094 | Δlevel = -0.0012
* Put 655 delta=-0.1009 | Call 725 delta=0.5208
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.
