# Film Slate Ultimates & Amortization Model

A title-level ultimate revenue and film cost amortization model for Lionsgate Studios' FY2025 theatrical slate, built under the individual-film-forecast-computation method (**ASC 926-20**).

Eight wide releases. Real production budgets and box office. Real reported figures from the FY2025 filing. Every output is a live formula — nothing is typed in.

**File:** `Film-Slate-Ultimates-Amortization-Model.xlsx` · 8 tabs · 1,106 formulas · 8 charts

---

## The finding

Lionsgate reported **$307.6M of motion picture segment profit** in FY2025. The eight wide releases that made up that year's theatrical slate **lost $194.7M** at title level.

The catalogue carried the year, not the slate. Library revenue hit an all-time high of $956M in the same period.

| | |
|---|---|
| Capitalized film cost, 8 titles | $348.5M |
| Worldwide box office | $258.0M |
| Modelled ultimate revenue (10-yr) | $389.4M — **1.12x** cost |
| Revenue recognized, 8 quarters | $324.4M |
| Amortization, 8 quarters | $289.0M — 82.9% of cost |
| **EBIT, 8 quarters** | **($194.7M)** — (60.0%) margin |
| Film cost still unamortized at Q8 | $59.5M |

And the distribution matters more than the average:

| Title | Budget | Worldwide BO | Ultimate / Cost | EBIT (8q) |
|---|---:|---:|---:|---:|
| The Strangers: Chapter 1 | $8.5M | $47.4M | **9.09x** | **+$32.3M** |
| Flight Risk | $25.0M | $48.7M | 2.91x | +$14.4M |
| Den of Thieves 2: Pantera | $40.0M | $58.4M | 2.19x | +$12.7M |
| Never Let Go | $20.0M | $21.8M | 1.47x | ($13.3M) |
| The Killer's Game | $30.0M | $5.9M | 0.36x | ($35.8M) |
| The Ministry of Ungentlemanly Warfare | $60.0M | $27.0M | 0.74x | ($44.6M) |
| The Crow | $50.0M | $16.0M | 0.47x | ($46.9M) |
| Borderlands | $115.0M | $32.9M | **0.38x** | **($113.5M)** |

Three of eight titles cover film cost, participations and P&A. One $8.5M horror title returns 9x. One $115M video-game adaptation loses more than the other seven combined. Slate economics are set by budget discipline, not by average performance.

---

## How the amortization works

The core mechanic, applied per title per quarter:

```
                        revenue recognized in period
period amortization  =  ────────────────────────────  ×  unamortized film cost at start of period
                        remaining ultimate at start
```

A title writes off cost in proportion to the revenue it earns against the revenue it is still expected to earn. Revise the ultimate down and the remaining cost amortizes faster; revise it far enough down and the title impairs.

Ultimate revenue is built from five windows — domestic theatrical rentals, international theatrical rentals, home entertainment/PVOD, pay-1/SVOD, and free TV plus library over ten years — each recognized on its own quarterly curve.

---

## What's in the workbook

Every sheet opens with a one-line takeaway in row 3, written as a formula so it recalculates with the model.

| Sheet | What it concludes |
|---|---|
| **Inputs** | Every actual and every lever. Column D tags each assumption as convention, anchored to the 10-K, or an estimate. |
| **Ultimates** | Ultimate revenue by window. Only 3 of 8 titles cover their cost. |
| **Amortization** | Eight quarters absorb 82.9% of film cost; $59.5M still sits against library revenue in years 3–10. |
| **Slate_Summary** | Revenue, EBIT and remaining cost by title, tied back to reported FY2025. |
| **Impairment** | At a 30% box office miss, 5 of 8 titles impair — $154.3M written down, 44.3% of capitalized film cost. |
| **FX** | A 5% currency move shifts EBIT by $2.2M, 0.6% of slate ultimate. FX is not the risk here. |
| **Cash_Forecast** | Cash trails revenue by $31.5M in the release quarter; the gap closes to $7.0M across eight quarters. |

