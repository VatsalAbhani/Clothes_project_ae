# Unit economics and LTV model

Companion to README §8. This file holds the working model for per-SKU contribution and cohort LTV.

## 1. Per-SKU contribution

Source style: Linen co-ord set #1 (NSM-CO1). Replicate the structure for every SKU in `/product/drop-01-linesheet.md`.

| Line item | USD | AED |
|---|---|---|
| FOB factory (fabric + CMT) | 38 | 140 |
| Shipping + duty + VAT | 10 | 37 |
| **Landed COGS** | **48** | **177** |
| Packaging + hangtag | 2 | 8 |
| **Fully-loaded COGS** | **~50** | **~185** |
| Retail price | ~243 | 890 |
| **Gross margin** | | **~79%** |

### Variable costs per unit sold (AED)

| Item | AED | % of retail |
|---|---|---|
| Payment gateway (~2.5%) | 22 | 2.5% |
| Shipping to customer (domestic, avg) | 25 | 2.8% |
| Return allowance (12% × AED 35 reverse logistics) | 4 | 0.5% |
| Packaging insert / tissue | 3 | 0.3% |
| **Variable cost total** | **54** | **6.1%** |

**Contribution margin per unit (AED):** 890 − 185 − 54 = **651 (73%)**.

This is the number to use for LTV calculations — not gross margin.

## 2. Marketing + ops allocation (launch cohort)

Treat these as variable-ish over the first 6 months:

| Bucket | AED (M1–M6) | Allocated per unit (at 150 units sold) |
|---|---|---|
| Paid media reserve | 4,000 | 27 |
| Sourcing agent | 9,000 | 60 |
| Shopify apps recurring | 3,000 | 20 |
| Pop-up (content + conversion) | 12,000 | 80 |
| **Total** | **28,000** | **187** |

**Contribution after marketing + ops (launch cohort):** 651 − 187 = **464 (52%)**. Later cohorts pick up amortised savings as pop-up and agent spend flatten.

## 3. Targets

- **Blended gross margin, drop-level:** 72–78%.
- **Contribution margin after variable marketing & ops (steady-state, post-launch):** 35%+.
- **Any style <70% gross margin:** rework pricing or fabric spec.

## 4. Cohort LTV model

Simple model. Populate inputs with real data from M6 onward.

### Inputs

| Input | Value | Source |
|---|---|---|
| AOV (first order) | AED 750 | Drop 01 blended estimate |
| AOV (repeat order) | AED 820 | Assumption — repeats skew higher-ticket |
| Contribution margin % (steady-state) | 60% | Net of variable marketing + ops |
| Repeat rate — order 2 (within 12 months) | 20% | README §12.3 target |
| Repeat rate — order 3 | 10% | Assumption |
| Repeat rate — order 4+ | 5% | Assumption |

### 12-month cohort LTV (per acquired customer)

| Order | Probability | Revenue (AED) | Contribution (AED) |
|---|---|---|---|
| 1 (acquisition) | 100% | 750 | 450 |
| 2 | 20% | 820 | 98 |
| 3 | 10% | 820 | 49 |
| 4+ | 5% | 820 | 25 |
| **12-month LTV (contribution)** | | | **~622** |

### CAC ceilings

| LTV / CAC | Implied CAC ceiling |
|---|---|
| 3.0 (target) | AED 207 |
| 2.5 (floor) | AED 249 |
| 4.0 (stretch) | AED 156 |

Matches the README §12.3 guardrails: blended CAC <AED 250 once paid-on, <AED 120 in the organic phase.

## 5. What to re-model when real data lands

At M6 and M12, re-run this with:
- Actual AOV by cohort (not blended).
- Actual 30 / 60 / 90 / 180-day repeat curves.
- Actual return rate by SKU (not blended 12%).
- Actual paid CAC by channel (Meta vs TikTok vs pop-up).
- Actual contribution after real support, fulfilment, and returns cost base settles.

Stop trusting targets by M9; start trusting measured cohort math.
