# Live book run — 2026-12-18

Run `2026-12-18-1797646800`. 3/8 legs diagnosed, 3 settled at expiry, 2 failed. `legs_narrated=3` `legs_silent=0` `llm_calls=3`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-18` | **Positions**: 3 | **Tickers**: AAPL, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `+$475.5000`
* **Total Model PnL**: `+$500.7569`
* **Aggregate model vs mark gap**: `+$25.2569`
* **Settled at expiry**: `-$397.5000` across 3 leg(s), not in the totals above (see Settled at expiry)

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `AAPL 335C 2027-01-15` | `+$410.0000` |
| 2 | `VZ 42C 2027-01-15` | `+$152.7569` |
| 3 | `AAPL 360C 2027-01-15` | `-$62.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$457.9261` |
| Gamma | `+$47.9258` |
| Vega | `-$2.5481` |
| Theta | `-$12.8631` |
| Residual | `+$10.3163` |

### Notable underlyings

* **AAPL**: `+$348.0000` aggregate option PnL
* **VZ**: `+$152.7569` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-18` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$410.0000` (+65.1%)
* **Model ΔP**: `+$410.0000`
* **Primary drivers**: **Delta PnL** (+92.0%) and **Gamma PnL** (+18.0%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-18` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 6.7%)
* **IV move**: +0.11 vol pts vs noise band ±0.96 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-17`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$410.0000`
* **Model ΔP (engine)**: `+$410.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$410.8411`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.8411` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.2%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$377.1920` | +92.0% | Stock moved from $328.73 to $337.76 (+9.0300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$73.8710` | +18.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$24.1938` | -5.9% | IV moved -0.67 vol pts (23.25% → 22.58%) |
| **Theta decay (Δt · Theta)** | `-$16.0281` | -3.9% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.8411` | -0.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$410.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.8411` (0.2% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$1.7324`
* Combined: `-$1.7324` | Residual after: `+$0.8913`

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

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-18` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$62.0000` (+91.2%)
* **Model ΔP**: `-$62.0000`
* **Primary drivers**: **Delta PnL** (-113.2%) and **Gamma PnL** (-48.1%) and **Vega PnL** (+34.9%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-18` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 15.4%)
* **IV move**: -1.56 vol pts vs noise band ±0.48 pts (exceeds noise band)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-17`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$62.0000`
* **Model ΔP (engine)**: `-$62.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$73.1639`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$11.1639` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (18.0%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$70.1736` | -113.2% | Stock moved from $328.73 to $337.76 (+9.0300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$29.8277` | -48.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$21.6457` | +34.9% | IV moved -1.61 vol pts (21.45% → 19.85%) |
| **Theta decay (Δt · Theta)** | `+$5.1917` | +8.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$11.1639` | +18.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$62.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$11.1639` (18.0% of |model|)
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.43).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `+$15.1544` | Volga PnL: `-$1.6218`
* Combined: `+$13.5326` | Residual after: `-$2.3687`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$5.1895`
* **spot**: `-$102.2933`
* **vol**: `+$35.1195`
* **rate**: `-$0.0354`
* Step sum: `-$62.0198` | Model ΔP: `-$62.0000` | Audit residual: `+$0.0198`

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

### Position 3 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-18` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$127.5000` (+22.6%)
* **Model ΔP**: `+$152.7569`
* **Primary drivers**: **Delta PnL** (+98.8%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position gained value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-18` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 12.2%)
* **IV move**: +0.00 vol pts vs noise band ±42.07 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-17`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$127.5000`
* **Model ΔP (engine)**: `+$152.7569`
* **Model vs Mark gap**: `+$25.2569` (+16.5% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$152.7633`

* **Method residual (ε_method)**: `-$0.0065` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$25.2569` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$150.9077` | +98.8% | Stock moved from $48.47 to $50.11 (+1.6400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$3.8824` | +2.5% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$0.0000` | +0.0% | IV moved +0.00 vol pts (41.41% → 41.41%) |
| **Theta decay (Δt · Theta)** | `-$2.0267` | -1.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0065` | -0.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$152.7569** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0065` (0.0% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* 
* Combined: `+$0.0000` | Residual after: `-$0.0065`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$2.0256`
* **spot**: `+$154.7825`
* **vol**: `+$0.0000`
* **rate**: `+$0.0231`
* Step sum: `+$152.7800` | Model ΔP: `+$152.7569` | Audit residual: `-$0.0231`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `+$1.6400` vs next cash dividend `+$0.7080` (gap `+$2.3480`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$8.2993` vs `+$8.1675` (gap `+$0.1318`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.5756` — material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.4442`
* **Dividend coverage** (dividend / time value): `3.74` — early exercise is economically relevant
* **Vol (Taylor Vega PnL)**: `+$0.0000`
* **Residual (Taylor ε)**: `-$0.0065`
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
* **Gamma dynamics**: Large spot move detected; convexity (Gamma) contributes more to the move than usual, so the linear Delta term understates it.
* **Ex-dividend window (2027-01-08)**: ITM positions carry early-exercise (assignment) risk around the ex-dividend date.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 3.74 (dividend $0.7080 vs time value $0.1893); ex-div is 21d out, expiry 28d out — early exercise is economically relevant.

---

## Settled at expiry

| Contract | Outcome | Settlement | PnL ($) |
| :--- | :--- | ---: | ---: |
| `JPM 340C 2026-12-18` | expired worthless | 0.0000 | `-$1.0000` |
| `JPM 340P 2026-12-18` | exercised | 35.7700 | `-$395.5000` |
| `PLUG 4C 2026-12-18` | expired worthless | 0.0000 | `-$1.0000` |

### Settled — `JPM 340C 2026-12-18`

`JPM 340C 2026-12-18` expired at the 2026-12-18 close (spot 304.23) and settles at intrinsic value, 0.0000 per option. No model, vol or news search is involved.

Prior mark: 0.0100 on 2026-12-17 (spot 300.90).

| Component | Per option | Position ($) |
| :--- | ---: | ---: |
| Intrinsic change from spot | `+$0.0000` | `+$0.0000` |
| Time value released | `-$0.0100` | `-$1.0000` |
| **Settlement PnL** | `-$0.0100` | `-$1.0000` |

* Expires worthless: no exercise, no stock delivery.

### Settled — `JPM 340P 2026-12-18`

`JPM 340P 2026-12-18` expired at the 2026-12-18 close (spot 304.23) and settles at intrinsic value, 35.7700 per option. No model, vol or news search is involved.

Prior mark: 39.7250 on 2026-12-17 (spot 300.90).

| Component | Per option | Position ($) |
| :--- | ---: | ---: |
| Intrinsic change from spot | `-$3.3300` | `-$333.0006` |
| Time value released | `-$0.6250` | `-$62.4994` |
| **Settlement PnL** | `-$3.9550` | `-$395.5000` |

* Exercised: the position sells 100 shares at 340. This report does not track the resulting stock position.

### Settled — `PLUG 4C 2026-12-18`

`PLUG 4C 2026-12-18` expired at the 2026-12-18 close (spot 1.13) and settles at intrinsic value, 0.0000 per option. No model, vol or news search is involved.

Prior mark: 0.0100 on 2026-12-17 (spot 1.07).

| Component | Per option | Position ($) |
| :--- | ---: | ---: |
| Intrinsic change from spot | `+$0.0000` | `+$0.0000` |
| Time value released | `-$0.0100` | `-$1.0000` |
| **Settlement PnL** | `-$0.0100` | `-$1.0000` |

* Expires worthless: no exercise, no stock delivery.


## Rolls

- **jpm_straddle_call**: `JPM 340C 2026-12-18` settled at the 2026-12-18 close. Rolled into `JPM 305C 2027-02-19` at the 2026-12-18 close (spot 304.23, mark 12.8750); its PnL starts with the next run.
- **jpm_straddle_put**: `JPM 340P 2026-12-18` settled at the 2026-12-18 close. Rolled into `JPM 305P 2027-02-19` at the 2026-12-18 close (spot 304.23, mark 12.8250); its PnL starts with the next run.
- **plug_deep_otm**: `PLUG 4C 2026-12-18` settled at the 2026-12-18 close. Rolled into `PLUG 2C 2027-03-19` at the 2026-12-18 close (spot 1.13, mark 0.0500); its PnL starts with the next run.


## Errors

- **spy_reversal_put** (SPY): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **spy_reversal_call** (SPY): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
