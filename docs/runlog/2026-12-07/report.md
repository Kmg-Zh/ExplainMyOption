# Live book run — 2026-12-07

Run `2026-12-07-1796696106`. 8/8 legs diagnosed, 0 settled at expiry, 0 failed. `legs_narrated=7` `legs_silent=1` `llm_calls=10`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-07` | **Positions**: 8 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `-$14.0000`
* **Total Model PnL**: `-$14.0000`
* **Aggregate model vs mark gap**: `+$0.0000`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `SPY 725C 2027-01-15` | `-$328.5000` |
| 2 | `JPM 340P 2026-12-18` | `+$325.0000` |
| 3 | `AAPL 335C 2027-01-15` | `+$195.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `-$51.7586` |
| Gamma | `+$23.6699` |
| Vega | `+$106.0197` |
| Theta | `-$88.7795` |
| Residual | `-$3.1515` |

### Notable underlyings

* **SPY**: `-$390.5000` aggregate option PnL
* **JPM**: `+$286.0000` aggregate option PnL
* **AAPL**: `+$60.0000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-07` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$195.0000` (+10.1%)
* **Model ΔP**: `+$195.0000`
* **Primary drivers**: **Delta PnL** (+124.0%) and **Theta decay** (-24.1%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The option’s move is dominated by the underlying share advance, with gamma adding a small convexity lift and theta partially offsetting the revaluation. Vega was a minor drag, but the feed marks observation as unreliable and explicitly suppresses a Vega narrative, so the clean read is that this was primarily a spot-driven repricing within the model. There are no retrieved headlines or named microstructure tags, so there is no separate catalyst layer to add beyond the stock move itself. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is tempered by the observation lock and the lack of headlines, even though attribution coverage is high and the residual is low. The dominant factor is clear from the blotter, but the tape does not support a richer event story.

---

## 2. Observation Lock

* **As-of**: `2026-12-07` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 7.0%)
* **IV move**: +0.24 vol pts vs noise band ±1.95 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-04`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$195.0000`
* **Model ΔP (engine)**: `+$195.0000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$193.2976`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.7024` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.9%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$241.7986` | +124.0% | Stock moved from $345.87 to $349.46 (+3.5900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$7.4671` | +3.8% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$8.8869` | -4.6% | IV moved -0.21 vol pts (26.51% → 26.30%) |
| **Theta decay (Δt · Theta)** | `-$47.0812` | -24.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.7024` | +0.9% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$195.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.7024` (0.9% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.3081`
* Combined: `+$0.3081` | Residual after: `+$1.3942`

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
* Watch for Taylor truncation or a full-surface reprice if the underlying move accelerates further, since the current decomposition is a close reference view rather than a guarantee of future linearity.
* No catalyst tags were retrieved, so there is no borrow, squeeze, or IV-crush mechanism to verify from the headline set.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-07` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$135.0000` (+26.5%)
* **Model ΔP**: `-$135.0000`
* **Primary drivers**: **Delta PnL** (-86.3%) and **Vega PnL** (-34.6%) and **Theta decay** (+26.4%).
* **Verdict**: The position was driven primarily by the stock’s upward move, which reduced the value of the short call through the dominant delta leg, with gamma adding a smaller convexity drag. Vega also moved against the position as implied volatility firmed, but it was secondary to the spot effect; the small residual is consistent with ordinary higher-order model effects rather than a separate catalyst. Early exercise is not a factor here because the American premium is negligible versus the European cross-check.
* **Confidence**: **Medium** — Confidence is medium because the attribution coverage is strong and observation quality is reliable, but the move is still a close-to-close model revaluation with a modest residual and no retrieved headlines to provide catalyst context. The valuation setup supports the delta-led diagnosis, while the vol change is present but not large enough to override the primary spot story.

---

## 2. Observation Lock

