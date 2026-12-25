# Live book run — 2026-12-24

Run `2026-12-24-1798165628`. 4/8 legs diagnosed, 0 settled at expiry, 4 failed. `legs_narrated=4` `legs_silent=0` `llm_calls=4`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-24` | **Positions**: 4 | **Tickers**: JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `+$323.0000`
* **Total Model PnL**: `+$325.8184`
* **Aggregate model vs mark gap**: `+$2.8184`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `JPM 305C 2027-02-19` | `+$197.5000` |
| 2 | `VZ 42C 2027-01-15` | `+$80.3184` |
| 3 | `SPY 655P 2027-01-15` | `+$50.5000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$358.7924` |
| Gamma | `-$2.6730` |
| Vega | `-$15.3398` |
| Theta | `-$12.3462` |
| Residual | `-$2.6150` |

### Notable underlyings

* **JPM**: `+$197.5000` aggregate option PnL
* **VZ**: `+$80.3184` aggregate option PnL
* **SPY**: `+$50.5000` aggregate option PnL

---

## Position Detail

### Position 1 — `JPM 305C 2027-02-19`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 305C 2027-02-19`  
**Analysis Date**: `2026-12-24` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$197.5000` (+13.9%)
* **Model ΔP**: `+$197.5000`
* **Primary drivers**: **Delta PnL** (+113.0%) and **Theta decay** (-12.8%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-24` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 4.0%)
* **IV move**: -0.57 vol pts vs noise band ±0.69 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-22`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$197.5000`
* **Model ΔP (engine)**: `+$197.5000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$197.4737`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.0263` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$223.2126` | +113.0% | Stock moved from $307.50 to $311.50 (+4.0000) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$9.9034` | +5.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$10.3090` | -5.2% | IV moved -0.21 vol pts (25.90% → 25.68%) |
| **Theta decay (Δt · Theta)** | `-$25.3334` | -12.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.0263` | +0.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$197.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.0263` (0.0% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.0913`
* Combined: `+$0.0913` | Residual after: `-$0.0650`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `+$4.0000` vs next cash dividend `+$1.6500` (gap `+$5.6500`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$16.1750` vs `+$16.5164` (gap `-$0.3414`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.0000` — not material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.3420`
* **Dividend coverage** (dividend / time value): `0.17` — carry/theta case, not an early-exercise case
* **Vol (Taylor Vega PnL)**: `-$10.3090`
* **Residual (Taylor ε)**: `+$0.0263`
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
* **Assignment watch**: ex-div `2027-01-06` — Dividend coverage 0.17 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 2 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-24` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$50.5000` (-54.3%)
* **Model ΔP**: `+$50.5000`
* **Primary drivers**: **Delta PnL** (+104.9%) and **Theta decay** (+36.3%) and **Gamma PnL** (-26.5%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-24` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid -2.4%)
* **IV move**: +0.21 vol pts vs noise band ±-0.05 pts (exceeds noise band)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-22`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$50.5000`
* **Model ΔP (engine)**: `+$50.5000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$53.3192`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$2.8192` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (5.6%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$52.9749` | +104.9% | Stock moved from $728.70 to $740.23 (+11.5300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$13.3798` | -26.5% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$4.6123` | -9.1% | IV moved +0.26 vol pts (25.66% → 25.91%) |
| **Theta decay (Δt · Theta)** | `+$18.3363` | +36.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$2.8192` | -5.6% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$50.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$2.8192` (5.6% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$1.6606` | other second-order: `-$0.0631`
* Combined: `+$1.5975` | Residual after: `-$4.4167`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$18.0021`
* **spot**: `+$35.0376`
* **vol**: `-$2.5397`
* Step sum: `+$50.5000` | Model ΔP: `+$50.5000` | Audit residual: `+$0.0000`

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

### Position 3 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-24` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$77.5000` (+9.2%)
* **Model ΔP**: `+$80.3184`
* **Primary drivers**: **Delta PnL** (+102.3%) and **Theta decay** (-6.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-24` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 4.3%)
* **IV move**: +1.56 vol pts vs noise band ±17.14 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-22`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$77.5000`
* **Model ΔP (engine)**: `+$80.3184`
* **Model vs Mark gap**: `+$2.8184` (+3.5% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$80.2943`

* **Method residual (ε_method)**: `+$0.0242` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$2.8184` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.0%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$82.1259` | +102.3% | Stock moved from $50.41 to $51.29 (+0.8800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.7938` | +1.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$2.4882` | +3.1% | IV moved +1.56 vol pts (54.59% → 56.15%) |
| **Theta decay (Δt · Theta)** | `-$5.1136` | -6.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.0242` | +0.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$80.3184** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.0242` (0.0% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$0.3877`
* Combined: `-$0.3877` | Residual after: `+$0.4119`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `+$0.8800` vs next cash dividend `+$0.7080` (gap `+$1.5880`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$9.4907` vs `+$9.4316` (gap `+$0.0591`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.5381` — material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.4793`
* **Dividend coverage** (dividend / time value): `3.53` — early exercise is economically relevant
* **Vol (Taylor Vega PnL)**: `+$2.4882`
* **Residual (Taylor ε)**: `+$0.0242`
* _Overlay only — not a trading edge. LSM/Heston stay diagnostic-only._

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `american_dividend_exercise_check`
* **Skipped candidates**:
  * `compare_to_official` — american check outranks model-risk cross-check

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV nois
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Ex-dividend window (2027-01-08)**: ITM positions carry early-exercise (assignment) risk around the ex-dividend date.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 3.53 (dividend $0.7080 vs time value $0.2007); ex-div is 15d out, expiry 22d out — early exercise is economically relevant.

---

### Position 4 — `PLUG 2C 2027-03-19`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 2C 2027-03-19`  
**Analysis Date**: `2026-12-24` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$2.5000` (-35.7%)
* **Model ΔP**: `-$2.5000`
* **Primary drivers**: **Vega PnL** (-116.3%) and **Delta PnL** (+19.2%) and **Theta decay** (-9.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Vega / implied volatility. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-24` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 22.2%)
* **IV move**: -17.97 vol pts vs noise band ±3.51 pts (exceeds noise band)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-22`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$2.5000`
* **Model ΔP (engine)**: `-$2.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$2.6537`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.1537` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (6.1%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$0.4789` | +19.2% | Stock moved from $1.09 to $1.11 (+0.0200) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0096` | +0.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$2.9067` | -116.3% | IV moved -17.59 vol pts (121.61% → 104.02%) |
| **Theta decay (Δt · Theta)** | `-$0.2355` | -9.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.1537` | +6.1% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$2.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.1537` (6.1% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.1159` | Volga PnL: `+$0.1897`
* Combined: `+$0.0738` | Residual after: `+$0.0799`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.2355`
* **spot**: `+$0.4789`
* **vol**: `-$2.7434`
* Step sum: `-$2.5000` | Model ΔP: `-$2.5000` | Audit residual: `+$0.0000`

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
* **Vega risk**: If IV was the main driver, it is exposed to post-event crush (e.g., an earnings release or Fed decision); watch implied volatility around scheduled catalysts.

---


## Errors

- **aapl_vertical_long** (AAPL): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **aapl_vertical_short** (AAPL): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **jpm_straddle_put** (JPM): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **spy_reversal_call** (SPY): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
