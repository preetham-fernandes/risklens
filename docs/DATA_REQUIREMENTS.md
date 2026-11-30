# DATA_REQUIREMENTS.md

**Project:** AI-Powered Fundamental and Market Risk Divergence Tool (FIN42330, Section B)
**Stage:** Implementation Phase, Stage 1 – Financial data requirements
**Authoritative source:** `PROJECT_SPECIFICATION.md` (revised specification, schema version 2.0). Section references (§) point to that document. Where the specification has an open decision (§18), this document records it as unresolved and does not settle it.
**Status:** Financial requirements analysis only. No schemas, code, synthetic data, expected results, tests or extraction logic are included. Nothing here asserts that any variable is reliably available from EdgarTools, yfinance or FRED. Every availability statement is a hypothesis to be tested in Stage 2.

**Review limitation.** When this analysis was prepared, §0–§13 and §16–§19 of the specification were read in full. §14.3 onwards (remaining test tables) and §15 (error handling) were not read in full. None of what was read suggests they define additional financial inputs, but a reviewer should confirm this.

---

## 0. Conventions Used in This Document

**Calculation identifiers**

| ID | Calculation | Spec § |
|---|---|---|
| `Z2` | Altman Z″-Score (non-manufacturer, no constant), including sub-terms X1–X4 | 6.2 |
| `RAT-1` | Net debt / EBITDA | 6.3 |
| `RAT-2` | Interest coverage | 6.3 |
| `RAT-3` | FCF / total financial debt | 6.3 |
| `RAT-4` | Current ratio | 6.3 |
| `RAT-5` | Total financial debt / total assets | 6.3 |
| `RAT-6` | EBIT margin | 6.3 |
| `MER` | Single-date Merton model (primary) | 7.1 |
| `BSN` | Bharath–Shumway naive approximation (benchmark, risk-neutral adaptation) | 7.3 |
| `REC` | Relative-percentile reconciliation and divergence classification | 9 |

**Variable classes** (used in Task 1 and Task 2)

| Class | Meaning |
|---|---|
| **Raw** | A reported financial-statement value read from the filing. |
| **Derived** | Computed from other fields by a documented formula. |
| **Market observation** | A price, share count, market capitalisation or rate observed at a market date. |
| **Model assumption** | A constant or convention fixed by the specification, not observed. |

**Fixed conventions inherited from the specification (§5.2):** amounts in actual USD; rates, volatilities and probabilities as decimals; consolidated statements only; one shared `fiscal_year_end` per snapshot; a missing value is never replaced by zero, `NaN` or another quantity; retained earnings and book equity may be negative.

**Downstream consumers that are not financial models.** The deterministic investigation rules (§12.3) read several values (current ratio, free cash flow, interest coverage, supplementary market indicators). They are listed in Task 2 only where they create an additional data requirement. They are not treated as approved financial calculations.

---

## 1. Model Dependency Analysis (Task 1)

### 1.1 Altman Z″-Score (`Z2`)

**Equation (§6.2):**

```
Z″ = 6.56·X1 + 3.26·X2 + 6.72·X3 + 1.05·X4

X1 = (current_assets − current_liabilities) / total_assets
X2 = retained_earnings / total_assets
X3 = ebit / total_assets
X4 = book_equity / total_liabilities
```

No additive constant. The variant with the 3.25 constant, the original Z and the Z′ are prohibited (§6.2). Coefficients and zone cutoffs (safe > 2.60, grey 1.10–2.60, distress < 1.10) are labelled `[ASSUMED]` and unverified (§18 item 1). Zones are display-only and do not enter reconciliation.

| Input variable | Class | Role in equation | Also used by |
|---|---|---|---|
| `current_assets_usd` | Raw | X1 numerator | RAT-4 |
| `current_liabilities_usd` | Raw | X1 numerator (subtracted) | RAT-4 |
| `total_assets_usd` | Raw | Denominator of X1, X2, X3 | RAT-5 |
| `retained_earnings_usd` | Raw | X2 numerator | None |
| `ebit_usd` | Derived (equals reported `operating_income_usd` when reported; otherwise a labelled proxy) | X3 numerator | RAT-1 (via EBITDA), RAT-2, RAT-6 |
| `ebit_basis` | Derived label | Not in equation; must accompany X3 and every EBIT-based result | RAT-1, RAT-2, RAT-6, REC eligibility |
| `book_equity_usd` | Raw (parent equity, excludes NCI; may be negative) | X4 numerator | None |
| `total_liabilities_usd` | Raw, or Derived via D1 | X4 denominator | None in a model equation; used in the `debt ≤ liabilities` validation that protects RAT and MER |
| Coefficients 6.56, 3.26, 6.72, 1.05 | Model assumption | Weights | None |


Rule from §6.2: any missing or invalid input makes Z″ `unavailable`. A partial Z″ must not be computed.

### 1.2 Supporting ratios

The six ratios are explanatory only. They do not enter reconciliation (§6.3).

#### RAT-1 Net debt / EBITDA

```
net_debt = total_financial_debt − cash_and_equivalents
EBITDA   = ebit + depreciation_amortisation          (derivation D4)
ratio    = net_debt / EBITDA
```

| Input variable | Class | Also used by |
|---|---|---|
| `short_term_financial_debt_usd` | Derived from borrowing components (see §3) | RAT-3, RAT-5, MER, BSN |
| `long_term_financial_debt_usd` | Derived from debt components (see §3) | RAT-3, RAT-5, MER, BSN |
| `total_financial_debt_usd` | Derived (short-term + long-term) | RAT-3, RAT-5 |
| `cash_and_equivalents_usd` (unrestricted only; short-term investments excluded) | Raw | None |
| `ebit_usd` | Derived (see §1.1) | Z2, RAT-2, RAT-6 |
| `depreciation_amortisation_usd` | Raw (cash flow statement; nullable) | None |

Status logic: EBITDA > 0 gives `valid` (a negative ratio is `net_cash`); EBITDA = 0 gives `undefined`; EBITDA < 0 gives `not_meaningful` (value `None`, flag `negative_ebitda`).

#### RAT-2 Interest coverage

```
interest_coverage = ebit / interest_expense
```

| Input variable | Class | Also used by |
|---|---|---|
| `ebit_usd` | Derived | Z2, RAT-1, RAT-6 |
| `interest_expense_usd` (positive magnitude; nullable) | Raw | Derivation D2 (EBIT proxy only) |

Status logic: interest expense > 0 gives `valid` (negative EBIT gives a valid negative value); interest expense reported as 0 gives `undefined` with flag `no_interest_expense`; `None` makes the ratio `unavailable`.

#### RAT-3 FCF / total financial debt

```
free_cash_flow = operating_cash_flow − capex            (derivation D5)
ratio          = free_cash_flow / total_financial_debt
```

| Input variable | Class | Also used by |
|---|---|---|
| `operating_cash_flow_usd` | Raw | None |
| `capex_usd` | Raw (positive magnitude) | None |
| `total_financial_debt_usd` | Derived | RAT-1, RAT-5 |

Status logic: debt > 0 gives `valid` (negative FCF gives a valid negative value); debt = 0 gives `undefined`.

#### RAT-4 Current ratio

```
current_ratio = current_assets / current_liabilities
```

| Input variable | Class | Also used by |
|---|---|---|
| `current_assets_usd` | Raw | Z2 (X1) |
| `current_liabilities_usd` | Raw | Z2 (X1) |

Status logic: current liabilities > 0 gives `valid`; current liabilities = 0 gives `undefined`.

#### RAT-5 Total financial debt / total assets

```
debt_to_assets = total_financial_debt / total_assets
```

| Input variable | Class | Also used by |
|---|---|---|
| `total_financial_debt_usd` | Derived | RAT-1, RAT-3 |
| `total_assets_usd` | Raw | Z2 (X1, X2, X3) |

Status logic: total assets > 0 gives `valid`. No `undefined` condition is stated apart from total assets ≤ 0, which makes the snapshot `invalid`.

#### RAT-6 EBIT margin

```
ebit_margin = ebit / revenue
```

