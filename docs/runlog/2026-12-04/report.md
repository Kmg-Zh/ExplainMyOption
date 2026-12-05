# Live book run — 2026-12-04

Run `2026-12-04-1796436902`. 8/8 legs diagnosed, 0 settled at expiry, 0 failed. `legs_narrated=8` `legs_silent=0` `llm_calls=12`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-04` | **Positions**: 8 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `-$346.5000`
* **Total Model PnL**: `-$309.1505`
* **Aggregate model vs mark gap**: `+$37.3495`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `SPY 725C 2027-01-15` | `-$652.0000` |
| 2 | `JPM 340P 2026-12-18` | `+$374.8495` |
| 3 | `SPY 655P 2027-01-15` | `-$146.5000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `-$516.4685` |
| Gamma | `+$54.0833` |
| Vega | `+$203.3099` |
| Theta | `-$35.6252` |
| Residual | `-$14.4500` |

### Notable underlyings

* **SPY**: `-$798.5000` aggregate option PnL
* **JPM**: `+$344.3495` aggregate option PnL
* **VZ**: `+$102.5000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-04` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$2.5000` (+0.1%)
* **Model ΔP**: `+$2.5000`
* **Primary drivers**: **Vega PnL** (+50.1%) and **Delta PnL** (-40.7%) and **Theta decay** (-8.5%).
* **Verdict**: The position’s modeled move was driven primarily by the higher implied volatility mark, with a smaller offset from the modest down-tick in spot and time decay. The residual is consistent with higher-order model effects around the option’s surface and path revaluation, but there is no named catalyst or headline evidence here to tie the move to an external event.
* **Confidence**: **Medium** — Confidence is tempered by the medium attribution coverage and a relatively high residual share, which means the Taylor view is only a partial explanation. The feed is reliable enough to read the model revaluation, but there are no headlines or named mechanisms to anchor a Layer B catalyst story.

---

## 2. Observation Lock

* **As-of**: `2026-12-04` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 7.2%)
* **IV move**: +2.71 vol pts vs noise band ±1.66 pts (exceeds noise band)
* **Prior observation**: `2026-12-03`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$2.5000`
* **Model ΔP (engine)**: `+$2.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$1.9804`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.5196` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (20.8%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$68.0886` | -40.7% | Stock moved from $346.85 to $345.87 (-0.9800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.5764` | +0.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$83.7888` | +50.1% | IV moved +2.01 vol pts (24.51% → 26.52%) |
| **Theta decay (Δt · Theta)** | `-$14.2963` | -8.5% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.5196` | +0.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$2.5000** | **+1.5%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.5196` (20.8% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$1.0123` | Volga PnL: `+$0.5344`
* Combined: `+$1.5467` | Residual after: `-$1.0271`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$14.2943`
* **spot**: `-$67.6296`
* **vol**: `+$84.4316`
* **rate**: `+$0.1229`
* Step sum: `+$2.6306` | Model ΔP: `+$2.5000` | Audit residual: `-$0.1306`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* The Greek decomposition is a reference view only; the remaining gap can reflect truncation, surface curvature, or path effects not captured by the first-order breakdown.
* No relevant headlines were retrieved, so there is no supported borrow, squeeze, or IV-crush narrative to verify from the tape.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-04` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$40.0000` (-7.3%)
* **Model ΔP**: `+$40.0000`
* **Primary drivers**: **Delta PnL** (+83.4%) and **Theta decay** (+30.0%) and **Vega PnL** (-11.4%).
* **Verdict**: The position was driven primarily by the stock slipping while the call remained exposed to directional delta, with theta support partially offsetting the move and only a small contribution from gamma. The Taylor run is clean and the residual is negligible, so the modeled change is explained by the factor decomposition rather than any separate microstructure issue. No relevant headlines were retrieved, so there is no Layer B catalyst to add beyond the spot move itself.
* **Confidence**: **Medium** — Confidence is supported by reliable observations, high attribution coverage, and a very small residual. Confidence is not higher because the move is modest and the feed contains no headline catalyst to independently challenge or enrich the factor story.

---

## 2. Observation Lock

* **As-of**: `2026-12-04` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 0.0%)
* **IV move**: -0.17 vol pts vs noise band ±0.00 pts (exceeds noise band)
* **Prior observation**: `2026-12-03`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$40.0000`
* **Model ΔP (engine)**: `+$40.0000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$40.1077`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.1077` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.3%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$33.3476` | +83.4% | Stock moved from $346.85 to $345.87 (-0.9800) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$0.6967` | -1.7% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$4.5478` | -11.4% | IV moved +0.10 vol pts (21.22% → 21.32%) |
| **Theta decay (Δt · Theta)** | `+$12.0047` | +30.0% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.1077` | -0.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$40.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.1077` (0.3% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.0632`
* Combined: `+$0.0632` | Residual after: `-$0.1710`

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

* The modeled attribution is stable, but small spot moves near this strike can still make the delta and gamma balance shift quickly on the next print.
* With no relevant headlines, there is no separate catalyst lane to verify; continue to watch only for changes in spot and implied volatility.
* American exercise premium is negligible, so early-exercise or dividend boundary effects are not part of the current explanation.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-04` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$30.5000` (-31.8%)
* **Model ΔP**: `-$30.5000`
* **Primary drivers**: **Delta PnL** (-126.5%) and **Vega PnL** (+48.0%) and **Theta decay** (-35.8%).
* **Verdict**: The position’s one-day revaluation was driven mainly by the downside spot move, which reduced the call’s intrinsic-backed value and dominated the Taylor stack. Gamma and Vega cushioned part of that move, while theta also weighed on the option; the small residual is consistent with normal truncation rather than a separate event. No relevant headlines were retrieved, so there is no Layer B catalyst to add beyond the modeled spot-driven explanation.
* **Confidence**: **Medium** — Confidence is moderate because the attribution coverage is strong and observation is reliable, but the residual is not zero and the news feed is empty. That means the run supports a clean model-based spot explanation, yet there is no external catalyst evidence to sharpen the narrative beyond the blotter.

---

## 2. Observation Lock

* **As-of**: `2026-12-04` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 7.6%)
* **IV move**: +0.35 vol pts vs noise band ±0.24 pts (exceeds noise band)
* **Prior observation**: `2026-12-03`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$30.5000`
* **Model ΔP (engine)**: `-$30.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$28.6624`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$1.8376` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (6.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$38.5904` | -126.5% | Stock moved from $320.91 to $317.85 (-3.0600) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$6.2061` | +20.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$14.6465` | +48.0% | IV moved +1.09 vol pts (24.01% → 25.10%) |
| **Theta decay (Δt · Theta)** | `-$10.9246` | -35.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$1.8376` | -6.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$30.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$1.8376` (6.0% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$3.2842` | Volga PnL: `+$0.4170`
* Combined: `-$2.8672` | Residual after: `+$1.0296`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$10.9228`
* **spot**: `-$30.2806`
* **vol**: `+$10.7061`
* **rate**: `+$0.0055`
* Step sum: `-$30.4919` | Model ΔP: `-$30.5000` | Audit residual: `-$0.0081`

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

* Model attribution is still subject to second-order truncation and path effects, especially when spot moves against the option.
* No relevant headline set was available, so there is no borrow, squeeze, or implied-vol catalyst to verify from the tape.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-04` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$337.5000` (+19.1%)
* **Model ΔP**: `+$374.8495`
* **Primary drivers**: **Delta PnL** (+73.0%) and **Vega PnL** (+28.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The model revaluation was driven primarily by the downside spot move, with delta doing most of the work on this put. Vega also added meaningfully because implied volatility rose sharply, but the blotter still ranks the move in the stock as the dominant modeled factor. There are no retrieved headlines, so the run should be read as a factor-led repricing rather than a catalyst-tied event. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The attribution coverage is strong and the residual is small, but observation reliability is flagged false and the IV calibration limitations mean the run should be treated as a coarse model read. The headline set is empty, so there is no independent news layer to confirm a catalyst explanation.

---

## 2. Observation Lock

* **As-of**: `2026-12-04` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 10.7%)
* **IV move**: +9.06 vol pts vs noise band ±8.48 pts (exceeds noise band)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-03`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$337.5000`
* **Model ΔP (engine)**: `+$374.8495`
* **Model vs Mark gap**: `+$37.3495` (+10.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$378.5810`

* **Method residual (ε_method)**: `-$3.7314` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$37.3495` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.0%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$273.6627` | +73.0% | Stock moved from $320.91 to $317.85 (-3.0600) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$6.2619` | +1.7% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$106.3565` | +28.4% | IV moved +9.06 vol pts (22.71% → 31.76%) |
| **Theta decay (Δt · Theta)** | `-$7.7002` | -2.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$3.7314` | -1.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$374.8495** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$3.7314` (1.0% of |model|)
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.02).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `-$31.5164` | Volga PnL: `+$38.2754`
* Combined: `+$6.7590` | Residual after: `-$10.4904`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* **Verifier reflect**: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV nois
* The delta-led attribution can still shift if the full surface or a different carry/dividend treatment changes the revaluation.
* Because no relevant headlines were retrieved, do not force a catalyst explanation; watch whether future tape confirms the implied volatility move or if it was just a mark reset.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-04` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$146.5000` (+66.4%)
* **Model ΔP**: `-$146.5000`
* **Primary drivers**: **Delta PnL** (-56.0%) and **Vega PnL** (-33.6%) and **Gamma PnL** (-9.1%).
* **Verdict**: The position was driven first by the down move in spot, with the put gaining from directional exposure as the underlying sold off. Vega also added to the revaluation because implied volatility rose, while theta partially offset the move; the remaining gap is consistent with higher-order truncation in the Taylor view rather than a separate catalyst. No named news catalyst was retrieved, so the tape reads as a model revaluation dominated by spot and supported by the vol shift.
* **Confidence**: **Medium** — The data quality is solid and the model reprice is calibrated, but the residual is not trivial and the move includes both spot and implied volatility effects. With no relevant headlines, Layer B context is absent, so the diagnosis stays centered on the blotter rather than an external event.

