# Live book run — 2026-12-01

Run `2026-12-01-1796177706`. 8/8 legs diagnosed, 0 settled at expiry, 0 failed. `legs_narrated=8` `legs_silent=0` `llm_calls=11`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-01` | **Positions**: 8 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `+$162.0000`
* **Total Model PnL**: `+$162.0000`
* **Aggregate model vs mark gap**: `+$0.0000`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `SPY 725C 2027-01-15` | `+$261.0000` |
| 2 | `AAPL 335C 2027-01-15` | `-$230.0000` |
| 3 | `AAPL 360C 2027-01-15` | `+$140.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$161.7487` |
| Gamma | `+$13.4126` |
| Vega | `+$10.3837` |
| Theta | `-$27.5022` |
| Residual | `+$3.9572` |

### Notable underlyings

* **SPY**: `+$391.0000` aggregate option PnL
* **JPM**: `-$101.5000` aggregate option PnL
* **AAPL**: `-$90.0000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-01` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$230.0000` (-9.2%)
* **Model ΔP**: `-$230.0000`
* **Primary drivers**: **Delta PnL** (-93.9%) and **Theta decay** (-5.6%).
* **Verdict**: The move is dominated by the option’s positive delta reacting to the stock’s drift lower, with a smaller assist from time decay and a minor offset from gamma. The run is a clean model revaluation under the FDM engine, and the tiny residual is consistent with ordinary Taylor truncation rather than a separate event-driven effect.
* **Confidence**: **Medium** — Confidence is medium because the attribution coverage is high, the observation is reliable, and the residual is low, but the headline set is empty so there is no external catalyst layer to confirm a market narrative. The American premium is negligible, so exercise and dividend effects do not complicate the read.

---

## 2. Observation Lock

* **As-of**: `2026-12-01` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 4.9%)
* **IV move**: -2.16 vol pts vs noise band ±1.38 pts (exceeds noise band)
* **Prior observation**: `2026-11-30`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$230.0000`
* **Model ΔP (engine)**: `-$230.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$229.4315`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.5685` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.2%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$215.9964` | -93.9% | Stock moved from $354.00 to $351.19 (-2.8100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$3.9091` | +1.7% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$4.5224` | -2.0% | IV moved -0.12 vol pts (24.46% → 24.34%) |
| **Theta decay (Δt · Theta)** | `-$12.8219` | -5.6% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.5685` | -0.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$230.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.5685` (0.2% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$0.1833`
* Combined: `-$0.1833` | Residual after: `-$0.3852`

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