| Input variable | Class | Also used by |
|---|---|---|
| `ebit_usd` | Derived | Z2, RAT-1, RAT-2 |
| `revenue_usd` | Raw | None |

Status logic: revenue > 0 gives `valid` (a negative margin is valid); revenue = 0 gives `undefined`.

### 1.3 Merton structural model (`MER`)

**Equations (§7.1):**

```
(1) E = V·N(d1) − F·exp(−r·T)·N(d2)
(2) σ_E·E = N(d1)·σ_V·V

d1 = [ln(V/F) + (r + ½σ_V²)·T] / (σ_V·√T)
d2 = d1 − σ_V·√T

Unknowns:  V (asset value), σ_V (asset volatility)       solved jointly from (1) and (2)
Outputs:   DD_RN = d2 = [ln(V/F) + (r − ½σ_V²)·T] / (σ_V·√T)
           PD_RN = N(−DD_RN)        (model-implied, risk-neutral; not a calibrated real-world PD)

F = short_term_financial_debt + 0.5 × long_term_financial_debt
r = ln(1 + y),   y = DGS1 observation as a decimal       (§18 item 2: convention unverified)
σ_E = sample std (ddof 1) of daily log returns of adjusted closes × √252
```

| Input variable | Class | Also used by |
|---|---|---|
| `market_cap_usd` (E) | Market observation (source selection open, §18 item 3) | BSN |
| `equity_volatility` (σ_E) | Derived from market observations (`adjusted_close_series`) | BSN |
| `default_barrier_usd` (F) | Derived from the two financial-debt components | BSN |
| `short_term_financial_debt_usd` | Derived | RAT-1, RAT-3, RAT-5, BSN (through F) |
| `long_term_financial_debt_usd` | Derived | RAT-1, RAT-3, RAT-5, BSN (through F) |
| `risk_free_rate_cc` (r) | Derived from the FRED DGS1 observation | BSN |
| `horizon_years` (T = 1.0) | Model assumption | BSN |
| `barrier_long_term_weight` (0.5) | Model assumption | BSN |
| `trading_days_per_year` (252) | Model assumption | None |
| Solver start values V₀ = E + F, σ_V,0 = σ_E·E/(E + F) | Derived, numerical only | BSN uses the same E + F idea as its V approximation |

Guards (§7.1): E > 0, F > 0, σ_E > 0, T > 0. F ≤ 0 gives `not_applicable` (`zero_default_barrier`). Book equity, total liabilities and every income-statement or cash-flow item are **not** inputs to the Merton model.

### 1.4 Bharath–Shumway naive approximation (`BSN`)

**Equations (§7.3, risk-neutral adaptation with μ = r):**

```
σ_D      = 0.05 + 0.25·σ_E
σ_V      = [E/(E+F)]·σ_E + [F/(E+F)]·σ_D
V        ≈ E + F
DD_naive = [ln((E+F)/F) + (μ − ½σ_V²)·T] / (σ_V·√T),    μ = r
PD_naive = N(−DD_naive)
```

The published form uses μ = trailing one-year stock return. It is optional (`MAY`) and labelled `published_form`.

| Input variable | Class | Also used by |
|---|---|---|
| `market_cap_usd` (E) | Market observation | MER |
| `equity_volatility` (σ_E) | Derived | MER |
| `default_barrier_usd` (F) | Derived | MER |
| `risk_free_rate_cc` (r, used as μ) | Derived | MER |
| `horizon_years` (T) | Model assumption | MER |
| σ_D constants 0.05 and 0.25 | Model assumption (published constants) | None |
| `drift_assumption` (μ = r) | Model assumption | MER (asset drift r) |
| Trailing 12-month stock return (optional published form only) | Derived from market observations | Overlaps the display-only `price_return_over_window` (see U-16) |

Usage rules (§7.3): benchmark outputs never enter percentile ranking or divergence, and `valid_for_reconciliation` is always `False`.

### 1.5 Fundamental and market risk reconciliation (`REC`)

**Equations (§9.2–§9.6):**

```
s_F = −Z″          s_M = −DD_RN                       (higher score = higher risk)
P(s) = 100 × [ #{j in U : s_j < s} + 0.5·#{j in U : s_j = s} ] / N      (ties: |difference| ≤ 1e-9)
D = P_M − P_F
D ≥ +25  → market_risk_relatively_higher
−25 < D < +25 → broad_agreement
D ≤ −25  → fundamental_risk_relatively_higher
```

| Input variable | Class | Also used by |
|---|---|---|
| Target `Z″` (output of Z2) | Derived | None |
| Target `DD_RN` (output of MER) | Derived | None |
| Reference-universe member `Z″_j` and `DD_j` for all j in U | Derived, frozen and versioned (§10.3) | None |
| Universe size N and `min_reference_universe_size` (20) | Model assumption / derived count | None |
| `divergence_threshold` (25.0 percentile points) | Model assumption | None |
| `reference_valuation_date`, target `valuation_date` | Market-date fields | MER, BSN, Z2 (as-of statement selection) |
| `snapshot_id`, `fiscal_year_end`, `valuation_date`, `risk_direction`, `valid_for_reconciliation` | Header and validity fields | All engines |

Reconciliation takes no raw financial statement value or market observation directly. Its financial dependence is entirely through Z″ and DD_RN, so any definitional inconsistency in the inputs of Z2 or MER propagates into the percentiles.

### 1.6 Cross-reference: which calculations consume each variable

A `●` means the variable is a direct input. A `○` means it enters through a derived variable.

| Variable | Z2 | RAT-1 | RAT-2 | RAT-3 | RAT-4 | RAT-5 | RAT-6 | MER | BSN | REC |
|---|---|---|---|---|---|---|---|---|---|---|
| `total_assets_usd` | ● |  |  |  |  | ● |  |  |  | ○ |
| `current_assets_usd` | ● |  |  |  | ● |  |  |  |  | ○ |
| `current_liabilities_usd` | ● |  |  |  | ● |  |  |  |  | ○ |
| `total_liabilities_usd` | ● |  |  |  |  |  |  |  |  | ○ |
| `retained_earnings_usd` | ● |  |  |  |  |  |  |  |  | ○ |
| `book_equity_usd` | ● |  |  |  |  |  |  |  |  | ○ |
| `operating_income_usd` / `ebit_usd` | ● | ○ | ● |  |  |  | ● |  |  | ○ |
| `interest_expense_usd` |  |  | ● |  |  |  |  |  |  |  |
| `revenue_usd` |  |  |  |  |  |  | ● |  |  |  |
| `depreciation_amortisation_usd` |  | ● |  |  |  |  |  |  |  |  |
| `operating_cash_flow_usd`, `capex_usd` |  |  |  | ● |  |  |  |  |  |  |
| `cash_and_equivalents_usd` |  | ● |  |  |  |  |  |  |  |  |
| Debt components (ST and LT) |  | ○ |  | ○ |  | ○ |  | ○ | ○ | ○ |
| `market_cap_usd` |  |  |  |  |  |  |  | ● | ● | ○ |
| `adjusted_close_series` → `equity_volatility` |  |  |  |  |  |  |  | ● | ● | ○ |
| FRED DGS1 → `risk_free_rate_cc` |  |  |  |  |  |  |  | ● | ● | ○ |
| `horizon_years` |  |  |  |  |  |  |  | ● | ● | ○ |


**Variables with the widest blast radius** (a definitional error affects three or more calculations): the debt components (up to six calculations), `ebit_usd` (five), `total_assets_usd` (three), `market_cap_usd` and `equity_volatility` (three, including REC).
---

## 2. Consolidated Financial Requirements Matrix (Task 2)

Each unique financial input appears **once**, with every consumer listed. "Proposed canonical field name" reuses the specification's name wherever one exists, so the two developers do not diverge on naming. Fields marked "named in the spec but absent from §5.4" are not new methodology. The specification already requires them for D1, D2, D3 or §5.7, but it does not list them in the variable table.

**Three distinctions the specification requires (§8.1), restated here**

