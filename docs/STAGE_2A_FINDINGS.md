# STAGE_2A_FINDINGS.md — Core financial statement extraction

**Project:** RiskLens (FIN42330, Section B) · **Stage:** 2A, verification items V-1 to V-11, V-17, V-21 of `DATA_REQUIREMENTS.md`
**Status:** Findings and *proposed* decisions. Nothing here is a final mapping. Decisions marked **PROPOSED** need team sign-off before Stage 3 (data contracts).
**Not yet done:** comparison with the filed statements (T-D2). Every value below is what EdgarTools 6.4.0 returned, not a verified filed figure. Use `manual_verification_priority.csv` for that check.

## 0. Evidence used

| Source | What it is |
|---|---|
| Run v1 | `notebooks/01_financial_statement_extraction.ipynb` executed locally on 30 Nov 2026 (commit `91d57e0`), reference date 2026-11-25, 10 companies. CSVs in `notebooks/`. |
| Run v2 logic on v1 data | The v2 summary and identity code applied offline to the v1 `financial_extraction_details.csv` (no new SEC calls). |
| Offline fixture run | The v2 notebook helpers executed on five real SEC XBRL filings from the EdgarTools v6.4.0 test fixtures (AAPL FY2023, MSFT FY2024, KO FY2023, XOM FY2022, BA FY2025). Used only to verify `standard_concept` mappings and code paths. |

Filings in run v1 (all original 10-Ks; no 10-K/A selected):

| Ticker | FYE | Filed | Accession | Filer CIK |
|---|---|---|---|---|
| AAPL | 2026-09-26 | 2026-11-03 | 0000320193-26-000026 | 320193 |
| MSFT | 2026-06-30 | 2026-07-29 | 0001193125-26-323660 | 789019 |
| BA | 2025-12-31 | 2026-01-30 | 0001628280-26-004357 | 12927 |
| HCA | 2025-12-31 | 2026-02-10 | 0001193125-26-044769 | 860730 |
| MCD | 2025-12-31 | 2026-02-24 | 0000063908-26-000035 | 63908 |
| CCL | 2025-11-30 | 2026-01-27 | 0000815097-26-000007 | 815097 |
| XOM | 2025-12-31 | 2026-02-18 | 0000034088-26-000045 | **34088** (predecessor registrant; current XOM CIK differs) |
| T | 2025-12-31 | 2026-02-09 | 0000732717-26-000120 | 732717 |
| RIVN | 2025-12-31 | 2026-02-12 | 0001874178-26-000008 | 1874178 |
| TSLA | 2025-12-31 | 2026-01-29 | 0001628280-26-003952 | 1318605 |

## 1. Availability (spec §5.5 raw facts, consolidated, fiscal-year period)

`spec` = a §5.5 tag returned a value · `expl` = only an exploratory tag did · `—` = nothing · `≠` = two spec tags disagree

| Field | AAPL | MSFT | BA | HCA | MCD | CCL | XOM | T | RIVN | TSLA | spec / 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| total_assets | spec | spec | spec | spec | spec | spec | spec | spec | spec | spec | 10 |
| current_assets / current_liabilities | spec | spec | spec | spec | spec | spec | spec | spec | spec | spec | 10 |
| total_liabilities | spec | spec | spec | — | — | — | spec | — | spec | spec | 6 |
| retained_earnings | spec | spec | spec | spec | spec | spec | spec | spec | spec | spec | 10 |
| book_equity (parent) | spec | spec | spec | spec | spec | spec | spec | — | — | spec | 8 |
| equity_incl_nci | — | — | spec | spec | — | — | spec | spec | spec | spec | 6 |
| non_controlling_interest | — | — | spec | spec | — | — | spec | spec | spec | spec | 6 |
| temporary_equity | — | — | — | — | — | — | — | spec | — | spec | 2 |
| cash_and_equivalents | spec | spec | spec | spec | spec | spec | spec | spec | spec | spec | 10 |
| cash_incl_restricted | spec | spec | spec | spec | spec | spec | spec | spec | spec | expl | 9 |
| operating_income | spec | spec | spec | — | spec | spec | — | spec | spec | spec | 8 |
| pretax_income | expl | expl | expl | expl | — | expl | expl | expl | expl | expl | 0 (no §5.5 tag exists) |
| interest_expense | — | spec | expl | spec | spec | spec | spec | spec | spec | spec | 8 |
| revenue | spec | spec | spec | spec | spec | spec | spec | spec | spec | spec | 10 |
| depreciation_amortisation | spec | — | spec | spec | ≠ | spec | spec | spec | spec | — | 8 |
| operating_cash_flow / capex | spec | spec | spec | spec | spec | spec | spec | spec | spec | spec | 10 |

