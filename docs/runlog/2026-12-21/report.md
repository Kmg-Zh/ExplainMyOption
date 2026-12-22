# Live book run — 2026-12-21

Run `2026-12-21-1797905851`. 3/8 legs diagnosed, 0 settled at expiry, 5 failed. `legs_narrated=3` `legs_silent=0` `llm_calls=3`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-21` | **Positions**: 3 | **Tickers**: AAPL, PLUG, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `+$225.0000`
* **Total Model PnL**: `+$222.9247`
* **Aggregate model vs mark gap**: `-$2.0753`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `AAPL 335C 2027-01-15` | `+$200.0000` |
| 2 | `VZ 42C 2027-01-15` | `+$22.9247` |
| 3 | `PLUG 2C 2027-03-19` | `+$0.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$254.5199` |
| Gamma | `+$16.6855` |
| Vega | `+$1.0651` |
| Theta | `-$55.1455` |
| Residual | `+$5.7996` |

### Notable underlyings

* **AAPL**: `+$200.0000` aggregate option PnL
* **VZ**: `+$22.9247` aggregate option PnL
* **PLUG**: `+$0.0000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-21` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$200.0000` (+19.2%)
* **Model ΔP**: `+$200.0000`
* **Primary drivers**: **Delta PnL** (+124.0%) and **Theta decay** (-25.3%) and **Gamma PnL** (+8.3%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-21` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 3.2%)
* **IV move**: -0.57 vol pts vs noise band ±0.62 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-18`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$200.0000`
* **Model ΔP (engine)**: `+$200.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$198.0169`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.9831` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$247.9939` | +124.0% | Stock moved from $337.76 to $342.01 (+4.2500) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$16.6790` | +8.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$16.0573` | -8.0% | IV moved -0.44 vol pts (22.58% → 22.14%) |
| **Theta decay (Δt · Theta)** | `-$50.5988` | -25.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.9831` | +1.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$200.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.9831` (1.0% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.5498`
* Combined: `+$0.5498` | Residual after: `+$1.4333`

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

---

### Position 2 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-21` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$25.0000` (+2.8%)
* **Model ΔP**: `+$22.9247`
* **Primary drivers**: **Vega PnL** (+72.6%) and **Delta PnL** (+29.3%) and **Theta decay** (-18.7%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Vega / implied volatility. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-21` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 13.1%)
* **IV move**: +14.75 vol pts vs noise band ±27.68 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-18`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$25.0000`
* **Model ΔP (engine)**: `+$22.9247`
* **Model vs Mark gap**: `-$2.0753` (-9.1% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$19.0947`

* **Method residual (ε_method)**: `+$3.8300` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$2.0753` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (16.7%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$6.7222` | +29.3% | Stock moved from $50.11 to $50.18 (+0.0700) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0041` | +0.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$16.6486` | +72.6% | IV moved +14.75 vol pts (41.41% → 56.15%) |
| **Theta decay (Δt · Theta)** | `-$4.2802` | -18.7% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$3.8300` | +16.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$22.9247** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$3.8300` (16.7% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.00).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `-$0.3571` | Volga PnL: `+$9.2240`
* Combined: `+$8.8670` | Residual after: `-$5.0369`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$4.1577`
* **spot**: `+$6.7893`
* **vol**: `+$20.2984`
* **rate**: `+$0.0247`
* Step sum: `+$22.9547` | Model ΔP: `+$22.9247` | Audit residual: `-$0.0301`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `+$0.0700` vs next cash dividend `+$0.7080` (gap `+$0.7780`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$8.5288` vs `+$8.4769` (gap `+$0.0519`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.4881` — material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.4365`
* **Dividend coverage** (dividend / time value): `2.03` — early exercise is economically relevant
* **Vol (Taylor Vega PnL)**: `+$16.6486`
* **Residual (Taylor ε)**: `+$3.8300`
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
* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Terminal break**: diagnostic budget exhausted with a large unexplained residual; the story is not reliable and needs human review.
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).
* **Ex-dividend window (2027-01-08)**: ITM positions carry early-exercise (assignment) risk around the ex-dividend date.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 2.03 (dividend $0.7080 vs time value $0.3488); ex-div is 18d out, expiry 25d out — early exercise is economically relevant.

---

### Position 3 — `PLUG 2C 2027-03-19`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 2C 2027-03-19`  
**Analysis Date**: `2026-12-21` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$0.0000` (+0.0%)
* **Model ΔP**: `+$0.0000`
* **Primary drivers**: **Vega PnL** (+49.7%) and **Theta decay** (-28.0%) and **Delta PnL** (-20.6%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Vega / implied volatility. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-21` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 40.0%)
* **IV move**: +3.12 vol pts vs noise band ±6.57 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-18`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$0.0000`
* **Model ΔP (engine)**: `+$0.0000`
* **Model vs Mark gap**: `+$0.0000`
* **Explained ΔP (Taylor ex-residual)**: `+$0.0135`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0135` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (>1000%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.1962` | -20.6% | Stock moved from $1.13 to $1.12 (-0.0100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0024` | +0.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$0.4738` | +49.7% | IV moved +3.03 vol pts (101.26% → 104.29%) |
| **Theta decay (Δt · Theta)** | `-$0.2665` | -28.0% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0135` | -1.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$0.0000** | **+0.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0135` (>1000% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.0112` | other second-order: `+$0.0081`
* Combined: `-$0.0031` | Residual after: `-$0.0103`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).

---


## Errors

- **aapl_vertical_short** (AAPL): RuntimeError: Failed to perform, curl: (28) Operation timed out after 529770 milliseconds with 0 bytes received. See https://curl.se/libcurl/c/libcurl-errors.html first for more details.
- **jpm_straddle_call** (JPM): RuntimeError: No comparable observation. JPM call was OK on t-1 and DAY_MISSING on 2026-12-21. A one-day attribution requires the same contract observed on both dates, so this run produces no attribution. This is a data coverage limitation, not an unexplained market move.
- **jpm_straddle_put** (JPM): RuntimeError: No comparable observation. JPM put was OK on t-1 and DAY_MISSING on 2026-12-21. A one-day attribution requires the same contract observed on both dates, so this run produces no attribution. This is a data coverage limitation, not an unexplained market move.
- **spy_reversal_put** (SPY): RuntimeError: No comparable observation. SPY put was OK on t-1 and DAY_MISSING on 2026-12-21. A one-day attribution requires the same contract observed on both dates, so this run produces no attribution. This is a data coverage limitation, not an unexplained market move.
- **spy_reversal_call** (SPY): RuntimeError: No comparable observation. SPY call was OK on t-1 and DAY_MISSING on 2026-12-21. A one-day attribution requires the same contract observed on both dates, so this run produces no attribution. This is a data coverage limitation, not an unexplained market move.