### Tie-out to reported FY2025

| Metric | Model (8 titles) | Lionsgate reported | Model as % |
|---|---:|---:|---:|
| Motion picture revenue | $324.4M | $1,589.7M | 20.4% |
| Amortization of films and TV | $289.0M | $1,642.1M | 17.6% |
| Investment in films, unamortized | $59.5M | $1,992.6M | 3.0% |

Eight wide releases sit inside a segment that also carries library, output deals and prior-year titles, so a fifth of reported segment revenue is the expected result rather than an error.

---

## What's real and what I assumed

This is the part most models leave vague. Each assumption is tagged in column D of the **Inputs** tab, with the reasoning in a cell comment.

**Actual** — every production budget, domestic and international box office figure, and every Lionsgate reported figure.

**Industry convention**
- Domestic theatrical rentals at 50% of domestic box office
- International theatrical rentals at 40% of international box office
- 10% discount rate on the short-horizon fair value test

**Anchored to the FY2025 filing**
- **Participations and residuals at 12% of ultimate.** Reported direct operating expense of $2,210.0M less amortization of $1,642.1M implies participation, residual and other cost of $567.9M, or 17.8% of revenue. The 12% assumption is set deliberately below that ceiling.
- **P&A as the greater of 45% of production budget or $18M.** Slate P&A of $191.3M equals 48% of reported distribution and marketing of $395.9M, which also covers television and home entertainment. The floor exists because a flat percentage of budget understates marketing spend on low-budget wide releases.

**Estimate — no public source exists**
- Home entertainment at 65% and pay-1 at 30% of domestic box office
- Free TV, international TV and library at 45% of worldwide box office. **This is the weakest assumption in the model.** It started at 15% and was raised because the output was implausible — calibrated against the reported segment, not derived from disclosed data.
- The quarterly revenue recognition curve
- International currency mix and cash collection lags

Studios do not disclose window-level or title-level revenue, so these cannot be sourced. They are tagged as estimates rather than presented as benchmarks, and they are the first things to replace with internal data.

---

## Using it

Every assumption sits in a pale yellow cell on **Inputs**. Change one and the whole workbook — including the takeaway sentences and all eight charts — recalculates.

Cell convention:

| | |
|---|---|
| Blue font | hardcoded input, editable |
| Black font | formula on the same sheet |
| Green font | link to another sheet |
| Pale yellow fill | assumption you are expected to change |

The scenario levers worth turning first are the box office miss (`Inputs!C39`), the FX shock (`Inputs!C40`), and the library share (`Inputs!C23`).

---

## Limitations

- Quarters index to each title's own release date, not to a single fiscal calendar. Mapping to fiscal quarters requires the release-date column on Inputs.
- The library window recognizes 44% of its ultimate inside eight quarters; the balance falls in years 3–10 and is outside the modelled horizon, which is why unamortized cost remains at Q8.
- Fair value in the impairment test is remaining ultimate net of participations, discounted one quarter. A production model discounts each future window separately.
- The FX sensitivity is translation exposure only. No hedging or USD-denominated output deals are modelled.

---

## Sources

- Lionsgate Studios Corp. FY2025 results, year ended 31 March 2025 — SEC EDGAR, CIK 0002052959. [Earnings release](https://www.sec.gov/Archives/edgar/data/2052959/000205295925000005/ex991earningsreleaseq4f2025.htm)
- Per-title production budget and box office — The Numbers (Nash Information Services), retrieved August 2026. Source URL for each title is in a cell comment on Inputs column D.
- ASC 926-20, *Entertainment — Films: Other Assets — Film Costs*, for the amortization and impairment treatment.

---

Built by [Selina Hach](https://selinahach.xyz) · [LinkedIn](https://linkedin.com/in/selina-hach)
