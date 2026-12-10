# Codebook: Memory prices, chipmaker spending and consumer hardware (JOUR773 final project, Chris Barylick)
**Date Generated:** 2026-12-06

## 1. Project Summary
Retail memory and storage prices rose sharply from Aug 2023 to Sep 2026 while memory makers' revenue and spending grew faster. The project also models how memory costs could pass through to three consumer products.

## 2. Source Files
| File Name | Size (Bytes) | MD5 Hash | Description |
| --- | --- | --- | --- |
| `memradar_usd_per_gb_2023-08_2026-09.csv` | 6143 | 0be0ebc34a6ecd788a2ac0e5860257e2 | Monthly median retail price in US dollars per gigabyte, built from Keepa-based retail listings. Contains 4 segments (DDR4, DDR5, SATA SSD, NVMe SSD) spanning Aug 2023 to Sep 2026. Exactly 38 months per segment. |
| `bloomberg_derived_summary.csv` | 501 | 18cb00f28f602e7e97f408bc7513a7cb | Derived summary of figures pulled from a Bloomberg Terminal on Dec. 3, 2026. Includes fields for SALES_REV_TURN (revenue), CAPITAL_EXPEND (capital expenditure, gross; negative values flipped to positive), and GROSS_MARGIN (percent). Calendar quarters in US dollars. Raw Bloomberg export is withheld under UMD's Bloomberg license. |

## 3. Output Files
| File / Chart Name | Type | Row Count / Format | Contains |
| --- | --- | --- | --- |
| `memradar_index.csv` | Clean CSV | 38 | Normalized month-by-month relative retail price indexes per memory segment. |
| `bloomberg_multiples.csv` | Clean CSV | 6 | Derived spending and revenue comparison multiples (Q3 2026 vs Q3 2023). |
| `projections.csv` | Clean CSV | 3 | Consumer product price estimates across various pass-through scenarios. |
| `holiday_months.csv` | Clean CSV | 12 | October-to-November and November-to-December seasonal price change statistics. |
| `memradar_index.png` | Chart | PNG (200 dpi) | Line plot displaying relative pricing changes from Aug 2023 to Sep 2026. |
| `bloomberg_growth.png` | Chart | PNG (200 dpi) | Bar chart displaying growth multiples for the memory makers alongside DDR5 retail prices. |
| `projections_growth.png` | Chart | PNG (200 dpi) | Grouped bar chart showcasing cost pass-through retail impact scenarios. |
| `holiday_months.png` | Chart | PNG (200 dpi) | Grouped bar chart depicting Black Friday month price changes across 2023-2025. |
| `results/JOUR773_Results.pdf` | Results | PDF | Figures 1–4 and Tables 1–4, each with a finding title and source line. |

## 4. Variable Dictionary

### Input `memradar_usd_per_gb_2023-08_2026-09.csv`
- **`segment`** (object): memory category (ddr4, ddr5, nvme_ssd, sata_ssd).
- **`month`** (object): calendar month, YYYY-MM.
- **`median_usd_per_gb`** (float64): monthly median retail listing price, USD per GB.
- **`index_aug2023`** (float64): index supplied in the source file, Aug 2023 = 100 (the notebook recomputes the index instead of using this column).

### Input `bloomberg_derived_summary.csv` and `bloomberg_multiples.csv`
- **`series`** (object): short ID for the row, e.g. mu_revenue.
- **`company`** (object): company name.
- **`measure`** (object): financial measure.
- **`Q3 2023`** (float64): value for that calendar quarter, in USD millions, or percent for gross margin.
- **`Q3 2026`** (float64): value for that calendar quarter, in USD millions, or percent for gross margin.
- **`multiple (Q3 2026 / Q3 2023)`** (float64): ratio rounded to one decimal, no units, blank for gross margin.
- **`units`** (object): units of the Q3 columns.
- **`calculated_multiple`** (float64): Q3 2026 / Q3 2023 computed by the notebook, unrounded, blank for gross margin.

### Clean `memradar_index.csv`
- **`month`** (object): calendar month, YYYY-MM.
- **`DDR4`** (float64): price index for that category, Aug 2023 = 100.
- **`DDR5`** (float64): price index for that category, Aug 2023 = 100.
- **`NVMe SSD`** (float64): price index for that category, Aug 2023 = 100.
- **`SATA SSD`** (float64): price index for that category, Aug 2023 = 100.