| Distinction | Quantity A | Quantity B | Where each is used |
|---|---|---|---|
| Debt versus liabilities | `total_financial_debt_usd` = interest-bearing borrowings (ST + LT). Excludes operating leases, payables, accruals, pensions, deferred taxes; finance leases excluded by default (§18 item 5). | `total_liabilities_usd` = all balance-sheet liabilities, excl. NCI and mezzanine equity. | Liabilities: Z2 (X4) only. Total financial debt: RAT-1, RAT-3, RAT-5. Barrier F (a third quantity = ST + 0.5 × LT): MER, BSN. |
| Book versus market equity | `book_equity_usd` = parent stockholders' equity from the balance sheet; may be negative. | `market_cap_usd` = equity market value at the reference date; must be positive. | Book: Z2 (X4) only. Market: MER, BSN only. The two signals are kept independent by this separation. |
| Reported versus proxy EBIT | `operating_income_usd` = reported operating income (loss). | `ebit_usd` = `operating_income_usd` when reported, else `pretax_income_usd + interest_expense_usd` with `ebit_basis = proxy_pretax_income_plus_interest`. The proxy includes non-operating items. | Both feed `ebit_usd`, which is the only EBIT used by Z2 (X3), RAT-1, RAT-2, RAT-6. Proxy companies are excluded from the reference universe. |

### 2.1 Financial statement inputs (EDGAR)

| Canonical field | Financial definition | Consuming calculations | Expected provider | Class | Unit | Period / date requirement | Negative valid? | Zero valid? | Consequence if unavailable |
|---|---|---|---|---|---|---|---|---|---|
| `total_assets_usd` | Total assets, consolidated, period-end. | Z2 (X1,X2,X3); RAT-5 | EDGAR | Raw | USD | Instant at `fiscal_year_end` | No (must be > 0) | No | Z2 and RAT-5 `unavailable`; a value < USD 1m is `invalid` (scale check). Snapshot unusable. |
| `current_assets_usd` | Total current assets (all, not only financial). | Z2 (X1); RAT-4 | EDGAR | Raw | USD | Instant at FYE | No (≥ 0, ≤ total assets) | Mathematically valid; economically rare | Z2 and RAT-4 `unavailable`. |
| `current_liabilities_usd` | Total current liabilities, including non-financial items. Not the same as short-term financial debt. | Z2 (X1); RAT-4 | EDGAR | Raw | USD | Instant at FYE | No (≥ 0, ≤ total liabilities) | Valid for X1; RAT-4 `undefined` at zero | Z2 and RAT-4 `unavailable`. |
| `total_liabilities_usd` | All balance-sheet liabilities, excluding NCI and mezzanine (temporary) equity. **Not financial debt.** | Z2 (X4); validation check `debt ≤ liabilities` | EDGAR (reported) or derived (D1) | Raw if reported; Derived if D1 | USD | Instant at FYE | No (≥ current liabilities) | No for X4 (`unavailable`) | Z2 `unavailable`. Must not be capped or substituted. D1 result with unknown mezzanine status is universe-ineligible. |
| `retained_earnings_usd` | Retained earnings or accumulated deficit. | Z2 (X2) | EDGAR | Raw | USD | Instant at FYE | **Yes** (informational flag only) | Yes | Z2 `unavailable`. |
| `book_equity_usd` | Stockholders' equity attributable to the parent, excluding NCI. **Book value, not market equity.** | Z2 (X4) | EDGAR | Raw | USD | Instant at FYE | **Yes** (flag `negative_book_equity`) | Yes (X4 = 0) | Z2 `unavailable`. |
| `non_controlling_interest_usd` | Non-controlling interest in equity (nullable). | Balance-sheet identity validation; excluded from `book_equity` and `total_liabilities` | EDGAR | Raw | USD | Instant at FYE | Not stated in spec (see U-15) | Yes | Identity check weakened; no model affected directly. Meaning of `None` unresolved (U-15). |
| `temporary_equity_usd` | Redeemable or mezzanine equity, including redeemable NCI (nullable). | D1; identity validation; universe eligibility | EDGAR | Raw | USD | Instant at FYE | No (≥ 0) | Yes | D1 may proceed with warning `mezzanine_status_unknown`, but the company is ineligible for the reference universe. |
| `equity_incl_nci_usd` | Total equity including NCI. **Named in D1 but absent from the §5.4 variable table.** | D1 only | EDGAR | Raw | USD | Instant at FYE | Yes | Yes | D1 not possible. If `Liabilities` is also missing, Z2 `unavailable`. |
| `operating_income_usd` | **Reported** operating income (loss) from the income statement. | `ebit_usd` → Z2 (X3), RAT-1, RAT-2, RAT-6 | EDGAR | Raw | USD | 12 months ending at FYE (≈350–380 days) | Yes (flag `negative_ebit`) | Yes | Fall back to D2 proxy if its inputs exist; otherwise EBIT missing and Z2, RAT-1, RAT-2, RAT-6 `unavailable`. |
| `pretax_income_usd` | Income before income taxes. **Named in D2 but absent from the §5.4 variable table.** | D2 (EBIT proxy only) | EDGAR | Raw | USD | 12 months ending at FYE | Yes | Yes | No proxy possible. |
| `interest_expense_usd` | Interest expense on borrowings, positive magnitude (nullable). `None` ≠ 0. | RAT-2; D2 | EDGAR | Raw | USD | 12 months ending at FYE | No (≥ 0) | Valid; RAT-2 `undefined` at zero | RAT-2 `unavailable`; D2 impossible. |
| `revenue_usd` | Total revenue. | RAT-6 | EDGAR | Raw | USD | 12 months ending at FYE | No (≥ 0) | Valid; RAT-6 `undefined` | RAT-6 `unavailable`. |
| `depreciation_amortisation_usd` | D&A from the cash flow statement (nullable). | `ebitda_usd` → RAT-1 | EDGAR | Raw | USD | 12 months ending at FYE | No (≥ 0) | Yes | EBITDA and RAT-1 `unavailable`. |
| `operating_cash_flow_usd` | Net cash from operating activities. | `free_cash_flow_usd` → RAT-3 | EDGAR | Raw | USD | 12 months ending at FYE | Yes | Yes | RAT-3 `unavailable`. |
| `capex_usd` | Payments to acquire property, plant and equipment, as a positive magnitude. | `free_cash_flow_usd` → RAT-3 | EDGAR | Raw | USD | 12 months ending at FYE | No (≥ 0) | Yes | RAT-3 `unavailable`. |
| `cash_and_equivalents_usd` | **Unrestricted** cash and cash equivalents only; short-term investments excluded. | `net_debt_usd` → RAT-1 | EDGAR | Raw | USD | Instant at FYE | No (≥ 0) | Yes | RAT-1 `unavailable` (reason `unrestricted_cash_missing`). Restricted-inclusive total must not be substituted. |
| `cash_incl_restricted_usd` | Cash, equivalents and restricted cash (nullable). **Informational only; must not feed any model.** | None (context display) | EDGAR | Raw | USD | Instant at FYE | No | Yes | None. |
| `cash_and_short_term_investments_usd` | Optional display-only context for net-debt interpretation (`MAY`, §6.3). | None | EDGAR | Raw | USD | Instant at FYE | No | Yes | None. |

### 2.2 Debt component inputs (EDGAR)

These component fields exist so that the short-term and long-term financial-debt aggregates can be audited for double counting (T-D5) and for the §5.7 evidence rules. Whether they become separate contract fields is a Stage 3 decision. The *financial* requirement is that each component can be traced.

