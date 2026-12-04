# Live book run — 2026-12-03

Run `2026-12-03-1796350506`. 7/8 legs diagnosed, 0 settled at expiry, 1 failed. `legs_narrated=6` `legs_silent=1` `llm_calls=8`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-03` | **Positions**: 7 | **Tickers**: AAPL, JPM, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `+$33.0000`
* **Total Model PnL**: `+$107.0459`
* **Aggregate model vs mark gap**: `+$74.0459`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `JPM 340P 2026-12-18` | `+$391.5459` |
| 2 | `AAPL 335C 2027-01-15` | `-$345.0000` |
| 3 | `AAPL 360C 2027-01-15` | `+$157.5000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$133.0422` |
| Gamma | `+$27.2987` |
| Vega | `-$7.8033` |
| Theta | `-$38.5385` |
| Residual | `-$6.9533` |

### Notable underlyings

* **JPM**: `+$334.5459` aggregate option PnL
* **AAPL**: `-$187.5000` aggregate option PnL
* **VZ**: `-$72.5000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-03` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$345.0000` (-15.1%)
* **Model ΔP**: `-$345.0000`
* **Primary drivers**: **Delta PnL** (-87.2%) and **Vega PnL** (-10.7%).
* **Verdict**: The move is dominated by the stock’s decline flowing through a long call’s delta exposure, with smaller offsets from gamma and time decay. The implied volatility slip added a secondary headwind, but the run is still mainly a spot-led revaluation under the official engine. With no retrieved headlines or named microstructure tags, there is no separate Layer B catalyst to assign beyond the tape and the model’s own repricing.
* **Confidence**: **Medium** — Confidence is tempered by a low residual and clean model coverage rather than by any missing catalyst signal. The blotter is internally consistent, market marks are reliable, and the main uncertainty is simply that there are no relevant headlines to anchor a separate news explanation.

---

## 2. Observation Lock

* **As-of**: `2026-12-03` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 3.4%)
* **IV move**: -2.15 vol pts vs noise band ±0.78 pts (exceeds noise band)
* **Prior observation**: `2026-12-02`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$345.0000`
* **Model ΔP (engine)**: `-$345.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$342.9610`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$2.0390` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.6%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$300.7321` | -87.2% | Stock moved from $350.95 to $346.85 (-4.1000) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$8.9017` | +2.6% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$37.0299` | -10.7% | IV moved -0.93 vol pts (25.43% → 24.51%) |
| **Theta decay (Δt · Theta)** | `-$14.1008` | -4.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$2.0390` | -0.6% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$345.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$2.0390` (0.6% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$1.8865`
* Combined: `-$1.8865` | Residual after: `-$0.1525`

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

