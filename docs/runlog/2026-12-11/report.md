# Live book run — 2026-12-11

Run `2026-12-11-1797041706`. 8/8 legs diagnosed, 0 settled at expiry, 0 failed. `legs_narrated=6` `legs_silent=2` `llm_calls=9`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-11` | **Positions**: 8 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `+$4.5000`
* **Total Model PnL**: `+$61.0485`
* **Aggregate model vs mark gap**: `+$56.5485`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `AAPL 335C 2027-01-15` | `-$260.0000` |
| 2 | `SPY 655P 2027-01-15` | `+$193.5000` |
| 3 | `AAPL 360C 2027-01-15` | `+$121.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$8.6279` |
| Gamma | `+$0.6980` |
| Vega | `+$97.9381` |
| Theta | `-$41.1064` |
| Residual | `-$5.1091` |

### Notable underlyings

* **SPY**: `+$184.5000` aggregate option PnL
* **AAPL**: `-$139.0000` aggregate option PnL
* **JPM**: `+$20.5485` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-11` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$260.0000` (-16.5%)
* **Model ΔP**: `-$260.0000`
* **Primary drivers**: **Delta PnL** (-66.5%) and **Vega PnL** (-28.6%) and **Theta decay** (-6.7%).
* **Verdict**: The position’s move was driven mainly by the lower underlying price, with gamma providing only a small offset and theta a modest additional drag. The concurrent implied volatility decline also weighed on the call, but it was secondary to the spot move in the modeled attribution. There were no retrieved headlines or named catalysts, so the run is best read as a clean factor revaluation rather than a news-led dislocation.
* **Confidence**: **Medium** — The attribution coverage is high, the observation is reliable, and the residual is negligible, so the model decomposition is clean. Confidence is still capped at medium because the feed has no headlines and the diagnosis must rely on the blotter rather than an external catalyst.

---

## 2. Observation Lock

* **As-of**: `2026-12-11` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.9%)
* **IV move**: -2.33 vol pts vs noise band ±0.31 pts (exceeds noise band)
* **Prior observation**: `2026-12-10`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$260.0000`
* **Model ΔP (engine)**: `-$260.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$259.7824`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.2176` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.1%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$172.9452` | -66.5% | Stock moved from $341.43 to $338.65 (-2.7800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$5.0536` | +1.9% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$74.3538` | -28.6% | IV moved -1.83 vol pts (27.09% → 25.27%) |
| **Theta decay (Δt · Theta)** | `-$17.5370` | -6.7% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.2176` | -0.1% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$260.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.2176` (0.1% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$1.4366`
* Combined: `-$1.4366` | Residual after: `+$1.2191`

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

* Watch for any larger spot gap or full-surface reprice, since the modeled split assumes the prior close Greeks and can understate higher-order effects if the move accelerates.
* No catalyst tags were present, so there is no borrow, squeeze, or IV-crush tape to verify in the headline layer.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-11` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$121.0000` (-32.5%)
* **Model ΔP**: `+$121.0000`
* **Primary drivers**: **Delta PnL** (+59.6%) and **Vega PnL** (+40.5%) and **Theta decay** (+9.9%).
* **Verdict**: The position’s model revaluation was dominated by the stock move through delta, with gamma a smaller offset and theta partly cushioning the decline in spot. Vega also contributed because implied volatility fell, but the blotter still points to spot direction as the main modeled driver. The residual is modest and consistent with normal truncation and path effects rather than a separate event-driven gap.
* **Confidence**: **Medium** — Confidence is supported by reliable marks, a high attribution coverage band, and a clear dominant delta signal. The residual is not large enough to overturn the modeled story, and there are no retrieved headlines or named catalyst mechanisms to anchor a Layer B event explanation.

---

## 2. Observation Lock

* **As-of**: `2026-12-11` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 9.1%)
* **IV move**: -1.19 vol pts vs noise band ±0.39 pts (exceeds noise band)
* **Prior observation**: `2026-12-10`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$121.0000`
* **Model ΔP (engine)**: `+$121.0000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$128.0578`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$7.0578` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (5.8%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$72.1634` | +59.6% | Stock moved from $341.43 to $338.65 (-2.7800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$5.0839` | -4.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$48.9533` | +40.5% | IV moved -1.41 vol pts (22.97% → 21.56%) |
| **Theta decay (Δt · Theta)** | `+$12.0250` | +9.9% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$7.0578` | -5.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$121.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$7.0578` (5.8% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$3.3808` | other second-order: `-$0.6217`
* Combined: `-$4.0025` | Residual after: `-$3.0553`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$12.0237`
* **spot**: `+$66.1119`
* **vol**: `+$42.8546`
* **rate**: `-$0.0320`
* Step sum: `+$120.9581` | Model ΔP: `+$121.0000` | Audit residual: `+$0.0419`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Delta / spot move**._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

_No corroborating headlines retrieved for this window._

---

## 7. Risk Watchlist

* Watch whether a fuller reprice or higher-order convexity could explain the remaining residual if the spot path becomes more volatile.
* No headline-backed catalyst is available here, so avoid inferring borrow, squeeze, or IV-crush mechanisms from this run.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-11` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$24.0000` (+>1000%)
* **Model ΔP**: `+$24.0000`
* **Primary drivers**: **Vega PnL** (+41.2%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position was driven primarily by the model’s unexplained revaluation gap rather than the first-order Greek bucket, with the volatility move contributing materially but not fully accounting for the change. Because the move in spot was small while implied volatility jumped sharply, the tape is consistent with higher-order convexity and surface effects that the Taylor view does not capture cleanly. No relevant headline catalyst was retrieved, so there is no evidence here to tie the gap to a named news event. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The model output is internally coherent and the official engine marks are calibrated, but observation reliability is false and the residual share is high, so the Greek decomposition should be treated as a reference view rather than a complete explanation. The news layer is empty, so there is no independent catalyst confirmation.

---

## 2. Observation Lock

* **As-of**: `2026-12-11` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 184.6%)
* **IV move**: +18.36 vol pts vs noise band ±7.35 pts (exceeds noise band)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-10`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$24.0000`
* **Model ΔP (engine)**: `+$24.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$8.7799`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$15.2201` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (63.4%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.1356` | -0.6% | Stock moved from $303.18 to $302.90 (-0.2800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0041` | +0.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$9.8793` | +41.2% | IV moved +15.66 vol pts (29.56% → 45.22%) |
| **Theta decay (Δt · Theta)** | `-$0.9680` | -4.0% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$15.2201` | +63.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$24.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$15.2201` (63.4% of |model|)
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.03).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `-$1.0914` | Volga PnL: `+$25.0689`
* Combined: `+$23.9776` | Residual after: `-$8.7574`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.9661`
* **spot**: `-$0.0759`
* **vol**: `+$25.0411`
* **rate**: `+$0.0010`
* Step sum: `+$24.0002` | Model ΔP: `+$24.0000` | Audit residual: `-$0.0002`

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
* Higher-order effects and full-surface revaluation can still dominate when the Taylor residual is large, even if the headline Greek bucket is mostly volatility.
* No relevant headlines were retrieved, so verify any later tape for an explicit catalyst, quote-quality issue, or implied-volatility reprice before assigning a news explanation.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-11` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$60.0000` (-0.1%)
* **Model ΔP**: `-$3.4515`
* **Primary drivers**: **Theta decay** (-52.5%) and **Delta PnL** (+40.5%) and **Vega PnL** (+6.6%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The Taylor run points to theta decay as the dominant modeled driver, with delta and vega partly offsetting it and leaving only a small method residual in the decomposition. However, the attribution does not fully explain this move and the story needs human review because the terminal break flag says a large part of the change remains unexplained. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is limited by the observation lock, the failed IV calibration notes, and the terminal unexplained break. The factor mix is clear enough for a theta-led model view, but the gap remains unexplained and no headline or catalyst evidence is available to close it.

---

## 2. Observation Lock

* **As-of**: `2026-12-11` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 9.1%)
* **IV move**: +0.46 vol pts vs noise band ±22.96 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-10`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$60.0000`
* **Model ΔP (engine)**: `-$3.4515`
* **Model vs Mark gap**: `+$56.5485` (->1000% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$3.2357`

* **Method residual (ε_method)**: `-$0.2158` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$56.5485` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (6.3%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$24.7532` | +40.5% | Stock moved from $303.18 to $302.90 (-0.2800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0277` | +0.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$4.0510` | +6.6% | IV moved +0.46 vol pts (62.43% → 62.89%) |
| **Theta decay (Δt · Theta)** | `-$32.0676` | -52.5% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.2158` | -0.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$3.4515** | **-5.6%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.2158` (6.3% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.0538` | other second-order: `+$0.0237`
* Combined: `-$0.0302` | Residual after: `-$0.1856`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$32.0605`
* **spot**: `+$25.2439`
* **vol**: `+$3.3620`
* **rate**: `-$0.0201`
* Step sum: `-$3.4747` | Model ΔP: `-$3.4515` | Audit residual: `+$0.0232`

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
* Monitor whether the remaining gap persists after a full mark review and any re-run with cleaner inputs, since truncation and path effects can still distort the model view.
* Because no relevant headlines were retrieved, do not force a borrow, squeeze, or IV-crush narrative without external confirmation.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-11` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$193.5000` (-28.2%)
* **Model ΔP**: `+$193.5000`
* **Primary drivers**: **Vega PnL** (+77.5%) and **Delta PnL** (+17.9%) and **Theta decay** (+11.5%).
* **Verdict**: The move is dominated by a revaluation effect in the option’s implied volatility layer, with the spot drift playing a secondary role and theta also helping the position. The residual is modest enough to fit routine Taylor truncation and quote noise rather than a separate story. The headline set is generic options education, so the named IV crush context belongs only as background for the model’s vega-led repricing, not as a SPY-specific catalyst.
* **Confidence**: **Medium** — The attribution is internally consistent and the observation is reliable, but the headline set is non-specific and the residual leaves some room for higher-order effects. Confidence is therefore capped at medium because there is no issuer-specific event and the tape does not support a stronger catalyst claim.

---

## 2. Observation Lock

* **As-of**: `2026-12-11` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.4%)
* **IV move**: -2.48 vol pts vs noise band ±0.07 pts (exceeds noise band)
* **Prior observation**: `2026-12-10`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$193.5000`
* **Model ΔP (engine)**: `+$193.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$205.8676`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$12.3676` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (6.4%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$34.5484` | +17.9% | Stock moved from $703.50 to $705.29 (+1.7900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$0.7145` | -0.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$149.8683` | +77.5% | IV moved -2.48 vol pts (28.03% → 25.54%) |
| **Theta decay (Δt · Theta)** | `+$22.1654` | +11.5% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$12.3676` | -6.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$193.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$12.3676` (6.4% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$3.4119` | Volga PnL: `-$4.5818`
* Combined: `-$7.9937` | Residual after: `-$4.3739`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$22.1671`
* **spot**: `+$33.3509`
* **vol**: `+$137.9937`
* **rate**: `+$0.0522`
* Step sum: `+$193.5639` | Model ΔP: `+$193.5000` | Audit residual: `-$0.0639`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Vega contraction**._

_Intel note: The items are generic options-education posts about implied volatility and post-earnings option decay, with no SPY-specific issuer, control-structure, or market event. No relevant or background news was present for the target._
_Intel triage discarded 3 low-relevance headline(s)._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

1. [Options IV Crush Calculator — Post-Earnings Vega Loss | StockNews.AI](https://stocknews.ai/tools/stock-iv-crush-options-calculator)
2. [Raja Ahir on Facebook: "You called the move correctly and the option still lost. Why? The culprit: IV crush. What actually h…"](https://www.facebook.com/groups/533484083460335/posts/4190034897805217)
3. [StockEarnings on Instagram: "Why can a call option lose money when the stock goes up? Implied volatility and time matter alongsid…"](https://www.instagram.com/p/Dgvmg_zCYUI)

---

## 7. Risk Watchlist

* Monitor whether any higher-order truncation or quote noise is still distorting the model-vs-Taylor gap.
* Keep the IV crush context in view as background only; there is no SPY-specific catalyst or borrow/squeeze signal in the headline set.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.38 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-11` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$9.0000` (-1.1%)
* **Model ΔP**: `-$9.0000`
* **Primary drivers**: **Delta PnL** (+45.4%) and **Vega PnL** (-34.9%) and **Theta decay** (-18.2%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-11` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 2.3%)
* **IV move**: -0.56 vol pts vs noise band ±0.12 pts (exceeds noise band)
* **Prior observation**: `2026-12-10`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$9.0000`
* **Model ΔP (engine)**: `-$9.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$8.3911`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.6089` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (6.8%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$57.7666` | +45.4% | Stock moved from $703.50 to $705.29 (+1.7900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$1.4019` | +1.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$44.3993` | -34.9% | IV moved -0.56 vol pts (18.60% → 18.04%) |
| **Theta decay (Δt · Theta)** | `-$23.1603` | -18.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.6089` | -0.5% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$9.0000** | **-7.1%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.6089` (6.8% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.7942` | Volga PnL: `+$0.1489`
* Combined: `-$0.6454` | Residual after: `+$0.0364`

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
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.23 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-11` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$5.0000` (-0.8%)
* **Model ΔP**: `-$5.0000`
* **Primary drivers**: **Delta PnL** (-151.3%) and **Vega PnL** (+70.8%) and **Theta decay** (-24.0%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-11` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 46.8%)
* **IV move**: +31.59 vol pts vs noise band ±79.20 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-10`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$5.0000`
* **Model ΔP (engine)**: `-$5.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$5.2174`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.2174` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (4.3%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$7.5669` | -151.3% | Stock moved from $48.01 to $47.93 (-0.0800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0084` | +0.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$3.5416` | +70.8% | IV moved +2.24 vol pts (30.09% → 32.33%) |
| **Theta decay (Δt · Theta)** | `-$1.2006` | -24.0% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.2174` | +4.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$5.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.2174` (4.3% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.0938` | Volga PnL: `+$0.2429`
* Combined: `+$0.3367` | Residual after: `-$0.1192`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `-$0.0800` vs next cash dividend `+$0.7080` (gap `+$0.6280`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$6.2000` vs `+$6.0324` (gap `+$0.1676`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.5507` — material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.3833`
* **Dividend coverage** (dividend / time value): `2.62` — early exercise is economically relevant
* **Vol (Taylor Vega PnL)**: `+$3.5416`
* **Residual (Taylor ε)**: `+$0.2174`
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
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 2.62 (dividend $0.7080 vs time value $0.2700); ex-div is 28d out, expiry 35d out — early exercise is economically relevant.

---

### Position 8 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-11` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$0.0000` (-0.0%)
* **Model ΔP**: `-$0.0000`
* **Primary drivers**: **Vega PnL** (+45.0%) and **Theta decay** (-41.1%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The attribution is dominated by the model's volatility revaluation, with smaller spot and gamma contributions offset by time decay. However, the diagnostic pass does not explain this move cleanly: the run flags a terminal unexplained break, so the story needs human review rather than a single-factor explanation. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Low** — Confidence is low because observation is unreliable, the attribution coverage is limited, and the unexplained residual is large relative to the model change. The pass also notes a terminal break, so the gap remains unexplained rather than resolved by the Greek decomposition.

---

## 2. Observation Lock

* **As-of**: `2026-12-11` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: -12.50 vol pts vs noise band ±36.41 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-10`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$0.0000`
* **Model ΔP (engine)**: `-$0.0000`
* **Model vs Mark gap**: `-$0.0000` (+100.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$0.0791`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0791` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (>1000%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$0.0439` | +5.0% | Stock moved from $1.06 to $1.07 (+0.0100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0007` | +0.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$0.3977` | +45.0% | IV moved +27.27 vol pts (440.88% → 468.15%) |
| **Theta decay (Δt · Theta)** | `-$0.3632` | -41.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0791` | -8.9% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$0.0000** | **-0.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0791` (>1000% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.0135` | Volga PnL: `+$0.0492`
* Combined: `+$0.0626` | Residual after: `-$0.1417`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.3628`
* **spot**: `+$0.0314`
* **vol**: `+$0.3314`
* **rate**: `+$0.0000`
* Step sum: `+$0.0000` | Model ΔP: `-$0.0000` | Audit residual: `-$0.0000`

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
* Check whether the full revaluation versus Greek decomposition still diverges under path repricing, especially given the large residual and terminal-break flag.
* Verify whether the quoted volatility jump is stable in the source marks before leaning on the volatility revaluation story.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0682 | level_proxy(t) = 0.2194
* Δskew = -0.0192 | Δlevel = -0.0152
* Put 655 delta=-0.1619 | Call 725 delta=0.3299
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.