| Canonical field | Financial definition | Consuming calculations | Expected provider | Class | Unit | Period / date requirement | Negative valid? | Zero valid? | Consequence if unavailable |
|---|---|---|---|---|---|---|---|---|---|
| `short_term_borrowings_usd` | Short-term borrowings line, including commercial paper and other short-term borrowings if the reported total already includes them. | `short_term_financial_debt_usd` | EDGAR | Raw | USD | Instant at FYE | No (≥ 0) | Yes (explicit zero is `available`) | If no other ST component can be established, ST debt is `missing` unless §5.7 evidence applies; then debt, F, RAT-1, RAT-3, RAT-5, MER, BSN, REC `unavailable`. |
| `commercial_paper_usd` | Commercial paper outstanding. Added only when the short-term-borrowings total is absent or documented as excluding it (§8.1). | `short_term_financial_debt_usd` | EDGAR | Raw | USD | Instant at FYE | No | Yes | As above, only when it is the sole source of the ST borrowings component. |
| `other_short_term_borrowings_usd` | Other short-term borrowings or lines of credit, with the same conditional-addition rule as commercial paper. | `short_term_financial_debt_usd` | EDGAR | Raw | USD | Instant at FYE | No | Yes | As above. |
| `current_maturities_long_term_debt_usd` | Current portion of long-term debt. Counted once, as short-term; never also in long-term debt. | `short_term_financial_debt_usd` | EDGAR | Raw | USD | Instant at FYE | No | Yes | ST debt `missing` unless §5.7 evidence applies; downstream as above. |
| `long_term_debt_total_usd` | Total long-term debt as reported, understood to **include** the current portion. Named in D3 and §5.7 but absent from §5.4. | D3; §5.7 `aggregate_reconciles` check | EDGAR | Raw | USD | Instant at FYE | No | Yes | D3 and `aggregate_reconciles` not possible. |
| `long_term_debt_noncurrent_usd` | Long-term debt excluding the current portion. | `long_term_financial_debt_usd` | EDGAR | Raw | USD | Instant at FYE | No | Yes | Use D3 if `long_term_debt_total_usd` and current maturities exist; otherwise LT debt `missing` unless §5.7 applies. |

### 2.3 Market observations

| Canonical field | Financial definition | Consuming calculations | Expected provider | Class | Unit | Period / date requirement | Negative valid? | Zero valid? | Consequence if unavailable |
|---|---|---|---|---|---|---|---|---|---|
| `last_close_usd` | Unadjusted closing price on `reference_valuation_date`. | `market_cap_usd` (if price × shares); market-cap cross-check | yfinance | Market observation | USD per share | Instant: reference valuation date (must be a trading day) | No | No | E unavailable if the price-times-shares route is used; MER, BSN, REC `unavailable`. No close on the date withholds reconciliation. |
| `shares_outstanding` | Shares used for market capitalisation. | `market_cap_usd` | yfinance and/or EDGAR (**source and date unresolved**, §18 item 3) | Market observation or Raw | shares | Date not defined in spec (U-10) | No | No | As above. |
| `market_cap_provider_usd` | Market capitalisation as reported by the provider. | Cross-check (`market_cap_mismatch` > 5%); possible source of E | yfinance | Market observation | USD | Provider's own date, which may not be the reference date | No | No | Cross-check not possible; E depends on the §18 item 3 decision. |
| `market_cap_usd` (E) | Equity market value at the reference valuation date. **Market equity, not book equity.** Selection of source is open. | MER; BSN; REC (indirectly) | yfinance (± EDGAR share count) | Market observation (Derived if price × shares) | USD | Instant: reference valuation date | No (must be > 0) | No | MER, BSN `unavailable`; REC withheld. |
| `adjusted_close_series` | Daily split- and dividend-adjusted closes. | `equity_volatility`; supplementary indicators; optional BSN published form | yfinance | Market observation | USD per share | 253 prices ending on the reference valuation date (minimum 201); no gap > 5 trading days | No | No | σ_E unavailable; MER, BSN, REC `unavailable`. |
| `risk_free_rate_decimal` | FRED DGS1 yield expressed as a decimal (FRED publishes percent). | `risk_free_rate_cc` → MER, BSN | FRED | Market observation | decimal | Latest observation on or before reference date; ≤ 5 calendar days warn, > 10 days `unavailable` | Permitted within −0.01 ≤ r ≤ 0.25 | Valid | MER, BSN `unavailable`; REC withheld. |

### 2.4 Model assumptions and frozen reference data

| Canonical field | Financial definition | Consuming calculations | Expected provider | Class | Unit | Period / date requirement | Negative valid? | Zero valid? | Consequence if unavailable |
|---|---|---|---|---|---|---|---|---|---|
| `horizon_years` (T) | Horizon of the Merton and naive models; set to 1.0. | MER, BSN | Project configuration | Model assumption `[ASSUMED]` | years | Not time-dependent | No (T > 0) | No | Not applicable; fixed. |
| `barrier_long_term_weight` | Weight on long-term debt in F; 0.5. | MER, BSN (through F) | Project configuration | Model assumption `[DESIGN]` | decimal | Not time-dependent | No | No | Not applicable; fixed. |
| `trading_days_per_year` | Annualisation factor √252 and return-window length. | `equity_volatility` | Project configuration | Model assumption `[DESIGN]` | days | Not time-dependent | No | No | Not applicable; fixed. |
| Z″ coefficients and variant label | 6.56, 3.26, 6.72, 1.05; `non_manufacturer_no_constant`. | Z2 | Project configuration | Model assumption `[ASSUMED]` | dimensionless | Not time-dependent | Not applicable | Not applicable | Verification against primary source outstanding (§18 item 1). |
| BSN debt-volatility constants | 0.05 (intercept) and 0.25 (slope on σ_E). | BSN | Project configuration | Model assumption (published constants `[VERIFIED]` via code and abstract) | decimal | Not time-dependent | Not applicable | Not applicable | Not applicable; fixed. No canonical field names exist in the spec. |
| `drift_assumption` (μ = r) | Asset drift in MER and drift in the BSN headline version. | MER, BSN | Project configuration | Model assumption `[DESIGN]` | label | Not time-dependent | Not applicable | Not applicable | Not applicable; fixed. |
| `divergence_threshold`, `min_reference_universe_size`, tie tolerance 1e-9 | Reconciliation parameters (25 points; 20 members). | REC | Project configuration | Model assumption `[DESIGN]` | points / count | Not time-dependent | Not applicable | Not applicable | Not applicable; configurable. |
| Reference-universe signals (`Z″_j`, `DD_j`) and membership | Frozen, versioned Z″ and DD_RN for each eligible member, computed on the reference valuation date. | REC | Frozen universe produced by Z2 and MER | Derived | Z″ unitless; DD in standard deviations | Statements: latest 10-K filed on or before the reference date. Market: reference date. | Yes (both signals may be negative) | Yes | Reconciliation withheld if N < 20, version missing or universe not frozen. |

### 2.5 Identification and date fields required by the financial logic

| Field | Why the financial logic needs it | Consumers |
|---|---|---|
| `fiscal_year_end` | Single balance-sheet date for every statement field; staleness tests (15 and 18 months). | Z2, RAT-1…6, MER, BSN, REC |
| `filing_date` | Look-ahead prevention: must be ≤ reference valuation date and ≥ `fiscal_year_end`. | All (eligibility) |
| `accession_number`, `form_type` (10-K or 10-K/A) | Provenance for the chosen filing. | Validation, audit |
| `reference_valuation_date` and `valuation_date` | One market date for target and universe; `valuation_date` must equal the reference date. | MER, BSN, REC |
| `risk_free_observation_date` | Staleness of the rate (5- and 10-day rules). | MER, BSN |
| `volatility_window_start`, `volatility_window_end`, `return_observations` | Defines σ_E; at least 200 returns. | MER, BSN |
| `snapshot_id`, `ticker`, `cik` | Header equality required before reconciliation. | REC |
| `currency` (must equal USD) | Non-USD facts are rejected. | All |
| `field_status` per field | `available`, `derived`, `inferred_zero`, `missing`, `invalid`. Drives `unavailable` propagation. | All |

### 2.6 Supplementary market indicators (not model inputs)

`price_return_over_window` and `max_drawdown_over_window` are computed from `adjusted_close_series` (§8.3). They must not enter any model or percentile. No separate data is required beyond row `adjusted_close_series`. They are listed so that the extraction experiment does not mistake them for model inputs.

---

## 3. Derived Financial Variables (Task 3)

