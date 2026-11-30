# STAGE_2A_FINDINGS.md — Core financial statement extraction

**Project:** RiskLens (FIN42330, Section B) · **Stage:** 2A, verification items V-1 to V-11, V-17, V-21 of `DATA_REQUIREMENTS.md`
**Status:** Findings and *proposed* decisions. Nothing here is a final mapping. Decisions marked **PROPOSED** need team sign-off before Stage 3 (data contracts). §4 lists Ichsan's proposals in plain language; all of them still need Preetham's review.
**Not yet done:** comparison with the filed statements (T-D2). Every value below is what EdgarTools 6.4.0 returned, not a verified filed figure. Use `manual_verification_priority.csv` for that check.

## 0. Evidence used

| Source | What it is |
|---|---|
| Run v1 | `notebooks/01_financial_statement_extraction.ipynb` executed locally on 30 Nov 2026 (commit `91d57e0`), reference date 2026-11-25, 10 companies. CSVs in `notebooks/`. |
| Run v2 logic on v1 data | The v2 summary and identity code applied offline to the v1 `financial_extraction_details.csv` (no new SEC calls). |
| Interest scan | `notebooks/02_interest_expense_scan.ipynb` executed locally on 30 Nov 2026, reference date 2026-11-25, 47 companies, 0 errors. Outputs `interest_scan_summary.csv`, `interest_scan_facts.csv`. Reviewed by hand in §4.1. |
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

**D2 accuracy check (run v1/v2 data).** D2 (pretax income + interest expense) was compared with the reported `OperatingIncomeLoss` for the companies that report both. MCD uses its `mcd:` pretax extension for this check only.

| Ticker | Reported EBIT | D2 | D2 − EBIT | % of EBIT |
|---|---|---|---|---|
| MCD | 12,393 | 12,479 | +86 | +0.7% |
| RIVN | −3,585 | −3,346 | +239 | +6.7% |
| CCL | 4,483 | 4,121 | −362 | −8.1% |
| MSFT | 155,237 | 168,985 | +13,748 | +8.9% |
| BA | 4,281 | 5,406 | +1,125 | +26.3% |
| TSLA | 4,355 | 5,616 | +1,261 | +29.0% |
| T | 24,162 | 33,811 | +9,649 | +39.9% |

USD m. AAPL cannot be tested (no interest-expense fact in FY2026). The gap is mostly non-operating income inside pretax income (interest income, investment gains, pension and equity-method items). The median absolute gap is 8.9%. Effect on Z″ through 6.72 × X3 (X3 = EBIT / total assets): T +0.15, MSFT +0.12, RIVN +0.11, TSLA +0.06, CCL −0.05, BA +0.04, MCD +0.01. D2 is a reasonable proxy, usually slightly above reported EBIT, but it is not reported EBIT.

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

## 4. Proposed decisions (waiting for Preetham's review)

Ichsan's proposals, in plain language. None is final until Preetham has reviewed it. The interest-scan evidence behind P-7 and P-13 is in §4.1.

