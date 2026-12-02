# STAGE_2A_FINDINGS.md — Core financial statement extraction

**Project:** RiskLens (FIN42330, Section B) · **Stage:** 2A, verification items V-1 to V-11, V-17, V-21 of `DATA_REQUIREMENTS.md`
**Status (2 Dec 2026)**
- Done: extraction runs, interest scan, reproduction (Task A), conflict handling (B1), manual verification against the SEC filings (Task D: 180 values, 0 extraction errors).
- Open before 2A closes: B2 unit resolution in notebook 01; agree P-14 (§4); copy the decisions in §4 into `DATA_REQUIREMENTS.md` and the specification.

## 0. Evidence used

| Source | What it gives | Commit |
|---|---|---|
| Notebook 01: extraction of the ten companies | §1–§3 values, balance-sheet identity, D1/D1b/D6 | `2917b93` |
| Notebook 02: interest-expense scan of 47 companies | §4.1 | `e3d41a2` |
| Notebook 01, Sections 11–12: reproduction from a clean kernel | D2 table and EdgarTools mapping check reproduced | `f581d3d` |
| Manual verification against the SEC filings (Task D) | Confirms §1–§3 values; evidence for §4 | `fccdbbf` |

All runs use the latest original 10-K filed on or before the reference date 2026-11-25.

Filings analysed (all original 10-Ks; no 10-K/A selected):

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
- **MCD:** `DepreciationDepletionAndAmortization` = 457m (the D&A line on the income statement, Task D; not on the cash-flow statement face) vs `DepreciationAndAmortization` = 2,199m (the cash-flow line). The §5.5 priority order would pick **457m, about 4.8× too low**.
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

## 4. Decisions (2 Dec 2026)

Plain-language version. P-1 to P-13 were agreed by the team on 2 Dec, based on both reviews and the Task D evidence; raise any objection before they are copied into `DATA_REQUIREMENTS.md` and the specification. P-14 is new and still proposed. Tasks C1–C3 of the closure tracker are P-6, P-7 and P-8. The interest evidence is in §4.1, the B3 note in §4.2. "Changed" marks what moved after the reviews and Task D.