* Watch whether a larger spot swing would make the Taylor approximation less precise, since higher-order effects can matter more after bigger moves.
* No relevant headlines were retrieved, so there is no borrow, squeeze, or implied-volatility catalyst to verify in this tape.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-01` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$140.0000` (-16.0%)
* **Model ΔP**: `+$140.0000`
* **Primary drivers**: **Delta PnL** (+90.7%) and **Theta decay** (+9.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The option’s model revaluation was driven mainly by the stock’s downward move against a call that still carries meaningful directional exposure. Smaller second-order effects from gamma and theta were present in the Greek decomposition, while the tiny residual suggests the Taylor view was broadly sufficient here. There is no named headline catalyst in the blotter, so this is a clean spot-led attribution rather than a news-driven gap story. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is tempered by the observation lock and the fact that the market feed is flagged as unreliable, so the diagnostic should stay coarse. That said, the dominant driver is clear from the blotter, the residual is small, and the American premium is negligible, so there is little sign of an exercise or dividend distortion.

---

## 2. Observation Lock

* **As-of**: `2026-12-01` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 6.1%)
* **IV move**: -0.13 vol pts vs noise band ±0.47 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-11-30`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$140.0000`
* **Model ΔP (engine)**: `+$140.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$140.6832`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.6832` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.5%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$127.0348` | +90.7% | Stock moved from $354.00 to $351.19 (-2.8100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$5.8544` | -4.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$6.3452` | +4.5% | IV moved -0.13 vol pts (21.25% → 21.12%) |
| **Theta decay (Δt · Theta)** | `+$13.1575` | +9.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.6832` | -0.5% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$140.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.6832` (0.5% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$0.0758`
* Combined: `-$0.0758` | Residual after: `-$0.6074`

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
* Watch whether a full-surface reprice would materially alter the spot-led attribution, since the Taylor view is only a reference decomposition.
* No named catalyst was retrieved, so do not infer borrow stress, squeeze dynamics, or IV-crush mechanics from the tape.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-01` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$16.0000` (+12.8%)
* **Model ΔP**: `+$16.0000`
* **Primary drivers**: **Delta PnL** (+171.8%) and **Theta decay** (-67.4%) and **Gamma PnL** (+14.8%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position’s move is primarily explained by the stock’s upside drift, with gamma adding some convexity and theta working against the gain. The remaining gap is consistent with higher-order model effects and quote noise rather than a separate news catalyst, since observation was locked and no relevant headlines were retrieved. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The dominant factor is clear from the Taylor breakdown, but observation was not reliable and the residual sits in a non-trivial band. Vega is explicitly suppressed in the narrative, and there is no headline set to validate or challenge a Layer B catalyst story.

---

## 2. Observation Lock

* **As-of**: `2026-12-01` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 14.2%)
* **IV move**: +0.28 vol pts vs noise band ±0.56 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-11-30`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$16.0000`
* **Model ΔP (engine)**: `+$16.0000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$17.3677`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$1.3677` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (8.5%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$27.4848` | +171.8% | Stock moved from $322.31 to $324.11 (+1.8000) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$2.3753` | +14.8% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$1.7076` | -10.7% | IV moved -0.10 vol pts (22.47% → 22.37%) |
| **Theta decay (Δt · Theta)** | `-$10.7847` | -67.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$1.3677` | -8.5% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$16.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$1.3677` (8.5% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.1954` | other second-order: `+$0.0041`
* Combined: `-$0.1913` | Residual after: `-$1.1764`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$10.7702`
* **spot**: `+$28.5655`
* **vol**: `-$1.8051`
* **rate**: `+$0.1516`
* Step sum: `+$16.1419` | Model ΔP: `+$16.0000` | Audit residual: `-$0.1419`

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
* Layer A: confirm whether the residual is just truncation / path effects from the full revaluation versus the Taylor approximation.
* Layer B: no named catalyst was retrieved, so do not infer borrow, squeeze, or IV-crush mechanics from this tape.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-01` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$117.5000` (-6.5%)
* **Model ΔP**: `-$117.5000`
* **Primary drivers**: **Delta PnL** (-141.7%) and **Vega PnL** (+31.1%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position was primarily driven by the put’s negative delta responding to the higher stock price, which outweighed the smaller gamma and theta effects. The higher implied volatility helped offset part of that move in the model, but the tape has no named catalyst and observation is locked, so the run should be read as a model revaluation rather than a news-led story. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The attribution is dominated by the modeled delta leg and the residual is not large enough to overturn that read, but observation is not reliable and the Vega narrative is suppressed by the code. With no retrieved headlines and no catalyst challenge, there is no independent Layer B mechanism to add.

---

## 2. Observation Lock

* **As-of**: `2026-12-01` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 14.6%)
* **IV move**: +3.83 vol pts vs noise band ±7.68 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-11-30`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$117.5000`
* **Model ΔP (engine)**: `-$117.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$131.4429`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$13.9429` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (11.9%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$166.4888` | -141.7% | Stock moved from $322.31 to $324.11 (+1.8000) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$2.2432` | +1.9% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$36.5498` | +31.1% | IV moved +3.70 vol pts (17.15% → 20.85%) |
| **Theta decay (Δt · Theta)** | `-$3.7471` | -3.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$13.9429` | +11.9% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$117.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$13.9429` (11.9% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$7.6671` | Volga PnL: `+$6.2333`
* Combined: `+$13.9005` | Residual after: `+$0.0424`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$3.7782`
* **spot**: `-$165.2717`
* **vol**: `+$51.6390`
* **rate**: `-$0.5129`
* Step sum: `-$117.9238` | Model ΔP: `-$117.5000` | Audit residual: `+$0.4238`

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
* Check whether the higher-order reprice from the spot move remains the main source of any remaining model-vs-mark gap as the option moves farther from the previous close.
* Because the feed is incomplete and no relevant headlines were retrieved, do not force an implied-volatility or borrow narrative without fresh market evidence.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-01` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$130.0000` (-34.7%)
* **Model ΔP**: `+$130.0000`
* **Primary drivers**: **Vega PnL** (+52.6%) and **Delta PnL** (+50.5%) and **Theta decay** (+10.2%).
* **Verdict**: The move is dominated by the modeled vol reprice: lower implied volatility lifted the put’s value more than the spot rise and time decay worked against it. The residual is consistent with Taylor truncation and path effects around the revaluation, while the tape also fits an implied-volatility / IV crush backdrop rather than a stock-specific event. The supplied headlines are generic options-tool content, so they support the IV crush framing only as background and do not indicate a separate issuer catalyst.
* **Confidence**: **Medium** — The attribution coverage is strong and the dominant Greek share is clear, but the residual is material enough to leave some path dependence in the full revaluation. News context is weak and generic, so the IV crush reading is supported by the blotter and digest rather than by a SPY-specific catalyst.

---

## 2. Observation Lock

* **As-of**: `2026-12-01` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.2%)
* **IV move**: -1.45 vol pts vs noise band ±0.04 pts (exceeds noise band)
* **Prior observation**: `2026-11-30`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$130.0000`
* **Model ΔP (engine)**: `+$130.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$142.2791`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$12.2791` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (9.4%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$65.5934` | +50.5% | Stock moved from $732.92 to $739.05 (+6.1300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$4.9564` | -3.8% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$68.4353` | +52.6% | IV moved -1.43 vol pts (27.02% → 25.59%) |
| **Theta decay (Δt · Theta)** | `+$13.2067` | +10.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$12.2791` | -9.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$130.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$12.2791` (9.4% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$6.7030` | Volga PnL: `-$2.6377`
* Combined: `-$9.3407` | Residual after: `-$2.9383`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$13.2295`
* **spot**: `+$59.6148`
* **vol**: `+$57.3120`
* **rate**: `+$0.4205`
* Step sum: `+$130.5767` | Model ΔP: `+$130.0000` | Audit residual: `-$0.5767`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Vega contraction**._

_Intel note: The items are generic options-analysis or educational pages rather than event headlines tied to SPY. No relevant issuer-specific or control-structure story is present in the supplied headlines._
_Intel triage discarded 3 low-relevance headline(s)._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

1. [SPY Options Analysis — VRP -9.1pp | VolRadar](https://volradar.com/ticker/SPY)
2. [Options Profit, Greeks & IV Crush Calculator | Tradestie](https://tradestie.com/tools/options-calculator)
3. [AI Options Trading: What AI Can and Can't Do | ApexVol](https://apexvol.com/ai-options-trading)

---

## 7. Risk Watchlist

* Watch for truncation and full-surface repricing effects around the model, since the residual is not negligible relative to the attribution.
* Keep the implied-volatility / IV crush framing in view, but do not look for a separate SPY event or squeeze mechanism in the supplied headlines.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.77 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-01` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$261.0000` (+10.8%)
* **Model ΔP**: `+$261.0000`
* **Primary drivers**: **Delta PnL** (+139.8%) and **Vega PnL** (-37.8%).
* **Verdict**: The move is primarily explained by the underlying rally flowing through the option’s positive delta, with gamma adding a smaller convexity boost. The implied-vol decline and time decay offset part of that gain, but the Taylor blend still leaves delta as the clear modeled driver. There are no relevant headlines in the digest, so there is no separate catalyst layer to add beyond the stock move itself; the residual is small and consistent with normal higher-order effects.
* **Confidence**: **Medium** — Confidence is medium because the blotter is internally consistent and observation is reliable, but the view is still a Greek-based one with a small residual and no news tape to independently challenge the attribution. The American premium is not material, so early exercise is not a separate explanation.

---

## 2. Observation Lock

* **As-of**: `2026-12-01` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 2.5%)
* **IV move**: -0.79 vol pts vs noise band ±0.35 pts (exceeds noise band)
* **Prior observation**: `2026-11-30`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$261.0000`
* **Model ΔP (engine)**: `+$261.0000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$256.6070`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$4.3930` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.7%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$364.9594` | +139.8% | Stock moved from $732.92 to $739.05 (+6.1300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$15.3021` | +5.9% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$98.6865` | -37.8% | IV moved -0.98 vol pts (18.32% → 17.34%) |
| **Theta decay (Δt · Theta)** | `-$24.9679` | -9.6% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$4.3930` | +1.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$261.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$4.3930` (1.7% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$2.6437`
* Combined: `+$2.6437` | Residual after: `+$1.7492`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `+$6.1300` vs next cash dividend `+$1.8890` (gap `+$8.0190`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$26.8050` vs `+$27.4277` (gap `-$0.6227`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.0000` — not material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.6235`
* **Dividend coverage** (dividend / time value): `0.15` — carry/theta case, not an early-exercise case
* **Vol (Taylor Vega PnL)**: `-$98.6865`
* **Residual (Taylor ε)**: `+$4.3930`
* _Overlay only — not a trading edge. LSM/Heston stay diagnostic-only._

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small
  * `american_dividend_exercise_check` — budget exhausted or lower priority

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Delta / spot move**._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

_No corroborating headlines retrieved for this window._

---

## 7. Risk Watchlist

* Higher-order effects remain possible around the spot jump, but the residual is small relative to the modeled move.
* No headline-linked Layer B mechanism is present; keep watching for any later borrow, squeeze, or implied volatility tape only if it actually appears in the feed.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.15 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-01` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$37.5000` (-6.7%)
* **Model ΔP**: `-$37.5000`
* **Primary drivers**: **Delta PnL** (-110.1%) and **Vega PnL** (+10.9%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position’s model change is dominated by the stock move, with the call losing value as spot slipped and the option remained deep enough in-the-money for delta to lead the tape. Gamma and theta were secondary drags, while the higher IV helped cushion part of the move; the small residual is consistent with normal truncation rather than a separate story. Early exercise is relevant here because the dividend support is meaningful versus remaining time value, so the American premium is part of the valuation backdrop. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is medium because the attribution is clear but the observation is not fully reliable, and the setup has an American early-exercise dimension that can shift the model versus a simpler European view. No relevant headlines were retrieved, so there is no independent catalyst layer to reinforce or challenge the factor story.

---

## 2. Observation Lock

* **As-of**: `2026-12-01` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 20.1%)
* **IV move**: +3.93 vol pts vs noise band ±17.60 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-11-30`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$37.5000`
* **Model ΔP (engine)**: `-$37.5000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$38.0748`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.5748` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.5%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$41.2815` | -110.1% | Stock moved from $47.25 to $46.80 (-0.4500) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.3615` | +1.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$4.0945` | +10.9% | IV moved +1.67 vol pts (27.35% → 29.02%) |
| **Theta decay (Δt · Theta)** | `-$1.2493` | -3.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.5748` | +1.5% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$37.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.5748` (1.5% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.4096` | other second-order: `+$0.1275`
* Combined: `+$0.5371` | Residual after: `+$0.0377`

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
* Watch for continued model slippage if the spot move becomes larger, since Taylor truncation and boundary shifts can matter more for a deep in-the-money American call.
* Verify ex-div and assignment sensitivity; the dividend coverage makes early exercise economically relevant even though no news catalyst was identified.
* **Assignment watch**: ex-div `2027-01-07` — Dividend coverage 1.67 (dividend $0.7080 vs time value $0.4250); ex-div is 37d out, expiry 45d out — early exercise is economically relevant.

---

### Position 8 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-01` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$0.0000` (+0.0%)
* **Model ΔP**: `+$0.0000`
* **Primary drivers**: **Delta PnL** (+46.6%) and **Theta decay** (-31.1%) and **Vega PnL** (-13.1%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The run is dominated by the modeled delta response to the stock’s upward move, with gamma adding a smaller convexity boost. The full revaluation is essentially flat after offsetting time decay and a modest vol drag, so the tape reads as a spot-led repricing rather than a new option-specific event. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Low** — Confidence is limited because observation quality is flagged unreliable, the residual band is high, and the surface diagnostics note an American FD surface failure. News support is absent, and the Vega narrative is suppressed, so the attribution should be treated as a coarse model-based read rather than a tight causal story.

---

## 2. Observation Lock

* **As-of**: `2026-12-01` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +0.00 vol pts vs noise band ±14.63 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-11-30`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$0.0000`
* **Model ΔP (engine)**: `+$0.0000`
* **Model vs Mark gap**: `+$0.0000`
* **Explained ΔP (Taylor ex-residual)**: `+$0.0550`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0550` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (>1000%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$0.4429` | +46.6% | Stock moved from $1.09 to $1.15 (+0.0600) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0322` | +3.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$0.1244` | -13.1% | IV moved -3.68 vol pts (323.46% → 319.79%) |
| **Theta decay (Δt · Theta)** | `-$0.2955` | -31.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0550` | -5.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$0.0000** | **+0.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0550` (>1000% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.0132` | other second-order: `+$0.0019`
* Combined: `-$0.0114` | Residual after: `-$0.0437`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.2954`
* **spot**: `+$0.4234`
* **vol**: `-$0.1279`
* **rate**: `+$0.0002`
* Step sum: `+$0.0002` | Model ΔP: `+$0.0000` | Audit residual: `-$0.0002`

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
* Higher-order truncation and the full-surface reprice can still distort the reference decomposition when spot moves and residuals are elevated.
* No relevant headline mechanism was retrieved, so there is no corroborated catalyst layer to verify beyond the stock move itself.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0643 | level_proxy(t) = 0.2204
* Δskew = -0.0066 | Δlevel = -0.0112
* Put 655 delta=-0.0789 | Call 725 delta=0.6513
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.