| # | What it is about | Proposal | Why | Preetham |
|---|---|---|---|---|
| P-1 | Total liabilities for companies with no minority shareholders (U-15) | When a company has no minority-interest line, use normal shareholders' equity in the liabilities formula (D1b), with a warning. | MCD and CCL have no minority-interest line; the balance sheet still adds up this way for AAPL and MSFT. | Pending |
| P-2 | Temporary equity not reported (U-15, U-17) | Treat it as zero in the liabilities formula, but keep the field empty in the data and mark it as assumed. | Balance sheet adds up exactly in 5 of 5 testable companies that report none. | Pending |
| P-3 | Temporary equity counted twice (U-17) | Use the total if the company reports one, otherwise add up the parts. Never add the total and the parts together. | TSLA reports the same 58m under both the total and a part. Only 2 companies tested, so re-check on T. | Pending |
| P-4 | Parent shareholders' equity missing (U-15) | Calculate it as total equity minus minority interest (D6), with a warning. | T and RIVN don't report it; the subtraction matches exactly in 4 of 4 companies that report all three numbers. | Pending |
| P-5 | Pretax income tag (U-8) | Add the two pretax-income tags companies actually use to the spec list. | 9 of 10 use a tag that is not in the spec, so the EBIT backup formula (D2) cannot run without it. | Pending |
| P-6 | Companies with no operating-income line (U-9) | Keep them in the universe. Estimate EBIT as pretax income + interest expense, flag it (`ebit_proxy_used`), and say in the UI and AI text that EBIT is an estimate. | HCA and XOM have no operating-income line. Tested on 7 companies that do: typical gap about 9%, worst +40% (T); Z″ moves by at most 0.15. | Pending |
| P-7 | Interest expense (U-7) | Use the interest-expense line on the income statement. If there is none, take it from the notes. If the company only reports interest net of interest received, mark the interest-coverage ratio as unavailable instead of guessing. Never fill with 0. | Scan of 47 companies (§4.1): works for 36 of 43. Some lines are labelled with a "gross" tag but are really net (LIN), so the rule also checks the label. | Pending |
| P-8 | Depreciation & amortisation (U-13) | Take D&A from the cash-flow statement. If the company's own line also includes other items (MSFT, TSLA), keep the number but show a warning (`da_includes_other_items`). | Picking the first tag in a list gives MCD 457m instead of the 2,199m on its cash-flow statement, a 4.8× EBITDA error. | Pending |
| P-9 | Cash (U-14) | Use only the plain "cash and cash equivalents" figure. Never use EdgarTools' standard cash row. | That row includes short-term investments for KO and MSFT. | Pending |
| P-10 | Capex (U-18) | If a company only reports a broader capex tag, accept it with a warning. | T. | Pending |
| P-11 | Which numbers count as the source (V-21) | Use the raw filed numbers. Use EdgarTools' standardised layer only to cross-check and to find the right lines. | The standardised names can merge different items (cash in P-9). | Pending |
| P-12 | Units (V-17) | Treat `usd`, `U_USD` and `iso4217:USD` as the same unit. | Otherwise MSFT and HCA fail the currency check by mistake. | Pending |
| P-13 | **New:** companies with their own lending arm | Leave them out of the v1 universe (CAT, DE, F, GM; check IBM). | Found by the interest scan (notebook 02), which checked how 47 large US companies report interest expense in their latest 10-K. For these four, interest and debt mix the industrial business with a finance company that lends to customers (e.g. Ford Credit). Their debt looks huge, so Merton and Z″ would read them as close to default when most of that debt funds customer loans. Same reason spec §10 leaves out banks. None of our 10 companies is affected. | Pending |

### 4.1 Interest-expense scan (notebook 02, 30 Nov 2026)

47 companies, latest original 10-K filed on or before 2026-11-25, 0 errors. The scan's `case` column trusts concept names. Reading the face labels and reconciling them against the net-interest facts showed this is not enough, so the table below is a manual review of `interest_scan_summary.csv` and `interest_scan_facts.csv`. Financials, utilities and REITs were not scanned (spec §10).

| Reviewed group | Companies | n | P-7 step |
|---|---|---|---|
| Gross face line, accepted concept | HCA, MCD, CCL, XOM, T, RIVN, TSLA, KO, PG, WMT¹, COST, HD, SBUX, NFLX, CMCSA, VZ, NVDA, ORCL, IBM², CSCO, UPS, FDX, UAL¹, JNJ, CVX, DOW, BA, HON, COP | 29 | 1 |
| No face line, accepted concept in the notes | MSFT, DIS¹, INTC, MMM¹, PFE, MRK | 6 | 2 |
| Face line under a company extension | GE (`ge:InterestAndOtherFinancialCharges`, 843m) | 1 | 3 |
| Net of interest income only | PEP¹, TGT¹, LIN¹ (net face line under a gross concept); LOW, NKE, DAL (net concepts only) | 6 | 4 |
| Nothing reported | AAPL | 1 | 5 |
| Captive finance arm | CAT, DE, F, GM | 4 | P-13 |

Concepts on the 29 gross face lines: `InterestExpenseNonoperating` 16, `InterestExpense` 7, `InterestAndDebtExpense` 3 (BA, HON, COP), `InterestExpenseDebt` 3 (WMT, CVX, DOW).

¹ Cases that change the rule (USD m):