| Field | Formula | Required underlying inputs | Consuming calculations | Undefined or unavailable when |
|---|---|---|---|---|
| `ebit_usd` | `operating_income_usd` if reported; else `pretax_income_usd + interest_expense_usd` (D2) | `operating_income_usd`; or `pretax_income_usd`, `interest_expense_usd` | Z2 (X3), RAT-1, RAT-2, RAT-6 | Operating income missing **and** either proxy input missing. |
| `ebit_basis` | `reported_operating_income` or `proxy_pretax_income_plus_interest` | Whichever path produced `ebit_usd` | Z2, RAT-1, RAT-2, RAT-6 (display); universe eligibility | Absent whenever `ebit_usd` is absent. Must be set whenever `ebit_usd` is set. |
| `short_term_financial_debt_usd` | Short-term borrowings (incl. CP and other, without double counting) + current maturities of long-term debt (§8.1) | `short_term_borrowings_usd`, `commercial_paper_usd`, `other_short_term_borrowings_usd`, `current_maturities_long_term_debt_usd` | RAT-1, RAT-3, RAT-5, MER, BSN | Any required component `missing` with no §5.7 evidence. |
| `long_term_financial_debt_usd` | `long_term_debt_noncurrent_usd`, or `long_term_debt_total_usd − current_maturities_long_term_debt_usd` (D3) | `long_term_debt_noncurrent_usd` or (`long_term_debt_total_usd`, `current_maturities_long_term_debt_usd`) | RAT-1, RAT-3, RAT-5, MER, BSN | Noncurrent tag missing and D3 inputs missing, with no §5.7 evidence. |
| `total_financial_debt_usd` | `short_term_financial_debt_usd + long_term_financial_debt_usd` | Both aggregates | RAT-1, RAT-3, RAT-5; validation | Either aggregate unavailable. |
| `default_barrier_usd` (F) | `short_term_financial_debt_usd + 0.5 × long_term_financial_debt_usd` | Both aggregates; `barrier_long_term_weight` | MER, BSN | Either aggregate unavailable. F ≤ 0 makes MER `not_applicable` (`zero_default_barrier`) and the company ineligible for REC. |
| `net_debt_usd` | `total_financial_debt_usd − cash_and_equivalents_usd` | Total financial debt; unrestricted cash | RAT-1 | Debt unavailable or unrestricted cash `missing`. |
| `ebitda_usd` | `ebit_usd + depreciation_amortisation_usd` (D4) | `ebit_usd`, `depreciation_amortisation_usd` | RAT-1 | Either input unavailable. RAT-1 `undefined` at EBITDA = 0; `not_meaningful` at EBITDA < 0. |
| `free_cash_flow_usd` | `operating_cash_flow_usd − capex_usd` (D5) | Both inputs | RAT-3 | Either input unavailable. |
| `total_liabilities_usd` (when derived) | `total_assets_usd − equity_incl_nci_usd − temporary_equity_usd` (D1) | `total_assets_usd`, `equity_incl_nci_usd`, `temporary_equity_usd` | Z2 (X4) | `Liabilities` missing and total assets or equity incl. NCI missing. Temporary equity `missing` allows the result with `mezzanine_status_unknown`, but it is universe-ineligible. |
| X1 | `(current_assets_usd − current_liabilities_usd) / total_assets_usd` | Three raw fields | Z2 | Total assets ≤ 0 or any input unavailable. |
| X2 | `retained_earnings_usd / total_assets_usd` | Two raw fields | Z2 | Total assets ≤ 0 or any input unavailable. |
| X3 | `ebit_usd / total_assets_usd` | `ebit_usd`, total assets | Z2 | Total assets ≤ 0 or EBIT unavailable. |
| X4 | `book_equity_usd / total_liabilities_usd` | Two fields | Z2 | Total liabilities ≤ 0 or missing; never capped or substituted. |
| `z_double_prime` (Z″) | `6.56·X1 + 3.26·X2 + 6.72·X3 + 1.05·X4` | X1–X4 | REC (primary fundamental signal) | Any X-term unavailable. No partial score. |
| `equity_log_returns` | `ln(P_t / P_{t−1})` on adjusted closes | `adjusted_close_series` | `equity_volatility` | Missing price in the window; fewer than 200 returns. |
| `equity_volatility` (σ_E) | `std(log returns, ddof=1) × √trading_days_per_year` | `adjusted_close_series`; 252 | MER, BSN | Fewer than 200 returns; outside 0.01 ≤ σ_E ≤ 3.0 (validation); a gap > 5 trading days. |
| `risk_free_rate_cc` (r) | `ln(1 + y)` by default, where y = DGS1 as a decimal (alternative `2·ln(1 + y/2)` is unresolved) | `risk_free_rate_decimal` | MER, BSN | DGS1 observation older than 10 calendar days, or no observation on or before the reference date. Convention open (U-12). |
| `market_cap_usd` (E) when computed | `last_close_usd × shares_outstanding` | Both fields | MER, BSN | Either input unavailable; selection rule against provider cap is open (U-10). |
| `barrier_to_equity` (F/E) | `default_barrier_usd / market_cap_usd` | F and E | MER (recorded); REC supporting indicator | F or E unavailable. |
| `asset_value_usd` (V) and `asset_volatility` (σ_V) | Solution of equations (1) and (2) for (V, σ_V) | E, σ_E, F, r, T | MER outputs; `d1`, `d2`, DD, PD | E ≤ 0, F ≤ 0, σ_E ≤ 0, T ≤ 0, or solver or constraint failure (`failed`). |
| `dd_risk_neutral` and `pd_risk_neutral` | `DD = d2`; `PD = N(−DD)` | V, σ_V, F, r, T | REC (DD only); display | MER `failed` or `not_applicable`. |
| `sigma_d_naive`, `sigma_v_naive`, `asset_value_approx_usd` | `0.05 + 0.25·σ_E`; `E/(E+F)·σ_E + F/(E+F)·σ_D`; `E + F` | E, σ_E, F | BSN | E + F ≤ 0 or σ_V,naive = 0 (guards not stated in the spec). |
| `dd_naive` and `pd_naive` | `[ln((E+F)/F) + (r − ½σ_V²)T] / (σ_V√T)`; `N(−DD)` | E, F, σ_E, r, T | BSN (display, benchmark, labelled fallback) | F ≤ 0; E unavailable. Never enters REC. |
| `risk_score_fundamental`, `risk_score_market` | `−Z″`; `−DD_RN` | Z″, DD_RN | REC | Either signal unavailable or failed. |
| `risk_percentile_fundamental`, `risk_percentile_market` | Mean-rank percentile of the risk score within U | Target score; frozen scores of all members in U | REC | N < 20 (production), universe unversioned, valuation dates mismatch, headers mismatch. |
| `divergence` (D) | `P_M − P_F` | Both percentiles | REC | Reconciliation withheld. |
| `price_return_over_window`, `max_drawdown_over_window` | `P_end / P_start − 1`; `min(P_t / running max − 1)` | `adjusted_close_series` | Display and investigation rules only | Series unavailable. Not a model input. |


### 3.1 Shared calculations that must be defined identically in both financial engines

The specification already forbids either engine from fetching data and requires both to read one frozen snapshot (§8.5). The list below identifies the calculations whose *definition* both developers will touch and where a silent difference would create a definitional, not economic, divergence.

| Shared item | Used by the fundamental engine | Used by the quantitative engine | What must be identical |
|---|---|---|---|
| Short-term and long-term financial debt | RAT-1, RAT-3, RAT-5 through `total_financial_debt_usd` | MER and BSN through `default_barrier_usd` | The same two aggregates, built from the same components, with the same treatment of current maturities, commercial paper and zero-evidence status. Neither engine may rebuild them. |
| Total financial debt versus barrier | Total = ST + LT | F = ST + 0.5 × LT | The weight 0.5 applies **only** to the barrier. Ratios use unweighted debt. |
| `fiscal_year_end`, `snapshot_id` | Statement date for Z2 and ratios | Same statement date for F | Identical values in both output headers. |
| Reference valuation date | Statement selection (latest 10-K filed on or before this date) | Price, volatility window, DGS1 observation | One date. No engine selects its own. |
| Field status propagation | Any input `missing` or `invalid` makes the output `unavailable` | Same rule for E, σ_E, F, r | Same status vocabulary and same definition of when a status is blocking. |
| Zero versus missing debt | `inferred_zero` affects ratios | `inferred_zero` affects F | The same evidence code recorded once, in provenance. |
| Unit and sign conventions | Actual USD; decimals | Actual USD; decimals | No millions or percent values anywhere in a contract. |
| Risk direction | Lower Z″ = higher risk | Lower DD = higher risk | Both state `lower_is_higher_risk`. |
| Eligibility rules for the reference universe | Proxy EBIT, derived liabilities with unknown mezzanine status | Zero barrier | One eligibility evaluation setting both flags (§8.5, staleness row). |

