# Live book run — 2026-12-02

Run `2026-12-02-1796264106`. 7/8 legs diagnosed, 0 settled at expiry, 1 failed. `legs_narrated=6` `legs_silent=1` `llm_calls=11`.

# Portfolio Option Diagnostic Report

**Analysis Date**: `2026-12-02` | **Positions**: 7 | **Tickers**: AAPL, JPM, SPY, VZ

---

## Portfolio Executive Summary

* **Total Mark MTM PnL**: `-$40.0000`
* **Total Model PnL**: `-$40.0000`
* **Aggregate model vs mark gap**: `-$0.0000`

| Rank | Contract | PnL ($) |
| ---: | :--- | ---: |
| 1 | `SPY 725C 2027-01-15` | `-$139.0000` |
| 2 | `VZ 42C 2027-01-15` | `+$117.5000` |
| 3 | `JPM 340P 2026-12-18` | `-$92.5000` |

### Aggregate factor attribution

| Factor | Portfolio ($) |
| :--- | ---: |
| Delta | `+$1.4423` |
| Gamma | `+$3.8294` |
| Vega | `-$6.5497` |
| Theta | `-$36.4414` |
| Residual | `-$2.2806` |

### Notable underlyings

* **VZ**: `+$117.5000` aggregate option PnL
* **SPY**: `-$114.5000` aggregate option PnL
* **JPM**: `-$80.5000` aggregate option PnL

---

## Position Detail

### Position 1 — `AAPL 335C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 335C 2027-01-15`  
**Analysis Date**: `2026-12-02` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$12.5000` (+0.6%)
* **Model ΔP**: `+$12.5000`
* **Primary drivers**: **Vega PnL** (+58.3%) and **Delta PnL** (-23.7%) and **Theta decay** (-17.8%).
* **Verdict**: Nothing to explain. The move is accounted for by carry and a small spot move; the unexplained portion is within tolerance. No news search was performed.
* **Confidence**: **Medium** — Escalation metric is at or below the quiet-day threshold; see the Mark Reconciliation section for the exact figures.

---

## 2. Observation Lock

* **As-of**: `2026-12-02` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 6.4%)
* **IV move**: +1.42 vol pts vs noise band ±1.81 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-01`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$12.5000`
* **Model ΔP (engine)**: `+$12.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$12.6307`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.1307` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.0%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities) (the components largely offset, so % Share is of the gross movement Σ|component|):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$17.8172` | -23.7% | Stock moved from $351.19 to $350.95 (-0.2400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0310` | +0.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$43.7440` | +58.3% | IV moved +1.10 vol pts (24.33% → 25.43%) |
| **Theta decay (Δt · Theta)** | `-$13.3271` | -17.8% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.1307` | -0.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$12.5000** | **+16.7%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.1307` (1.0% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.1550` | Volga PnL: `+$0.2422`
* Combined: `+$0.3972` | Residual after: `-$0.5279`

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

---