| # | What it is about | Decision | Why (evidence) | Changed after review? | Status |
|---|---|---|---|---|---|
| P-1 | Total liabilities when there is no minority-interest line (U-15) | Use normal shareholders' equity in the liabilities formula (D1b), flag `d1_book_equity_no_nci`. Keep the NCI field empty (not 0). | Task D: MCD and CCL show no NCI line and no total-liabilities line; total assets − equity matches the printed liabilities (61,306; 39,403). | Added: NCI stays "missing", not 0. | Agreed |
| P-2 | Temporary equity not reported (U-15, U-17) | Treat it as 0 inside the liabilities formula only, status `assumed_zero_absent_tag`. Keep the field empty. | Task D: none of the eight companies without the tag shows a temporary-equity line on the balance sheet; identity closes for all ten. | Clarified: assumption is used in D1 only and always flagged. | Agreed |
| P-3 | Temporary equity counted twice (U-17) | Use the total if reported, otherwise add the parts. Never add total and parts. | TSLA: 58 under both tags, printed once. Task D on T: one line, 2,001, no double count. | No | Agreed |
| P-4 | Parent equity missing (U-15) | Total equity − NCI (D6), flag `parent_equity_derived`. | Task D: T's equity components sum exactly to 110,533; RIVN 4,594 − 28 = 4,566. | No | Agreed |
| P-5 | Pretax income tag (U-8) | Add the two pretax tags companies actually use to the spec list. Company-extension pretax tags (MCD) are not added. | 9 of 10 use a non-spec tag. MCD does not need D2 (it reports operating income). | No | Agreed |
| P-6 (C1) | Companies with no operating-income line (U-9) | **Keep them out of the v1 reference universe.** Individual analysis is still allowed with EBIT = pretax income + interest (D2), flagged `ebit_proxy_used` and shown as an estimate in the UI and AI text. Revisit after the universe is built, by checking how much the proxy moves percentile ranks. | D2 vs reported EBIT: median gap 8.9%, up to +40%, Z″ moves up to 0.15; a small Z″ change can move a percentile rank a lot. XOM's pretax income also includes 5,064 of equity-affiliate income. Only 2 of 10 affected. | **Yes** (was: keep in universe) | Agreed |
| P-7 (C2) | Interest expense (U-7) | Target: interest expense in profit or loss, after capitalised interest, before interest income. Take the income-statement line; if none, the notes; if only a net figure exists, the coverage ratio is unavailable. If accepted concepts disagree (>1%), the value is **unavailable** (`interest_concepts_conflict`), not the first by priority. A partial face line (WMT) is kept but marked `interest_face_line_partial`. Never 0. Full rule in §4.1. | Scan of 47 companies: rule works for 36 of 43. Task D: MSFT 3,051 (notes), MMM 946 (the notes reconcile to the face line), PEP/TGT net only, COP 855 = incurred − capitalised. | **Yes**: conflicts now return unavailable (was: first by priority). | Agreed |
| P-8 (C3) | Depreciation & amortisation (U-13) | Take D&A from the cash-flow statement. Check the **label for every concept**, us-gaap included. If it includes impairment or other items (MSFT, TSLA, XOM), keep the value, flag `da_includes_other_items`, and mark EBITDA and net debt / EBITDA as approximate (`ebitda_approximate`). | Task D: MCD cash-flow line 2,199 vs 457 on the income statement; XOM's us-gaap D&A line says "includes impairments". | **Yes**: label check on all concepts; EBITDA marked approximate. | Agreed |
| P-9 | Cash (U-14) | Balance-sheet "cash and cash equivalents" from the raw fact only. Never EdgarTools' standard cash row. | Standard row includes short-term investments (KO, MSFT). Task D: cash incl. restricted is higher for BA (+742), TSLA (+1,103), T (+293), CCL (+30). | No | Agreed |
| P-10 | Capex (U-18) | A broader capex tag is accepted as an approximation with provenance, flag `capex_broader_scope`. | T. Task D: TSLA's capex line is "net of sales" (8,527). | Clarified: approximation, not equivalent. | Agreed |
| P-11 | Source of record (V-21) | Raw filed facts are the numbers. The standardised layer is for cross-checks and finding lines only. | Standard names can merge items (P-9). Fixtures: 26 of 26 observed mappings consistent, but consistency is not correctness. | No | Agreed |
| P-12 | Units (V-17) | Decide USD from the **unit definition** (`iso4217:USD` in the filing's unit list), not from the unit's name. USD-per-share and other compound units are rejected. | A name whitelist (`usd`, `U_USD`) would reject DE's valid unit `Unit_Standard_USD_IFEQnBQ-BUCA0LOhAmMIRw`. Implemented in B2. | **Yes** (was: name whitelist) | Agreed |
| P-13 | Companies with their own lending arm | Leave them out of the v1 universe (CAT, DE, F, GM; check IBM). | Interest and debt mix the industrial business with a finance company (e.g. Ford Credit), which would distort Merton and Z″. Same reason spec §10 leaves out banks. | No | Agreed |
| P-14 | **New:** revenue that includes other income | v1: keep the reported `Revenues` value, but flag `revenue_includes_other_income` when the statement shows a separate sales line below a "revenues and other income" total. Revenue-based ratios (EBIT margin) are then shown as approximate. Revisit if more companies show it. | Task D: XOM's `Revenues` is 332,238 = sales 323,905 + equity-affiliate income 5,064 + other income 3,269. The sales line appears to be tagged as `Revenues` with a dimension member, so a simple concept switch would not find it [Medium confidence; needs check]. Z″ does not use revenue. | New | Proposed |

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
- **PEP** "Net interest expense and other" (`InterestExpense`, 1,121) and **TGT** "Net interest expense" (`InterestExpenseNonoperating`, 445). The labels say net and cash interest paid is higher (1,748; 629). Task D: neither filing tags a gross interest-expense figure in its notes, so both stay net only (step 4).
- **WMT.** Face line "Debt", 2,318, is one component. Interest on finance leases and financing obligations adds 481, giving 2,799 gross. This reconciles exactly to net 2,431 + interest income 368. Step 1 takes 2,318, an understatement of about 17%. [High confidence.]
- **UAL.** Two face rows: interest expense 1,373 and capitalised interest 206 (`InterestCostsCapitalizedAdjustment`). Target value 1,167.
- **DIS.** No face line. The `InterestExpense` fact is −1,906 (sign reversed); net interest is −1,157. Use 1,906 with warning.
- **MMM.** No face line. `InterestExpenseNonoperating` 946 and `InterestExpenseDebt` 448 disagree. Task D: 946 is the P&L figure (interest expense 946 − interest income 232 + pension 104 − Solventum 402 = 416, the face line "Other expense (income), net"). The automated rule still returns `unavailable` for this conflict; 946 is recorded as verified evidence.

Reconciliations that support the target definition: FDX 970 − interest income 437 = net 533; PFE 2,671 − 603 = net 2,068 (both exact). LOW's components (1,487 + 20 + 25 − 8 − 121 = 1,403) do not reconcile exactly to its net 1,406, so they are not summed.

² Captive finance. F's face line is "Interest expense on Company debt excluding Ford Credit" (1,254). GM's is "Automotive interest expense" (727) against `gm:InterestExpenseAndFinancingInterestExpense` 7,219. CAT shows "Interest expense of Financial Products" (1,359) plus a second row for the industrial business. DE's 3,170 is consolidated and mostly the finance arm [Medium confidence]. IBM is kept in step 1, but its financing segment's interest sits in cost of financing, so it may follow the same pattern to a smaller degree [Medium confidence]. Check IBM before it enters the universe.

**P-7 rule (technical).** Target: interest expense recognised in profit or loss, after capitalised interest, before interest income. **(1) Face line:** an income-statement row with an accepted concept whose label does not say it is net of interest income (a label with "net" counts as net unless it reads "net of capitalized interest" or "net of portion capitalized"). If a separate capitalised-interest row (`InterestCostsCapitalizedAdjustment`) is on the face, subtract it, warning `capitalised_interest_netted` (UAL). If the label does not contain "interest", keep the value with warning `interest_face_line_partial` (WMT "Debt"). **(2) Notes:** no face line → consolidated fiscal-year fact, priority `InterestExpense` > `InterestExpenseNonoperating` > `InterestAndDebtExpense` > `InterestExpenseDebt`, warning `interest_from_notes`. Negative value → absolute value plus warning `interest_sign_reversed` (DIS). Two accepted concepts more than 1% apart → `unavailable`, reason `interest_concepts_conflict` (MMM; changed after review, was: first by priority). **(3) Extension:** a face line under a company-extension concept whose label says interest → accept with warning `interest_from_extension` (GE). **(4) Net only** (net-labelled face line or only net concepts) → RAT-2 `unavailable`, reason `only_net_interest_reported`. No fallback to note facts, to keep the rule simple (LIN could be recovered by hand). D2 may use the net figure with warning `d2_net_interest`; D2 then also removes interest income, which brings it closer to operating EBIT. **(5) Nothing** → RAT-2 `unavailable`, reason `interest_expense_not_reported`. Never 0.

**Run-01 companies.** Nothing changes for the ten companies in notebook 01: AAPL is step 5, MSFT is step 2, BA and the other seven are step 1.

**Limitation.** The notebook 02 classifier is an observation tool. The production extractor must add the label check (step 1) and the capitalised-interest row handling; the concept name alone misclassified 3 of 32 "spec concept" face lines.

### 4.2 B3: are the D2 interest tags hindsight?

Section 11 of notebook 01 uses a fixed `INTEREST_TAGS` map to reproduce the D2 table. The interest scan shows that the P-7 rule selects exactly the same concept for all nine companies (HCA, MCD, XOM `InterestExpense`; MSFT, CCL, T, RIVN, TSLA `InterestExpenseNonoperating`; BA `InterestAndDebtExpense`) and nothing for AAPL (`interest_scan_summary.csv`). So the D2 numbers do not depend on a hindsight choice. The map stays a reproduction aid; the production extractor uses the P-7 rule. No new experiment is needed.

### 4.3 Carried forward (not decided in 2A)

| Item | Goes to |
|---|---|
| Finance-lease interest: include it in interest expense when debt includes finance leases (TSLA, XOM, BA report them together) | 2B, with the debt definition |
| XOM `DebtCurrent` larger than its components (older filing) | 2B |
| IBM financing segment (possible captive-finance pattern) | Universe build |
| XOM sales line as a dimensional fact (P-14) | 2C (dimensions) |
| LIN gross interest recoverable by hand (575 before capitalisation) | Not planned for v1 |

## 5. Next steps

1. Done: run v1/v2 (30 Nov), interest scan (30 Nov), reproduction Task A (1 Dec), conflict handling B1 (2 Dec), manual verification Task D (2 Dec), revised decisions P-1 to P-14 (2 Dec, this document).
2. Agree P-14 (§4). Any objection to P-1 to P-13 is raised before step 4.
3. Finish B2 in notebook 01 (unit resolution from the unit definition, P-12) and the full notebook run.
4. Record the outcomes in `DATA_REQUIREMENTS.md` §5 (F2) and the specification §5.5, §5.6, §18 (F3), then close 2A (F4).
5. Stage 2B (debt components, V-12 to V-15) can start in a separate notebook (`03_debt_components.ipynb`) without touching notebook 01. Task D already gives the printed debt lines of all ten companies as a reference.