---

## 4. Data Availability Verification Requirements (Task 4)

**Principle.** An XBRL concept name, an EdgarTools method name or a yfinance field name is a *candidate*, not evidence of availability. Every statement below is a hypothesis. The specification itself labels the tag names `[ASSUMED]` (§5.5), the EdgarTools API surface unverified (§5.1, §18 item 7) and the yfinance terms and stability unverified (§18 item 6).

**No fallback mapping and no missing-data substitution policy is finalised in this document.** The results of Stage 2 decide those.

### 4.1 Variables requiring empirical verification

| ID | Variable(s) | Why availability may be uncertain | Potential extraction or reporting complications | What to verify through Python execution |
|---|---|---|---|---|
| V-1 | `total_assets_usd`, `current_assets_usd`, `current_liabilities_usd`, `retained_earnings_usd` | Core items, but Level 1 (standardised statements) and Level 2 (raw facts) are separate code paths and may disagree. Some filers present unclassified balance sheets with no current subtotals. | Companies without a classified balance sheet; retained earnings combined with other equity captions or reported as accumulated deficit; duplicate facts from multiple filings or restated comparatives. | Whether each value is returned for every test company by Level 1 and by Level 2; whether the two levels give identical values; which fiscal-year-end and filing each value came from; exact agreement with the filed statement (T-D2). |
| V-2 | `total_liabilities_usd` (reported) | Many balance sheets do not present a total-liabilities subtotal. The spec's own D1 exists because `Liabilities` may be absent. | Total may be omitted; it may include or exclude mezzanine equity depending on presentation; standardised statements may compute it rather than read it. | How often a reported value exists; whether Level 1 returns a reported or a computed figure; whether the value reconciles with total assets − equity − NCI − temporary equity. |
| V-3 | `book_equity_usd` versus `equity_incl_nci_usd` | Two similar concepts. A standardised statement may return total equity where parent equity is required. | Companies with NCI; negative equity; equity including mezzanine items. | Which concept each extraction path returns; whether parent equity differs from total equity where NCI exists; correct sign for negative-equity companies. |
| V-4 | `non_controlling_interest_usd`, `temporary_equity_usd` | Absence can mean zero, not applicable, or not extracted. The spec uses `None` for absent but also shows `temporary_equity_usd = 0.0` in its example. | Redeemable NCI may be reported inside either field; two tags are listed as alternatives for temporary equity (§5.5) though they are different items. | For companies known to have NCI and mezzanine equity, whether each tag is returned; whether `None` can be distinguished from zero; whether redeemable NCI appears in both fields. |
| V-5 | `operating_income_usd` (reported) | Some income statements have no operating-income subtotal. A standardised layer may compute operating income rather than read a reported line. | If computed, `ebit_basis = reported_operating_income` would be wrong; different companies label the line differently. | Whether each company has a genuine reported operating-income fact; whether Level 1 values equal the filed subtotal; how to detect a computed value; frequency of the proxy-needed case. |
| V-6 | `pretax_income_usd` and `interest_expense_usd` (D2 inputs) | Neither is in the §5.4 table or §5.5 tag list (pretax income); interest expense has three candidate tags with different meanings. | Interest expense net of income, gross, or non-operating-only; interest on leases; capitalised interest; sign conventions; pretax income with equity-method items. | For each test company, which of the three interest tags exist, whether they hold different values, and which reconciles to the income statement or debt note; sign of the returned value; whether pretax income exists. |
| V-7 | `interest_expense_usd` (RAT-2) | The spec treats `None` and 0 differently, so the experiment must separate absent, zero and not reported. | Zero-debt companies; interest reported only in notes; interest included in another line. | Whether an explicit zero is ever returned; whether absence can be separated from a true zero; basis of the value (borrowings only or total). |
| V-8 | `revenue_usd` | Three alternative tags with different scope; companies may use more than one across years. | Tag changes after ASC 606; excluded items; multi-line revenue presentations. | Which tag is present per company; whether alternatives give different values; consistency with the income-statement top line. |
| V-9 | `depreciation_amortisation_usd` | Nullable by spec. Three alternative tags, one of which includes accretion. | D&A split across several cash-flow lines; amortisation of intangibles, debt costs or leases included or excluded; depletion. | Which tags exist; whether alternatives differ in value; whether the value corresponds to the cash-flow line the spec intends. |
| V-10 | `operating_cash_flow_usd`, `capex_usd` | Capex tag candidates differ in scope (PP&E only versus productive assets). | Capex split across several lines; capitalised software; acquisitions; finance-lease additions; sign (payments reported positive). | Tag presence; sign convention returned; whether the two capex candidates differ; whether OCF includes or excludes discontinued operations. |
| V-11 | `cash_and_equivalents_usd` (unrestricted) | The spec allows **no fallback** for this field (§5.5), so absence directly disables RAT-1. | Cash reported under a combined caption with restricted cash or short-term investments; standardised layers may return a combined figure; different tag labels. | Presence of the primary tag per company; whether Level 1 returns unrestricted cash or a combined total; frequency of the missing case; whether the restricted-inclusive tag exists separately. |
| V-12 | Short-term debt components | The spec adds components in some cases and treats them as alternatives in others (U-1). Total, CP and other-borrowings tags may overlap. | Commercial paper inside or outside the borrowings total; current maturities tagged under several concepts; `DebtCurrent` covering more than debt; finance-lease current portion inside current debt. | For every test company: all short-term debt-related facts present; whether any is a subtotal of another; whether the sum equals the debt note; direction and size of any double counting under the additive rule versus the priority-list rule. |
| V-13 | Long-term debt components | D3 assumes `LongTermDebt` includes the current portion. This is not established. | Convertible notes; unamortised discounts and issuance costs; debt tagged in more than one concept; finance leases within long-term debt tags; secured and unsecured split. | Whether `LongTermDebt`, current maturities and the noncurrent tag reconcile arithmetically; whether the noncurrent tag exists; which tag matches the debt note (T-D5); basis of the reported amount (carrying versus principal). |
| V-14 | Zero or absent debt evidence (§5.7) | The three evidence codes must be testable, but their inputs are themselves uncertain. | A tag may be absent because debt is zero, because it was aggregated elsewhere, or because it was extracted incorrectly. | For companies with truly zero short-term or long-term debt (and for companies where the component is aggregated), whether an explicit zero fact is ever reported; whether the `aggregate_reconciles` test can be performed; how often each evidence code could fire. |
| V-15 | Finance (capital) lease liabilities | Excluded by default (§18 item 5), but the exclusion can only be applied if the amounts are identifiable. | Finance leases may sit inside debt tags, in separate lease tags, or in other liabilities; materiality threshold for the warning is undefined. | Which tags exist; whether any debt tag already includes finance leases; amounts relative to financial debt; ability to distinguish operating from finance leases. |
| V-16 | Filing selection and as-of logic | The spec requires the latest 10-K or 10-K/A filed on or before the reference date and one fiscal year-end per snapshot. | 10-K/A that is partial; transition periods; 52/53-week years; restated comparatives; facts for the same period repeated across filings; fiscal years not ending in December. | Whether filing dates and fiscal-year-ends can be recovered per fact; correct selection at several past reference dates; whether any fact in a snapshot comes from a different fiscal year-end; duration of flow items (350–380 days). |
| V-17 | Consolidation, dimensions and units | The spec rejects dimensioned or non-USD facts, but whether EdgarTools exposes this information is unverified. | Segment or member-qualified facts returned by default; non-USD units; scale (thousands or millions) handling. | Whether dimensions and units are visible on each extracted fact; whether any returned value was dimensioned; whether scale is already normalised to actual USD. |
| V-18 | `shares_outstanding`, `market_cap_provider_usd`, `last_close_usd` | Provider values often reflect the provider's current date, not the reference date (§8.3). Share count date is unresolved (§18 item 3). | Multi-class shares; recent splits, issuance or buybacks; yfinance share count versus filing cover-page count; unadjusted versus adjusted close. | Whether a historical share count at a past reference date can be obtained from any approved source; the date each share count refers to; difference between price × shares and provider market cap at the reference date; whether an unadjusted close is retrievable for a past date. |
| V-19 | `adjusted_close_series` | yfinance is unofficial; adjustments are relative to the retrieval date; history may change between retrievals. | Gaps, halts, delistings, recent listings; dividend and split adjustments shifting past values; time-zone and trading-calendar handling. | Number of prices and returns returned for a past window; whether two retrievals on different days give the same log returns; gaps over 5 trading days; behaviour for companies with under 253 prices; sensitivity of σ_E to adjusted versus unadjusted closes. |
| V-20 | `risk_free_rate_decimal` (DGS1) | The quoting convention is `[ASSUMED]` (§18 item 2). FRED series contain missing observations on non-business days. | Units (percent versus decimal); missing-value markers; observations older than the reference date; revision policy. | Units and missing-value format returned; most recent observation on or before several reference dates; typical lag to the nearest prior observation; documented quoting basis from the FRED series page; effect of the two conversions on r. |
| V-21 | EdgarTools API surface (version 6.4.0) | Method names and returned structures were not verified (§5.1, §18 item 7). | Level 1 may differ between versions; response format may vary by filing. | Which methods exist and what each returns in version 6.4.0; whether Level 1 output is a reported or standardised value; request-rate and identity requirements are respected. |


