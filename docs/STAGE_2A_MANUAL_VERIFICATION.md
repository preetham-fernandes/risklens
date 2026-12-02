# STAGE_2A_MANUAL_VERIFICATION.md — Task D (T-D2)

**Project:** RiskLens (FIN42330, Section B) · **Date:** 2 Dec 2026 · **Owner:** Ichsan
**Input:** `notebooks/manual_verification_priority.csv` at commit `d944e0f` (110 rows), plus 70 extra checks.
**Output:** `notebooks/manual_verification_results.csv` (180 rows). The generated `manual_verification_priority.csv` is left untouched, so a notebook rerun cannot overwrite the evidence.

## 1. Method

- **Filed values** come from the SEC's own statement pages (the "R" pages of each filing, e.g. `R4.htm`). The SEC renders these from the filed inline-XBRL 10-K, independently of EdgarTools. Each row in the results file links to the page it came from.
- **AI assistance (Claude) was used** to read the pages and transcribe the rows. Safeguards:
  1. The balance-sheet identity (total assets = liabilities + temporary equity + total equity) holds exactly on the transcribed values for all 10 companies.
  2. Income-statement subtotals reconcile: operating income + other income − interest = pretax income for all eight companies with an operating-income line (MCD within 1m rounding).
  3. A value counts as verified only when the transcription and EdgarTools agree. These are two independent paths.
  4. Ichsan spot-checks the values in §5 by eye.
- **What this verifies:** that EdgarTools picked the right fact (period, consolidation, sign, scale and line). It does not verify the company's own tagging, because the printed 10-K numbers *are* the tagged facts.
- **Checked:** the 11 checklist fields for all 10 companies (110 rows). Extra checks on the same filings (70 rows): current assets, current liabilities, retained earnings, cash including restricted, pretax income, operating cash flow and capex.

## 2. Results

| Outcome | Rows |
|---|---|
| Extracted value equals the filed value | 150 (81 checklist + 69 extra) |
| Line absent in the filing and not extracted (correct `NOT_FOUND`) | 19 |
| Not extracted, but the derived value equals the filed statement (D1 HCA, T; D1b MCD, CCL; D6 T, RIVN) | 6 |
| Non-match, definitional (see §3) | 5 |
| **EdgarTools extraction errors** (wrong period, sign, scale, dimension or line) | **0** |

## 3. The five non-matches

| Ticker | Field | Filed | Extracted | Reading |
|---|---|---|---|---|
| MCD | D&A | 2,199 (cash-flow line) | 457 and 2,199 (two candidates) | 457 is the partial D&A line on the income statement. Supports P-8 (take the cash-flow line). |
| MSFT | D&A | 38,534 "Depreciation, amortization, and other" | not found | Company-extension concept and combined with other items. P-8 warning. |
| TSLA | D&A | 6,148 "Depreciation, amortization and impairment" | not found | Same as MSFT; includes impairment. P-8 warning. |
| MCD | Pretax income | 10,897 | not found | Company-extension concept (known, P-5). |
| XOM | Revenue | Sales 323,905 | 332,238 | **New.** `us-gaap:Revenues` is XOM's "total revenues and other income": it includes income from equity affiliates (5,064) and other income (3,269). Revenue-based ratios would be overstated by 2.6%. |

## 4. New findings for Task E

1. **XOM revenue definition (new).** Proposal: when a company reports both a sales line and a total that includes other income, use the sales line. Otherwise flag `revenue_includes_other_income`. Needs a tag check on more companies before it becomes a rule.
2. **XOM D&A label (P-8).** The value matches, but the filed label reads "Depreciation and depletion (includes impairments)" under a standard us-gaap concept. So the P-8 label check must cover us-gaap concepts too, not only company extensions.
3. **Decisions now backed by filed statements:**
   - P-1 / D1b: MCD and CCL.
   - D1: HCA and T.
   - P-3 on T: one redeemable-NCI line of 2,001, no double count.
   - P-4 / D6: T and RIVN. T's equity components sum exactly to 110,533.
   - P-6: HCA and XOM have no operating-income subtotal.
   - P-8: MCD.
4. **Cash (P-9).** Cash including restricted cash differs from balance-sheet cash for BA (+742), TSLA (+1,103), T (+293) and CCL (+30). Using balance-sheet cash for net debt is the right choice.

### Interest-expense cases (D3)

| Ticker | Filed evidence | Result |
|---|---|---|
| MSFT | Note "Components of Other Income (Expense), Net": interest expense 3,051 | P-7 step 2 confirmed. |
| MMM | Note: interest expense 946, interest income (232), pension 104, Solventum (402) = 416 = the face line "Other expense (income), net" | **946 is the P&L figure.** The 448 `InterestExpenseDebt` fact sits outside this reconciliation. The conflict is resolved by statement context. |
| PEP | Face "Net interest expense and other" 1,121. Tagged notes have only interest paid (1,748). | No gross figure tagged. P-7 step 4 (unavailable) confirmed. |
| TGT | Face "Net interest expense" 445. No gross figure in tagged notes. | P-7 step 4 confirmed. |
| COP | Facts: incurred 1,239 − capitalised 384 = 855 face line | 855 matches the P-7 target definition. The 37.5% gap flagged in review is capitalised interest, not an error. |
| WMT | Facts: 2,318 + 481 = 2,799 gross; net 2,431 + interest income 368 = 2,799 | The face line "Debt" is partial. Flag stands. |
| AAPL | Face shows only "Other income/(expense), net" | P-7 step 5 (unavailable) confirmed. |

## 5. Spot-checks by eye (Ichsan)

| # | Open | Look for | Expected | Checked |
|---|---|---|---|---|
| 1 | MCD `R9.htm` (cash flow) | Depreciation and amortization | 2,199 |✓|
| 2 | HCA `R4.htm` (balance sheet) | Liability lines; no total line | sum 63,491 |✓|
| 3 | T `R6.htm` (balance sheet) | Redeemable Noncontrolling Interest | 2,001 |✓|
| 4 | XOM `R3.htm` (income statement) | Sales vs total revenues | 323,905 / 332,238 |✓|
| 5 | MSFT `R48.htm` (other income note) | Interest expense | (3,051) |✓|
| 6 | MMM `R70.htm` (other expense note) | Interest expense / total | 946 / 416 |✓|

Links are in `manual_verification_results.csv` (MCD, HCA, T, XOM, MSFT). MMM: `https://www.sec.gov/Archives/edgar/data/66740/000006674026000014/R70.htm`.