* Watch whether a larger spot gap would make higher-order convexity more important than the first-pass delta view.
* No Layer B catalyst is available from the retrieved tape; do not infer borrow, squeeze, or IV-crush mechanics without a named headline or tag.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-03` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$157.5000` (-22.3%)
* **Model ΔP**: `+$157.5000`
* **Primary drivers**: **Delta PnL** (+104.7%) and **Theta decay** (+8.1%) and **Gamma PnL** (-8.0%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The run is explained primarily by the option’s delta exposure to the lower underlying price, with gamma and theta partially offsetting and only a very small model residual left over. Because the observation is locked and no relevant headlines were retrieved, there is no supported Layer B catalyst to add; the tape reads as a clean model revaluation rather than a news-led repricing. Early exercise is not in play here, so the American feature does not change the diagnosis. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is medium because the attribution coverage is strong and the residual is minimal, but observation reliability is flagged as false and no catalyst headlines were retrieved. Vega narrative is also suppressed by the code, so the diagnosis should stay coarse and anchored to the modeled spot move rather than any surface interpretation.

---

## 2. Observation Lock

* **As-of**: `2026-12-03` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 3.6%)
* **IV move**: -0.02 vol pts vs noise band ±0.23 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-02`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$157.5000`
* **Model ΔP (engine)**: `+$157.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$157.7529`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.2529` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.2%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$164.9116` | +104.7% | Stock moved from $350.95 to $346.85 (-4.1000) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$12.6676` | -8.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$7.2538` | -4.6% | IV moved +0.15 vol pts (21.06% → 21.22%) |
| **Theta decay (Δt · Theta)** | `+$12.7627` | +8.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.2529` | -0.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$157.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.2529` (0.2% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.2521`
* Combined: `+$0.2521` | Residual after: `-$0.5050`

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
* Layer A: the remaining gap can still come from higher-order truncation or quote noise, but the model fit is already tight.
* Layer B: no headline-backed catalyst was available; verify whether any later tape or company-specific news appears before reading the move as news-driven.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-03` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$57.0000` (-37.3%)
* **Model ΔP**: `-$57.0000`
* **Primary drivers**: **Delta PnL** (-135.9%) and **Vega PnL** (+39.9%) and **Gamma PnL** (+26.5%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The revaluation is dominated by the underlying share move, which pushed the call lower as delta exposure was the main modeled driver. Gamma and vega partially offset the decline, while theta also detracted, leaving a small unexplained remainder consistent with second-order effects and path truncation rather than a separate catalyst. Early exercise is not a meaningful factor here because the American premium is negligible versus the European cross-check. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The attribution is internally consistent and the model/mark calibration is clean, but observation reliability is flagged false and the residual is medium-sized relative to the run. There are no retrieved headlines, and the search was locked, so the diagnosis rests on the blotter rather than an external event explanation.

---

## 2. Observation Lock

* **As-of**: `2026-12-03` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 27.1%)
* **IV move**: +1.88 vol pts vs noise band ±0.96 pts (exceeds noise band)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-02`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$57.0000`
* **Model ΔP (engine)**: `-$57.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$52.8490`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$4.1510` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (7.3%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$77.4355` | -135.9% | Stock moved from $325.10 to $320.91 (-4.1900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$15.1121` | +26.5% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$22.7381` | +39.9% | IV moved +1.25 vol pts (22.76% → 24.01%) |
| **Theta decay (Δt · Theta)** | `-$13.2636` | -23.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$4.1510` | -7.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$57.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$4.1510` (7.3% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$5.2931` | other second-order: `+$0.5024`
* Combined: `-$4.7906` | Residual after: `+$0.6396`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$13.2644`
* **spot**: `-$59.9964`
* **vol**: `+$16.2589`
* **rate**: `-$0.0032`
* Step sum: `-$57.0051` | Model ΔP: `-$57.0000` | Audit residual: `+$0.0051`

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
* Watch whether the spot move continues to dominate the modeled attribution, since higher-order convexity can still bend the next revaluation when the underlying keeps moving.
* Verify that the quoted surface and marks remain stable, because with no retrieved headlines the remaining gap is more likely truncation or re-mark noise than a new catalyst.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-03` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$317.5000` (+24.9%)
* **Model ΔP**: `+$391.5459`
* **Primary drivers**: **Delta PnL** (+91.1%) and **Vega PnL** (+9.8%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The modeled move is led by the put's directional exposure to the stock decline, with gamma adding a smaller convexity lift and theta a modest drag. However, the attribution does not fully explain this move and the run flags a terminal break, so the story needs human review rather than a fully closed-form catalyst explanation. With no relevant headlines retrieved and observation locked, there is no supported Layer B catalyst to attach to the residual. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is limited by the observation lock, the noted calibration limitations, and the terminal unexplained break. The dominant modeled driver is clear, but a meaningful part of the model price change remains unexplained and no headline evidence is available to confirm a separate catalyst.

---

## 2. Observation Lock

* **As-of**: `2026-12-03` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 8.7%)
* **IV move**: +2.47 vol pts vs noise band ±7.03 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-02`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$317.5000`
* **Model ΔP (engine)**: `+$391.5459`
* **Model vs Mark gap**: `+$74.0459` (+18.9% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$402.2458`

* **Method residual (ε_method)**: `-$10.6999` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$74.0459` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (2.7%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$356.8054` | +91.1% | Stock moved from $325.10 to $320.91 (-4.1900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$15.6487` | +4.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$38.4975` | +9.8% | IV moved +2.47 vol pts (20.24% → 22.71%) |
| **Theta decay (Δt · Theta)** | `-$8.7057` | -2.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$10.6999` | -2.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$391.5459** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$10.6999` (2.7% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$13.0346` | other second-order: `+$2.9041`
* Combined: `-$10.1305` | Residual after: `-$0.5694`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$8.7020`
* **spot**: `+$374.3407`
* **vol**: `+$25.9088`
* **rate**: `+$0.0143`
* Step sum: `+$391.5619` | Model ΔP: `+$391.5459` | Audit residual: `-$0.0161`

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
* Layer A remains the directional spot move, but the unexplained gap means higher-order effects, quote noise, or calibration limits may still be distorting the attribution.
* No Layer B mechanism is confirmed by the tape; keep watching for any later-confirmed catalyst or market microstructure detail that would explain the unresolved break.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-03` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$0.5000` (+0.2%)
* **Model ΔP**: `-$0.5000`
* **Primary drivers**: **Vega PnL** (-51.0%) and **Theta decay** (+38.5%) and **Delta PnL** (+9.5%).
* **Verdict**: The position was driven primarily by a modeled rise in implied volatility, which outweighed the smaller spot move and left the full revaluation lower for the day. Theta helped offset part of that move, while the residual is consistent with normal higher-order effects and model truncation rather than a separate catalyst. No relevant headlines were retrieved, so there is no Layer B event story to attach to the tape.
* **Confidence**: **Medium** — Confidence is medium because the feed is calibrated and observation is reliable, but the residual band is high and there are no relevant headlines to validate a market catalyst. The Greek decomposition points clearly to the modeled Vega line as the dominant driver, with the remainder explained by offsetting carry and small spot movement.

---

## 2. Observation Lock

* **As-of**: `2026-12-03` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.4%)
* **IV move**: +0.35 vol pts vs noise band ±0.04 pts (exceeds noise band)
* **Prior observation**: `2026-12-02`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$0.5000`
* **Model ΔP (engine)**: `-$0.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$0.7555`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.2555` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (51.1%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$2.3677` | +9.5% | Stock moved from $738.86 to $739.18 (+0.3200) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$0.0112` | -0.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$12.7432` | -51.0% | IV moved +0.36 vol pts (25.16% → 25.51%) |
| **Theta decay (Δt · Theta)** | `+$9.6311` | +38.5% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.2555` | +1.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$0.5000** | **-2.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.2555` (51.1% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.0826` | Volga PnL: `-$0.1796`
* Combined: `-$0.0969` | Residual after: `+$0.3525`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$9.6297`
* **spot**: `+$2.2918`
* **vol**: `-$12.4217`
* **rate**: `-$0.0126`
* Step sum: `-$0.5128` | Model ΔP: `-$0.5000` | Audit residual: `+$0.0128`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* Higher-order convexity and Taylor truncation can still distort the attribution when the residual band is elevated, so the full revaluation remains the better read than any single Greek line.
* No catalyst evidence was retrieved, so verify whether the implied volatility move reflects surface repricing rather than a news-driven shock.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.86 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-03` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$33.0000` (+1.3%)
* **Model ΔP**: `+$33.0000`
* **Primary drivers**: **Vega PnL** (+106.5%) and **Theta decay** (-69.2%) and **Delta PnL** (+63.9%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-03` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 2.0%)
* **IV move**: +0.17 vol pts vs noise band ±0.27 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-02`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$33.0000`
* **Model ΔP (engine)**: `+$33.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$33.4466`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.4466` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.4%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$21.0733` | +63.9% | Stock moved from $738.86 to $739.18 (+0.3200) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0452` | +0.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$35.1577` | +106.5% | IV moved +0.37 vol pts (16.24% → 16.62%) |
| **Theta decay (Δt · Theta)** | `-$22.8296` | -69.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.4466` | -1.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$33.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.4466` (1.4% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$0.0456`
* Combined: `-$0.0456` | Residual after: `-$0.4010`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `+$0.3200` vs next cash dividend `+$1.8890` (gap `+$2.2090`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$25.7450` vs `+$26.3876` (gap `-$0.6426`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.0000` — not material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.6434`
* **Dividend coverage** (dividend / time value): `0.16` — carry/theta case, not an early-exercise case
* **Vol (Taylor Vega PnL)**: `+$35.1577`
* **Residual (Taylor ε)**: `-$0.4466`
* _Overlay only — not a trading edge. LSM/Heston stay diagnostic-only._

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small
  * `american_dividend_exercise_check` — budget exhausted or lower priority

---

## 6. Root-Cause Market Intelligence

_Observation unreliable — event linkage suppressed; reconcile marks before catalyst stories._


---

## 7. Risk Watchlist

* No action needed; move is within theta/carry tolerance.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.16 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-03` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$72.5000` (-11.3%)
* **Model ΔP**: `-$72.5000`
* **Primary drivers**: **Vega PnL** (-65.1%) and **Delta PnL** (-46.8%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The modeled move is led by the option’s sensitivity to the sharp implied-volatility reset, with spot lower and only a small secondary contribution from delta while gamma and theta remain minor. Because the observation is locked and no relevant headlines were retrieved, the run should be read as a model revaluation dominated by implied volatility rather than a news-linked catalyst. Early exercise remains economically relevant here, so the American framework and dividend schedule are part of the pricing context, but they do not replace the main vega-driven diagnosis. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Medium** — Confidence is tempered by the observation lock, the absence of retrieved headlines, and the fact that the toolchain flags the residual as medium. The vega story is supported by the blotter, but the guidance also says to suppress a stronger narrative when observation reliability is weak.

---

## 2. Observation Lock

* **As-of**: `2026-12-03` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 11.5%)
* **IV move**: -15.87 vol pts vs noise band ±20.82 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-02`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$72.5000`
* **Model ΔP (engine)**: `-$72.5000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$82.8806`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$10.3806` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (14.3%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$33.9481` | -46.8% | Stock moved from $47.82 to $47.43 (-0.3900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.2699` | +0.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$47.1696` | -65.1% | IV moved -13.90 vol pts (38.24% → 24.34%) |
| **Theta decay (Δt · Theta)** | `-$2.0327` | -2.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$10.3806` | +14.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$72.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$10.3806` (14.3% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$1.9336` | Volga PnL: `+$5.2049`
* Combined: `+$3.2713` | Residual after: `+$7.1093`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$2.0333`
* **spot**: `-$33.7708`
* **vol**: `-$36.6954`
* **rate**: `-$0.0076`
* Step sum: `-$72.5070` | Model ΔP: `-$72.5000` | Audit residual: `+$0.0070`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* Watch whether the residual stays within the expected truncation band as the surface and path reprice are refreshed.
* Verify the dividend and early-exercise boundary remain consistent with the American pricing context, since that can shift the model around expiry.
* **Assignment watch**: ex-div `2027-01-07` — Dividend coverage 2.89 (dividend $0.7080 vs time value $0.2450); ex-div is 35d out, expiry 43d out — early exercise is economically relevant.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0723 | level_proxy(t) = 0.2160
* Δskew = +0.0018 | Δlevel = +0.0026
* Put 655 delta=-0.0739 | Call 725 delta=0.6591
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.


## Errors

- **plug_deep_otm** (PLUG): RuntimeError: Data break: T-1 calibrated IV ~= quote-source IV failed. PLUG 4C 2026-12-18 mark 0.0200 on 2026-12-02 at spot 1.22 calibrates to 314.86% vol; the quote source reads 250.00% (+64.85 vol pts). A mark and a spot taken at different times produce this gap. No correction applied; nothing was narrated. This is a data problem, not an unexplained market move.