- **LIN.** Face line "Interest expense - net", concept `InterestExpenseNonoperating`, 255. It equals `InterestExpenseDebt` 575 − interest income 209 − capitalised interest 111 exactly, and equals `InterestIncomeExpenseNet` (−255). The concept says gross; the value is net. [High confidence: exact reconciliation.]
- **PEP** "Net interest expense and other" (`InterestExpense`, 1,121) and **TGT** "Net interest expense" (`InterestExpenseNonoperating`, 445). The labels say net and cash interest paid is higher (1,748; 629). Treated as net. [Medium confidence: label and cash-paid evidence only; check against the notes.]
- **WMT.** Face line "Debt", 2,318, is one component. Interest on finance leases and financing obligations adds 481, giving 2,799 gross. This reconciles exactly to net 2,431 + interest income 368. Step 1 takes 2,318, an understatement of about 17%. [High confidence.]
- **UAL.** Two face rows: interest expense 1,373 and capitalised interest 206 (`InterestCostsCapitalizedAdjustment`). Target value 1,167.
- **DIS.** No face line. The `InterestExpense` fact is −1,906 (sign reversed); net interest is −1,157. Use 1,906 with warning.
- **MMM.** No face line. `InterestExpenseNonoperating` 946 and `InterestExpenseDebt` 448 disagree. Priority takes 946. Which one is the P&L figure needs manual verification. [Low confidence.]

Reconciliations that support the target definition: FDX 970 − interest income 437 = net 533; PFE 2,671 − 603 = net 2,068 (both exact). LOW's components (1,487 + 20 + 25 − 8 − 121 = 1,403) do not reconcile exactly to its net 1,406, so they are not summed.

² Captive finance. F's face line is "Interest expense on Company debt excluding Ford Credit" (1,254). GM's is "Automotive interest expense" (727) against `gm:InterestExpenseAndFinancingInterestExpense` 7,219. CAT shows "Interest expense of Financial Products" (1,359) plus a second row for the industrial business. DE's 3,170 is consolidated and mostly the finance arm [Medium confidence]. IBM is kept in step 1, but its financing segment's interest sits in cost of financing, so it may follow the same pattern to a smaller degree [Medium confidence]. Check IBM before it enters the universe.

**Proposed P-7 rule (technical).** Target: interest expense recognised in profit or loss, after capitalised interest, before interest income. **(1) Face line:** an income-statement row with an accepted concept whose label does not say it is net of interest income (a label with "net" counts as net unless it reads "net of capitalized interest" or "net of portion capitalized"). If a separate capitalised-interest row (`InterestCostsCapitalizedAdjustment`) is on the face, subtract it, warning `capitalised_interest_netted` (UAL). If the label does not contain "interest", keep the value with warning `interest_face_line_partial` (WMT "Debt"). **(2) Notes:** no face line → consolidated fiscal-year fact, priority `InterestExpense` > `InterestExpenseNonoperating` > `InterestAndDebtExpense` > `InterestExpenseDebt`, warning `interest_from_notes`. Negative value → absolute value plus warning `interest_sign_reversed` (DIS). Two accepted concepts more than 1% apart → first by priority plus warning `interest_concepts_conflict` (MMM). **(3) Extension:** a face line under a company-extension concept whose label says interest → accept with warning `interest_from_extension` (GE). **(4) Net only** (net-labelled face line or only net concepts) → RAT-2 `unavailable`, reason `only_net_interest_reported`. No fallback to note facts, to keep the rule simple (LIN could be recovered by hand). D2 may use the net figure with warning `d2_net_interest`; D2 then also removes interest income, which brings it closer to operating EBIT. **(5) Nothing** → RAT-2 `unavailable`, reason `interest_expense_not_reported`. Never 0.

**Run-01 companies.** Nothing changes for the ten companies in notebook 01: AAPL is step 5, MSFT is step 2, BA and the other seven are step 1.

**Limitation.** The notebook 02 classifier is an observation tool. The production extractor must add the label check (step 1) and the capitalised-interest row handling; the concept name alone misclassified 3 of 32 "spec concept" face lines.

## 5. Next steps

1. Done 30 Nov: notebook v2 run locally, all ten companies processed, results identical to the tables above (commit `2917b93`).
2. Done 30 Nov: interest scan run (47 companies); P-7 proposal written and P-13 raised (§4.1).
3. Manual verification (T-D2): fill `manual_verification_priority.csv` against the filed statements. Start with total assets, total liabilities (or the D1 value), book equity and operating income for all ten companies. Add the open interest cases from §4.2: MMM (946 vs 448), PEP and TGT (net or gross).
4. Preetham's review of P-1 to P-13 (§4). Record the outcomes in `DATA_REQUIREMENTS.md` §5 and the specification (§5.5, §5.6, §18).
5. Stage 2B: debt components (V-12 to V-15). Earlier offline work on older filings already shows `DebtCurrent` can exceed the sum of its components (XOM FY2022: 634m vs 255m) and that XOM and BA file long-term debt only together with finance leases. That experiment should test this on the current filings.