---

## 2. Observation Lock

* **As-of**: `2026-12-04` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 2.2%)
* **IV move**: +1.42 vol pts vs noise band ±0.09 pts (exceeds noise band)
* **Prior observation**: `2026-12-03`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$146.5000`
* **Model ΔP (engine)**: `-$146.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$134.7791`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$11.7209` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (8.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$82.0665` | -56.0% | Stock moved from $739.18 to $728.08 (-11.1000) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$13.3963` | -9.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$49.2096` | -33.6% | IV moved +1.39 vol pts (25.51% → 26.90%) |
| **Theta decay (Δt · Theta)** | `+$9.8932` | +6.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$11.7209` | -8.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$146.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$11.7209` (8.0% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$11.0385` | Volga PnL: `-$2.6722`
* Combined: `-$13.7107` | Residual after: `+$1.9899`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$9.8940`
* **spot**: `-$94.2845`
* **vol**: `-$62.1230`
* **rate**: `+$0.0449`
* Step sum: `-$146.4686` | Model ΔP: `-$146.5000` | Audit residual: `-$0.0314`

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

* Watch whether the residual stays contained if the position is rechecked with a full path reprice rather than the Taylor approximation.
* No catalyst layer was identified, so there is no borrow, squeeze, or IV-crush item to verify from headlines.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.51 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-04` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$652.0000` (-25.3%)
* **Model ΔP**: `-$652.0000`
* **Primary drivers**: **Delta PnL** (-112.2%) and **Gamma PnL** (+8.2%) and **Vega PnL** (+7.0%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The move is dominated by the call’s delta exposure to the lower spot tape, with gamma and vega partially offsetting that decline and theta adding a smaller carry drag. The residual is minimal, so the modeled revaluation is largely explained by the spot move rather than by a separate tape event. The American-versus-European gap is not material, so this is not an early-exercise case. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is limited by the observation lock and the absence of retrieved headlines, but the attribution coverage is high and the residual is low. The desk signal is internally consistent: the dominant modeled driver is clear, while the IV move is small and vega narrative is suppressed by the data-quality flags.

---

## 2. Observation Lock

* **As-of**: `2026-12-04` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.4%)
* **IV move**: +0.10 vol pts vs noise band ±0.14 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-03`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$652.0000`
* **Model ΔP (engine)**: `-$652.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$655.9051`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$3.9051` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.6%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$731.6866` | -112.2% | Stock moved from $739.18 to $728.08 (-11.1000) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$53.6927` | +8.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$45.5331` | +7.0% | IV moved +0.49 vol pts (16.62% → 17.11%) |
| **Theta decay (Δt · Theta)** | `-$23.4443` | -3.6% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$3.9051` | +0.6% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$652.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$3.9051` (0.6% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$4.1998`
* Combined: `+$4.1998` | Residual after: `-$0.2946`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `-$11.1000` vs next cash dividend `+$1.8890` (gap `-$9.2110`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$19.2250` vs `+$19.7849` (gap `-$0.5599`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.0000` — not material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.5605`
* **Dividend coverage** (dividend / time value): `0.12` — carry/theta case, not an early-exercise case
* **Vol (Taylor Vega PnL)**: `+$45.5331`
* **Residual (Taylor ε)**: `+$3.9051`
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
* Check whether any later full-surface reprice or quote update changes the spot-driven attribution, since the current run is a reference view from prior engine Greeks.
* Monitor the ex-div / carry setup only as a small background effect; the dividend does not create a material early-exercise premium here.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.12 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-04` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$102.5000` (+18.1%)
* **Model ΔP**: `+$102.5000`
* **Primary drivers**: **Delta PnL** (+94.7%) and **Vega PnL** (+6.3%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The move is dominated by the option’s high directional exposure to the stock’s higher close, with gamma adding a modest convexity boost. Vega also helped because implied volatility moved up, but the run should be read primarily as a spot-led revaluation rather than a pure vol event. The small residual is consistent with normal Taylor truncation and the American-style pricing framework, with no named catalyst available in the blotter to add a separate story. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is tempered by the observation lock and the absence of retrieved headlines, so there is no independent catalyst layer to challenge or confirm the modeled factor mix. The residual is small, but the surface diagnostics note model limitations, so the attribution should stay at a coarse level.

---

## 2. Observation Lock

* **As-of**: `2026-12-04` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 4.5%)
* **IV move**: -0.24 vol pts vs noise band ±9.81 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-03`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$102.5000`
* **Model ΔP (engine)**: `+$102.5000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$103.9463`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$1.4463` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.4%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$97.0574` | +94.7% | Stock moved from $47.43 to $48.45 (+1.0200) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$1.4353` | +1.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$6.4085` | +6.3% | IV moved +4.11 vol pts (24.33% → 28.44%) |
| **Theta decay (Δt · Theta)** | `-$0.9549` | -0.9% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$1.4463` | -1.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$102.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$1.4463` (1.4% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$2.3882` | other second-order: `+$0.8542`
* Combined: `-$1.5340` | Residual after: `+$0.0877`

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
* Watch whether the full revaluation remains close to the Taylor split if spot keeps moving, since truncation and American boundary effects can widen the gap.
* Because the contract is American and early exercise is economically relevant, verify dividend and time-value mechanics if the price path starts to flatten near the next ex-div window.
* **Assignment watch**: ex-div `2027-01-07` — Dividend coverage 2.83 (dividend $0.7080 vs time value $0.2500); ex-div is 34d out, expiry 42d out — early exercise is economically relevant.

---

### Position 8 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-04` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$0.0000` (+0.0%)
* **Model ΔP**: `+$0.0000`
* **Primary drivers**: **Vega PnL** (+49.4%) and **Theta decay** (-30.0%) and **Delta PnL** (-15.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The modeled move is dominated by the volatility revaluation in the FDM run, with the spot drift and carry effects playing smaller offsetting roles. Because the observation is locked and the market feed is flagged unreliable, this should be read as a model reprice rather than a clean market-to-market story. The large residual is consistent with higher-order truncation and the very short-dated option profile, but there is no named catalyst to attach to it. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Low** — Confidence is low because observation reliability is false, the vega narrative is explicitly suppressed, and there are no retrieved headlines or relevant microstructure tags. The residual band is high and the surface diagnostics show limitations, so the decomposition is only a rough reference view.

---

## 2. Observation Lock

* **As-of**: `2026-12-04` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +12.50 vol pts vs noise band ±23.47 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-03`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$0.0000`
* **Model ΔP (engine)**: `+$0.0000`
* **Model vs Mark gap**: `+$0.0000`
* **Explained ΔP (Taylor ex-residual)**: `+$0.0308`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0308` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (>1000%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.1042` | -15.4% | Stock moved from $1.24 to $1.22 (-0.0250) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0039` | +0.6% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$0.3338` | +49.4% | IV moved +14.91 vol pts (285.45% → 300.36%) |
| **Theta decay (Δt · Theta)** | `-$0.2027` | -30.0% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0308` | -4.6% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$0.0000** | **+0.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0308` (>1000% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.0220` | Volga PnL: `+$0.0313`
* Combined: `+$0.0092` | Residual after: `-$0.0400`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.2026`
* **spot**: `-$0.0839`
* **vol**: `+$0.2866`
* **rate**: `+$0.0000`
* Step sum: `+$0.0000` | Model ΔP: `+$0.0000` | Audit residual: `-$0.0000`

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
* Check whether the full-surface reprice or path effects would materially change the attribution, since the Taylor view is only approximate here.
* Because no relevant headlines were retrieved, do not force a borrow, squeeze, or implied-volatility catalyst without independent tape evidence.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0855 | level_proxy(t) = 0.2235
* Δskew = +0.0132 | Δlevel = +0.0076
* Put 655 delta=-0.1104 | Call 725 delta=0.5560
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.