## 2. Findings by verification item

**V-1 (core balance-sheet items).** Total assets, current assets, current liabilities and retained earnings returned a single consolidated value for 10/10. Statement-row values equal the raw facts wherever both exist (`corroborated_by_raw_fact = True`).

**V-2 (total liabilities).** A reported `Liabilities` fact exists for 6/10. HCA, MCD, CCL and T present no total line (discovery scan found only `LiabilitiesCurrent` and `LiabilitiesAndStockholdersEquity`). Where it is reported, the identity in §3 holds exactly.

**V-3 (parent vs total equity).**
- Book equity (`StockholdersEquity`) is present for 8/10. **T**: the concept exists only as dimensional facts (equity-statement components), so no consolidated parent figure was returned. **RIVN**: the concept is absent. Both report `StockholdersEquityIncludingPortionAttributableToNoncontrollingInterest` and `MinorityInterest`.
- Signs are correct for negative equity: HCA −6,027m, MCD −1,791m.
- EdgarTools standard layer (fixture run, 5 filings): `AllEquityBalance` = parent equity, `AllEquityBalanceIncludingMinorityInterest` = total equity, `MinorityInterestBalance` = NCI. The v1 guess that `TotalEquity` could stand for either was wrong.

**V-4 (NCI, temporary equity, absent vs zero).** No explicit zero fact was returned for any field in any company. Absence and zero therefore **cannot be told apart from the tags alone**. §3 provides indirect evidence. TSLA files the same 58m under both `RedeemableNoncontrollingInterestEquityCarryingAmount` (§5.5) and `TemporaryEquityCarryingAmountIncludingPortionAttributableToNoncontrollingInterests` (exploratory), so the two tags overlap and must not be added.

**V-5 (reported operating income).** `OperatingIncomeLoss` exists for 8/10. HCA and XOM have no operating-income subtotal fact (consistent with their income-statement formats; confirm in the filings). RIVN is negative (−3,585m). The standard layer maps `OperatingIncomeLoss` to `OperatingIncomeLoss` only, so it does not invent a subtotal where none is filed (fixture run: XOM FY2022 also had none).

**V-6 (D2 inputs).** Pretax income exists for 9/10, but only under a tag that is **not** in §5.5 (`IncomeLossFromContinuingOperationsBeforeIncomeTaxesExtraordinaryItemsNoncontrollingInterest`). MCD uses `mcd:IncomeLossFromContinuingOperationsBeforeIncomeTaxes` (10,897m = us-gaap Domestic 3,291m + Foreign 7,606m); MCD does not need D2. The two companies that need D2 (HCA, XOM) have both inputs: HCA 9,832m + 2,248m; XOM 41,268m + 603m.

**V-7 (interest expense).** Four concepts are in use: `InterestExpense` (HCA, MCD, XOM), `InterestExpenseNonoperating` (MSFT, CCL, T, RIVN, TSLA), `InterestAndDebtExpense` (BA, not in §5.5). **AAPL reports no interest-expense fact under any concept** in its FY2026 10-K (it did in FY2023: 3,933m). CCL and MCD label the line "net of capitalized interest" (capitalised interest, not interest income). The standard layer maps all four to `InterestExpense`.

**V-8 (revenue).** One non-dimensional revenue value for 10/10. TSLA reports the same value under `Revenues` and `RevenueFromContractWithCustomerExcludingAssessedTax`. BA's contract-revenue facts are all dimensional; `Revenues` is clean. No conflicts between spec tags in this sample.

**V-9 (D&A).**
- **MCD:** `DepreciationDepletionAndAmortization` = 457m (not on the cash-flow statement face) vs `DepreciationAndAmortization` = 2,199m (the cash-flow line). The §5.5 priority order would pick **457m, about 4.8× too low**.
- **MSFT and TSLA:** no us-gaap D&A tag. The cash-flow lines are extensions: `msft:DepreciationAmortizationAndOther` 38,534m and `tsla:DepreciationAmortizationAndImpairment` 6,148m. Both include more than D&A ("other", "impairment").
- **XOM (fixture FY2022):** the D&A line is labelled "includes impairments". Check the FY2025 label.

**V-10 (OCF, capex).** OCF 10/10. Capex: `PaymentsToAcquirePropertyPlantAndEquipment` 9/10; **T** reports only `PaymentsToAcquireProductiveAssets` (20,842m). All capex values are positive magnitudes.

