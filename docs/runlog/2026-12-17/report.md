# Live book run — 2026-12-17

Run `2026-12-17-1797560583`. 6/8 legs diagnosed, 0 settled at expiry, 2 failed. `legs_narrated=5` `legs_silent=1` `llm_calls=5`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-17` | **Positions**: 6 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `-$182.0000`
* **Total Model PnL**: `-$359.7752`
* **Aggregate model vs mark gap**: `-$177.7752`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `JPM 340P 2026-12-18` | `-$779.2522` |
| 2 | `SPY 655P 2027-01-15` | `+$356.0000` |
| 3 | `AAPL 360C 2027-01-15` | `+$78.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `-$167.6608` |
| Gamma | `-$112.3507` |
| Vega | `+$296.5131` |
| Theta | `-$72.5620` |
| Residual | `-$303.7148` |

### Notable underlyings

* **JPM**: `-$780.2522` aggregate option PnL
* **SPY**: `+$356.0000` aggregate option PnL
* **AAPL**: `+$78.0000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-17` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$78.0000` (-53.4%)
* **Model ΔP**: `+$78.0000`
* **Primary drivers**: **Delta PnL** (+68.1%) and **Theta decay** (+30.4%) and **Vega PnL** (+26.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-17` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 20.6%)
* **IV move**: -0.85 vol pts vs noise band ±0.52 pts (exceeds noise band)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-14`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$78.0000`
* **Model ΔP (engine)**: `+$78.0000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$89.8055`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$11.8055` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (15.1%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$53.0863` | +68.1% | Stock moved from $332.67 to $328.73 (-3.9400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$7.6211` | -9.8% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$20.5912` | +26.4% | IV moved -0.96 vol pts (22.42% → 21.45%) |
| **Theta decay (Δt · Theta)** | `+$23.7492` | +30.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$11.8055` | -15.1% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$78.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$11.8055` (15.1% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$4.1152` | other second-order: `-$0.5307`
* Combined: `-$4.6459` | Residual after: `-$7.1596`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$23.5212`
* **spot**: `+$40.8543`
* **vol**: `+$13.5935`
* **rate**: `-$0.0336`
* Step sum: `+$77.9354` | Model ΔP: `+$78.0000` | Audit residual: `+$0.0646`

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
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).

---

### Position 2 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-17` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$1.0000` (-50.0%)
* **Model ΔP**: `-$1.0000`
* **Primary drivers**: **Vega PnL** (+34.8%) and **Theta decay** (-14.3%) and **Delta PnL** (+8.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Unexplained residual. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Low** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-17` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +27.73 vol pts vs noise band ±3.95 pts (exceeds noise band)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-14`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$1.0000`
* **Model ΔP (engine)**: `-$1.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$11.3660`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$12.3660` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (>1000%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$2.7929` | +8.4% | Stock moved from $294.09 to $300.90 (+6.8100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$1.7610` | +5.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$11.5753` | +34.8% | IV moved +31.03 vol pts (51.81% → 82.84%) |
| **Theta decay (Δt · Theta)** | `-$4.7633` | -14.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$12.3660` | -37.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$1.0000** | **-3.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$12.3660` (>1000% of |model|)
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.63).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `+$15.0951` | Volga PnL: `+$21.9281`
* Combined: `+$37.0232` | Residual after: `-$49.3892`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$1.9998`
* **spot**: `+$0.0006`
* **vol**: `+$0.9994`
* **rate**: `+$0.0000`
* Step sum: `-$0.9998` | Model ΔP: `-$1.0000` | Audit residual: `-$0.0002`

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
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).

---

### Position 3 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-17` | **Status**: Verified by QuantLib (fdm_local_vol)

---

## 1. Headline

* **Mark MTM PnL**: `-$605.0000` (-16.6%)
* **Model ΔP**: `-$779.2522`
* **Primary drivers**: **Delta PnL** (-80.3%) and **Vega PnL** (+31.4%) and **Theta decay** (-18.9%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-17` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 6.7%)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-14`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$605.0000`
* **Model ΔP (engine)**: `-$779.2522`
* **Model vs Mark gap**: `-$174.2522` (+22.4% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$516.1848`

* **Method residual (ε_method)**: `-$263.0674` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$174.2522` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (33.8%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$626.0412` | -80.3% | Stock moved from $294.09 to $300.90 (+6.8100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$11.9011` | +1.5% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$244.8757` | +31.4% | IV moved +53.27 vol pts (95.65% → 148.93%) |
| **Theta decay (Δt · Theta)** | `-$146.9204` | -18.9% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$263.0674` | -33.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$779.2522** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$263.0674` (33.8% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.02).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `+$88.9264` | Volga PnL: `+$145.2937`
* Combined: `+$234.2202` | Residual after: `-$497.2876`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$98.2928`
* **spot**: `-$680.9998`
* **vol**: `+$0.0000`
* **rate**: `+$0.0000`
* Step sum: `-$779.2925` | Model ΔP: `-$779.2522` | Audit residual: `+$0.0403`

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
* **Terminal break**: diagnostic budget exhausted with a large unexplained residual; the story is not reliable and needs human review.
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).

---

### Position 4 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-17` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$356.0000` (-61.8%)
* **Model ΔP**: `+$356.0000`
* **Primary drivers**: **Delta PnL** (+114.8%) and **Gamma PnL** (-33.3%) and **Theta decay** (+18.2%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-17` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 2.3%)
* **IV move**: -0.07 vol pts vs noise band ±0.08 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-14`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$356.0000`
* **Model ΔP (engine)**: `+$356.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$367.5708`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$11.5708` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (3.3%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$408.6693` | +114.8% | Stock moved from $697.43 to $719.14 (+21.7100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$118.4071` | -33.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$12.3781` | +3.5% | IV moved -0.22 vol pts (26.10% → 25.88%) |
| **Theta decay (Δt · Theta)** | `+$64.9305` | +18.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$11.5708` | -3.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$356.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$11.5708` (3.3% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$4.1180` | other second-order: `-$0.0397`
* Combined: `-$4.1577` | Residual after: `-$7.4131`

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
* **Gamma dynamics**: Large spot move detected; convexity (Gamma) contributes more to the move than usual, so the linear Delta term understates it.

---

### Position 5 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-17` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$10.0000` (-1.7%)
* **Model ΔP**: `-$11.4920`
* **Primary drivers**: **Delta PnL** (-55.7%) and **Theta decay** (-52.3%) and **Vega PnL** (+9.2%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-17` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 7.7%)
* **IV move**: +0.49 vol pts vs noise band ±12.93 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-14`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$10.0000`
* **Model ΔP (engine)**: `-$11.4920`
* **Model vs Mark gap**: `-$1.4920` (+13.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$11.3430`

* **Method residual (ε_method)**: `-$0.1490` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$1.4920` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.3%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$6.3962` | -55.7% | Stock moved from $48.54 to $48.47 (-0.0700) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0071` | +0.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$1.0609` | +9.2% | IV moved +0.49 vol pts (40.92% → 41.41%) |
| **Theta decay (Δt · Theta)** | `-$6.0149` | -52.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.1490` | -1.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$11.4920** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.1490` (1.3% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.0285`
* Combined: `+$0.0285` | Residual after: `-$0.1775`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$5.9562`
* **spot**: `-$6.4644`
* **vol**: `+$0.9335`
* **rate**: `+$0.0393`
* Step sum: `-$11.4478` | Model ΔP: `-$11.4920` | Audit residual: `-$0.0442`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `-$0.0700` vs next cash dividend `+$0.7080` (gap `+$0.6380`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$6.7715` vs `+$6.6693` (gap `+$0.1022`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.5154` — material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.4135`
* **Dividend coverage** (dividend / time value): `2.35` — early exercise is economically relevant
* **Vol (Taylor Vega PnL)**: `+$1.0609`
* **Residual (Taylor ε)**: `-$0.1490`
* _Overlay only — not a trading edge. LSM/Heston stay diagnostic-only._

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `compare_to_official` — path_reprice selected for severity >10%
  * `american_dividend_exercise_check` — path_reprice outranks ex-div window

---

## 6. Root-Cause Market Intelligence

_Observation unreliable — event linkage suppressed; reconcile marks before catalyst stories._


---

## 7. Risk Watchlist

* No action needed; move is within theta/carry tolerance.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 2.35 (dividend $0.7080 vs time value $0.3015); ex-div is 22d out, expiry 29d out — early exercise is economically relevant.

---

### Position 6 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-17` | **Status**: Verified by QuantLib (fdm_local_vol)

---

## 1. Headline

* **Mark MTM PnL**: `+$0.0000` (-100.0%)
* **Model ΔP**: `-$2.0310`
* **Primary drivers**: **Vega PnL** (+41.4%) and **Theta decay** (-24.3%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Vega / implied volatility. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Low** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-17` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-14`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$0.0000`
* **Model ΔP (engine)**: `-$2.0310`
* **Model vs Mark gap**: `-$2.0310` (+100.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$2.7251`

* **Method residual (ε_method)**: `-$4.7561` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$2.0310` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (234.2%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$0.2280` | +1.6% | Stock moved from $1.04 to $1.07 (+0.0300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0083` | +0.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$6.0319` | +41.4% | IV moved +387.50 vol pts (712.50% → 1100.00%) |
| **Theta decay (Δt · Theta)** | `-$3.5432` | -24.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$4.7561` | -32.6% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$2.0310** | **-13.9%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$4.7561` (234.2% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.04).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `+$0.5123` | Volga PnL: `+$5.1197`
* Combined: `+$5.6320` | Residual after: `-$10.3881`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$2.0310`
* **spot**: `+$0.0000`
* **vol**: `+$0.0000`
* **rate**: `+$0.0000`
* Step sum: `-$2.0310` | Model ΔP: `-$2.0310` | Audit residual: `-$0.0000`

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
* **Terminal break**: diagnostic budget exhausted with a large unexplained residual; the story is not reliable and needs human review.
* **Vega risk**: If IV was the main driver, it is exposed to post-event crush (e.g., an earnings release or Fed decision); watch implied volatility around scheduled catalysts.
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).

---


## Errors

- **aapl_vertical_long** (AAPL): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **spy_reversal_call** (SPY): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