### Position 2 — `AAPL 360C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `AAPL 360C 2027-01-15`  
**Analysis Date**: `2026-12-02` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$25.0000` (-3.4%)
* **Model ΔP**: `+$25.0000`
* **Primary drivers**: **Theta decay** (+50.9%) and **Delta PnL** (+39.2%) and **Vega PnL** (+10.4%).
* **Verdict**: The modeled move is dominated by time decay in the short-dated call, with delta from the small spot drift and a smaller vega contribution working alongside it. The Taylor residual is negligible, so the FDM revaluation is well explained by the listed Greeks rather than by any separate event or microstructure effect. With no relevant headlines retrieved and the catalyst critic skipped, there is no Layer B mechanism to add beyond the model-based decay story.
* **Confidence**: **Medium** — Confidence is supported by reliable observations, high attribution coverage, and a low residual band. The main limitation is that the run is a model revaluation with no headline context, so the diagnosis should stay at the factor level and not overstate any external catalyst.

---

## 2. Observation Lock

* **As-of**: `2026-12-02` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 3.5%)
* **IV move**: -0.29 vol pts vs noise band ±0.27 pts (exceeds noise band)
* **Prior observation**: `2026-12-01`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$25.0000`
* **Model ΔP (engine)**: `+$25.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$25.0853`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.0853` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.3%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$9.7937` | +39.2% | Stock moved from $351.19 to $350.95 (-0.2400) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$0.0429` | -0.2% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$2.6013` | +10.4% | IV moved -0.05 vol pts (21.12% → 21.06%) |
| **Theta decay (Δt · Theta)** | `+$12.7333` | +50.9% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.0853` | -0.3% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$25.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.0853` (0.3% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `-$0.0051`
* Combined: `-$0.0051` | Residual after: `-$0.0802`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_No catalyst search — move below materiality / observation lock._


---

## 7. Risk Watchlist

* Check whether the same decay profile persists as expiry approaches, since short-dated theta can remain the main source of model movement.
* No relevant catalyst tape was retrieved, so there is nothing to verify on borrow, squeeze, or implied volatility narratives.

---

### Position 3 — `JPM 340C 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340C 2026-12-18`  
**Analysis Date**: `2026-12-02` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$12.0000` (+8.5%)
* **Model ΔP**: `+$12.0000`
* **Primary drivers**: **Delta PnL** (+141.8%) and **Theta decay** (-100.3%) and **Vega PnL** (+57.6%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The run is driven primarily by the stock’s modest upward move, with the option revaluation led by delta and a smaller assist from gamma. Vega also contributed, but the tape is not calling for a separate volatility narrative because the observation is locked and the Vega story is suppressed; the small residual is consistent with ordinary truncation and model noise rather than a distinct catalyst. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The attribution is internally consistent and the dominant driver is clear, but observation reliability is flagged false and the residual band is only medium. With no retrieved headlines and a locked catalyst search, there is no independent Layer B confirmation beyond the model revaluation.

---

## 2. Observation Lock

* **As-of**: `2026-12-02` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 6.5%)
* **IV move**: +0.10 vol pts vs noise band ±0.28 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-01`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$12.0000`
* **Model ΔP (engine)**: `+$12.0000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$12.6966`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.6966` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (5.8%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$17.0135` | +141.8% | Stock moved from $324.11 to $325.10 (+0.9900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.7978` | +6.6% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$6.9174` | +57.6% | IV moved +0.39 vol pts (22.37% → 22.76%) |
| **Theta decay (Δt · Theta)** | `-$12.0321` | -100.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.6966` | -5.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$12.0000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.6966` (5.8% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `+$0.3964` | other second-order: `+$0.0522`
* Combined: `+$0.4487` | Residual after: `-$1.1453`

### Sequential full revaluation (t → S → σ → r)
* **time**: `-$12.0301`
* **spot**: `+$17.0349`
* **vol**: `+$6.9949`
* **rate**: `+$0.0205`
* Step sum: `+$12.0202` | Model ΔP: `+$12.0000` | Audit residual: `-$0.0202`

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
* Higher-order convexity and path effects can still leave a small gap versus the Taylor breakdown even when the revaluation is directionally clean.
* No catalyst layer was available here; verify whether any later tape or company-specific news appears before treating the move as purely spot-led.

---

### Position 4 — `JPM 340P 2026-12-18`

# Option Price Movement Diagnostic Report

**Contract**: `JPM 340P 2026-12-18`  
**Analysis Date**: `2026-12-02` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$92.5000` (-5.5%)
* **Model ΔP**: `-$92.5000`
* **Primary drivers**: **Delta PnL** (-91.3%) and **Theta decay** (-9.3%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The move is explained primarily by the put’s negative delta responding to a modest uptick in the stock, with theta also adding a smaller decay drag. The second-order Taylor pieces were minor, and the residual is small enough to read as normal model truncation rather than a separate story. There is no headline layer to add here, so this run is a clean model revaluation on spot and carry. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — The attribution is internally consistent and the residual is low, but observation reliability is flagged false and there are no retrieved headlines to provide external confirmation. That keeps the diagnosis straightforward but not fully corroborated by market context.

---

## 2. Observation Lock

* **As-of**: `2026-12-02` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `thin` (spread/mid 1.3%)
* **IV move**: -6.13 vol pts vs noise band ±0.62 pts (exceeds noise band)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-01`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$92.5000`
* **Model ΔP (engine)**: `-$92.5000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$91.7425`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.7575` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (0.8%)
  Escalation basis: method residual — today's option quote tier is `thin`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$84.4100` | -91.3% | Stock moved from $324.11 to $325.10 (+0.9900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.8215` | +0.9% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$0.4756` | +0.5% | IV moved +0.03 vol pts (20.86% → 20.89%) |
| **Theta decay (Δt · Theta)** | `-$8.6296` | -9.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.7575` | -0.8% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$92.5000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.7575` (0.8% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.0269`
* Combined: `+$0.0269` | Residual after: `-$0.7844`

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
* Residual is small, so the main thing to verify is whether a fuller reprice or boundary effect would emerge under a different surface or mark set.
* No catalyst layer is available; with no relevant headlines retrieved, there is no borrow, squeeze, or implied-vol narrative to monitor from this tape.

---

### Position 5 — `SPY 655P 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 655P 2027-01-15`  
**Analysis Date**: `2026-12-02` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$24.5000` (-10.0%)
* **Model ΔP**: `+$24.5000`
* **Primary drivers**: **Vega PnL** (+67.3%) and **Theta decay** (+41.5%) and **Delta PnL** (-6.1%).
* **Verdict**: The revaluation is dominated by the model’s vega bucket, with theta also supporting the move and spot contributing only modestly. The residual is small, so the Taylor picture is largely intact; the relevant SPY headline is consistent with an IV crush backdrop helping the option cheapen as implied volatility eased.
* **Confidence**: **Medium** — The attribution is well-covered by the model and the residual is low, but the feed is still a close-to-close proxy rather than a live tape read. The headline support for an IV crush theme is relevant, though it is auxiliary to the blotter and does not replace the modeled vega driver.

---

## 2. Observation Lock

* **As-of**: `2026-12-02` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 1.8%)
* **IV move**: -0.40 vol pts vs noise band ±0.06 pts (exceeds noise band)
* **Prior observation**: `2026-12-01`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$24.5000`
* **Model ΔP (engine)**: `+$24.5000`
* **Model vs Mark gap**: `+$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$25.1630`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$0.6630` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `-$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (2.7%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$1.4984` | -6.1% | Stock moved from $739.05 to $738.86 (-0.1900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `-$0.0040` | -0.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$16.4933` | +67.3% | IV moved -0.43 vol pts (25.59% → 25.16%) |
| **Theta decay (Δt · Theta)** | `+$10.1722` | +41.5% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$0.6630` | -2.7% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$24.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$0.6630` (2.7% of |model|)

### Second-order Taylor (vanna, volga)
* Volga PnL: `-$0.2654` | other second-order: `+$0.0603`
* Combined: `-$0.2051` | Residual after: `-$0.4579`

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Vega contraction**._

_Intel note: One SPY-specific market commentary item was kept as relevant because it explicitly references SPY and a vol-crush theme. The remaining items are background options-volatility material that can frame the tape but are not issuer-specific events._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

1. **'Trump put' and 'vol crush' fueling AI rebound - Nomura (SPY:NYSEARCA) | Seeking Alpha** _(Source: Seeking Alpha)_
   The headline references SPY directly and cites a vol-crush backdrop in the market narrative.

_Peer / sector background (indirect context, not a required catalyst):_

2. **SPY Options Analysis — VRP -9.1pp | VolRadar** _(Source: VolRadar)_
   A SPY options analytics page showing a volatility risk premium reading.
3. **Options volatility surface: term structure and skew | Tradytics** _(Source: Tradytics)_
   An educational piece about options volatility surface concepts and not a SPY-specific event.

---

## 7. Risk Watchlist

* Check whether the next revaluation still shows a vega-led repricing or whether truncation and the full-surface reprice start to matter more than the Taylor estimate.
* Watch for continued IV crush in SPY and whether the vol backdrop stays soft enough to keep overriding ordinary spot drift.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.86 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 6 — `SPY 725C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `SPY 725C 2027-01-15`  
**Analysis Date**: `2026-12-02` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `-$139.0000` (-5.2%)
* **Model ΔP**: `-$139.0000`
* **Primary drivers**: **Vega PnL** (-75.0%) and **Theta decay** (-17.2%) and **Delta PnL** (-8.9%).
* **Verdict**: The modeled move is led by the vega leg, with theta decay also contributing and spot essentially flat, so the run is mainly a revaluation tied to lower implied volatility rather than a directional equity swing. The relevant tape context points to IV crush, which is consistent with the headline language and supports the vol-led explanation, while the small residual leaves little unexplained after the Taylor split.
* **Confidence**: **Medium** — Confidence is moderate because the feed is calibrated and the residual is small, but the market move is also small and the headline set is limited to tape context rather than issuer-specific mechanics. The relevant headline fits the observed implied-vol decline, though it is still auxiliary to the quantified vega-led attribution.

---

## 2. Observation Lock

* **As-of**: `2026-12-02` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `reliable` (spread/mid 3.3%)
* **IV move**: -1.02 vol pts vs noise band ±0.44 pts (exceeds noise band)
* **Prior observation**: `2026-12-01`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `-$139.0000`
* **Model ΔP (engine)**: `-$139.0000`
* **Model vs Mark gap**: `-$0.0000` (+0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `-$140.5168`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `+$1.5168` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.1%)
  Escalation basis: method residual — the prior-day option quote is not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `-$12.3748` | -8.9% | Stock moved from $739.05 to $738.86 (-0.1900) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$0.0149` | +0.0% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `-$104.2913` | -75.0% | IV moved -1.09 vol pts (17.33% → 16.24%) |
| **Theta decay (Δt · Theta)** | `-$23.8655` | -17.2% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `+$1.5168` | +1.1% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **-$139.0000** | **-100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `+$1.5168` (1.1% of |model|)

### Second-order Taylor (vanna, volga)
* other second-order: `+$0.1962`
* Combined: `+$0.1962` | Residual after: `+$1.3206`

### Ex-div attribution overlay (official PnL stays the American FDM Taylor blotter)
* **Spot drop vs dividend** (per share): spot `-$0.1900` vs next cash dividend `+$1.8890` (gap `+$1.6990`)
* **American FDM vs European analytic (no cash div, cross-check, per option)**: `+$25.4150` vs `+$26.0606` (gap `-$0.6456`)
* **Early-exercise premium** (American vs European, same dividend schedule, signed, not floored, per option): `+$0.0000` — not material
* **Dividend PV effect** (European, same divs − no divs, per option): `-$0.6465`
* **Dividend coverage** (dividend / time value): `0.16` — carry/theta case, not an early-exercise case
* **Vol (Taylor Vega PnL)**: `-$104.2913`
* **Residual (Taylor ε)**: `+$1.5168`
* _Overlay only — not a trading edge. LSM/Heston stay diagnostic-only._

### Diagnostic tool summary

* **Tools run** (3 total; costly 0/1, free tools do not use the budget): `reconcile_mark_vs_model`, `quote_quality_and_noise_band`, `taylor_second_order`
* **Skipped candidates**:
  * `deep_diagnostics` — mark calibrated and gap small
  * `american_dividend_exercise_check` — budget exhausted or lower priority

---

## 6. Root-Cause Market Intelligence

_Targeted retrieval for dominant driver: **Vega contraction**._

_Intel note: One SPY-linked headline is relevant because it explicitly references vol crush in a market context. The other items are options/volatility background material that can inform the tape but do not add issuer-specific control or corporate mechanics._

_Yahoo `Ticker.news` returns ticker-level titles; the query string is not applied._

1. **'Trump put' and 'vol crush' fueling AI rebound - Nomura (SPY:NYSEARCA) | Seeking Alpha**

_Peer / sector background (indirect context, not a required catalyst):_

2. **SPY Options Analysis — VRP -9.1pp | VolRadar** _(Source: VolRadar)_
   A SPY options analytics page discussing volatility risk premium and related options context.
3. **Options volatility surface: term structure and skew | Tradytics** _(Source: Tradytics)_
   An educational options article about volatility surface concepts that is not issuer-specific.

---

## 7. Risk Watchlist

* Monitor whether the next mark still shows a full-surface reprice rather than a simple one-day decay step, since higher-order curvature can still distort a short-dated option view.
* Watch for continued IV crush and volatility compression in SPY tape context, since that is the relevant headline mechanism tied to the move.
* **Assignment watch**: ex-div `2026-12-17` — Dividend coverage 0.16 — the dividend does not exceed remaining time value, or the ex-div date does not land before expiry. This is a carry/theta case, not an early-exercise case, even if a premium is reported above.

---

### Position 7 — `VZ 42C 2027-01-15`

# Option Price Movement Diagnostic Report

**Contract**: `VZ 42C 2027-01-15`  
**Analysis Date**: `2026-12-02` | **Status**: Verified by QuantLib (fdm_flat)

---

## 1. Headline

* **Mark MTM PnL**: `+$117.5000` (+22.5%)
* **Model ΔP**: `+$117.5000`
* **Primary drivers**: **Delta PnL** (+77.2%) and **Vega PnL** (+23.4%).
* **Verifier**: PARTIAL — narrative shipped with caveats (reflect applied).
* **Verdict**: Reflect (PARTIAL): The position’s move was led by the stock’s rise, with the call’s long delta doing most of the work in the full revaluation. Vega also moved the model, but the tape is observation-locked and the run explicitly suppresses a Vega narrative, so the headline explanation remains the spot-driven reprice rather than a market-news story. The small residual is consistent with ordinary second-order effects and truncation around the modeled move, not a separate catalyst. Caveats: Quote/IV observation lock limits how strongly we can attribute this move to a single Greek. Direction may be OK, but quote quality limits falsifiability; treat factor attribution as indicative. Gaps: Observation lock — quote tier or IV noise band
* **Confidence**: **Medium** — Confidence is moderate because the attribution coverage is high and the dominant driver is clear, but observation is unreliable and no headlines were retrieved. The IV move is large, yet the run suppresses Vega narrative and provides no relevant catalyst labels, so the diagnostic should stay coarse and anchored to the model reprice.

---

## 2. Observation Lock

* **As-of**: `2026-12-02` | **Data**: `yfinance` | **IV prev**: `chain_t1`
* **Quote tier**: `wide` (spread/mid 20.3%)
* **IV move**: +10.89 vol pts vs noise band ±19.15 pts (inside noise band — **Vega story not falsifiable**)
* **Observation lock**: downgrade factor narratives; prefer gap/residual classification over news.
* **Prior observation**: `2026-12-01`

---

## 3. Mark Reconciliation

* **Mark ΔP (MTM)**: `+$117.5000`
* **Model ΔP (engine)**: `+$117.5000`
* **Model vs Mark gap**: `-$0.0000` (-0.0% of model)
* **Explained ΔP (Taylor ex-residual)**: `+$118.9642`
* **Mark calibration**: active (`diagnostics.mark_calibrated`)

* **Method residual (ε_method)**: `-$1.4642` — arithmetic, not news (ΔP_model minus the Taylor components).
* **Model residual (ε_model)**: `+$0.0000` — ΔP_market − ΔP_model; the only residual a catalyst may explain.
* **Escalation basis**: `method` (1.2%)
  Escalation basis: method residual — today's option quote tier is `wide`, not reliable; this run explains a model price change, not a market price change.

---

## 4. Quantitative PnL Attribution

Greek-based (Taylor) attribution (official FDM Greeks, T-1 sensitivities):

| Attribution Component | Value ($) | % Share | Quant Driver |
| :--- | ---: | ---: | :--- |
| **Delta PnL (ΔS · Delta)** | `+$90.7356` | +77.2% | Stock moved from $46.80 to $47.82 (+1.0200) |
| **Gamma PnL (½(ΔS)² · Gamma)** | `+$2.2112` | +1.9% | Convexity from the spot move |
| **Vega PnL (Δσ · Vega)** | `+$27.5101` | +23.4% | IV moved +9.23 vol pts (29.01% → 38.24%) |
| **Theta decay (Δt · Theta)** | `-$1.4926` | -1.3% | Calendar time decay (1 day) |
| **Unexplained residual (ε)** | `-$1.4642` | -1.2% | American EE, skew curvature, dividend discreteness, model gap |
| **Total Model PnL** | **+$117.5000** | **+100.0%** | ΔP = P₁ − P₀ (model) |

---

## 5. Residual Drill

* **Taylor residual**: `-$1.4642` (1.2% of |model|)

### Second-order Taylor (vanna, volga)
* Vanna PnL: `-$4.4163` | Volga PnL: `+$2.7453`
* Combined: `-$1.6710` | Residual after: `+$0.2068`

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
* Check whether the residual stays small under a full-surface reprice or alternate mark source, since the current split is a Taylor approximation around the prior close.
* Monitor the next option tape for any verified implied volatility repricing, but do not infer a news catalyst from this run because no relevant headlines were captured.
* **Assignment watch**: ex-div `2027-01-07` — Dividend coverage 1.22 (dividend $0.7080 vs time value $0.5800); ex-div is 36d out, expiry 44d out — early exercise is economically relevant.

---


## Skew proxy (SPY risk reversal)

* skew_proxy(t) = +0.0705 | level_proxy(t) = 0.2134
* Δskew = +0.0062 | Δlevel = -0.0071
* Put 655 delta=-0.0740 | Call 725 delta=0.6585
* Nearest-listed-strike approximation of 25-delta, not a fit or a surface -- actual deltas recorded above, not assumed.


## Errors

- **plug_deep_otm** (PLUG): RuntimeError: Data break: T calibrated IV ~= quote-source IV failed. PLUG 4C 2026-12-18 mark 0.0200 on 2026-12-02 at spot 1.22 calibrates to 315.88% vol; the quote source reads 250.00% (+65.88 vol pts). A mark and a spot taken at different times produce this gap. No correction applied; nothing was narrated. This is a data problem, not an unexplained market move.
