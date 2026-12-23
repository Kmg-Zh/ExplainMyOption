# Live book run — 2026-12-22

Run `2026-12-22-1797992103`. 8/8 legs diagnosed, 0 settled at expiry, 0 failed. `legs_narrated=7` `legs_silent=1` `llm_calls=7`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-22` | **Positions**: 8 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `-$13.0000`
* **Total Model PnL**: `-$47.1819`
* **Aggregate model vs mark gap**: `-$34.1819`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `JPM 305P 2027-02-19` | `-$162.5000` |
| 2 | `JPM 305C 2027-02-19` | `+$132.5000` |
| 3 | `SPY 655P 2027-01-15` | `+$23.5000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$26.0178` |
| Gamma | `+$6.1879` |
| Vega | `+$51.8172` |
| Theta | `-$134.3192` |
| Residual | `+$3.1145` |

### Notable underlyings

* **AAPL**: `-$38.5000` aggregate option PnL
* **JPM**: `-$30.0000` aggregate option PnL
* **VZ**: `+$15.8181` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-22` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$17.5000` (-1.4%)
* **Model ΔP**: `-$17.5000`
* **Primary drivers**: **Delta PnL** (-39.3%) and **Vega PnL** (+38.8%) and **Theta decay** (-21.1%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-22` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 5.3%)
* **IV move**: +1.26 vol pts vs noise band ±1.01 pts (exceeds noise band)
* **Prior observation**: `2026-12-21`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$17.5000`
* **Model ΔP (engine)**: `-$17.5000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$17.0683`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.4317` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (2.5%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$31.3827` | -39.3% | Stock moved from $342.01 to $341.54 (-0.4700) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.2025` | +0.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$30.9776` | +38.8% | IV moved +0.95 vol pts (22.12% → 23.08%) |
| **Theta decay (Δt · Theta)** | `-$16.8657` | -21.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.4317` | -0.5% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$17.5000** | **-21.9%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.4317` (2.5% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.2576` | other second-order: `+$0.0817`
* Combined: `+$0.3393` | Residual after: `-$0.7710`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Theta / carry**._

_No corroborating headlines retrieved for this window._

---

## 7. Risk Watchlist

* No action needed; move is within theta/carry tolerance.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-22` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$21.0000` (+16.2%)
* **Model ΔP**: `-$21.0000`
* **Primary drivers**: **Delta PnL** (-51.9%) and **Theta decay** (+30.7%) and **Gamma PnL** (-8.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-22` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 10.6%)
* **IV move**: -0.23 vol pts vs noise band ±0.36 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-18`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$21.0000`
* **Model ΔP (engine)**: `-$21.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$28.1748`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$7.1748` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (34.2%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$53.1685` | -51.9% | Stock moved from $337.76 to $341.54 (+3.7800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$8.5948` | -8.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$2.0993` | +2.0% | IV moved -0.10 vol pts (19.84% → 19.74%) |
| **Theta decay (Δt · Theta)** | `+$31.4893` | +30.7% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$7.1748` | +7.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$21.0000** | **-20.5%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$7.1748` (34.2% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.4506` | other second-order: `-$0.0058`
* Combined: `+$0.4448` | Residual after: `+$6.7300`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$30.9840`
* **spot**: `-$54.1923`
* **vol**: `+$2.2132`
* **rate**: `-$0.1467`
* Step sum: `-$21.1417` | Model ΔP: `-$21.0000` | Audit residual: `+$0.1417`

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
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).

---

### Position 3 — `JPM 305C 2027-02-19`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 305C 2027-02-19`  
**Analysis Date**: `2026-12-22` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$132.5000` (+10.3%)
* **Model ΔP**: `+$132.5000`
* **Primary drivers**: **Delta PnL** (+128.2%) and **Theta decay** (-36.6%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-22` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 7.0%)
* **IV move**: +0.31 vol pts vs noise band ±1.03 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-18`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$132.5000`
* **Model ΔP (engine)**: `+$132.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$133.8687`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$1.3687` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$169.8977` | +128.2% | Stock moved from $304.23 to $307.50 (+3.2700) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$6.5632` | +5.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$5.8378` | +4.4% | IV moved +0.12 vol pts (25.78% → 25.90%) |
| **Theta decay (Δt · Theta)** | `-$48.4299` | -36.6% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$1.3687` | -1.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$132.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$1.3687` (1.0% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.0096`
* Combined: `+$0.0096` | Residual after: `-$1.3783`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `+$3.2700` vs next cash dividend `+$1.6500` (gap `+$4.9200`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$14.2000` vs `+$14.4969` (gap `-$0.2969`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.0000` — not material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.2973`
* **Dividend coverage** (dividend / time value): `0.14` — carry/theta case, not an early-exercise case
* **Vol (Taylor Vega PnL)**: `+$5.8378`
* **Residual (Taylor ε)**: `-$1.3687`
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
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Ex-dividend window (2027-01-06)**: ITM positions carry early-exercise (assignment) risk around the ex-dividend date.
* **Assignment watch**: ex-div `2027-01-06` — Dividend coverage 0.14 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 4 — `JPM 305P 2027-02-19`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 305P 2027-02-19`  
**Analysis Date**: `2026-12-22` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$162.5000` (-12.7%)
* **Model ΔP**: `-$162.5000`
* **Primary drivers**: **Delta PnL** (-98.9%) and **Theta decay** (-21.0%) and **Vega PnL** (+16.7%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-22` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 5.4%)
* **IV move**: +0.10 vol pts vs noise band ±0.62 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-18`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$162.5000`
* **Model ΔP (engine)**: `-$162.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$160.6630`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$1.8370` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.1%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$160.7171` | -98.9% | Stock moved from $304.23 to $307.50 (+3.2700) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$7.0165` | +4.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$27.0988` | +16.7% | IV moved +0.54 vol pts (25.00% → 25.54%) |
| **Theta decay (Δt · Theta)** | `-$34.0611` | -21.0% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$1.8370` | -1.1% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$162.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$1.8370` (1.1% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.1124`
* Combined: `+$0.1124` | Residual after: `-$1.9495`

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
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Ex-dividend window (2027-01-06)**: ITM positions carry early-exercise (assignment) risk around the ex-dividend date.
* **Assignment watch**: ex-div `2027-01-06` — Dividend coverage 0.15 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-22` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$23.5000` (-20.2%)
* **Model ΔP**: `+$23.5000`
* **Primary drivers**: **Theta decay** (+157.7%) and **Vega PnL** (-96.4%) and **Delta PnL** (+30.2%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Theta / time decay. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-22` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 2.2%)
* **IV move**: +1.06 vol pts vs noise band ±0.06 pts (exceeds noise band)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-18`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$23.5000`
* **Model ΔP (engine)**: `+$23.5000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$21.2961`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$2.2039` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (9.4%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$7.0869` | +30.2% | Stock moved from $727.39 to $728.70 (+1.3100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$0.1901` | -0.8% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$22.6551` | -96.4% | IV moved +1.02 vol pts (24.63% → 25.66%) |
| **Theta decay (Δt · Theta)** | `+$37.0545` | +157.7% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$2.2039` | +9.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$23.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$2.2039` (9.4% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.8576` | Volga PnL: `-$1.1735`
* Combined: `-$0.3159` | Residual after: `+$2.5198`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$35.5996`
* **spot**: `+$5.3815`
* **vol**: `-$17.4491`
* **rate**: `+$0.0867`
* Step sum: `+$23.6186` | Model ΔP: `+$23.5000` | Audit residual: `-$0.1186`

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
* No dominant secondary driver; the Greeks reconcile with the move, subject to mark quality.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-22` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$20.0000` (-1.4%)
* **Model ΔP**: `-$20.0000`
* **Primary drivers**: **Theta decay** (-53.7%) and **Delta PnL** (+39.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Theta / time decay. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-22` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 3.4%)
* **IV move**: +0.29 vol pts vs noise band ±0.33 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-18`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$20.0000`
* **Model ΔP (engine)**: `-$20.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$16.8522`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$3.1478` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (15.7%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$73.7705` | +39.4% | Stock moved from $727.39 to $728.70 (+1.3100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$1.1090` | +0.6% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$8.7862` | +4.7% | IV moved +0.11 vol pts (15.12% → 15.23%) |
| **Theta decay (Δt · Theta)** | `-$100.5179` | -53.7% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$3.1478` | -1.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$20.0000** | **-10.7%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$3.1478` (15.7% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$0.0677`
* Combined: `-$0.0677` | Residual after: `-$3.0800`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$102.8976`
* **spot**: `+$74.9514`
* **vol**: `+$8.0827`
* **rate**: `+$1.0762`
* Step sum: `-$18.7874` | Model ΔP: `-$20.0000` | Audit residual: `-$1.2126`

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
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-22` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$50.0000` (+1.9%)
* **Model ΔP**: `+$15.8181`
* **Primary drivers**: **Delta PnL** (+133.5%) and **Vega PnL** (-18.7%) and **Theta decay** (-18.3%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-22` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 4.1%)
* **IV move**: -1.56 vol pts vs noise band ±10.99 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-21`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$50.0000`
* **Model ΔP (engine)**: `+$15.8181`
* **Model vs Mark gap**: `-$34.1819` (-216.1% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$15.3196`

* **Method residual (ε_method)**: `+$0.4986` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$34.1819` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (3.2%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$21.1191` | +133.5% | Stock moved from $50.18 to $50.41 (+0.2300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0600` | +0.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$2.9633` | -18.7% | IV moved -1.56 vol pts (56.15% → 54.59%) |
| **Theta decay (Δt · Theta)** | `-$2.8963` | -18.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.4986` | +3.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$15.8181** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.4986` (3.2% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.2084`
* Combined: `+$0.2084` | Residual after: `+$0.2902`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$2.8943`
* **spot**: `+$21.2827`
* **vol**: `-$2.5684`
* **rate**: `+$0.0494`
* Step sum: `+$15.8695` | Model ΔP: `+$15.8181` | Audit residual: `-$0.0514`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `+$0.2300` vs next cash dividend `+$0.7080` (gap `+$0.9380`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$8.6875` vs `+$8.6300` (gap `+$0.0575`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.5104` — material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.4532`
* **Dividend coverage** (dividend / time value): `2.55` — early exercise is economically relevant
* **Vol (Taylor Vega PnL)**: `-$2.9633`
* **Residual (Taylor ε)**: `+$0.4986`
* _Overlay only — not a trading edge. LSM/Heston stay diagnostic-only._

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `compare_to_official` — path_reprice selected for severity >10%
  * `american_dividend_exercise_check` — path_reprice outranks ex-div window
* **Playbook records** (selected by code for the narrator): `terminal-break` (`terminal_unexplained_break`)

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Escalate**: terminal unexplained break — pause model tuning; verify marks and data clock.
* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV nois
* **Terminal break**: diagnostic budget exhausted with a large unexplained residual; the story is not reliable and needs human review.
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Ex-dividend window (2027-01-08)**: ITM positions carry early-exercise (assignment) risk around the ex-dividend date.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 2.55 (dividend $0.7080 vs time value $0.2775); ex-div is 17d out, expiry 24d out — early exercise is economically relevant.

---

### Position 8 — `PLUG 2C 2027-03-19`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 2C 2027-03-19`  
**Analysis Date**: `2026-12-22` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$2.0000` (+40.0%)
* **Model ΔP**: `+$2.0000`
* **Primary drivers**: **Vega PnL** (+131.8%) and **Delta PnL** (-29.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Vega / implied volatility. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-22` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 57.1%)
* **IV move**: +17.19 vol pts vs noise band ±12.10 pts (exceeds noise band)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-21`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$2.0000`
* **Model ΔP (engine)**: `+$2.0000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$1.9775`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.0225` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.1%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.5881` | -29.4% | Stock moved from $1.12 to $1.09 (-0.0300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0217` | +1.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$2.6359` | +131.8% | IV moved +17.33 vol pts (104.28% → 121.61%) |
| **Theta decay (Δt · Theta)** | `-$0.0921` | -4.6% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.0225` | +1.1% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$2.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.0225` (1.1% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.1874` | Volga PnL: `+$0.2505`
* Combined: `+$0.0631` | Residual after: `-$0.0406`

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
* **Vega risk**: If IV was the main driver, it is exposed to post-event crush (e.g., an earnings release or Fed decision); watch implied volatility around scheduled catalysts.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0859 | level_proxy(t) = 0.2101
* Δskew = +0.0077 | Δlevel = +0.0068
* Put 655 delta=-0.0459 | Call 725 delta=0.5810
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.
