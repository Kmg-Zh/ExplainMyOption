# Live book run — 2026-12-14

Run `2026-12-14-1797300906`. 2/8 legs diagnosed, 0 settled at expiry, 6 failed. `legs_narrated=2` `legs_silent=0` `llm_calls=2`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-14` | **Positions**: 2 | **Tickers**: JPM, PLUG

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `-$24.0000`
* **Total Model PnL**: `-$24.5125`
* **Aggregate model vs mark gap**: `-$0.5125`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `JPM 340C 2026-12-18` | `-$24.0000` |
| 2 | `PLUG 4C 2026-12-18` | `-$0.5125` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `-$31.2197` |
| Gamma | `+$15.9403` |
| Vega | `+$24.0618` |
| Theta | `-$29.6681` |
| Residual | `-$3.6269` |

### Notable underlyings

* **JPM**: `-$24.0000` aggregate option PnL
* **PLUG**: `-$0.5125` aggregate option PnL

---

## Position Detail

### Position 1 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-14` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$24.0000` (-92.3%)
* **Model ΔP**: `-$24.0000`
* **Primary drivers**: **Delta PnL** (-31.5%) and **Theta decay** (-29.3%) and **Vega PnL** (+21.7%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Delta / spot move. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Low** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-14` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: -0.98 vol pts vs noise band ±4.02 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-11`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$24.0000`
* **Model ΔP (engine)**: `-$24.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$22.6779`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$1.3221` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (5.5%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$31.1420` | -31.5% | Stock moved from $302.90 to $294.09 (-8.8100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$15.9360` | +16.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$21.4974` | +21.7% | IV moved +6.58 vol pts (45.22% → 51.80%) |
| **Theta decay (Δt · Theta)** | `-$28.9693` | -29.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$1.3221` | -1.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$24.0000** | **-24.3%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$1.3221` (5.5% of |model|)
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.51).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `-$22.7709` | Volga PnL: `+$5.2713`
* Combined: `-$17.4997` | Residual after: `+$16.1775`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$22.2886`
* **spot**: `-$3.2440`
* **vol**: `+$1.5360`
* **rate**: `+$0.0002`
* Step sum: `-$23.9964` | Model ΔP: `-$24.0000` | Audit residual: `-$0.0036`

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

---

### Position 2 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-14` | **Status**: Verified by QuantLib (fdm_local_vol)

---

## 1. Headline

* **Mark MTM PnL**: `+$0.0000` (-99.8%)
* **Model ΔP**: `-$0.5125`
* **Primary drivers**: **Vega PnL** (+45.4%) and **Theta decay** (-12.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position lost value over the session; the largest attributed component is Vega / implied volatility. Residual and American effects are flagged when Taylor coverage is below desk thresholds. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Low** — LLM synthesis failed — using rule-based summary. Quant sections remain engine-verified.

---

## 2. Observation Lock

* **As-of**: `2026-12-14` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +287.50 vol pts vs noise band ±33923.19 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-11`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$0.0000`
* **Model ΔP (engine)**: `-$0.5125`
* **Model vs Mark gap**: `-$0.5125` (+100.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$1.7923`

* **Method residual (ε_method)**: `-$2.3047` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.5125` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (449.7%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.0777` | -1.4% | Stock moved from $1.07 to $1.04 (-0.0300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0043` | +0.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$2.5644` | +45.4% | IV moved +287.50 vol pts (425.00% → 712.50%) |
| **Theta decay (Δt · Theta)** | `-$0.6988` | -12.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$2.3047` | -40.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$0.5125** | **-9.1%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$2.3047` (449.7% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.06).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `-$0.3149` | Volga PnL: `+$4.2689`
* Combined: `+$3.9540` | Residual after: `-$6.2588`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.5120`
* **spot**: `-$0.0005`
* **vol**: `+$0.0000`
* **rate**: `+$0.0000`
* Step sum: `-$0.5125` | Model ΔP: `-$0.5125` | Audit residual: `-$0.0000`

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
* **Terminal break**: diagnostic budget exhausted with a large unexplained residual; the story is not reliable and needs human review.
* **Quote quality**: IV move sits inside the bid-ask noise band — do not treat Vega as a falsifiable driver from this quote alone.
* **Elevated residual**: Likely contributors are the American early-exercise boundary, discrete dividends, vol skew curvature, and mark quality. Model limitations flagged above (the residual size is in the quantitative sections; prose carries no figures).

---


## Errors

- **aapl_vertical_long** (AAPL): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **aapl_vertical_short** (AAPL): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **jpm_straddle_put** (JPM): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **spy_reversal_put** (SPY): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **spy_reversal_call** (SPY): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
- **vz_div_call** (VZ): OpenAIRateLimitError: Error code: 429 - {'error': {'message': 'You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.', 'type': 'insufficient_quota', 'param': None, 'code': 'credit_balance_exhausted'}}