### 4.2 Coverage dimensions for the Stage 2 experiment

The experiment should deliberately include companies that stress each uncertainty, not only the ten development tickers (§10.2). The design itself belongs to Stage 2. The dimensions below are the financial characteristics it must cover:

- Negative book equity; accumulated deficit.
- Negative or missing reported operating income.
- Non-controlling interest and mezzanine equity present.
- Commercial paper outstanding; no short-term borrowings; no debt at all.
- Finance leases present.
- Convertible or discounted debt.
- Large marketable securities beside small unrestricted cash; restricted cash present.
- Non-calendar fiscal year; 52/53-week year; a 10-K/A in the as-of window.
- Multi-class share structures; recent splits or share issuance.
- Several past reference dates, including one before a recent 10-K filing.

### 4.3 What this stage deliberately does not decide

- Which XBRL tag is the "primary" for any field, or the order of alternatives.
- Whether a missing component may be imputed, inferred as zero or derived beyond D1–D5.
- Which source provides market capitalisation and share count.
- Which DGS1 conversion is correct.
---

## 5. Unresolved Financial Definitions (Task 5)

The items below are ambiguities or internal inconsistencies in the specification. They do not propose new methodology. Where a decision is listed as needed, the decision is for the project team. Where empirical evidence is listed, it refers to the Stage 2 verification items in §4.