* **As-of**: `2026-12-07` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 4.7%)
* **IV move**: +1.52 vol pts vs noise band ±0.35 pts (exceeds noise band)
* **Prior observation**: `2026-12-04`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$135.0000`
* **Model ΔP (engine)**: `-$135.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$136.7775`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.7775` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.3%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$116.4506` | -86.3% | Stock moved from $345.87 to $349.46 (+3.5900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$9.2652` | -6.9% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$46.7354` | -34.6% | IV moved +1.11 vol pts (21.32% → 22.42%) |
| **Theta decay (Δt · Theta)** | `+$35.6738` | +26.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.7775` | +1.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$135.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.7775` (1.3% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$2.7985` | other second-order: `-$0.2530`
* Combined: `-$3.0515` | Residual after: `+$4.8289`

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

* Track whether the next close introduces a larger gap between the Taylor approximation and the full revaluation, especially if spot accelerates further or the curve re-prices more sharply.
* No early-exercise distortion is evident; the remaining time value still dominates the dividend-related boundary check.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-07` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$39.0000` (-59.5%)
* **Model ΔP**: `-$39.0000`
* **Primary drivers**: **Delta PnL** (-72.3%) and **Theta decay** (-70.8%) and **Vega PnL** (+19.1%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The move is best explained by the option’s delta exposure to the stock’s decline, with theta also weighing on the mark and gamma partly cushioning the slide. The residual is consistent with higher-order model effects and quote noise around a small spot move; there is no headline set to support a separate catalyst story, and the American premium is negligible so early exercise is not a factor. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is limited by the observation lock and the lack of retrieved headlines, while the residual remains material enough to leave some of the model move unexplained by the first-order Greek stack. The market feed is calibrated, but the diagnostic should stay coarse because there is no auxiliary catalyst evidence to tighten the story.

---

## 2. Observation Lock

* **As-of**: `2026-12-07` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 71.7%)
* **IV move**: +2.08 vol pts vs noise band ±1.79 pts (exceeds noise band)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-04`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$39.0000`
* **Model ΔP (engine)**: `-$39.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$43.4032`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$4.4032` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (11.3%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$28.2009` | -72.3% | Stock moved from $317.85 to $314.78 (-3.0700) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$4.9715` | +12.7% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$7.4396` | +19.1% | IV moved +0.73 vol pts (25.10% → 25.83%) |
| **Theta decay (Δt · Theta)** | `-$27.6134` | -70.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$4.4032` | +11.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$39.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$4.4032` (11.3% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$2.0835` | other second-order: `+$0.1925`
* Combined: `-$1.8910` | Residual after: `+$6.2942`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$26.4362`
* **spot**: `-$16.2355`
* **vol**: `+$3.6809`
* **rate**: `+$0.0060`
* Step sum: `-$38.9847` | Model ΔP: `-$39.0000` | Audit residual: `-$0.0153`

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
* Layer A: a modest spot move can still leave meaningful truncation and path effects in a deep-out-of-the-money call, so the residual should be treated as model arithmetic rather than a separate event.
* Layer B: no headline-backed mechanism was retrieved, so there is no borrow, squeeze, or IV-crush narrative to verify on this run.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-07` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$325.0000` (+14.5%)
* **Model ΔP**: `+$325.0000`
* **Primary drivers**: **Delta PnL** (+88.7%) and **Vega PnL** (+18.1%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The option gain was driven primarily by the underlying slipping, which favored the put and dominated the day’s revaluation. Vega also helped because implied volatility rose, but that effect was secondary and the tape is not reliable enough to force a richer volatility narrative. The small residual is consistent with second-order and model-boundary effects rather than a separate catalyst. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The factor split is clear and the attribution coverage is high, but observation reliability is marked false and the residual is not zero. There are no retrieved headlines, so Layer B remains limited to the market move and model diagnostics rather than a named external catalyst.

---

## 2. Observation Lock

* **As-of**: `2026-12-07` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 7.4%)
* **IV move**: +7.01 vol pts vs noise band ±12.51 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-04`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$325.0000`
* **Model ΔP (engine)**: `+$325.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$336.9480`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$11.9480` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (3.7%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$288.1536` | +88.7% | Stock moved from $317.85 to $314.78 (-3.0700) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$4.7041` | +1.4% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$58.7735` | +18.1% | IV moved +7.95 vol pts (22.64% → 30.59%) |
| **Theta decay (Δt · Theta)** | `-$14.6832` | -4.5% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$11.9480` | -3.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$325.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$11.9480` (3.7% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$19.9960` | Volga PnL: `+$17.4342`
* Combined: `-$2.5618` | Residual after: `-$9.3863`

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
* Check whether the full revaluation remains stable if the spot move is larger than the local Taylor approximation can comfortably absorb.
* Because the feed is incomplete and observation reliability is false, verify whether the volatility move is a clean chain re-mark or partly a quote-quality effect.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-07` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$62.0000` (+16.9%)
* **Model ΔP**: `-$62.0000`
* **Primary drivers**: **Delta PnL** (-123.6%) and **Theta decay** (+67.8%) and **Vega PnL** (-38.8%).
* **Verdict**: The move is primarily explained by the put’s negative delta responding to the lower underlying, with gamma adding a smaller convexity tail. Theta partially offset the revaluation, while the remaining gap is modest and consistent with Taylor truncation and repricing noise rather than a separate event-driven catalyst.
* **Confidence**: **Medium** — The attribution is supported by reliable observation and high coverage from the model, but the residual is not zero and the surface diagnostics show some model limitations. No relevant headlines were retrieved, so there is no Layer B catalyst to anchor beyond the blotter’s factor story; the American early-exercise premium is negligible for this setup.

---

## 2. Observation Lock

* **As-of**: `2026-12-07` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.4%)
* **IV move**: +0.53 vol pts vs noise band ±0.06 pts (exceeds noise band)
* **Prior observation**: `2026-12-04`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$62.0000`
* **Model ΔP (engine)**: `-$62.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$65.4955`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$3.4955` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (5.6%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$76.6287` | -123.6% | Stock moved from $728.08 to $721.14 (-6.9400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$6.8749` | -11.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$24.0318` | -38.8% | IV moved +0.52 vol pts (26.90% → 27.42%) |
| **Theta decay (Δt · Theta)** | `+$42.0399` | +67.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$3.4955` | +5.6% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$62.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$3.4955` (5.6% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$2.7835` | other second-order: `-$0.3269`
* Combined: `-$3.1104` | Residual after: `+$6.6059`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$41.9380`
* **spot**: `-$78.7251`
* **vol**: `-$25.2212`
* **rate**: `+$0.1339`
* Step sum: `-$61.8744` | Model ΔP: `-$62.0000` | Audit residual: `-$0.1256`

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

* Check whether the next reprice remains dominated by spot sensitivity, since higher-order effects can matter when the underlying keeps moving.
* Because no relevant headlines were retrieved, there is no borrow, squeeze, or IV-crush tape to verify; treat the move as a clean model revaluation unless fresh catalyst evidence appears.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.44 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-07` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$328.5000` (-17.1%)
* **Model ΔP**: `-$328.5000`
* **Primary drivers**: **Delta PnL** (-117.5%) and **Vega PnL** (+33.9%) and **Theta decay** (-22.4%).
* **Verdict**: The move was dominated by the option’s directional exposure to the stock decline, with the Greeks showing delta as the main modeled driver and the rest of the Taylor stack partly offsetting it. The small residual is consistent with normal higher-order effects rather than a separate story. No relevant headlines were retrieved, so Layer B does not add a named catalyst; this run is a clean model revaluation driven by the spot move and carry.
* **Confidence**: **Medium** — Confidence is medium because the attribution coverage is strong and the residual is small, but the market feed is headline-light and the surface diagnostics note some engine limitations. The move is well explained by the modeled delta leg, with gamma, vega, and theta acting as secondary offsets inside the same revaluation.

---

## 2. Observation Lock

* **As-of**: `2026-12-07` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 0.6%)
* **IV move**: +0.85 vol pts vs noise band ±0.05 pts (exceeds noise band)
* **Prior observation**: `2026-12-04`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$328.5000`
* **Model ΔP (engine)**: `-$328.5000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$325.5673`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$2.9327` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.9%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$385.9824` | -117.5% | Stock moved from $728.08 to $721.14 (-6.9400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$22.5646` | +6.9% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$111.3092` | +33.9% | IV moved +1.14 vol pts (17.10% → 18.24%) |
| **Theta decay (Δt · Theta)** | `-$73.4587` | -22.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$2.9327` | -0.9% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$328.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$2.9327` (0.9% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$2.5420`
* Combined: `+$2.5420` | Residual after: `-$5.4747`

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

* Higher-order convexity and truncation remain the main check on the Taylor split, but the residual is small enough that they do not change the core diagnosis.
* No Layer B catalyst was supplied; verify whether future sessions bring a named news or microstructure driver before assigning any non-model explanation.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.12 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-07` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$27.5000` (+4.1%)
* **Model ΔP**: `+$27.5000`
* **Primary drivers**: **Delta PnL** (+93.8%) and **Vega PnL** (+17.6%) and **Theta decay** (-10.9%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-07` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 6.5%)
* **IV move**: +4.93 vol pts vs noise band ±14.27 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-04`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$27.5000`
* **Model ΔP (engine)**: `+$27.5000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$27.7270`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.2270` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.8%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$25.8032` | +93.8% | Stock moved from $48.45 to $48.72 (+0.2700) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0801` | +0.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$4.8510` | +17.6% | IV moved +3.29 vol pts (27.86% → 31.15%) |
| **Theta decay (Δt · Theta)** | `-$3.0073` | -10.9% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.2270` | -0.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$27.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.2270` (0.8% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.4838` | Volga PnL: `+$0.6301`
* Combined: `+$0.1464` | Residual after: `-$0.3733`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Observation unreliable — event linkage suppressed; reconcile marks before catalyst stories._


---

## 7. Risk Watchlist

* No action needed; move is within theta/carry tolerance.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 2.78 (dividend $0.7080 vs time value $0.2550); ex-div is 32d out, expiry 39d out — early exercise is economically relevant.

---

### Position 8 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-07` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$3.0000` (+300.0%)
* **Model ΔP**: `+$3.0000`
* **Primary drivers**: **Vega PnL** (+110.0%) and **Theta decay** (-21.6%) and **Delta PnL** (-8.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The run is dominated by a revaluation from the sharp rise in implied volatility, with the spot decline playing a secondary drag and theta also working against the position. Because the observation is unreliable and the residual is material, the Taylor split should be treated as a reference view rather than a full explanation; the headline result is still the model’s vega-led repricing. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Low** — Confidence is low because the feed is flagged as observation unreliable, the residual is elevated, and there are no headlines to supply an external catalyst check. The model also notes deferred local-vol calibration, so the move is best read as a model reprice with higher-order effects left in the residual.

---

## 2. Observation Lock

* **As-of**: `2026-12-07` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +100.00 vol pts vs noise band ±37.27 pts (exceeds noise band)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-04`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$3.0000`
* **Model ΔP (engine)**: `+$3.0000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$2.4224`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$0.5776` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (19.3%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.2512` | -8.4% | Stock moved from $1.22 to $1.16 (-0.0600) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0225` | +0.8% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$3.3006` | +110.0% | IV moved +154.47 vol pts (299.38% → 453.85%) |
| **Theta decay (Δt · Theta)** | `-$0.6494` | -21.6% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$0.5776` | +19.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$3.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$0.5776` (19.3% of |model|)
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.09).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `-$0.5234` | Volga PnL: `+$3.0504`
* Combined: `+$2.5270` | Residual after: `-$1.9494`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.5695`
* **spot**: `-$0.1154`
* **vol**: `+$3.6849`
* **rate**: `+$0.0000`
* Step sum: `+$3.0000` | Model ΔP: `+$3.0000` | Audit residual: `-$0.0000`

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
* Higher-order convexity and path effects can still distort the Taylor split when the spot move is small but the residual is elevated; verify with the full revaluation path if needed.
* With no relevant headlines or microstructure tokens retrieved, do not force a squeeze, borrow, or IV-crush narrative beyond the observed implied-volatility jump.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0822 | level_proxy(t) = 0.2305
* Δskew = -0.0033 | Δlevel = +0.0069
* Put 655 delta=-0.1284 | Call 725 delta=0.4889
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.