### Clean `projections.csv`
- **`product`** (object): product name.
- **`baseline_price`** (float64): launch price in USD (for PS6, the starting price used in the model, based on leaker KeplerL2's estimates).
- **`s`** (float64): memory's estimated share of the launch price, a fraction, blank for PS6.
- **`M`** (float64): the memory cost-increase multiplier used in the model.
- **`price_p25`** (float64): projected price in USD if 25% of the memory cost increase is passed to buyers.
- **`price_p50`** (float64): projected price in USD if 50% of the memory cost increase is passed to buyers.
- **`price_p100`** (float64): projected price in USD if 100% of the memory cost increase is passed to buyers.

### Clean `holiday_months.csv`
- **`segment`** (object): memory category.
- **`year`** (int64): calendar year.
- **`oct_to_nov_pct`** (float64): percent change in monthly median $/GB from October to November (the Black Friday month).
- **`nov_to_dec_pct`** (float64): percent change in monthly median $/GB from November to December.


## 5. Derived Calculations
- **Price Index**: calculated as `(price in month / price in Aug 2023) * 100`, computed separately per segment.
- **Growth Multiple**: calculated as `Q3 2026 value / Q3 2023 value`. Note that gross margin gets no multiple because it changes from negative to positive.
- **Pass-through Model**: modeled via `price = MSRP * (1 + s * M * p)` where `s` is the memory component share of retail cost, `M` is the memory cost-increase multiplier used in the model, and `p` is the pass-through rate (0.25, 0.50, 1.00).
- **PlayStation 6**: modeled via `$699 + p * $200` (leaker KeplerL2 retail cost estimates).
- **Holiday Percent Change**: calculated as `((November median / October median) - 1) * 100` and `((December median / November median) - 1) * 100` per segment and year.

## 6. Key Results

### Retail Memory Price Index (Sep 2026)
| Segment | Sep 2026 Index | Growth Multiple |
| --- | --- | --- |
| DDR4 | 319.8 | 3.2x |
| DDR5 | 523.1 | 5.2x |
| SATA SSD | 317.8 | 3.2x |
| NVMe SSD | 289.3 | 2.9x |

### Chipmaker Financial Growth (Q3 2023 to Q3 2026)
| Series | Company | Metric | Q3 2023 | Q3 2026 | Growth Multiple |
| --- | --- | --- | --- | --- | --- |
| mu_revenue | Micron | Revenue | 4010.0 | 54229.0 | 13.5x |
| skhynix_revenue | SK hynix | Revenue | 6909.0 | 73904.0 | 10.7x |
| mu_capex | Micron | Capital expenditure (gross) | 1461.0 | 11110.0 | 7.6x |
| skhynix_capex | SK hynix | Capital expenditure (gross) | 1153.0 | 8950.0 | 7.8x |
| samsung_capex | Samsung (whole company) | Capital expenditure (gross) | 9925.0 | 19016.0 | 1.9x |
| mu_gross_margin | Micron | Gross margin | -10.8 | 86.8 | n/a (margin went from negative to positive) |

### Consumer Hardware Pass-Through Projections
| Product | Baseline Price | 25% Pass-Through | 50% Pass-Through | 100% Pass-Through |
| --- | --- | --- | --- | --- |
| RTX 5080 | $999.00 | $1025.67 | $1052.33 | $1105.67 |
| Ring Wired Doorbell Pro (3rd gen) | $249.99 | $254.11 | $258.24 | $266.49 |
| Sony PlayStation 6 | $699.00 | $749.00 | $799.00 | $899.00 |

### Holiday Months Price Changes (Oct-to-Nov and Nov-to-Dec)
| Segment | Year | Oct-to-Nov Pct | Nov-to-Dec Pct |
| --- | --- | --- | --- |
| DDR4 | 2023 | 1.9% | -2.0% |
| DDR4 | 2024 | -4.7% | -7.5% |
| DDR4 | 2025 | 39.6% | 17.4% |
| DDR5 | 2023 | 0.2% | 3.4% |
| DDR5 | 2024 | -4.8% | 6.1% |
| DDR5 | 2025 | 68.4% | 48.5% |
| SATA SSD | 2023 | 2.1% | 4.5% |
| SATA SSD | 2024 | 9.0% | 5.2% |
| SATA SSD | 2025 | 14.6% | 17.8% |
| NVMe SSD | 2023 | 5.2% | 6.7% |
| NVMe SSD | 2024 | -0.7% | 3.9% |
| NVMe SSD | 2025 | 15.8% | 33.0% |

## 7. Integrity Checks
All checks executed successfully before compiling this report. The following assertions have **Passed**:
- **File size check**: `memradar_usd_per_gb_2023-08_2026-09.csv` size is 6143 bytes (Passed).
- **File hash check**: `memradar_usd_per_gb_2023-08_2026-09.csv` MD5 is 0be0ebc34a6ecd788a2ac0e5860257e2 (Passed).
- **File size check**: `bloomberg_derived_summary.csv` size is 501 bytes (Passed).
- **File hash check**: `bloomberg_derived_summary.csv` MD5 is 18cb00f28f602e7e97f408bc7513a7cb (Passed).
- **Output existence check**: All clean CSVs and charts exist (Passed).
- **Observations check**: Exactly 38 months per segment found in MemRadar data (Passed).
- **Synthetic data test**: Straight-line pricing check was passed with no perfectly straight lines detected.
- **Pricing check**: DDR5 initial value (3.3396) and final value (17.4686) within bounds (Passed).
- **Checkpoint checks**: All index checkpoint validations within ±0.3 index points passed.
- **Bloomberg values check**: Raw metrics for Micron and SK hynix matched target presentation data (Passed).
- **Bloomberg recomputation verification**: Raw Q3 metrics matched raw files multiple columns dynamically verified to 1 decimal place (Passed).
- **Scenario exact formula validation**: Mathematical pass-through checks validated against constants to the cent (Passed).
- **Holiday exact assertions check**: DDR5 oct_to_nov_pct = 0.2 (2023), -4.8 (2024), 68.4 (2025) and DDR4 = 1.9, -4.7, 39.6 validated against holiday_months.csv (Passed).

## 8. Limitations
- MemRadar uses listing prices, not prices people actually paid.
- Samsung capex is for the whole company, not just memory.
- Bloomberg reports gross capex, while Micron reports net capex, so the two can differ.
- Bloomberg rows are calendar quarters, while Micron's fiscal year differs.
- The values for s and M are the author's estimates.
- The projections are scenarios, not forecasts.
- The PS6 price is not announced.
- The holiday analysis uses monthly medians, not Black Friday sale-day prices, which were not tracked. MemRadar data ends Sep 2026, so it does not cover Black Friday 2026.

## 9. AI Disclosure
- Google Gemini in Colab drafted and debugged analysis code.
- An earlier Gemini session produced synthetic data files. The notebook's integrity checks caught them, and they were not used.
- Claude (Anthropic) helped draft slides and text and checked figures against sources.
- The author verified every figure against its source.