**V-11 (cash).** Unrestricted cash tag present 10/10. Restricted-inclusive cash differs from unrestricted cash for BA, CCL, T and TSLA. **The standard layer is unusable for unrestricted cash:** `CashAndMarketableSecurities` is assigned both to `CashAndCashEquivalentsAtCarryingValue` and to `CashCashEquivalentsAndShortTermInvestments` (fixture run: KO 9,366m vs 12,363m; MSFT 18,315m vs 75,543m).

**V-17 (dimensions, units).** Dimensional facts are identifiable (`dim_*` columns) and were excluded. Units appear as `usd` (8 companies) and `U_USD` (MSFT, HCA); both are USD. No non-USD unit and no scale problem observed. v2 adds `unit_normalised`.

**V-21 (EdgarTools 6.4.0 API).**
- Calls verified by execution: `Company`, `get_filings`, `filing.xbrl()`, `xbrl.statements.balance_sheet() / income_statement() / cash_flow_statement()`, `Statement.to_dataframe(view="standard", presentation=False)`, `xbrl.facts.to_dataframe()`, `filing.obj().financials`.
- Instant facts carry their date in `period_instant`, not `period_end` (the v1 bug).
- The `dimension` column in statement frames is boolean.
- `get_revenue()` and `get_total_assets()` return values but not periods.

## 3. Balance-sheet identity and D1 feasibility (run v1, USD m, spec raw values)

`gap = total assets − total liabilities − equity incl. NCI − temporary equity`. An absent temporary-equity tag is counted as 0 **for this test only**. AAPL, MSFT, MCD and CCL have neither an NCI tag nor an incl-NCI tag, so book equity stands in for equity incl. NCI.

| Ticker | TA | TL (reported) | Book eq. | Eq. incl. NCI | NCI | Temp. eq. | Gap | BE + NCI − EqT | D1 as spec | D1 variant | Parent eq. derived |
|---|---|---|---|---|---|---|---|---|---|---|---|
| AAPL | 404,548 | 292,455 | 112,093 | — | — | — | **0** | | | | |
| MSFT | 758,376 | 315,989 | 442,387 | — | — | — | **0** | | | | |
| BA | 168,235 | 162,778 | 5,454 | 5,457 | 3 | — | **0** | 0 | | | |
| HCA | 60,720 | — | −6,027 | −2,771 | 3,256 | — | | 0 | 63,491 | | |
| MCD | 59,515 | — | −1,791 | — | — | — | | | — | 61,306 | |
| CCL | 51,687 | — | 12,284 | — | — | — | | | — | 39,403 | |
| XOM | 448,980 | 182,354 | 259,386 | 266,626 | 7,240 | — | **0** | 0 | | | |
| T | 420,198 | — | — | 126,491 | 15,958 | 2,001 | | | 291,706 | | 110,533 |
| RIVN | 14,864 | 10,270 | — | 4,594 | 28 | — | **0** | | | | 4,566 |
| TSLA | 137,806 | 54,941 | 82,137 | 82,807 | 670 | 58 | **0** | 0 | | | |

What it shows:
- **The identity closes exactly for all six companies with a reported total liabilities figure.** For the five of them without a temporary-equity tag (AAPL, MSFT, BA, XOM, RIVN), counting the absent tag as 0 is consistent with the filing. This is evidence, not proof.
- **BE + NCI = equity incl. NCI exactly** wherever all three exist (BA, HCA, XOM, TSLA). Permanent NCI and parent equity are not double counted.
- **TSLA:** temporary equity (58m) sits outside both `Liabilities` and equity incl. NCI. D1 must subtract it, as the spec says.
- **D1 as specified works for only 2 of the 4 companies without a total-liabilities line** (HCA, T). MCD and CCL fail only because they have no NCI and therefore no incl-NCI tag.

## 4. Decisions needed (PROPOSED)

