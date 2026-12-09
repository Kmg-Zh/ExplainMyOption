# Live book run — 2026-12-08

Run `2026-12-08-1796782509`. 8/8 legs diagnosed, 0 settled at expiry, 0 failed. `legs_narrated=7` `legs_silent=1` `llm_calls=9`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-08` | **Positions**: 8 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `+$640.5000`
* **Total Model PnL**: `+$568.8364`
* **Aggregate model vs mark gap**: `-$71.6636`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `AAPL 335C 2027-01-15` | `+$367.5000` |
| 2 | `JPM 340P 2026-12-18` | `+$203.3364` |
| 3 | `AAPL 360C 2027-01-15` | `-$150.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$651.9413` |
| Gamma | `+$8.5278` |
| Vega | `+$130.0143` |
| Theta | `-$38.3858` |
| Residual | `-$183.2613` |

### Notable underlyings

* **AAPL**: `+$217.5000` aggregate option PnL
* **JPM**: `+$195.8364` aggregate option PnL
* **SPY**: `+$118.5000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-08` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$367.5000` (+17.3%)
* **Model ΔP**: `+$367.5000`
* **Primary drivers**: **Delta PnL** (+89.9%) and **Vega PnL** (+12.0%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The move is explained primarily by the option’s directional exposure to the stock’s rise, with gamma adding a smaller convexity lift and theta partially offsetting the gain. Vega also contributed positively, but the narrative remains a clean model revaluation led by spot rather than a news-linked catalyst or microstructure event. The residual is small, so truncation noise is limited and there is no basis here for a separate catalyst story. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The attribution is internally consistent and the residual is low, but observation reliability is flagged false and no relevant headlines were retrieved, so the diagnosis should stay at a coarse factor level. Vega narration is also suppressed by the code, and the market tape does not provide an independent Layer B mechanism.

---

## 2. Observation Lock

* **As-of**: `2026-12-08` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 8.6%)
* **IV move**: +2.40 vol pts vs noise band ±3.05 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-07`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$367.5000`
* **Model ΔP (engine)**: `+$367.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$371.0079`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$3.5079` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$330.5180` | +89.9% | Stock moved from $349.46 to $354.05 (+4.5900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$11.7995` | +3.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$44.1733` | +12.0% | IV moved +1.15 vol pts (26.29% → 27.44%) |
| **Theta decay (Δt · Theta)** | `-$15.4829` | -4.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$3.5079` | -1.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$367.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$3.5079` (1.0% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$2.4633`
* Combined: `-$2.4633` | Residual after: `-$1.0446`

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
* Check whether a larger spot swing would make higher-order convexity more important than the reference Taylor view.
* No catalyst-based watchlist applies here because there were no relevant headlines, and the data do not support a borrow, squeeze, or IV-crush narrative.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-08` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$150.0000` (+23.3%)
* **Model ΔP**: `-$150.0000`
* **Primary drivers**: **Delta PnL** (-115.6%) and **Vega PnL** (+15.6%) and **Gamma PnL** (-10.4%).
* **Verdict**: The run is explained primarily by the stock’s rise, which pushed this short call against the desk and dominated the full revaluation. Gamma and Vega moved the result modestly, but they were secondary to the directional spot leg; the small residual is consistent with ordinary truncation and engine approximation rather than a separate market event. With no relevant headlines retrieved, there is no Layer B catalyst to add beyond the spot-driven move.
* **Confidence**: **Medium** — Confidence is supported by reliable observation, high attribution coverage, and a low residual band. The only caution is that the move was larger than the spot band suggests, so a small amount of higher-order convexity and model approximation remains in the gap.

---

## 2. Observation Lock

* **As-of**: `2026-12-08` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 0.0%)
* **IV move**: -0.76 vol pts vs noise band ±0.00 pts (exceeds noise band)
* **Prior observation**: `2026-12-07`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$150.0000`
* **Model ΔP (engine)**: `-$150.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$151.6929`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.6929` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.1%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$173.3269` | -115.6% | Stock moved from $349.46 to $354.05 (+4.5900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$15.6287` | -10.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$23.3764` | +15.6% | IV moved -0.54 vol pts (22.42% → 21.88%) |
| **Theta decay (Δt · Theta)** | `+$13.8863` | +9.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.6929` | +1.1% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$150.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.6929` (1.1% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$1.1390`
* Combined: `+$1.1390` | Residual after: `+$0.5539`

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

* Higher-order convexity and the close-to-close Taylor truncation can still leave a small gap versus the full revaluation, especially in a short-dated call.
* No named catalyst was retrieved, so there is no headline-based IV, borrow, or squeeze mechanism to verify in this run.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-08` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$7.5000` (-28.3%)
* **Model ΔP**: `-$7.5000`
* **Primary drivers**: **Delta PnL** (-36.6%) and **Vega PnL** (+32.1%) and **Theta decay** (-14.6%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The run is explained first by the modeled delta exposure, with the stock drifting lower and the call losing value as spot moved away from the strike. Gamma and vega partly offset that move, while theta also worked against the position; the remaining gap is a higher-order residual consistent with a small spot move inside a noisy, low-attribution tape. No named catalyst was retrieved, so there is no evidence-based Layer B event to add beyond the model revaluation. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is limited by weak observation quality, low attribution coverage, and a large residual share relative to the model move. The market feed also shows the previous IV source came from the chain snapshot, so the vol line should be treated as proxied market input rather than a separate news-driven conclusion. The brief requested no Layer B mechanism and the search plan found no relevant headlines, so the diagnosis stays at the factor level.

---

## 2. Observation Lock

* **As-of**: `2026-12-08` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 84.2%)
* **IV move**: +2.69 vol pts vs noise band ±2.08 pts (exceeds noise band)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-07`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$7.5000`
* **Model ΔP (engine)**: `-$7.5000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$4.2346`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$3.2654` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (43.5%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$15.0287` | -36.6% | Stock moved from $314.78 to $311.53 (-3.2500) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$3.6251` | +8.8% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$13.1734` | +32.1% | IV moved +2.49 vol pts (25.83% → 28.32%) |
| **Theta decay (Δt · Theta)** | `-$6.0044` | -14.6% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$3.2654` | -7.9% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$7.5000** | **-18.2%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$3.2654` (43.5% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$6.0482` | Volga PnL: `+$1.8076`
* Combined: `-$4.2406` | Residual after: `+$0.9752`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$5.9999`
* **spot**: `-$9.6650`
* **vol**: `+$8.1671`
* **rate**: `+$0.0042`
* Step sum: `-$7.4935` | Model ΔP: `-$7.5000` | Audit residual: `-$0.0065`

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
* Higher-order curvature and quote noise can still distort the Taylor split when the move is small relative to the option’s sensitivity.
* No headline-supported borrow, squeeze, or implied-vol story is available here; verify any future tape against fresh market data before adding a catalyst layer.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-08` | **Status**: Verified by QuantLib (fdm_local_vol)

---

## 1. Headline

* **Mark MTM PnL**: `+$275.0000` (+7.7%)
* **Model ΔP**: `+$203.3364`
* **Primary drivers**: **Delta PnL** (+138.6%) and **Vega PnL** (+55.9%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The blotter’s modeled factor story is led by spot sensitivity, with the put benefiting from the stock’s decline and a smaller contribution from volatility and convexity. However, the attribution does not explain the move: the residual is large, observation quality is weak, and the diagnostic pass flags a terminal unexplained break that needs human review rather than a fully closed-form story. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The dominant factor is clear in the Taylor view, but the run is limited by unreliable observation quality, a large unexplained gap, and failed calibration notes. There are no relevant headlines to support a Layer B catalyst, and the critic was skipped because observation is locked; the remaining break is therefore still unexplained.

---

## 2. Observation Lock

* **As-of**: `2026-12-08` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 13.4%)
* **IV move**: +9.74 vol pts vs noise band ±165.12 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-07`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$275.0000`
* **Model ΔP (engine)**: `+$203.3364`
* **Model vs Mark gap**: `-$71.6636` (-35.2% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$381.9131`

* **Method residual (ε_method)**: `-$178.5767` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$71.6636` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (87.8%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$281.8884` | +138.6% | Stock moved from $314.78 to $311.53 (-3.2500) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$5.4880` | +2.7% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$113.6445` | +55.9% | IV moved +9.74 vol pts (38.77% → 48.51%) |
| **Theta decay (Δt · Theta)** | `-$19.1079` | -9.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$178.5767` | -87.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$203.3364** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$178.5767` (87.8% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$21.2286` | Volga PnL: `+$19.5066`
* Combined: `-$1.7220` | Residual after: `-$176.8547`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$116.3644`
* **spot**: `+$319.6316`
* **vol**: `+$0.0000`
* **rate**: `-$0.0220`
* Step sum: `+$203.2451` | Model ΔP: `+$203.3364` | Audit residual: `+$0.0913`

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
* Layer A remains a reference view only here because the residual is large and the attribution gap is not closed by the diagnostic pass.
* Escalate for human review of the unexplained break; no named catalyst, borrow, or IV-crush mechanism is confirmed by the tape.
* American exercise premium is negligible; the dividend does not cover the remaining time value, so early exercise is not a finding.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-08` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$74.0000` (-17.2%)
* **Model ΔP**: `+$74.0000`
* **Primary drivers**: **Delta PnL** (+55.9%) and **Vega PnL** (+27.9%) and **Theta decay** (+22.1%).
* **Verdict**: The run is mainly explained by the put’s negative delta reacting to the stock’s upward move, with smaller support from positive theta decay and some vega contribution as implied volatility eased. The remaining gap is modest and consistent with ordinary Taylor truncation rather than a separate market event; there are no named headlines or microstructure mechanisms to add a Layer B catalyst.
* **Confidence**: **Medium** — The attribution is internally consistent and observation quality is good, but the move is still a short-dated option revaluation where second-order effects and American-style boundary effects can leave a small residual. There are no relevant headlines to corroborate an external catalyst, so the diagnosis stays at the blotter level.

---

## 2. Observation Lock

* **As-of**: `2026-12-08` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.1%)
* **IV move**: -0.41 vol pts vs noise band ±0.04 pts (exceeds noise band)
* **Prior observation**: `2026-12-07`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$74.0000`
* **Model ΔP (engine)**: `+$74.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$76.6319`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$2.6320` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (3.6%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$41.3293` | +55.9% | Stock moved from $721.14 to $724.36 (+3.2200) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$1.6923` | -2.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$20.6339` | +27.9% | IV moved -0.42 vol pts (27.42% → 27.01%) |
| **Theta decay (Δt · Theta)** | `+$16.3610` | +22.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$2.6320` | -3.6% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$74.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$2.6320` (3.6% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$1.0580` | other second-order: `-$0.1906`
* Combined: `-$1.2486` | Residual after: `-$1.3834`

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

* Layer A: for a short-dated American put, small spot moves can still leave some truncation and boundary noise in the Taylor view.
* Layer B: no relevant headlines were retrieved, so there is no borrow, squeeze, or IV-crush mechanism to verify from the tape.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.53 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-08` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$44.5000` (+2.8%)
* **Model ΔP**: `+$44.5000`
* **Primary drivers**: **Delta PnL** (+56.0%) and **Vega PnL** (-32.8%) and **Theta decay** (-9.3%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-08` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 0.4%)
* **IV move**: -0.99 vol pts vs noise band ±0.04 pts (exceeds noise band)
* **Prior observation**: `2026-12-07`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$44.5000`
* **Model ΔP (engine)**: `+$44.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$44.0022`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.4978` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.1%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$157.4659` | +56.0% | Stock moved from $721.14 to $724.36 (+3.2200) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$4.8187` | +1.7% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$92.2052` | -32.8% | IV moved -0.98 vol pts (18.24% → 17.25%) |
| **Theta decay (Δt · Theta)** | `-$26.0772` | -9.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.4978` | +0.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$44.5000** | **+15.8%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.4978` (1.1% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$0.0402`
* Combined: `-$0.0402` | Residual after: `+$0.5380`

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
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.12 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-08` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$40.0000` (+5.7%)
* **Model ΔP**: `+$40.0000`
* **Primary drivers**: **Delta PnL** (+73.6%) and **Vega PnL** (+25.9%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The move is primarily explained by the call’s high delta responding to the stock’s rise, with the revaluation also reflecting a smaller positive contribution from implied volatility. The Taylor residual is modest, so the attribution is broadly consistent with a straightforward spot-led rerate rather than a large higher-order dislocation. Early exercise is economically relevant here, so the American setup includes a meaningful dividend-and-exercise boundary effect inside the model. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The attribution is well-covered by the modeled Greeks, but observation reliability is false and the market feed is incomplete on catalysts. There are no relevant headlines to tie to Layer B, and the American early-exercise premium means the option path is sensitive to dividend timing and exercise boundary effects.

---

## 2. Observation Lock

* **As-of**: `2026-12-08` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 10.2%)
* **IV move**: +8.50 vol pts vs noise band ±17.41 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-07`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$40.0000`
* **Model ΔP (engine)**: `+$40.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$38.7559`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.2441` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (3.1%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$29.4550` | +73.6% | Stock moved from $48.72 to $49.03 (+0.3100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.1076` | +0.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$10.3489` | +25.9% | IV moved +6.58 vol pts (31.12% → 37.70%) |
| **Theta decay (Δt · Theta)** | `-$1.1556` | -2.9% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.2441` | +3.1% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$40.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.2441` (3.1% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.9964` | Volga PnL: `+$2.0995`
* Combined: `+$1.1030` | Residual after: `+$0.1411`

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
* Higher-order convexity and the American exercise boundary can still nudge the full revaluation away from the simple Taylor breakdown.
* Watch for dividend timing and exercise behavior, since the call’s early-exercise feature is economically relevant.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 2.05 (dividend $0.7080 vs time value $0.3450); ex-div is 31d out, expiry 38d out — early exercise is economically relevant.

---

### Position 8 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-08` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$3.0000` (-75.0%)
* **Model ΔP**: `-$3.0000`
* **Primary drivers**: **Vega PnL** (-104.4%) and **Theta decay** (-26.8%) and **Delta PnL** (-12.0%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The model move is dominated by the volatility revaluation in the option engine, with the spot drift and time decay secondary to that repricing. Because the observation is locked and the tape is incomplete, the run should be read as a model revaluation rather than a clean market-to-market story; the large residual is consistent with higher-order convexity and truncation effects around a sharp implied-vol move. No relevant headline catalyst was retrieved, so there is no supported Layer B event explanation to add. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Low** — Confidence is low because observation quality is weak, the code suppresses a Vega narrative, and the residual is large relative to the model move. The blotter supports a volatility-led revaluation, but the missing headline set and incomplete market feed limit how far that story can be pushed.

---

## 2. Observation Lock

* **As-of**: `2026-12-08` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +0.00 vol pts vs noise band ±58.60 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-07`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$3.0000`
* **Model ΔP (engine)**: `-$3.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$4.2858`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.2858` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (42.9%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.3596` | -12.0% | Stock moved from $1.16 to $1.13 (-0.0300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0098` | +0.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$3.1309` | -104.4% | IV moved -77.79 vol pts (453.85% → 376.06%) |
| **Theta decay (Δt · Theta)** | `-$0.8051` | -26.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.2858` | +42.9% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$3.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.2858` (42.9% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.1618` | Volga PnL: `+$0.6577`
* Combined: `+$0.8195` | Residual after: `+$0.4663`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.8048`
* **spot**: `-$0.2966`
* **vol**: `-$1.8985`
* **rate**: `+$0.0000`
* Step sum: `-$3.0000` | Model ΔP: `-$3.0000` | Audit residual: `-$0.0000`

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
* Watch whether the residual remains elevated on a full-surface repricing, since truncation and path effects can distort the Taylor split when implied volatility moves sharply.
* Verify whether future prints continue to show implied volatility dislocation versus the prior chain mark, because the current tape does not supply a catalyst link.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0881 | level_proxy(t) = 0.2235
* Δskew = +0.0058 | Δlevel = -0.0070
* Put 655 delta=-0.1122 | Call 725 delta=0.5178
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.