| ID | Ambiguity or inconsistency | Why it matters | Models affected | Decision or evidence needed |
|---|---|---|---|---|
| U-1 | Short-term debt tags: the §5.5 table lists `CommercialPaper`, `OtherShortTermBorrowings`, `LineOfCredit` as *alternatives in priority order*, implying the first available is used. §8.1 says to *add* commercial paper or other borrowings when `ShortTermBorrowings` is absent or excludes them. | One reading takes one tag, the other sums several. The two developers could build different short-term debt for the same company. | RAT-1, RAT-3, RAT-5, MER, BSN, REC (all through debt) | Decision on the combination rule, informed by whether the tags overlap in real filings (V-12). |
| U-2 | `DebtCurrent` is allowed "only if it excludes borrowings already counted", but no test for exclusion is defined. | Without a testable rule, the inclusion decision becomes developer judgement. | Same as U-1 | Empirical: what `DebtCurrent` contains versus the other short-term tags; then a decision on a verifiable condition. |
| U-3 | `LongTermDebt` semantics. D3 assumes it includes the current portion. §5.7 `aggregate_reconciles` requires it to equal "the sum of the other reported components" without naming those components. | If the aggregate does or does not include the current portion, D3 and the reconciliation test give different answers. | RAT-1, RAT-3, RAT-5, MER, BSN, REC | Empirical: arithmetic relationship between `LongTermDebt`, current maturities and the noncurrent tag (V-13). Decision: which components make up the §5.7 test. |
| U-4 | Barrier basis. Merton defines F as the *face value* of debt (§7.2). Balance-sheet debt is a *carrying amount*, which can differ from principal (discounts, issuance costs, hedge adjustments, convertible accounting). | F is the strike and appears in both Merton equations. The spec does not say whether carrying value is an accepted proxy for face value. | MER, BSN, REC | Decision (document carrying value as the accepted measure or require principal). Empirical: size of the carrying-versus-principal gap in test companies. |
| U-5 | Finance leases and other debt-like claims. Default is exclusion with a warning `finance_lease_not_included` "when material finance lease tags exist", but materiality is undefined. Debt tags may already contain finance leases, so exclusion may not be achievable. | Debt, F and X4 differ by lease treatment. A warning that is triggered differently by each developer is an inconsistent data-quality signal. | RAT-1, RAT-3, RAT-5, MER, BSN; also the `debt ≤ liabilities` check | Decision (§18 item 5) and empirical evidence (V-15) on whether leases are separable. |
| U-6 | §5.7 evidence codes were written mainly for long-term debt. `aggregate_reconciles` uses `LongTermDebt` and has no obvious short-term equivalent. `no_borrowings_disclosure` requires a "balance sheet shows no borrowings line", which is a text-level check the application does not perform (§11.7). | A missing short-term component may be unsolvable under the rules, or each developer may invent a different evidence test. | RAT-1, RAT-3, RAT-5, MER, BSN, REC (universe eligibility) | Decision on which components each code covers and how `no_borrowings_disclosure` is verified (§18 item 19, still open). |
| U-7 | `interest_expense_usd` is defined as "interest expense on borrowings", but the alternative tags (`InterestExpenseDebt`, `InterestExpenseNonoperating`) have different scope. It is used both for RAT-2 and as an input to the EBIT proxy. Net-of-income and gross forms are not distinguished. | RAT-2 and the proxy EBIT can use different interest definitions across companies. A net figure can be zero or negative when the spec requires ≥ 0. | RAT-2, `ebit_usd` (proxy), Z2, RAT-1, RAT-6 | Empirical evidence (V-6, V-7); then a decision on the accepted definition and handling of a negative or net value. |
| U-8 | What counts as "reported" operating income. If Level 1 standardises or computes operating income, `ebit_basis = reported_operating_income` may be asserted for a value that was not reported. The proxy also contains non-operating items by construction. | Reported versus proxy status decides universe eligibility. A misclassified value corrupts the reference distribution (§8.5, "Z″ percentiles built on mixed definitions"). | Z2, RAT-1, RAT-2, RAT-6, REC | Empirical (V-5): whether Level 1 operating income can be tied to a filed line. Decision: the test that sets `ebit_basis`. |
| U-9 | Eligibility of a **target** with a proxy EBIT. §18 item 18 says proxy companies may be analysed as targets (flagged `ebit_proxy_used`). §9.4 lists "eligibility rules met (§10.2)" as a condition for a company to be eligible, and §10.2 excludes proxy EBIT. | If §10.2 applies to targets, proxy-EBIT targets are withheld. If it applies only to universe members, they are not. The two developers could implement either. | Z2, REC | Decision (resolving §9.4 versus §18 item 18). Not an empirical question. |
| U-10 | Market-capitalisation source and share-count date (§18 item 3). §5.4 names yfinance with a cross-check, while §8.3 allows `provider_market_cap` or `price_times_shares`. The default stated in §18 is price × shares at the reference date, but the date of the share count is not specified, and provider share counts commonly reflect the retrieval date. | E is the largest single driver of Merton and naive results. A different source or share date changes E, V and DD, and therefore the percentile. | MER, BSN, REC | Empirical (V-18): availability of a historical share count. Decision: source, share-count date and treatment of multiple share classes. |
| U-11 | Price-window rules. §5.4 requires "≥ 200 returns", §7.2 targets 252 returns with a warning below 252, and §10.1 requires at least 252 trading days of price history. Also: "no gap over 5 consecutive trading days" does not say how a return across a gap is treated. Volatility uses adjusted closes, while market cap uses an unadjusted close. | The same company can be supported or unsupported depending on which rule is implemented, and σ_E differs with the gap treatment. | MER, BSN, REC | Decision on the single minimum (200 or 252) and the gap rule. Empirical (V-19): how often gaps and short histories occur. |
| U-12 | Risk-free rate. (a) Quoting convention and conversion are unresolved (§18 item 2). (b) The validation bound −0.01 ≤ r ≤ 0.25 does not say whether it applies to the yield y or to the converted r. (c) FRED units (percent) and missing-value handling are not specified. (d) "Within 5 calendar days" and "beyond 10 days" leave the 5–10 day range implicit (warning). | The conversion alone changes DD by about 0.0007 in the specification's worked example, but a unit error (percent versus decimal) would change it by orders of magnitude. | MER, BSN, REC | Empirical (V-20) plus an authoritative statement of the DGS1 quoting basis. Decision on conversion and on what the bound applies to. |
| U-13 | EBITDA definition. EBITDA = EBIT + cash-flow-statement D&A. Alternative tags include accretion, and cash-flow D&A may include amortisation of items not in operating income. D&A is nullable, but its absence disables RAT-1. | EBITDA can be overstated or understated relative to a company's own definition. Different alternative tags produce different values. | RAT-1 | Empirical (V-9). Decision on which tags are accepted as D&A. |
| U-14 | Cash definition. Net debt uses unrestricted cash only and ignores short-term investments. The spec acknowledges this overstates leverage for companies holding marketable securities, and §18 item 4 leaves the missing-tag handling open (default: unavailable). | The ratio's meaning differs substantially by company, and a developer may be tempted to substitute a broader cash figure. | RAT-1 | Empirical (V-11): frequency of missing tags. Decision to confirm the default. |
| U-15 | Meaning of nullable fields and `None`. `non_controlling_interest_usd`, `temporary_equity_usd`, `interest_expense_usd`, `depreciation_amortisation_usd` and `cash_incl_restricted_usd` are nullable, yet §10.2 requires "every mandatory snapshot field" to be `available`. The spec does not list which fields are mandatory. For NCI, `None` may mean none exists or not found. The balance-sheet identity subtracts NCI and temporary equity, and the spec does not say how `None` is treated in that arithmetic. The spec states no sign rule for NCI. | Universe membership, the identity warning and ratio availability all depend on which fields are mandatory and how absence is read. | Z2 (D1), RAT-1, RAT-2, REC eligibility | Decision on the mandatory-field list and the `None` semantics. Empirical (V-4, V-7, V-9): whether absent and zero can be distinguished. |
| U-16 | Published-form BSN drift. The optional published form needs the stock's trailing one-year return. The spec does not say whether this is price or total return, nor how it relates to the 252-return window or to `price_return_over_window` (adjusted close, window ends). Guard conditions for the naive formulas (for example E + F ≤ 0) are also not stated. | Two developers could compute different μ, and the display-only indicator could be reused as a model input, which the spec forbids. | BSN | Decision on the return definition, or on dropping the optional form. Not model-affecting if the option is not built. |
| U-17 | Temporary equity and redeemable NCI. `temporary_equity_usd` is defined to include redeemable NCI, but its primary tag covers amounts attributable to the parent, and redeemable NCI is a separate alternative tag. NCI is also a separate field. D1 subtracts only temporary equity and equity including NCI. | Redeemable NCI may be counted in both fields or in neither, changing D1 total liabilities and the identity check. | Z2 (X4 through D1) | Empirical (V-4) on tag overlap. Decision on a non-overlapping definition. |
| U-18 | Capex scope. Primary tag is PP&E purchases; the alternative is "productive assets", a broader concept. Capitalised software, acquisitions and finance-lease additions are not addressed. | FCF and RAT-3 differ across companies depending on which tag is found. | RAT-3 | Empirical (V-10). Decision on accepted tags. |
| U-19 | Revenue scope. Alternatives (`Revenues`, contract revenue excluding assessed tax, `SalesRevenueNet`) can differ in scope and cover different years' reporting regimes. | EBIT margin is not comparable if the base differs. | RAT-6 | Empirical (V-8). Decision on accepted tags. |
| U-20 | Filing selection details. "Latest 10-K or 10-K/A filed on or before the reference date" does not say what to do when the latest filing is a 10-K/A that does not contain full financial statements, or for a transition-period report. Restated comparatives in a later filing are used only if that filing is on or before the reference date. | A partial amendment could be selected as the "latest filing" and yield an incomplete or mixed snapshot. | All | Empirical (V-16). Decision on form types accepted and how partial amendments are handled. |
| U-21 | Staleness measure. "15 months" and "18 months" are measured between `valuation_date` and `fiscal_year_end`, but the unit conversion (calendar months versus days) is not specified. | A boundary company could be included by one developer and excluded by the other. | Z2, MER, REC (eligibility) | Decision on the calculation method. |
| U-22 | Altman Z″ coefficients, constant and cutoffs are `[ASSUMED]` and unverified against Altman's primary papers (§6.2, §18 item 1). A secondary source mixed the constant with the no-constant cutoffs. | Z″ is the fundamental signal in REC. A wrong coefficient changes every percentile. | Z2, REC | Verification against the primary source. No Python experiment can settle this. |
| U-23 | Validation severity and eligibility. §8.3 defines several rules (for example `debt_exceeds_liabilities`, `balance_sheet_identity_gap`, `market_cap_mismatch`) as warnings, while §10.2 requires a universe member to "pass every validation rule". It is not stated whether a warning-level failure removes a company from the universe. | Reference universe membership could differ between developers, giving different N and different percentiles. | REC | Decision on which validation outcomes are blocking for membership and for targets. |

### 5.1 Open decisions already recorded in the specification (§18)

These are not new findings. They are the open items that directly affect the data requirements and are cross-referenced above. The stated default applies until each is resolved.

| §18 item | Topic | Stated default | Cross-reference |
|---|---|---|---|
| 1 | Altman Z″ coefficients, cutoffs, no constant | Use §6.2; `zone_cutoffs_verified = False` | U-22 |
| 2 | DGS1 quoting convention and conversion | `r = ln(1 + y)` | U-12, V-20 |
| 3 | Market-cap source and share-count date | Price × shares at the reference date, cross-checked against the provider at 5% | U-10, V-18 |
| 4 | Missing unrestricted-cash tag when a restricted-inclusive total exists | RAT-1 `unavailable`; restricted figure shown for context only | U-14, V-11 |
| 5 | Finance (capital) lease liabilities | Excluded, with a warning | U-5, V-15 |
| 7 | EdgarTools 6.4.0 method names and Level 1 data | Verify on all 10 development companies before coding | V-21 |
| 13 | Captive finance subsidiaries or unusual debt structures | Warn; consider exclusion from the final universe | U-5, U-6 |
| 18 | Proxy-EBIT companies as targets | Allowed with `ebit_proxy_used` | U-9 |
| 19 | `no_borrowings_disclosure` evidence code | Allowed with warning and manual review; universe-ineligible | U-6 |


### 5.2 Next stage

Stage 2 (the extraction experiment) should be designed from §4, using the coverage dimensions in §4.2 and recording, for every variable and company, the level used, the tag or method that returned the value, the fiscal year-end and filing, the unit, and the exact filed value for comparison. Stage 3 (data contracts) should start only after the empirical results are reviewed and the decisions in the §5 table that are marked "Decision" have been taken.