| # | Topic (DATA_REQ ref) | Proposal | Evidence | Effect if adopted |
|---|---|---|---|---|
| P-1 | D1 when no NCI exists (U-15) | **D1b:** if no `MinorityInterest` / `Noncontrolling*` concept exists for the FYE and no incl-NCI tag exists, use book equity as equity incl. NCI in D1. Warn `d1_book_equity_no_nci`. | MCD, CCL: no NCI concept in discovery scan; identity closes this way for AAPL and MSFT. | TL available for MCD and CCL (10/10 with D1/D1b). |
| P-2 | Absent temporary equity (U-15, U-17) | Treat an absent temporary-equity tag as 0 in D1 and in the identity, with status `assumed_zero_absent_tag`. Keep the field `None` in the snapshot. | Identity gap 0 in 5/5 testable companies with no temp-equity tag. | HCA leaves `mezzanine_status_unknown`; D1 usable for HCA. |
| P-3 | Temporary-equity tag set (U-17) | `temporary_equity_usd` = `TemporaryEquityCarryingAmountIncludingPortionAttributableToNoncontrollingInterests` if present; else the sum of `TemporaryEquityCarryingAmountAttributableToParent` and `RedeemableNoncontrollingInterestEquityCarryingAmount` that exist. Never add the total to its parts. | TSLA: total and redeemable-NCI tags both 58m. | Removes double counting. Only 2 companies tested: confirm on T. |
| P-4 | Missing parent equity (U-15) | **D6:** `book_equity = equity_incl_nci − NCI` when `StockholdersEquity` has no consolidated fact. Warn `derived_book_equity`. | T, RIVN; the identity BE + NCI = EqT holds exactly in 4/4 companies with all three. | Book equity 10/10. Needs a new §5.6 entry. |
| P-5 | Pretax income tag (U-8, D2) | Add `IncomeLossFromContinuingOperationsBeforeIncomeTaxesExtraordinaryItemsNoncontrollingInterest` (primary) and `...MinorityInterestAndIncomeLossFromEquityMethodInvestments` to §5.5. | 9/10 use the first. Not in §5.5 today, so D2 is formally impossible. | D2 works for HCA, XOM. |
| P-6 | Proxy-EBIT targets (U-9) | Decide whether HCA- and XOM-type companies may be universe members. If not, the universe loses about 2 in 10. | HCA, XOM have no operating-income subtotal. | Universe size planning (≥ 20 members). |
| P-7 | Interest-expense tag set (U-7) | Accept `InterestExpense`, `InterestExpenseNonoperating`, `InterestExpenseDebt`, **`InterestAndDebtExpense`**. If none exists, RAT-2 = `unavailable` with reason `interest_expense_not_reported` (never 0). | BA uses `InterestAndDebtExpense`; AAPL FY2026 reports none. | RAT-2 for BA; AAPL documented. |
| P-8 | D&A selection rule (U-13) | Use the D&A concept that appears **on the cash-flow statement** (statement row, operating section), not the first tag in a priority list. Decide whether a company-extension face line (MSFT, TSLA) is accepted with warning `da_includes_other_items` or makes RAT-1 `unavailable`. | MCD: priority order gives 457m, the face line is 2,199m. | Prevents a 4.8× EBITDA error on MCD. |
| P-9 | Cash (U-14) | Confirm: unrestricted cash from `CashAndCashEquivalentsAtCarryingValue` raw fact only. **Never** use the standard-layer cash row. | `CashAndMarketableSecurities` covers cash + short-term investments in KO and MSFT. | None beyond the confirmation. |
| P-10 | Capex scope (U-18) | Accept `PaymentsToAcquireProductiveAssets` when the PP&E tag is absent, with warning `capex_broader_scope`. | T. | RAT-3 for T. |
| P-11 | Level 1 policy (V-21) | Use raw facts as the source of record. Use the standard layer only as a cross-check and to locate face lines, because its names can merge different items (cash). | V-11, V-9 findings. | Simplifies the extractor; Level 1 becomes "statement face" rather than "standardised values". |
| P-12 | Units (V-17) | Normalise `usd`, `U_USD`, `iso4217:USD` to `USD` before the currency check. | MSFT, HCA. | Avoids false `invalid` on 2/10 companies. |

## 5. Next steps

1. Re-run notebook v2 locally (Sections 1→10) and commit the new CSVs, including `financial_standard_concept_map.csv`, which confirms the standard names for all ten companies.
2. Manual verification (T-D2): fill `manual_verification_priority.csv` against the filed statements. Start with total assets, total liabilities (or the D1 value), book equity and operating income for all ten companies.
3. Team decision on P-1 to P-12. Record the outcomes in `DATA_REQUIREMENTS.md` §5 and the specification (§5.5, §5.6, §18).
4. Stage 2B: debt components (V-12 to V-15). Earlier offline work on older filings already shows `DebtCurrent` can exceed the sum of its components (XOM FY2022: 634m vs 255m) and that XOM and BA file long-term debt only together with finance leases. That experiment should test this on the current filings.
