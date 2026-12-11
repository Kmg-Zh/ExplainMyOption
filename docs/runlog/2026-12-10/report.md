# Live book run — 2026-12-10

Run `2026-12-10-1796955303`. 8/8 legs diagnosed, 0 settled at expiry, 0 failed. `legs_narrated=8` `legs_silent=0` `llm_calls=13`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-10` | **Positions**: 8 | **Tickers**: AAPL, JPM, PLUG, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `-$554.5000`
* **Total Model PnL**: `-$581.3039`
* **Aggregate model vs mark gap**: `-$26.8039`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `JPM 340P 2026-12-18` | `+$1,005.6961` |
| 2 | `SPY 725C 2027-01-15` | `-$799.5000` |
| 3 | `AAPL 335C 2027-01-15` | `-$705.0000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `-$899.8130` |
| Gamma | `+$190.3171` |
| Vega | `+$264.8079` |
| Theta | `-$35.2693` |
| Residual | `-$101.3466` |

### Notable underlyings

* **SPY**: `-$1,187.5000` aggregate option PnL
* **JPM**: `+$998.6961` aggregate option PnL
* **AAPL**: `-$355.0000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-10` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$705.0000` (-31.0%)
* **Model ΔP**: `-$705.0000`
* **Primary drivers**: **Delta PnL** (-117.0%) and **Gamma PnL** (+9.0%) and **Vega PnL** (+8.1%).
* **Verdict**: The position was driven primarily by the underlying selloff, which pushed the call lower and dominated the one-day revaluation. Gamma and vega provided partial offsets, but they did not change the fact that delta was the main modeled factor. There are no retrieved headlines here, so the move is explained by the spot-and-vol repricing rather than a named catalyst.
* **Confidence**: **Medium** — The attribution is internally consistent and the observation is reliable, with high coverage and a low residual. Confidence stays medium because there are no retrieved headlines to tie the stock move to a specific catalyst, so Layer B is limited to background context only.

---

## 2. Observation Lock

* **As-of**: `2026-12-10` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 3.5%)
* **IV move**: -1.37 vol pts vs noise band ±0.68 pts (exceeds noise band)
* **Prior observation**: `2026-12-09`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$705.0000`
* **Model ΔP (engine)**: `-$705.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$718.8869`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$13.8869` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (2.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$824.7928` | -117.0% | Stock moved from $352.27 to $341.43 (-10.8400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$63.7881` | +9.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$56.7571` | +8.1% | IV moved +1.63 vol pts (25.46% → 27.09%) |
| **Theta decay (Δt · Theta)** | `-$14.6393` | -2.1% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$13.8869` | +2.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$705.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$13.8869` (2.0% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$9.8927` | other second-order: `+$0.4850`
* Combined: `+$10.3777` | Residual after: `+$3.5093`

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

* The main attribution could still be slightly distorted by Taylor truncation, but the residual is small and the model revaluation is already the cleanest read.
* No relevant headlines were retrieved, so there is no basis to add a squeeze, borrow, or IV-crush narrative beyond the observed spot and implied-vol move.

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-10` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$350.0000` (-48.4%)
* **Model ΔP**: `+$350.0000`
* **Primary drivers**: **Delta PnL** (+128.6%) and **Gamma PnL** (-26.2%).
* **Verdict**: The position was dominated by the adverse spot move in the underlying, with the call’s directional exposure as the main modeled driver of the one-day revaluation. Gamma and Vega both reduced the move, but they were secondary to the directional reprice; the tiny residual is consistent with normal Taylor truncation and quote noise rather than a separate event. There are no retrieved headlines or named microstructure tags, so Layer B is limited to the tape move itself.
* **Confidence**: **Medium** — Confidence is supported by reliable observations, high attribution coverage, and a low residual band. Confidence is capped at medium because the move is a model revaluation on previous-close Greeks, the spot move was modest rather than extreme, and there is no news catalyst to validate a broader story.

---

## 2. Observation Lock

* **As-of**: `2026-12-10` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.3%)
* **IV move**: -0.08 vol pts vs noise band ±0.07 pts (exceeds noise band)
* **Prior observation**: `2026-12-09`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$350.0000`
* **Model ΔP (engine)**: `+$350.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$343.8351`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$6.1649` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.8%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$449.9783` | +128.6% | Stock moved from $352.27 to $341.43 (-10.8400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$91.5689` | -26.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$29.3172` | -8.4% | IV moved +0.67 vol pts (22.30% → 22.97%) |
| **Theta decay (Δt · Theta)** | `+$14.7429` | +4.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$6.1649` | +1.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$350.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$6.1649` (1.8% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$2.3427`
* Combined: `+$2.3427` | Residual after: `+$3.8222`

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

* Watch for whether a fuller surface reprice would materially change the directional attribution, though current residuals look small.
* No named catalyst, borrow, or IV-crush signal was retrieved, so any follow-up should focus on the underlying spot path and quote quality rather than a separate event story.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-10` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$7.0000` (-77.8%)
* **Model ΔP**: `-$7.0000`
* **Primary drivers**: **Delta PnL** (-31.0%) and **Gamma PnL** (+28.5%) and **Vega PnL** (+15.7%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The run is dominated by the stock’s downside move against a far out-of-the-money call, so the modeled loss is primarily a delta-led revaluation. The gamma offset and higher implied volatility helped cushion the move, but they did not overcome the spot-driven decay in the option. With no retrieved headlines and observation marked unreliable, there is no supported Layer B catalyst to add; the residual is best treated as model/tape noise and higher-order truncation rather than a named event. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Low** — Confidence is low because the observation is flagged unreliable, attribution coverage is weak, and the residual band is high. There are no retrieved headlines to anchor a catalyst story, and the residual is too large to cleanly separate spot, vol, and truncation effects with conviction.

---

## 2. Observation Lock

* **As-of**: `2026-12-10` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +5.86 vol pts vs noise band ±3.96 pts (exceeds noise band)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-09`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$7.0000`
* **Model ΔP (engine)**: `-$7.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$4.9719`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$11.9719` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (171.0%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$18.8706` | -31.0% | Stock moved from $312.69 to $303.18 (-9.5100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$17.3587` | +28.5% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$9.5450` | +15.7% | IV moved +4.04 vol pts (25.52% → 29.56%) |
| **Theta decay (Δt · Theta)** | `-$3.0612` | -5.0% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$11.9719` | -19.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$7.0000** | **-11.5%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$11.9719` (171.0% of |model|)
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.92).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `-$20.7341` | Volga PnL: `+$3.4782`
* Combined: `-$17.2559` | Residual after: `+$5.2840`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$3.0583`
* **spot**: `-$5.5131`
* **vol**: `+$1.5710`
* **rate**: `-$0.0001`
* Step sum: `-$7.0005` | Model ΔP: `-$7.0000` | Audit residual: `+$0.0005`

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
* Monitor whether the next reprice remains dominated by spot sensitivity versus higher-order truncation, since the move is large relative to the option’s small model value.
* No named catalyst or microstructure mechanism is supported by the digest here; keep watching for any confirmed borrow, squeeze, or IV-crush evidence before adding a Layer B explanation.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-10` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$1,032.5000` (+35.7%)
* **Model ΔP**: `+$1,005.6961`
* **Primary drivers**: **Delta PnL** (+84.8%) and **Vega PnL** (+18.4%).
* **Verdict**: The move is dominated by the put’s delta response to the stock decline, with gamma adding a smaller convexity lift and theta a minor drag. Vega also helped because implied volatility rose sharply, but the tape still reads primarily as a spot-led revaluation rather than a vol-only event. The headline set provides no JPM-specific catalyst, so the residual is best treated as model noise and higher-order revaluation effects rather than a news-driven gap.
* **Confidence**: **Medium** — Attribution coverage is high and the dominant factor is clear, but the residual is only moderate and the vol move is unusually large relative to the spot move. The available headlines are non-specific, so there is no concrete catalyst to anchor the Layer B explanation.

---

## 2. Observation Lock

* **As-of**: `2026-12-10` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 6.0%)
* **IV move**: +21.02 vol pts vs noise band ±12.88 pts (exceeds noise band)
* **Prior observation**: `2026-12-09`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$1,032.5000`
* **Model ΔP (engine)**: `+$1,005.6961`
* **Model vs Mark gap**: `-$26.8039` (-2.7% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$1,060.1439`

* **Method residual (ε_method)**: `-$54.4477` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$26.8039` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (5.4%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$852.3368` | +84.8% | Stock moved from $312.69 to $303.18 (-9.5100) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$41.2917` | +4.1% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$185.0966` | +18.4% | IV moved +21.02 vol pts (41.41% → 62.43%) |
| **Theta decay (Δt · Theta)** | `-$18.5812` | -1.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$54.4477` | -5.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$1,005.6961** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$54.4477` (5.4% of |model|)
* **Regime**: the move this day is outside the range where a Taylor expansion is valid (r_spot = 0.05).
  The Greek decomposition below is shown for reference; the headline attribution comes from full revaluation.

### Second-order Taylor (vanna, volga) — reference only, see Regime above
* Vanna PnL: `-$121.5166` | Volga PnL: `+$81.7127`
* Combined: `-$39.8040` | Residual after: `-$14.6438`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$18.5720`
* **spot**: `+$897.6039`
* **vol**: `+$126.6650`
* **rate**: `+$0.0139`
* Step sum: `+$1,005.7109` | Model ΔP: `+$1,005.6961` | Audit residual: `-$0.0147`

### Diagnostic tool summary

* **Tools run** (4 total; costly 1/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`, `path_reprice`

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Delta / spot move**._

_Intel note: The only JPM-specific item is a bare company reference with no actionable headline content. The other item is generic earnings-trading education from a market venue and is not specific to JPM._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

1. **JPM** _(Source: tavily.com/knowledge/company/t9xYkr9jE0SB)_
   Single-item company reference for JPMorgan Chase; no event, catalyst, or PnL-relevant headline content is provided.

_Peer / sector background (indirect context, not a required catalyst):_

2. **Cboe Global Markets on Instagram: "Trade the number, not just the stock. Three steps connect a company's earnings release to a tradeabl…"** _(Source: instagram.com)_
   General market education content about trading around earnings; not specific to JPM and kept only as background tape.

---

## 7. Risk Watchlist

* Higher-order convexity and full-surface revaluation can still account for the residual when spot and implied volatility both move materially.
* Verify whether the implied volatility jump persists in the next mark; the tape currently shows volatility as an important but secondary contributor, not a standalone catalyst.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-10` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$388.0000` (+130.6%)
* **Model ΔP**: `-$388.0000`
* **Primary drivers**: **Delta PnL** (-55.3%) and **Vega PnL** (-20.4%) and **Gamma PnL** (-17.2%).
* **Verdict**: The move was dominated by the underlying selloff, with the position’s negative delta doing most of the work in the full revaluation. Gamma and implied volatility added to the loss, while theta partially offset it. No named headline catalyst was retrieved, so the tape is best read as a model-driven spot and reprice story rather than a news-led one.
* **Confidence**: **Medium** — Confidence is medium because the dominant factor is clear and observation quality is reliable, but the residual is not trivial and the attribution remains a modeled revaluation rather than a pure mark-to-market. With no relevant headlines or microstructure tokens, there is no auxiliary catalyst evidence to sharpen the story beyond spot, vol, and second-order effects.

---

## 2. Observation Lock

* **As-of**: `2026-12-10` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.8%)
* **IV move**: +1.67 vol pts vs noise band ±0.10 pts (exceeds noise band)
* **Prior observation**: `2026-12-09`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$388.0000`
* **Model ΔP (engine)**: `-$388.0000`
* **Model vs Mark gap**: `+$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$347.0110`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$40.9890` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (10.6%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$214.5115` | -55.3% | Stock moved from $724.75 to $703.50 (-21.2500) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$66.6994` | -17.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$79.3362` | -20.4% | IV moved +1.95 vol pts (26.07% → 28.02%) |
| **Theta decay (Δt · Theta)** | `+$13.5361` | +3.5% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$40.9890` | -10.6% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$388.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$40.9890` (10.6% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$32.2966` | Volga PnL: `-$4.5104`
* Combined: `-$36.8070` | Residual after: `-$4.1820`

### Sequential full revaluation (t → S → σ → r)
* **time**: `+$13.5340`
* **spot**: `-$286.7204`
* **vol**: `-$114.7969`
* **rate**: `-$0.0383`
* Step sum: `-$388.0215` | Model ΔP: `-$388.0000` | Audit residual: `+$0.0216`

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

* Second-order convexity and truncation can still distort the Greek split around a larger spot move, so keep an eye on whether the full revaluation continues to outpace the Taylor bucket.
* No relevant catalyst tags were provided, so there is no borrow, squeeze, or IV-crush narrative to verify from the tape.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.28 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-10` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$799.5000` (-48.9%)
* **Model ΔP**: `-$799.5000`
* **Primary drivers**: **Delta PnL** (-138.4%) and **Gamma PnL** (+28.3%) and **Vega PnL** (+15.1%).
* **Verdict**: The move is dominated by the option’s directional exposure to the underlying’s decline, with gamma partially offsetting the drop and a smaller positive vol effect cushioning the revaluation. This is a clean factor-led repricing rather than a catalyst-driven tape; no relevant headlines were retrieved, and the residual is small enough to leave the modeled delta story intact.
* **Confidence**: **Medium** — The data quality is solid and the attribution coverage is high, but the run still relies on a Taylor decomposition over a sizable spot move, so some higher-order drift can remain in the residual. There are no retrieved headlines or independent catalyst mechanisms to challenge or refine the modeled driver.

---

## 2. Observation Lock

* **As-of**: `2026-12-10` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.8%)
* **IV move**: +0.80 vol pts vs noise band ±0.09 pts (exceeds noise band)
* **Prior observation**: `2026-12-09`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$799.5000`
* **Model ΔP (engine)**: `-$799.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$785.5911`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$13.9089` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.7%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$1,106.5541` | -138.4% | Stock moved from $724.75 to $703.50 (-21.2500) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$225.9712` | +28.3% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$120.8512` | +15.1% | IV moved +1.32 vol pts (17.29% → 18.60%) |
| **Theta decay (Δt · Theta)** | `-$25.8594` | -3.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$13.9089` | -1.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$799.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$13.9089` (1.7% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$4.4480`
* Combined: `+$4.4480` | Residual after: `-$18.3569`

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

* Watch for higher-order truncation effects if the spot move extends further, since the Greek decomposition is a reference view and not a full reprice.
* No named catalyst is available in the blotter, so there is nothing to verify on borrow, squeeze, or implied volatility from the news tape.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.23 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-10` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$37.5000` (-5.7%)
* **Model ΔP**: `-$37.5000`
* **Primary drivers**: **Delta PnL** (-99.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The move is dominated by the option’s delta exposure to the lower stock price, with gamma and theta only minor offsets and a negligible method residual. This is a clean model revaluation rather than a story driven by news flow, and there are no retrieved headlines to add a separate catalyst layer. The American option’s early-exercise value is material versus the European cross-check, so the dividend/exercise boundary is part of the pricing context rather than a separate event-driven explanation. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is moderate because the attribution is tightly concentrated in the modeled delta leg, but observation reliability is flagged false and no headlines were retrieved. The residual is negligible, yet the early-exercise premium is material, so the American boundary matters in the valuation even though it does not change the dominant driver.

---

## 2. Observation Lock

* **As-of**: `2026-12-10` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 6.4%)
* **IV move**: -4.30 vol pts vs noise band ±12.63 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-09`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$37.5000`
* **Model ΔP (engine)**: `-$37.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$37.4987`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0013` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.0%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$37.2686` | -99.4% | Stock moved from $48.40 to $48.01 (-0.3900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.1697` | +0.5% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$0.6807` | +1.8% | IV moved +0.49 vol pts (29.60% → 30.10%) |
| **Theta decay (Δt · Theta)** | `-$1.0804` | -2.9% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0013` | -0.0% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$37.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0013` (0.0% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.1020`
* Combined: `+$0.1020` | Residual after: `-$0.1033`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `-$0.3900` vs next cash dividend `+$0.7080` (gap `+$0.3180`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$6.2500` vs `+$6.0679` (gap `+$0.1821`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.5707` — material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.3889`
* **Dividend coverage** (dividend / time value): `2.95` — early exercise is economically relevant
* **Vol (Taylor Vega PnL)**: `+$0.6807`
* **Residual (Taylor ε)**: `-$0.0013`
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
* The attribution is stable at the current move size, but the American early-exercise boundary can still matter near ex-div and expiry.
* Verify whether the dividend/exercise relationship remains material if spot or implied volatility shifts further; there is no supported borrow or IV-crush narrative from the digest.
* **Assignment watch**: ex-div `2027-01-08` — Dividend coverage 2.95 (dividend $0.7080 vs time value $0.2400); ex-div is 29d out, expiry 36d out — early exercise is economically relevant.

---

### Position 8 — `PLUG 4C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `PLUG 4C 2026-12-18`  
**Analysis Date**: `2026-12-10` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$0.0000` (+0.0%)
* **Model ΔP**: `+$0.0000`
* **Primary drivers**: **Vega PnL** (+49.4%) and **Theta decay** (-30.4%) and **Delta PnL** (-12.2%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The modeled move is led by Vega, with theta decay and delta offsetting part of the revaluation, but the attribution does not explain this move cleanly and needs human review. The residual is large relative to the modeled change, so the desk should treat this as a terminal-break case where the path reprice and the Taylor buckets do not fully reconcile. No relevant headlines were retrieved, so there is no Layer B catalyst to attach beyond the observation lock and the unexplained break. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Vega story not falsifiable from quote Gaps: Vega narrative suppressed by quote noise band
* **Confidence**: **Low** — Confidence is low because observation quality is weak, the residual is large, and the playbook explicitly says the attribution does not explain the move. The vol move is extreme, but the system also suppresses a Vega narrative here, so the gap remains unexplained rather than fully attributed.

---

## 2. Observation Lock

* **As-of**: `2026-12-10` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `unquoted`
* **IV move**: +62.50 vol pts vs noise band ±68.57 pts (inside noise band — **Vega story not falsifiable**)
* **Deep OTM/ITM**: Vega near zero — treat IV moves with caution.
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-09`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$0.0000`
* **Model ΔP (engine)**: `+$0.0000`
* **Model vs Mark gap**: `+$0.0000` (+100.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$0.0795`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0795` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (>1000%)
  Escalation basis: method residual — today's option quote tier is `unquoted`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$0.1304` | -12.2% | Stock moved from $1.09 to $1.06 (-0.0300) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0060` | +0.6% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$0.5306` | +49.4% | IV moved +33.63 vol pts (407.25% → 440.88%) |
| **Theta decay (Δt · Theta)** | `-$0.3267` | -30.4% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0795` | -7.4% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$0.0000** | **+0.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0795` (>1000% of |model|)
* **Terminal break**: diagnostic budget exhausted with large unexplained residual/gap; the factor story is not reliable and needs human review.

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$0.0439` | Volga PnL: `+$0.0792`
* Combined: `+$0.0353` | Residual after: `-$0.1148`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$0.3263`
* **spot**: `-$0.0909`
* **vol**: `+$0.4173`
* **rate**: `-$0.0000`
* Step sum: `-$0.0000` | Model ΔP: `+$0.0000` | Audit residual: `+$0.0000`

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
* The remaining gap is unexplained at the current attribution granularity; verify whether the full reprice, quote quality, or higher-order path effects are dominating.
* No named catalyst was retrieved, so watch for any later confirmation from headlines or tape that could clarify the vol revaluation or other market-side distortion.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0874 | level_proxy(t) = 0.2346
* Δskew = +0.0087 | Δlevel = +0.0123
* Put 655 delta=-0.1930 | Call 725 delta=0.3227
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.
