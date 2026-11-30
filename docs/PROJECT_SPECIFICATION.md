# AI-Powered Fundamental and Market Risk Divergence Tool — Project Specification

**Course:** FIN42330 Python for Financial Data Science, Section B (AI-powered website)
**Document type:** Single source of truth for implementation (revised specification, supersedes the earlier "Credit Signal Reconciliation Tool" specification)
**Status:** Design baseline. All financial methodologies are carried over unchanged from the previous specification. Positioning, outputs, AI behaviour and a small number of documented corrections have changed (see §19).

---

## 0. How to Use This Document

### 0.1 Requirement keywords

| Keyword | Meaning |
|---|---|
| **MUST** / **MUST NOT** | Mandatory. Deviation breaks integration, financial correctness or the coursework requirements. |
| **SHOULD** | Recommended. Deviation requires a documented reason. |
| **MAY** | Optional enhancement. Never a dependency of a mandatory feature. |

### 0.2 Evidence labels

| Label | Meaning |
|---|---|
| **[VERIFIED]** | Checked against a primary or official source during the research phases (§16). |
| **[ASSUMED]** | Standard practice or prior knowledge that was not verified against a primary source. Implementers MUST check it before final submission. |
| **[DESIGN]** | Project-specific decision. It is not an established financial methodology and the write-up MUST describe it as such. |
| **[UNVERIFIED]** | A factual claim about an external product or source that research did not confirm. It MUST NOT be stated as fact in the application or report. |

### 0.3 Precedence

§8 (Shared Financial Assumptions and Integration Contracts) overrides any other section where wording conflicts. §18 lists decisions that remain open. Until one is resolved, use the stated default.

### 0.4 Canonical synthetic company "XYZ" (used in every worked example)

Every worked example, schema example and test fixture in this document uses this one company. All amounts are actual USD (tables show USD millions only for readability).

| Item | Value | Item | Value |
|---|---|---|---|
| Total assets | 1,000.0 m | Revenue | 800.0 m |
| Current assets | 400.0 m | Reported operating income (EBIT) | 100.0 m |
| Current liabilities | 250.0 m | Interest expense | 12.0 m |
| Total liabilities | 650.0 m | Depreciation and amortisation | 30.0 m |
| Retained earnings | 200.0 m | Operating cash flow | 110.0 m |
| Book equity (parent) | 350.0 m | Capital expenditure | 40.0 m |
| Short-term financial debt | 50.0 m | Cash and cash equivalents | 60.0 m |
| Long-term financial debt | 250.0 m | Non-controlling interest | none |
| Total financial debt | 300.0 m | **Default barrier** $F = 50 + 0.5\times250$ | **175.0 m** |
| Equity market capitalisation $E$ | 500.0 m (20,000,000 shares × USD 25.00) | Equity volatility $\sigma_E$ | 0.35 |
| FRED DGS1 yield $y$ | 4.59% (0.0459) | Risk-free rate used $r=\ln(1+y)$ | 0.044878 |
| Horizon $T$ | 1 year | Balance sheet identity | 650 + 350 = 1,000 ✓ |

Derived values used throughout: EBITDA = 130.0 m; net debt = 240.0 m; free cash flow = 70.0 m.

All numerical outputs in this document were recomputed independently with SciPy during the preparation of this revision.

### 0.5 Revision note

A revision history is in §19. It lists what changed, what did not, and why.

---

## 1. Project Purpose and Positioning

### 1.1 Purpose

The application is an AI-powered **complementary investment due diligence tool**. It helps an investor identify and interpret disagreements between:
- a company's **accounting-based financial health** (Altman Z″ and supporting ratios), and
- its **market-implied financial distress risk** (Merton structural model).

It is a financial risk **screening and research-prioritisation** tool. It is **not** a comprehensive investment assessment, a financial advisory system, a stock screener, a valuation tool or a trading tool.

### 1.2 Central question

> **"Is there a financial risk that my existing investment analysis might be overlooking?"**

The intended journey: an investor discovers or researches a stock on an existing platform, then uses this application as an additional layer of financial risk assessment.

The application MUST help the user determine:
1. Whether the company's reported financial health and market-implied distress risk agree.
2. Whether one assessment indicates relatively greater financial vulnerability than the other.
3. Which observable financial and market indicators warrant further attention.
4. Which financial disclosures and risk factors to investigate before making an investment decision.

### 1.3 Target users

| Tier | User | Use |
|---|---|---|
| Primary | Self-directed retail equity investors evaluating individual US-listed stocks, including those investigating highly leveraged, turnaround or recently declining stocks | Check for a financial risk that other analysis may have overlooked, and learn what to investigate next |
| Secondary | Corporate credit analysts, corporate lenders, equity and financial risk analysts | Transparent comparison of two established distress measures, with access to full calculations and assumptions |

The application MUST make its outputs accessible to users without credit-risk expertise while retaining technical detail for advanced users (§12, section F).

### 1.4 Objectives

1. Implement Altman Z″ and six supporting ratios from SEC annual financial statements.
2. Implement the full single-date Merton model, with the Bharath–Shumway naive approximation as a benchmark and labelled fallback.
3. Compare the two primary signals as relative risk percentiles within a consistent, versioned reference universe, and classify divergence with a configurable threshold.
4. Use an LLM to explain Python-computed results in accessible language and to point to specific due diligence topics.
5. Keep every financial calculation reproducible, auditable and independent of the UI, external APIs and the LLM.

### 1.5 Mandatory functional requirements

| ID | Requirement |
|---|---|
| R1 | Fundamental assessment: Altman Z″ plus the six ratios in §6. |
| R2 | Quantitative assessment: single-date Merton model returning implied asset value, implied asset volatility, risk-neutral distance to default and risk-neutral default probability (§7). |
| R3 | Reconciliation: relative percentile comparison and divergence classification (§9). |
| R4 | AI interpretation of structured Python outputs for a non-specialist audience (§11). |
| R5 | A Streamlit application that runs end-to-end from a supported ticker and presents results in the order in §12. |

### 1.6 Inputs and outputs

- **Input:** one supported US-listed non-financial ticker. Optional: the divergence threshold (default 25 percentile points).
- **Outputs:** a validated financial snapshot; Z″ and ratio results; Merton and Bharath–Shumway results; percentiles, divergence and classification; an LLM interpretation; deterministic due diligence guidance; data-quality warnings; dates and methodology (§12).

### 1.7 Scope and exclusions

**In scope:** US-listed non-financial companies that file annual 10-Ks in USD.

**Out of scope (MUST NOT be implemented as mandatory features):**
- Buy, sell or hold recommendations, price targets, valuation conclusions or return predictions.
- Official or agency-equivalent credit ratings, and calibrated real-world default probabilities.
- Automated lending decisions.
- Additional financial models, valuation methodologies, trading strategies, portfolio optimisation or stress testing.
- Banks, insurers, REITs and regulated utilities in the final reconciliation universe.
- Non-USD reporters and foreign private issuers.
- Reading or summarising news, filings text or corporate events (unless retrieved, §11.7).

---

## 2. Problem Statement and Research Justification

### 2.1 Documented problems (supported by sources in §16)

| # | Finding | Evidence |
|---|---|---|
| D1 | Individual investors frequently fail to use accounting information in trading decisions. In one study they did not incorporate earnings news into trades, and tended to trade on price information instead. | DeHaan et al. working paper [VERIFIED: abstract and summary read] |
| D2 | The same research asks whether this reflects lack of awareness, high acquisition cost or behavioural bias, and concludes that regulation aimed only at making information available is unlikely to be effective on its own. | Columbia Blue Sky Blog summary [VERIFIED: summary read] |
| D3 | Financial literacy among retail investors is weak. The SEC's study found limited understanding of basic concepts. An Irish government review also notes limited financial literacy and a lack of initiatives targeting retail investors. | SEC 2012 study; Irish Department of Finance review [VERIFIED: snippets read; full documents not read] |
| D4 | Equity holders sit behind creditors. Existing shares are often cancelled in Chapter 11. | Investopedia, Fidelity, and a 2026 summary of recent cases [VERIFIED: summaries, low to medium source quality] |
| D5 | Individual investors hold a large share of the stock of firms already in Chapter 11, and average returns on those stocks are poor. | Secondary media report of an academic study [VERIFIED: secondary only; the underlying study was not read] |
| D6 | Since 1981, financially distressed US stocks have delivered anomalously low returns despite higher volatility and market betas. | Campbell, Hilscher & Szilagyi (2008) [VERIFIED: abstract] |

### 2.2 Why the two measures carry different information

- **Accounting-based (Altman Z″):** annual book values, backward-looking, shaped by accounting conventions. It is available only when statements are filed.
- **Market-implied (Merton):** equity price and volatility, forward-looking and fast to update, but sensitive to market sentiment and to the debt proxy.
- Hillegeist et al. (2004) conclude that a Black–Scholes–Merton-based bankruptcy probability contains more information than Altman's Z-Score and Ohlson's O-Score [VERIFIED: abstract]. A hybrid-model study reports that the best weight varies by company characteristics such as size and liquidity [VERIFIED: abstract-level snippet].
- Evidence on whether distress risk is rewarded with higher returns is **mixed**: Vassalou & Xing (2004) and a study using Moody's KMV default probabilities reach different conclusions. The tool therefore MUST NOT imply any return signal (§13).

### 2.3 Inferred, not documented

| # | Inference | Status |
|---|---|---|
| I1 | Retail investors specifically have difficulty interpreting disagreement between an accounting-based and a market-implied distress measure | **No study found.** This is inferred from D1–D3. The application and report MUST NOT claim research has established it. |
| I2 | A divergence between Z″ and distance to default is useful as a prompt for research | Inferred. Professional platforms compare fundamentals-based and market-based credit models (§3), which suggests practitioner interest. Predictive value of **this** divergence metric is not demonstrated. |
| I3 | A free, explainable version of this comparison is not available to retail investors | **Partially verified only** (§3). Several platforms were checked, others were not. |

### 2.4 Problem statement (to be used in the report and UI)

> Many self-directed investors rely mainly on price movements and summary indicators, and research shows that individual investors often under-use accounting information. For shareholders, financial distress matters because equity is the residual claim: in the worst outcomes, existing shares can be cancelled. Accounting-based and market-implied measures capture different information and can disagree. We are not aware of evidence that investors specifically struggle with this disagreement, and we have not verified that no accessible tool exists. This application provides a transparent, explained comparison of the two perspectives as a prompt for further due diligence.

---

## 3. Competitive Positioning and Differentiation

### 3.1 Position

The application does **not** compete with general-purpose screeners, valuation platforms or trading tools. Professional platforms already offer comparable forms of risk analysis. This project's contribution is a **simplified, transparent, explained version** of fundamentals-versus-market distress comparison, built only on free public data, with no institutional subscription. The methodology is established and **not claimed to be academically novel**. The report MUST NOT claim that no competing retail solution exists.

### 3.2 Platform comparison

| Platform | Verified capability | Source | Not verified | Relation to this tool |
|---|---|---|---|---|
| Simply Wall St | A "Financial Health" section examining the balance sheet, liquidity and metrics such as debt-to-equity | [Help article](https://support.simplywall.st/hc/en-us/articles/9812782597135-Understanding-The-Financial-Health-Section) (page dated 2024) | Presence of any market-implied distress measure | Accounting-oriented health checks; no market-implied comparison found |
| GuruFocus | Pages show Altman Z-Score, Piotroski F-Score, financial-strength grade and warning signs | [Piotroski page](https://www.gurufocus.com/term/fscore); stock pages, e.g. [AMZN summary](https://www.gurufocus.com/stock/AMZN/summary?search=amzn&r=e0896795fabb5cc2adaaa9826f61761c) (Nov 2026) | Whether a Merton-type measure appears on subscription-only pages | Accounting-based scores; no market-implied divergence found on public pages |
| Seeking Alpha | Quant ratings built on factor grades; user articles discussing Altman Z | [Quant performance page](https://seekingalpha.com/performance/quant) | Whether any distress-divergence feature exists | Different purpose (ratings and commentary) |
| Yahoo Finance | **[UNVERIFIED]** | – | Everything | MUST NOT claim a gap or a capability |
| TradingView | **[UNVERIFIED]** | – | Everything | MUST NOT claim a gap or a capability |
| Bloomberg | Default risk model (DRSK) and a market-implied PD measure (MIPD). Bloomberg describes comparing the two to indicate over- or under-pricing of credit risk | [Bloomberg article](https://www.bloomberg.com/professional/insights/data/combining-credit-risk-methodologies-for-360-surveillance/); [DRSK overview](https://data.bloomberglp.com/professional/sites/10/2093894.pdf) | Details of proprietary models | Professional equivalent of a fundamentals-versus-market comparison; subscription only |
| S&P Global Credit Analytics | Fundamentals-based and market-signals-based PD models | [Credit Analytics](https://www.spglobal.com/market-intelligence/en/solutions/products/credit-analytics); [PD and scoring models](https://www.spglobal.com/market-intelligence/en/news-insights/research/probability-of-default-and-scoring-models-similarities-and-differences) | How divergence is presented | Professional equivalent; subscription only |

The comparison is based on public pages and snippets. It is **not** an exhaustive audit of any platform. The report MUST state this.

### 3.3 Differentiators

The primary differentiator is **quantifiable and explainable divergence between accounting-based and market-implied financial distress risk**. The four supporting differentiators:

1. **Dual-model assessment:** distress from an accounting-based view and a structural market-implied view.
2. **Quantifiable signal divergence:** magnitude and direction measured against a consistent reference universe.
3. **Explainable financial risk:** model outputs translated into accessible, evidence-grounded explanations.
4. **Actionable due diligence:** specific indicators and disclosures to investigate further.

---

## 4. System Architecture

### 4.1 Principles

- **MUST:** Financial calculations are pure functions of validated inputs. They perform no network calls, file access or UI calls, and they never call the LLM.
- **MUST:** Components exchange only the contracts in §8. No component reads another component's internals.
- **MUST:** Every output carries the snapshot identifier, company identifier and analysis timestamp.
- **MUST:** The due diligence guidance is produced by deterministic Python rules (§12.3), not by the LLM. The LLM explains and prioritises supplied items only.
- **SHOULD:** A failure degrades one component without crashing the application (§15).

### 4.2 Component diagram

```mermaid
flowchart TD
    U[User: ticker] --> APP[Streamlit application]
    APP --> SUP{Supported company?}
    SUP -- no --> MSG[Unsupported-company message with reason]
    SUP -- yes --> FDA[Financial data acquisition<br/>EdgarTools / SEC EDGAR]
    SUP -- yes --> MDA[Market data acquisition<br/>yfinance + FRED DGS1<br/>as of reference valuation date]
    UNI[(Frozen reference universe<br/>versioned snapshot)] -->|reference valuation date| MDA
    FDA --> NV[Data normalisation and validation]
    MDA --> NV
    NV -->|FinancialSnapshot + MarketSnapshot + ModelAssumptions + Provenance| FE[Fundamental engine<br/>Altman Z'' + 6 ratios]
    NV -->|same snapshot| QE[Quantitative engine<br/>Merton primary + Bharath-Shumway benchmark]
    FE -->|FundamentalAssessment| RE[Reconciliation engine]
    QE -->|MertonAssessment| RE
    UNI --> RE
    QE -->|BenchmarkAssessment: display only| APP
    FE --> DD[Due diligence guidance rules<br/>deterministic]
    QE --> DD
    RE --> DD
    NV -->|warnings| DD
    DD -->|InvestigationItems| AI[AI interpretation engine<br/>LLM API]
    FE --> AI
    QE --> AI
    RE --> AI
    NV -->|warnings| AI
    AI -->|InterpretationResult| APP
    FE --> APP
    QE --> APP
    RE --> APP
    DD --> APP
    NV -->|warnings, dates| APP
```

### 4.3 Component responsibilities

| Component | Responsibility | Inputs | Outputs | Dependencies |
|---|---|---|---|---|
| Financial data acquisition | Retrieve annual statements via the three-level approach (§5.3) | Ticker, reference valuation date | Raw facts with provenance | EdgarTools, SEC EDGAR |
| Market data acquisition | Retrieve prices, market cap and the risk-free rate as of the reference valuation date | Ticker, reference valuation date | Raw prices, market cap, DGS1 observation | yfinance, FRED API |
| Normalisation and validation | Convert to the shared schema, validate, flag quality, freeze the snapshot | Raw facts | `FinancialSnapshot`, `MarketSnapshot`, `ModelAssumptions`, `Provenance` | None at run time |
| Fundamental engine | Z″ and six ratios | Snapshot contracts | `FundamentalAssessment` | NumPy, Pandas |
| Quantitative engine | Merton (primary) and Bharath–Shumway (benchmark) | Snapshot contracts | `MertonAssessment`, `BenchmarkAssessment` | NumPy, SciPy |
| Reconciliation engine | Percentiles, divergence, classification | Both primary outputs, reference universe | `ReconciliationResult` | NumPy, SciPy |
| Due diligence guidance | Select investigation items using documented rules | All assessments, warnings | `InvestigationItems` | None (pure Python) |
| AI interpretation engine | Build the prompt from structured results, validate the response | All outputs | `InterpretationResult` | LLM API, python-dotenv |
| Streamlit application | Orchestrate, display in the required order, handle errors | Ticker | Interface | All components |

---

## 5. Financial Data Acquisition and Validation

### 5.1 Approved technology stack

| Purpose | Technology | Notes |
|---|---|---|
| SEC financial data | EdgarTools 6.4.0 | Pin the version. Its API surface was **not verified**; developers MUST confirm the methods they use [ASSUMED]. |
| Equity prices and market cap | yfinance | Unofficial. Terms and stability not verified (§18). |
| Risk-free rate | FRED API, series DGS1 | Free API key, supplied via `.env`. |
| Numerics | NumPy, Pandas, SciPy | |
| Interface | Streamlit | Required by the coursework. |
| Configuration | python-dotenv | Keys in `.env` with empty values in the submission. |
| Testing | pytest | |
| LLM | Provider not yet selected (§18) | At least one LLM API call is required by the coursework; use a cheaper model. |
| Offline validation | Bloomberg Terminal | Not a runtime dependency (§14.6). |

SEC fair access limits requests to 10 per second [VERIFIED: sec.gov "Accessing EDGAR Data"]. SEC asks for an identifying User-Agent [ASSUMED]. The identity string MUST be configurable from the environment.

### 5.2 Conventions for all financial variables

- **Units:** actual USD, never millions or billions. Interest rates, volatility and probabilities are decimals.
- **Currency:** unit of every extracted fact MUST be USD. Facts in another unit MUST be rejected as `invalid`.
- **Consolidation:** consolidated statements only. Facts carrying segment or member dimensions MUST be rejected.
- **Sign:** balance sheet items and `capex_usd` are non-negative magnitudes, except **retained earnings and book equity, which MUST be permitted to be negative** (accumulated deficit; negative stockholders' equity). Negative values in those two fields are valid inputs and MUST NOT be rejected, floored or flagged as errors. They generate informational warnings only (`negative_retained_earnings`, `negative_book_equity`). Operating income and operating cash flow keep their economic sign.
- **Scale check:** a total assets value under USD 1 million for a listed US company MUST be flagged `invalid` with a scale warning.
- **Field status vocabulary:**

| Status | Meaning |
|---|---|
| `available` | Read directly from the source |
| `derived` | Computed from other available fields by a documented derivation (§5.6) |
| `inferred_zero` | A missing **debt component** set to 0.0 on documented evidence (§5.7) |
| `missing` | Not found |
| `invalid` | Found but failed validation |

- **Missing values:** `None` with status `missing`. A missing value MUST NEVER be silently replaced by zero or by a different quantity. The only permitted zero assignments are an explicitly reported zero (`available`) and an evidence-based `inferred_zero` for debt components under §5.7.

### 5.3 Three-level extraction approach

The extractor MUST attempt each variable in this order and record the level used.

| Level | Method | Rules |
|---|---|---|
| 1 | EdgarTools built-in financial statement methods | Preferred. Use the standardised statement values for the filing selected under the period rules |
| 2 | Alternative XBRL fact queries | When Level 1 yields nothing, use the tag priority lists in §5.5 |
| 3 | Financially valid derived calculations | Only the derivations in §5.6. Each carries status `derived` and a warning |

If all three fail, the status is `missing`.

**Period selection rules (all MUST):**
- Use the latest annual filing (10-K or 10-K/A) whose **filing date is on or before the reference valuation date** (§8.2). This prevents look-ahead bias.
- Take instant items at the fiscal year-end date of that filing.
- Take flow items for the 12 months ending on that same date. Accept durations of roughly 350–380 days (52/53-week years).
- When several facts exist for the same item and period, use the one from the latest filing on or before the reference valuation date. Record the accession number.
- All fields in a snapshot MUST share one fiscal year-end. Mixed fiscal years cause the snapshot to be rejected.

### 5.4 Variable specification

| Field | Financial definition | Source | Type | Unit | Period | Validation |
|---|---|---|---|---|---|---|
| `total_assets_usd` | Total assets, consolidated | EDGAR | float | USD | Instant, FYE | MUST be > 0 |
| `current_assets_usd` | Total current assets | EDGAR | float | USD | Instant, FYE | ≥ 0 and ≤ total assets |
| `current_liabilities_usd` | Total current liabilities | EDGAR | float | USD | Instant, FYE | ≥ 0 |
| `total_liabilities_usd` | All liabilities, excluding non-controlling interest and mezzanine (temporary) equity | EDGAR | float | USD | Instant, FYE | ≥ current liabilities; > 0 for X4 |
| `retained_earnings_usd` | Retained earnings or accumulated deficit | EDGAR | float | USD | Instant, FYE | **Any sign** |
| `book_equity_usd` | Stockholders' equity attributable to the parent, excluding NCI | EDGAR | float | USD | Instant, FYE | **Any sign** |
| `non_controlling_interest_usd` | Non-controlling interest in equity | EDGAR | float, nullable | USD | Instant, FYE | Informational |
| `temporary_equity_usd` | Redeemable or mezzanine equity, including redeemable NCI | EDGAR | float, nullable | USD | Instant, FYE | ≥ 0 |
| `operating_income_usd` | **Reported** operating income (loss) from the income statement | EDGAR | float | USD | 12 months | Any sign |
| `ebit_usd` | The EBIT value used by all models. Equals `operating_income_usd` when reported, otherwise an alternative proxy (§6.1) | Derived | float | USD | 12 months | Any sign |
| `ebit_basis` | `reported_operating_income` or `proxy_pretax_income_plus_interest` | Derived | str | – | – | MUST be set whenever `ebit_usd` is |
| `revenue_usd` | Total revenue | EDGAR | float | USD | 12 months | ≥ 0 |
| `short_term_financial_debt_usd` | See §8.1 | EDGAR | float | USD | Instant, FYE | ≥ 0 |
| `long_term_financial_debt_usd` | See §8.1 | EDGAR | float | USD | Instant, FYE | ≥ 0 |
| `interest_expense_usd` | Interest expense on borrowings, positive magnitude | EDGAR | float, nullable | USD | 12 months | ≥ 0. `None` ≠ 0 |
| `cash_and_equivalents_usd` | **Unrestricted** cash and cash equivalents only | EDGAR | float | USD | Instant, FYE | ≥ 0 |
| `cash_incl_restricted_usd` | Cash, equivalents and restricted cash, if reported separately | EDGAR | float, nullable | USD | Instant, FYE | Informational only; MUST NOT feed any model |
| `operating_cash_flow_usd` | Net cash from operating activities | EDGAR | float | USD | 12 months | Any sign |
| `capex_usd` | Payments to acquire property, plant and equipment, as a positive magnitude | EDGAR | float | USD | 12 months | ≥ 0 |
| `depreciation_amortisation_usd` | D&A from the cash flow statement | EDGAR | float, nullable | USD | 12 months | ≥ 0 |
| `market_cap_usd` | Equity market capitalisation at the reference valuation date | yfinance (cross-checked) | float | USD | Instant | MUST be > 0 |
| `adjusted_close_series` | Daily split- and dividend-adjusted closes | yfinance | Series | USD/share | Window ending at the reference valuation date | ≥ 200 returns; no gap over 5 consecutive trading days |
| `equity_volatility` | Annualised standard deviation of daily log returns | Derived | float | decimal | Same window | 0.01 ≤ σ_E ≤ 3.0 |
| `risk_free_rate` | DGS1 latest observation on or before the reference valuation date | FRED | float | decimal | Observation date | −0.01 ≤ r ≤ 0.25 |

### 5.5 Tag priority lists (Level 2)

Tags are standard us-gaap names [ASSUMED]. Developers MUST confirm each against real filings.

| Field | Primary tag | Alternatives, in priority order |
|---|---|---|
| Total assets | Assets | – |
| Current assets / liabilities | AssetsCurrent / LiabilitiesCurrent | – |
| Total liabilities | Liabilities | Derivation D1 |
| Retained earnings | RetainedEarningsAccumulatedDeficit | – |
| Book equity | StockholdersEquity | – |
| Equity including NCI | StockholdersEquityIncludingPortionAttributableToNoncontrollingInterest | – |
| Non-controlling interest | MinorityInterest | – |
| Temporary equity | TemporaryEquityCarryingAmountAttributableToParent | RedeemableNoncontrollingInterestEquityCarryingAmount |
| Operating income | OperatingIncomeLoss | Derivation D2 (proxy) |
| Revenue | Revenues | RevenueFromContractWithCustomerExcludingAssessedTax, SalesRevenueNet |
| Short-term borrowings | ShortTermBorrowings | CommercialPaper, OtherShortTermBorrowings, LineOfCredit |
| Current maturities of long-term debt | LongTermDebtCurrent | DebtCurrent (only if it excludes borrowings already counted) |
| Long-term debt, noncurrent | LongTermDebtNoncurrent | Derivation D3 |
| Interest expense | InterestExpense | InterestExpenseDebt, InterestExpenseNonoperating |
| Unrestricted cash | CashAndCashEquivalentsAtCarryingValue | **None.** See below |
| Cash incl. restricted | CashCashEquivalentsRestrictedCashAndRestrictedCashEquivalents | Stored only in `cash_incl_restricted_usd` |
| Operating cash flow | NetCashProvidedByUsedInOperatingActivities | – |
| Capex | PaymentsToAcquirePropertyPlantAndEquipment | PaymentsToAcquireProductiveAssets |
| D&A | DepreciationDepletionAndAmortization | DepreciationAndAmortization, DepreciationAmortizationAndAccretionNet |

**Restricted cash.** If the unrestricted cash tag is missing, `cash_and_equivalents_usd` MUST be `missing`. The restricted-inclusive total MUST NOT be substituted. Consequently Net debt / EBITDA is `unavailable` for that company, with reason `unrestricted_cash_missing`, and a warning shows whether a restricted-inclusive figure exists for context (§18, item 4).

### 5.6 Permitted derivations (Level 3)

| ID | Derivation | Conditions |
|---|---|---|
| D1 | `total_liabilities_usd = total_assets_usd − equity_incl_nci_usd − temporary_equity_usd` | `Liabilities` missing and total assets and equity including NCI are available. `temporary_equity_usd` is subtracted when reported. If the temporary-equity status is `missing`, the derivation MAY proceed with warning `mezzanine_status_unknown`, and the result is **not eligible** as a reference-universe member (§10). |
| D2 | `ebit_usd = pretax_income + interest_expense`, with `ebit_basis = proxy_pretax_income_plus_interest` | Reported operating income missing and both inputs available. Warning `ebit_proxy_used` (the proxy includes non-operating items). |
| D3 | `long_term_financial_debt_usd = LongTermDebt − LongTermDebtCurrent` | Noncurrent tag missing but both inputs available. |
| D4 | `ebitda_usd = ebit_usd + depreciation_amortisation_usd` | Both available. |
| D5 | `free_cash_flow_usd = operating_cash_flow_usd − capex_usd` | Both available. |

No other derivation is permitted without an entry here.

### 5.7 Zero assignment for missing debt components

A missing debt component MUST NOT be treated as zero by default. It becomes `inferred_zero` only if **at least one** of the following evidence conditions holds. The condition MUST be recorded in provenance.

| Code | Evidence |
|---|---|
| `explicit_zero_reported` | The tag is reported with value 0 (status `available`, not `inferred_zero`) |
| `aggregate_reconciles` | A total long-term-debt aggregate (`LongTermDebt`) is reported, and it equals the sum of the other reported components within 0.5%, so the missing component is consistent with zero |
| `no_borrowings_disclosure` | No debt-related tag is found **and** interest expense is reported as zero **and** the balance sheet shows no borrowings line. Allowed only for a manual-review case; the app MUST show warning `debt_assumed_zero_review` |

If no condition holds, the component is `missing`, and every output that depends on total financial debt or the default barrier is `unavailable`.

### 5.8 Specific handling rules

| Issue | Requirement |
|---|---|
| Alternative tags | Follow the priority lists and record the tag used. |
| Non-controlling interest | `book_equity_usd` and `total_liabilities_usd` exclude NCI. Record NCI and temporary equity separately. Total assets can exceed liabilities plus book equity by NCI and mezzanine amounts. |
| Debt double-counting | Apply §8.1 exactly. |
| Currency | Non-USD facts rejected. |
| Reporting dates | All fields share one fiscal year-end. |
| Stale data | §8.2. |
| Captive finance subsidiaries or unusual debt structures | Flag and display a warning. |
| Reported operating income versus proxy | `ebit_basis` MUST be displayed wherever EBIT-based results are shown. |

---

## 6. Fundamental Credit Risk Engine

### 6.1 Definitions used by this engine (MUST match §8.1)

| Term | Definition |
|---|---|
| EBIT | `ebit_usd`. Equals **reported** `operating_income_usd` (`ebit_basis = reported_operating_income`). If operating income is not reported, the proxy pretax income + interest expense MAY be used (`ebit_basis = proxy_pretax_income_plus_interest`, warning `ebit_proxy_used`). The basis MUST be shown wherever EBIT-based results appear. |
| EBITDA | EBIT + `depreciation_amortisation_usd` (derivation D4) |
| Free cash flow | `operating_cash_flow_usd` − `capex_usd` (D5) |
| Total financial debt | `short_term_financial_debt_usd` + `long_term_financial_debt_usd` |
| Net debt | Total financial debt − `cash_and_equivalents_usd` (unrestricted cash and equivalents only; short-term investments excluded) |

### 6.2 Altman Z″-Score (non-manufacturer, no emerging-market constant)

This is **not** the original Z-Score, the Z′-Score for private firms, or the emerging-market Z″ variant. A Z″ with an additive constant of 3.25 MUST NOT be used.

$$Z'' = 6.56\,X_1 + 3.26\,X_2 + 6.72\,X_3 + 1.05\,X_4$$

| Term | Definition | Inputs |
|---|---|---|
| $X_1$ | (Current assets − current liabilities) / total assets | `current_assets_usd`, `current_liabilities_usd`, `total_assets_usd` |
| $X_2$ | Retained earnings / total assets | `retained_earnings_usd`, `total_assets_usd` |
| $X_3$ | EBIT / total assets | `ebit_usd`, `total_assets_usd` |
| $X_4$ | Book equity / total liabilities | `book_equity_usd`, `total_liabilities_usd` |

Coefficients and the absence of a constant are **[ASSUMED]**: they match research notes and secondary sources, but Altman's primary papers were not opened. A secondary source mixed the constant with the no-constant cutoffs. Developers MUST verify against the primary source before final submission.

**Calculation:** all four ratios use the same snapshot. Total assets and total liabilities are period-end values.

**Classification (display only; not used in reconciliation)**

| Zone | Z″ range | Label |
|---|---|---|
| Safe | Z″ > 2.60 | `safe` |
| Grey | 1.10 ≤ Z″ ≤ 2.60 | `grey` |
| Distress | Z″ < 1.10 | `distress` |

The cutoffs are [ASSUMED] for the no-constant version. They are historical conventions, not probabilities of default, and the UI MUST say so. The application MUST NOT use the zone to say a company "will" or "is likely to" go bankrupt.

**Edge cases**

| Condition | Treatment |
|---|---|
| Negative EBIT | Valid. $X_3 < 0$. Warning `negative_ebit`. |
| Negative book equity | **Explicitly permitted.** $X_4 < 0$. Warning `negative_book_equity`. |
| Negative retained earnings | **Explicitly permitted.** $X_2 < 0$. Informational flag `negative_retained_earnings`. |
| Total assets ≤ 0 or missing | $X_1, X_2, X_3$ undefined. Z″ `unavailable`; status `invalid`. |
| Total liabilities ≤ 0 or missing | $X_4$ undefined. Z″ `unavailable`. MUST NOT cap or substitute. |
| Any input `missing` or `invalid` | Z″ `unavailable` with the list of missing inputs. A partial Z″ MUST NOT be computed. |
| EBIT from proxy | Z″ is computed, flagged `ebit_proxy_used`, and the company is **not eligible** as a reference-universe member (§10). |
| Outliers | No winsorisation of the raw score. Percentile ranking is robust to outliers. |

**Outputs:** $X_1$–$X_4$, weighted contributions, Z″, zone label, status, warnings, `ebit_basis`.

**Worked example (XYZ, §0.4)**

| Term | Calculation | Value | Contribution |
|---|---|---|---|
| $X_1$ | (400 − 250) / 1,000 | 0.150000 | 0.984000 |
| $X_2$ | 200 / 1,000 | 0.200000 | 0.652000 |
| $X_3$ | 100 / 1,000 | 0.100000 | 0.672000 |
| $X_4$ | 350 / 650 | 0.538462 | 0.565385 |
| **Z″** | | **2.873385** | zone `safe` |

### 6.3 Supplementary financial ratios

These are **explanatory only**. The primary reconciliation signal is Z″, not a composite of the ratios.

| Ratio | Formula | Interpretation | `valid` | `undefined` | `not_meaningful` |
|---|---|---|---|---|---|
| Net debt / EBITDA | Net debt ÷ EBITDA | Years of EBITDA to repay net debt. Higher = more leveraged | EBITDA > 0. A negative result means net cash (flag `net_cash`) | EBITDA = 0 | EBITDA < 0: value `None`, flag `negative_ebitda` |
| Interest coverage | EBIT ÷ interest expense | Times operating profit covers interest. Lower = weaker | Interest expense > 0. Negative EBIT gives a valid negative value (flag `negative_ebit`) | Interest expense reported as 0 (flag `no_interest_expense`) | – |
| FCF / total financial debt | FCF ÷ total financial debt | Share of debt covered by one year of free cash flow | Debt > 0. Negative FCF gives a valid negative value | Debt = 0 | – |
| Current ratio | Current assets ÷ current liabilities | Short-term liquidity | Current liabilities > 0 | Current liabilities = 0 | – |
| Total financial debt / total assets | Total financial debt ÷ total assets | Book leverage | Total assets > 0 | – | – |
| EBIT margin | EBIT ÷ revenue | Operating profitability | Revenue > 0. Negative value is valid | Revenue = 0 | – |

**Status vocabulary (MUST be distinguished):**
- `valid`: computed and meaningful.
- `undefined`: a zero denominator or structural condition makes the ratio mathematically undefined.
- `not_meaningful`: computable, but economically misleading, so no value is shown.
- `unavailable`: an input is missing or invalid.

A ratio whose status is not `valid` MUST have `value = None`. The exception is `net_cash` for Net debt / EBITDA, which carries a valid negative value.

**Limitation:** net debt subtracts unrestricted cash and equivalents only. Companies holding large marketable securities will look more leveraged than they are. A display-only `cash_and_short_term_investments_usd` MAY be shown for context.

**Worked example (XYZ)**

| Ratio | Calculation | Value |
|---|---|---|
| Net debt / EBITDA | (300 − 60) / (100 + 30) = 240 / 130 | 1.846154 |
| Interest coverage | 100 / 12 | 8.333333 |
| FCF / total financial debt | (110 − 40) / 300 | 0.233333 |
| Current ratio | 400 / 250 | 1.600000 |
| Total financial debt / total assets | 300 / 1,000 | 0.300000 |
| EBIT margin | 100 / 800 | 0.125000 |

---

## 7. Quantitative Credit Risk Engine

### 7.1 Primary model: single-date Merton

**Framework.** Firm asset value follows geometric Brownian motion with volatility $\sigma_V$. Debt is a single zero-coupon obligation with face value $F$ due at $T$. Equity is a European call on the assets with strike $F$.

$$E = V\,N(d_1) - F e^{-rT} N(d_2) \tag{1}$$

$$\sigma_E E = N(d_1)\,\sigma_V V \tag{2}$$

$$d_1 = \frac{\ln(V/F) + (r + \tfrac12\sigma_V^2)T}{\sigma_V\sqrt{T}},\qquad d_2 = d_1 - \sigma_V\sqrt{T}$$

| Symbol | Meaning | Unit |
|---|---|---|
| $E$ | Equity market value (`market_cap_usd`) | USD |
| $\sigma_E$ | Annualised equity volatility | decimal |
| $F$ | Default barrier (§7.2) | USD |
| $r$ | Risk-free rate, continuously compounded | decimal |
| $T$ | Horizon | years (1.0) |
| $V$ | Implied asset value (unknown) | USD |
| $\sigma_V$ | Implied asset volatility (unknown) | decimal |

**Risk-neutral outputs**

$$DD_{RN} = d_2 = \frac{\ln(V/F) + (r - \tfrac12\sigma_V^2)T}{\sigma_V\sqrt{T}},\qquad PD_{RN} = N(-DD_{RN})$$

**Computational specification**

| Step | Requirement |
|---|---|
| Unknowns | Solve $(V,\sigma_V)$ from (1) and (2) simultaneously with SciPy. |
| Parameterisation | MUST solve in log space: $x = (\ln V, \ln\sigma_V)$. |
| Scaling | MUST use relative residuals: $f_1 = (E_{model}-E)/E$ and $f_2 = (N(d_1)\sigma_V V/E - \sigma_E)/\sigma_E$. |
| Initial guess | $V_0 = E + F$, $\sigma_{V,0} = \sigma_E\,E/(E+F)$ [ASSUMED, naive Bharath–Shumway-style starting values]. |
| Solver | Primary: a SciPy root-finder for nonlinear systems. Secondary: a bounded least-squares solver with multiple starting points. |
| Constraints (post-check) | $V > E$; $0 < \sigma_V \le \sigma_E$ (the equity elasticity $N(d_1)V/E \ge 1$ for a call); $\sigma_V \in [0.001, 5.0]$. |
| Convergence | Solver success AND $\max|f_i| \le 10^{-8}$ AND the constraints above. |
| Independent check | SHOULD verify with a one-dimensional reduction: for a trial $\sigma_V$ solve (1) for $V$ with a bracketing root-finder, then solve (2) for $\sigma_V$. The methods MUST agree to $10^{-6}$ relative on $V$, $\sigma_V$ and DD. |
| Failure | If the solver or checks fail: `status = "failed"`, a machine-readable `failure_reason`, and `None` for DD and PD. MUST NOT return approximate values labelled as the primary model. |
| Input guards | $E>0$, $F>0$, $\sigma_E>0$, $T>0$. If $F \le 0$ (no financial debt): `status = "not_applicable"`, reason `zero_default_barrier`, and the company is ineligible for reconciliation. |
| High leverage | A very low DD at high $F/E$ is a valid result. Record $F/E$. |

**Worked example (XYZ: $E = 500$ m, $F = 175$ m, $\sigma_E = 0.35$, $r = 0.044878$, $T = 1$)**

| Quantity | Value |
|---|---|
| Starting point | $V_0 = 675.0$ m; $\sigma_{V,0} = 0.25926$ |
| Solution $V$ | 667.32 m |
| Solution $\sigma_V$ | 0.26224 |
| $d_1$ | 5.40623 |
| $d_2 = DD_{RN}$ | 5.14399 |
| $PD_{RN}$ | 1.345 × 10⁻⁷ |
| $N(d_1)$ | 0.99999997 |
| Max relative residual | below $10^{-12}$ |
| One-dimensional cross-check | $V$ = 667.32 m, $\sigma_V$ = 0.26224 (agreement to $10^{-10}$ relative or better) |
| Barrier-to-equity $F/E$ | 0.35 |

Check of (2): $0.99999997 \times 0.26224 \times 667.32 / 500 = 0.350$ ✓.

**Rate-convention sensitivity.** Using $r = 2\ln(1+y/2) = 0.045381$ instead gives $DD_{RN} = 5.1447$, a difference of 0.0007. The rate convention is an open decision (§18, item 2), and its effect on DD is small.

Developers MUST reproduce this table to the stated precision as a unit test.

### 7.2 Approved model assumptions

| Assumption | Value | Status |
|---|---|---|
| Horizon | $T = 1$ year | [ASSUMED] literature convention |
| Equity volatility | Sample standard deviation (ddof = 1) of daily log returns of adjusted closes, × √252 | [DESIGN] |
| Volatility window | The most recent 252 trading-day returns ending at the reference valuation date (253 prices). Minimum 200 returns, with a warning below 252 | [DESIGN] |
| Equity value | `market_cap_usd` at the reference valuation date | [DESIGN] |
| Risk-free rate | Latest DGS1 observation on or before the reference valuation date, as a decimal | [DESIGN] |
| Rate compounding | Default $r = \ln(1+y)$. Alternative $r = 2\ln(1+y/2)$ if DGS1 is a bond-equivalent yield. Convention not verified (§18, item 2) | [ASSUMED] |
| Default barrier | $F = \text{short-term financial debt} + 0.5 \times \text{long-term financial debt}$ | [DESIGN], KMV-style |
| Operating leases | Excluded from financial debt | [DESIGN] |
| Headline drift | Asset drift = $r$ (risk-neutral) | [DESIGN] |

**Original Merton versus the adopted barrier.** In Merton (1974), $F$ is the face value of a single zero-coupon debt issue maturing at $T$. Real firms have many maturities. KMV-style practice uses a "default point" of short-term debt plus a fraction of long-term debt. The Bharath–Shumway SAS code uses current debt plus half of long-term debt [VERIFIED: code read]. This barrier is a heuristic, not part of the original model. The UI MUST show its components. The barrier $F$ is also the strike in (1) and (2); no separate debt value is used.

**Interpretation.** $PD_{RN}$ is a risk-neutral, model-implied probability under a stylised model. It is **not** a calibrated real-world probability of default and MUST be labelled `model_implied_risk_neutral` everywhere, including the AI prompt and UI.

**No absolute risk classes for Merton.** The application MUST NOT define "safe", "moderate" or "high-risk" bands for DD or PD. No methodological justification for such cutoffs exists in this project. DD and PD are shown as numbers with a plain-language explanation, and risk is characterised only through relative percentiles (§9).

### 7.3 Bharath–Shumway naive benchmark

**Published method [VERIFIED: code and abstract]**

$$\sigma_D = 0.05 + 0.25\,\sigma_E$$

$$\sigma_V = \frac{E}{E+F}\sigma_E + \frac{F}{E+F}\sigma_D,\qquad V \approx E + F$$

$$DD_{naive} = \frac{\ln\!\big((E+F)/F\big) + (\mu - \tfrac12\sigma_V^2)T}{\sigma_V\sqrt{T}},\qquad PD_{naive} = N(-DD_{naive})$$

In the published method $\mu$ is the stock's trailing one-year return.

**Project's risk-neutral adaptation [DESIGN]:** set $\mu = r$. This is the benchmark's headline version and is directly comparable with the primary model, which also uses drift $r$. It uses the same $E$, $\sigma_E$, $F$, $r$, $T$. **Optional [MAY]:** display the published form with $\mu$ = trailing 12-month stock return, labelled `published_form`.

**Worked example (XYZ)**

| Quantity | Value |
|---|---|
| $\sigma_D$ | 0.1375 |
| $\sigma_V$ | 0.29491 |
| $V \approx E + F$ | 675.0 m |
| $DD_{naive}$ | 4.58218 |
| $PD_{naive}$ | 2.301 × 10⁻⁶ |
| Primary Merton DD for comparison | 5.14399 |

The paper concludes that Merton DD is not a sufficient statistic for default probability but that its functional form is useful, and that the naive version performs comparably [VERIFIED: abstract]. The naive version ignores option convexity and approximates V, so it differs from the primary model, most for highly levered firms.

**Usage rules (MUST)**
- The benchmark is displayed beside the primary model with its own labels.
- If the primary solver fails, the benchmark MAY be shown as a labelled fallback (`fallback_for_failed_primary`).
- Benchmark outputs MUST NOT enter the percentile ranking or the divergence metric. A company whose primary Merton failed is ineligible for reconciliation.
- Iterative KMV-style estimation is optional [MAY], never a dependency of a mandatory feature.

---

## 8. Shared Financial Assumptions and Integration Contracts

This section governs all independent development. Both engines MUST read their inputs only from these contracts. No simplification is permitted on the grounds of the changed audience.

### 8.1 Financial definitions

| Term | Definition | Computation |
|---|---|---|
| `short_term_financial_debt_usd` | Interest-bearing borrowings due within 12 months | See below |
| `long_term_financial_debt_usd` | Interest-bearing borrowings due after 12 months | See below |
| `total_financial_debt_usd` | Sum of the two | Short-term + long-term |
| `default_barrier_usd` | Merton default barrier $F$ | Short-term + 0.5 × long-term |
| `total_liabilities_usd` | All balance sheet liabilities excluding NCI and mezzanine equity | As reported, or D1 |
| `book_equity_usd` | Parent stockholders' equity excluding NCI. **May be negative** | As reported |
| `cash_and_equivalents_usd` | Unrestricted cash and cash equivalents only | As reported; never substituted (§5.5) |
| `ebit_usd` | Reported operating income, or the labelled proxy | §6.1 |
| Fiscal period | 12 months ending at `fiscal_year_end` from one 10-K | |
| Currency, units | USD, actual dollars | |

**Short-term financial debt** = short-term borrowings (including commercial paper and other short-term borrowings) + current maturities of long-term debt.
- If a total short-term borrowings tag already includes commercial paper, commercial paper MUST NOT be added again. Add `CommercialPaper` or `OtherShortTermBorrowings` only when `ShortTermBorrowings` is absent or documented as excluding them.
- Current maturities of long-term debt are counted once, as short-term, and MUST NOT also appear in long-term debt.

**Long-term financial debt** = long-term debt excluding the current portion.

**Excluded from both:** operating lease liabilities, accounts payable, accrued liabilities, pension obligations, deferred taxes.

**Finance (capital) lease liabilities:** open decision (§18, item 5). Default: excluded, with warning `finance_lease_not_included` when material finance lease tags exist.

**Missing components:** a missing component is `missing` unless the evidence rules in §5.7 apply.

**Three different quantities.** Total liabilities, total financial debt and the Merton default barrier are different and MUST NOT be used interchangeably. Z″ uses total liabilities. Ratios use total financial debt. Merton uses the default barrier.

### 8.2 Reporting and valuation dates

Both engines MUST use the same validated annual snapshot.

| Date field | Definition | Rule |
|---|---|---|
| `fiscal_year_end` | Balance sheet date of the 10-K used | Shared by all statement fields |
| `filing_date` | Date the 10-K was filed | MUST be ≤ `valuation_date` (no look-ahead) |
| `reference_valuation_date` | The valuation date of the frozen reference universe snapshot (a trading day) | The single market date for all reconciliation |
| `valuation_date` | The market valuation date of this analysis | **MUST equal `reference_valuation_date`** whenever reconciliation is computed |
| `volatility_window_start`, `volatility_window_end` | First and last return dates | End = `valuation_date` |
| `risk_free_observation_date` | Date of the DGS1 observation | ≤ `valuation_date`; within 5 calendar days, otherwise warning `stale_risk_free_rate`; beyond 10 days the model is `unavailable` |
| `analysis_timestamp` | UTC time of the run | ISO 8601 |

**Same market date for target and universe (MUST).** The target company's price, market capitalisation, volatility window and risk-free rate MUST be computed as of `reference_valuation_date`, the same date used for every reference company. This replaces the earlier tolerance of up to 30 days. If the target has no closing price on that date (for example a later listing), reconciliation is withheld.

**As-of statements (MUST).** For the target and for every reference company, the statements used are the latest 10-K filed on or before `reference_valuation_date`.

**Consequence for freshness.** Results are "as of" the reference date. When the analysis timestamp is more than 10 trading days after `reference_valuation_date` (configurable), the app MUST show warning `reference_universe_aged`. Refreshing means rebuilding the universe under a new version (§10). The app MUST NOT silently mix a newer market date with an older universe. A display-only live view of absolute Z″ and DD at the latest date, with no reconciliation, is a MAY (§18, item 9).

**Newer filings.** A filing made after `reference_valuation_date` is not used. The app MAY say a newer filing might exist only if the application actually checked for it.

**Look-ahead prevention:** no data dated after `reference_valuation_date` may be used.

**Stale data thresholds [DESIGN, configurable]**

| Condition | Action |
|---|---|
| `valuation_date − fiscal_year_end` > 15 months | Warning `stale_financials` |
| > 18 months | Excluded from reconciliation. Individual results may still be displayed with an exclusion notice |
| No closing price within 5 trading days before the valuation date | Warning `stale_prices` and model `unavailable` |
| `filing_date` earlier than `fiscal_year_end` | Snapshot rejected as inconsistent |

The UI MUST show statement dates and the market valuation date separately.

### 8.3 Shared input data contract

All values are Python-native. `None` indicates a missing value. Every financial field has a companion status in `field_status`.

**Company metadata**

| Field | Meaning | Type | Unit | Mandatory |
|---|---|---|---|---|
| `ticker` | Upper-case listing ticker | str | – | Yes |
| `cik` | 10-digit zero-padded SEC CIK | str | – | Yes |
| `company_name` | Registrant name | str | – | Yes |
| `sic_code` | SEC SIC code | str, nullable | – | No |
| `sector_label` | Sector grouping for display | str, nullable | – | No |
| `exchange` | Primary listing exchange | str, nullable | – | No |
| `currency` | Reporting currency | str | ISO 4217 | Yes (MUST equal "USD") |
| `supported` | Passes the supported-company rules (§10.1) | bool | – | Yes |
| `unsupported_reason` | Code when not supported | str, nullable | – | No |

```python
company_metadata = {
    "ticker": "XYZ", "cik": "0000000000", "company_name": "Example Corp",
    "sic_code": "3571", "sector_label": "Technology Hardware", "exchange": "NASDAQ",
    "currency": "USD", "supported": True, "unsupported_reason": None,
}
```

**Financial statement data (`FinancialSnapshot`)**

Amounts are float USD or `None`. Additional identifiers:

| Field | Type | Meaning |
|---|---|---|
| `snapshot_id` | str | `{cik}_{fiscal_year_end}_{accession}` |
| `fiscal_year_end` | str (ISO date) | Balance sheet date |
| `fiscal_year` | int | Fiscal year label |
| `filing_date` | str (ISO date) | 10-K filing date |
| `accession_number` | str | SEC accession number |
| `form_type` | str | "10-K" or "10-K/A" |
| `field_status` | dict[str, str] | Per-field status: available, derived, inferred_zero, missing, invalid |

```python
financial_snapshot = {   # company XYZ (§0.4)
    "snapshot_id": "0000000000_2025-12-31_0000000000-26-000001",
    "fiscal_year_end": "2025-12-31", "fiscal_year": 2025,
    "filing_date": "2026-02-10", "accession_number": "0000000000-26-000001", "form_type": "10-K",
    "total_assets_usd": 1.0e9, "current_assets_usd": 4.0e8, "current_liabilities_usd": 2.5e8,
    "total_liabilities_usd": 6.5e8, "retained_earnings_usd": 2.0e8, "book_equity_usd": 3.5e8,
    "non_controlling_interest_usd": None, "temporary_equity_usd": 0.0,
    "operating_income_usd": 1.0e8, "ebit_usd": 1.0e8, "ebit_basis": "reported_operating_income",
    "revenue_usd": 8.0e8,
    "short_term_financial_debt_usd": 5.0e7, "long_term_financial_debt_usd": 2.5e8,
    "total_financial_debt_usd": 3.0e8, "default_barrier_usd": 1.75e8,
    "interest_expense_usd": 1.2e7, "cash_and_equivalents_usd": 6.0e7, "cash_incl_restricted_usd": None,
    "operating_cash_flow_usd": 1.1e8, "capex_usd": 4.0e7, "depreciation_amortisation_usd": 3.0e7,
    "field_status": {"total_assets_usd": "available", "total_liabilities_usd": "available",
                     "ebit_usd": "available", "interest_expense_usd": "available"},
}
```

**Validation rules (MUST):**
- `total_financial_debt_usd = short_term + long_term` (floating tolerance); `default_barrier_usd = short_term + 0.5 × long_term`.
- `total_assets_usd > 0`; `current_assets_usd ≤ total_assets_usd`; `current_liabilities_usd ≤ total_liabilities_usd`.
- `total_financial_debt_usd ≤ total_liabilities_usd`, otherwise warning `debt_exceeds_liabilities` (possible double counting).
- Balance sheet identity: `total_assets − total_liabilities − book_equity − NCI − temporary_equity` MUST be within 0.5% of total assets, otherwise warning `balance_sheet_identity_gap`. (Negative `book_equity_usd` and `retained_earnings_usd` are valid and do not trigger an error.)
- `fiscal_year_end ≤ filing_date`; every statement field belongs to the same `fiscal_year_end`.
- `ebit_basis` is present whenever `ebit_usd` is present.

**Market data (`MarketSnapshot`)**

| Field | Meaning | Type | Unit | Mandatory |
|---|---|---|---|---|
| `valuation_date` | Equals `reference_valuation_date` (§8.2) | str (ISO) | – | Yes |
| `last_close_usd` | Unadjusted close on the valuation date | float | USD/share | Yes |
| `shares_outstanding` | Shares used for market cap | float | shares | Yes |
| `market_cap_usd` | Equity market value | float | USD | Yes |
| `market_cap_source` | `provider_market_cap` or `price_times_shares` | str | – | Yes |
| `equity_volatility` | Annualised, decimal | float | decimal | Yes |
| `return_observations` | Number of log returns used | int | count | Yes |
| `volatility_window_start`, `volatility_window_end` | Window dates | str (ISO) | – | Yes |
| `risk_free_rate_decimal` | DGS1 yield as a decimal | float | decimal | Yes |
| `risk_free_rate_cc` | Continuously compounded rate used in the models | float | decimal | Yes |
| `risk_free_observation_date` | DGS1 observation date | str (ISO) | – | Yes |
| `supplementary_indicators` | Descriptive indicators for the user; **not model inputs** | dict | – | No (nullable) |

`supplementary_indicators` is an addition made for this revision (justified in §19): the due diligence guidance needs recent market movement. It contains `price_return_over_window` (adjusted close at window end ÷ at window start − 1) and `max_drawdown_over_window` (minimum over the window of price ÷ running maximum price − 1). They MUST NOT enter any model or percentile. When market capitalisation moves with price, `price_return_over_window` describes the change; share count changes are not tracked.

```python
market_snapshot = {   # company XYZ (§0.4); the supplementary values are illustrative inputs
    "valuation_date": "2026-11-25", "last_close_usd": 25.0, "shares_outstanding": 2.0e7,
    "market_cap_usd": 5.0e8, "market_cap_source": "price_times_shares",
    "equity_volatility": 0.35, "return_observations": 252,
    "volatility_window_start": "2025-11-25", "volatility_window_end": "2026-11-25",
    "risk_free_rate_decimal": 0.0459, "risk_free_rate_cc": 0.044878,
    "risk_free_observation_date": "2026-11-24",
    "supplementary_indicators": {"price_return_over_window": 0.12, "max_drawdown_over_window": -0.28},
}
```

**Market validation (MUST):** `market_cap_usd > 0`; `0.01 ≤ equity_volatility ≤ 3.0`; `return_observations ≥ 200`; `risk_free_observation_date ≤ valuation_date`; `valuation_date == reference_valuation_date`. A provider market cap MUST be compared with `last_close_usd × shares_outstanding`; a difference over 5% raises `market_cap_mismatch`. Multi-class share structures can cause legitimate differences and MUST be flagged. The market-cap source for the headline model is an open decision (§18, item 3); provider market cap often reflects the provider's current date, which may differ from the reference date.

**Model assumptions (`ModelAssumptions`)**

| Field | Value | Type |
|---|---|---|
| `schema_version` | "2.0" | str |
| `horizon_years` | 1.0 | float |
| `trading_days_per_year` | 252 | int |
| `default_barrier_rule` | "ST_debt + 0.5 * LT_debt" | str |
| `barrier_long_term_weight` | 0.5 | float |
| `drift_assumption` | "risk_free" | str |
| `lease_treatment` | "operating_leases_excluded" | str |
| `risk_free_conversion` | "ln(1+y)" | str |
| `divergence_threshold` | 25.0 | float (percentile points) |
| `min_reference_universe_size` | 20 | int |
| `target_reference_universe_size` | 30 | int |
| `reference_universe_aged_trading_days` | 10 | int |
| `stale_financials_warning_months` | 15 | int |
| `stale_financials_exclusion_months` | 18 | int |
| `z_double_prime_variant` | "non_manufacturer_no_constant" | str |

**Provenance and quality (`Provenance`)**

| Field | Type | Meaning |
|---|---|---|
| `extraction_level` | dict[str, int] | Level (1, 2 or 3) per field |
| `xbrl_tag_used` | dict[str, str or None] | Tag per field |
| `derived_fields` | list[str] | Fields with status `derived` |
| `inferred_zero_evidence` | dict[str, str] | Evidence code (§5.7) per `inferred_zero` field |
| `warnings` | list[dict] | `code`, `severity` ("info", "warning", "error"), `message`, `field` (nullable) |
| `data_sources` | dict[str, str] | Provider and library version per source |
| `retrieved_at_utc` | str (ISO 8601) | Retrieval time |
| `cache_used` | bool | Whether cached data were used |

```python
provenance = {
    "extraction_level": {"total_assets_usd": 1, "short_term_financial_debt_usd": 2},
    "xbrl_tag_used": {"total_assets_usd": "Assets",
                      "short_term_financial_debt_usd": "CommercialPaper+LongTermDebtCurrent"},
    "derived_fields": [], "inferred_zero_evidence": {},
    "warnings": [],
    "data_sources": {"sec": "EdgarTools 6.4.0", "prices": "yfinance", "rates": "FRED DGS1"},
    "retrieved_at_utc": "2026-11-26T17:00:00Z", "cache_used": False,
}
```

**Representation of missing, invalid and unavailable values**

| Situation | Representation |
|---|---|
| Missing input | Value `None`, status `missing` |
| Invalid input | Value `None`, status `invalid`, warning severity "error" |
| Calculation not possible | Output value `None`; `status` in {`unavailable`, `undefined`, `not_meaningful`, `failed`, `not_applicable`}; `reasons` list |
| Never | `NaN`, `inf` or `0` as a substitute for unknown |

### 8.4 Standardised model output contracts

**Common header (MUST appear in every output)**

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | str | "2.0" |
| `ticker`, `cik` | str | Company identifiers |
| `snapshot_id` | str | Same as the input snapshot |
| `fiscal_year_end` | str (ISO) | From the snapshot |
| `valuation_date` | str (ISO) | From the market snapshot |
| `analysis_timestamp` | str (ISO 8601) | Run time |
| `model_name` | str | e.g. "altman_z_double_prime" |
| `status` | str | "ok", "partial", "failed", "unavailable", "not_applicable" |
| `valid_for_reconciliation` | bool | True only when the primary signal is valid and passes staleness and eligibility rules |
| `warnings` | list[dict] | Same warning structure as provenance |

**Fundamental assessment** (company XYZ; the only change to this contract in this revision is the added `ebit_basis` field)

```python
fundamental_assessment = {
    "schema_version": "2.0", "ticker": "XYZ", "cik": "0000000000",
    "snapshot_id": "0000000000_2025-12-31_0000000000-26-000001",
    "fiscal_year_end": "2025-12-31", "valuation_date": "2026-11-25",
    "analysis_timestamp": "2026-11-26T17:00:00Z",
    "model_name": "altman_z_double_prime", "status": "ok",
    "valid_for_reconciliation": True, "warnings": [],
    "primary_signal": {"name": "altman_z_double_prime", "value": 2.873385,
                       "risk_direction": "lower_is_higher_risk"},
    "altman": {
        "variant": "non_manufacturer_no_constant", "ebit_basis": "reported_operating_income",
        "x1": 0.150000, "x2": 0.200000, "x3": 0.100000, "x4": 0.538462,
        "contributions": {"x1": 0.984000, "x2": 0.652000, "x3": 0.672000, "x4": 0.565385},
        "zone": "safe", "zone_cutoffs": {"distress_below": 1.10, "safe_above": 2.60},
        "zone_cutoffs_verified": False, "flags": [],
    },
    "ratios": {
        "net_debt_to_ebitda": {"value": 1.846154, "status": "valid", "flags": []},
        "interest_coverage":  {"value": 8.333333, "status": "valid", "flags": []},
        "fcf_to_total_debt":  {"value": 0.233333, "status": "valid", "flags": []},
        "current_ratio":      {"value": 1.600000, "status": "valid", "flags": []},
        "debt_to_assets":     {"value": 0.300000, "status": "valid", "flags": []},
        "ebit_margin":        {"value": 0.125000, "status": "valid", "flags": []},
    },
}
```

**Primary Merton assessment** (XYZ; header fields omitted for brevity but MUST be present)

```python
merton_assessment = {
    "model_name": "merton_single_date", "status": "ok", "valid_for_reconciliation": True,
    "primary_signal": {"name": "distance_to_default_risk_neutral", "value": 5.14399,
                       "risk_direction": "lower_is_higher_risk"},
    "inputs_used": {"equity_value_usd": 5.0e8, "equity_volatility": 0.35,
                    "default_barrier_usd": 1.75e8, "risk_free_rate_cc": 0.044878, "horizon_years": 1.0},
    "solution": {"asset_value_usd": 6.6732e8, "asset_volatility": 0.26224,
                 "d1": 5.40623, "d2": 5.14399,
                 "risk_neutral_default_probability": 1.345e-07,
                 "probability_label": "model_implied_risk_neutral",
                 "barrier_to_equity": 0.35},
    "numerics": {"converged": True, "solver": "root_hybr",
                 "initial_guess": {"asset_value_usd": 6.75e8, "asset_volatility": 0.25926},
                 "max_relative_residual": 1e-12,
                 "constraint_checks": {"V_gt_E": True, "sigmaV_le_sigmaE": True, "sigmaV_in_bounds": True},
                 "cross_check_agreement": True, "failure_reason": None},
}
```

If failed: `status = "failed"`, `primary_signal.value = None`, `solution` values `None`, `numerics.failure_reason` non-empty.

**Bharath–Shumway benchmark assessment** (XYZ)

```python
benchmark_assessment = {
    "model_name": "bharath_shumway_naive_risk_neutral", "status": "ok",
    "valid_for_reconciliation": False,       # MUST always be False
    "role": "benchmark",                     # or "fallback_for_failed_primary"
    "signal": {"name": "distance_to_default_naive_risk_neutral", "value": 4.58218,
               "risk_direction": "lower_is_higher_risk"},
    "solution": {"debt_volatility": 0.1375, "asset_volatility": 0.29491,
                 "asset_value_approx_usd": 6.75e8, "naive_default_probability": 2.301e-06,
                 "probability_label": "model_implied_risk_neutral"},
    "drift_used": "risk_free", "published_form": None,
}
```

**Credit signal reconciliation** (XYZ analysed against the 10-firm illustrative universe of §9.7, hence development mode)

```python
reconciliation_result = {
    "model_name": "relative_percentile_reconciliation",
    "status": "ok",                  # "ok" or "withheld"
    "withheld_reasons": [],
    "universe": {"universe_id": "illustrative_v0", "universe_version": "sha256:EXAMPLE",
                 "reference_valuation_date": "2026-11-25", "target_valuation_date": "2026-11-25",
                 "valuation_dates_match": True, "n_eligible": 10, "company_in_universe": False,
                 "development_mode": True},
    "signals": {"fundamental_z_double_prime": 2.873385, "market_dd_risk_neutral": 5.14399},
    "risk_percentiles": {"fundamental": 40.0, "market": 0.0},
    "percentile_method": "mean_rank_of_risk_score",
    "divergence": {"value": -40.0, "threshold": 25.0,
                   "class": "fundamental_risk_relatively_higher",
                   "label": "Fundamental risk relatively higher"},
    "supporting_indicators": {"equity_volatility": 0.35, "barrier_to_equity": 0.35,
                              "net_debt_to_ebitda": 1.846154, "interest_coverage": 8.333333},
    "limitations": ["relative_ranking_only", "project_specific_threshold",
                    "cross_industry_comparison", "small_reference_universe"],
}
```

The 0.0 market percentile arises because XYZ's DD (5.14) is higher than every firm in the illustrative universe (maximum 4.00), so XYZ ranks below all of them in market risk. The result is mechanically correct but shows why small universes give extreme percentiles. A relative position at 0 or 100 MUST NOT be described as "no risk" or "maximum risk".

Divergence `class` values: `market_risk_relatively_higher`, `broad_agreement`, `fundamental_risk_relatively_higher`, `withheld`.

**Investigation items (`InvestigationItems`; new, produced by deterministic rules, §12.3)**

```python
investigation_items = [
    {"id": "INV_LIQUIDITY", "topic": "Liquidity and capital resources", "priority": "normal",
     "trigger_codes": ["always"],
     "observed_facts": [{"label": "current_ratio", "value": 1.6}, {"label": "free_cash_flow_usd", "value": 7.0e7}],
     "where_to_look": [{"document": "Form 10-K", "section": "Item 7, Liquidity and Capital Resources"}],
     "examined_by_application": False},
]
```

**AI interpretation input and output contracts** are defined in §11.

### 8.5 Integration consistency matrix

| Shared item | Fundamental engine use | Quantitative engine use | Why it matters | Validation rule | Consequence of inconsistency |
|---|---|---|---|---|---|
| Debt definitions | Total financial debt in ratios | Default barrier $F$ | The same debt must give the same leverage story | Both read the two debt fields from the snapshot. Barrier check in §8.3 | Ratios and DD disagree for definitional reasons, so reconciliation attributes a data error to economics |
| Total liabilities vs financial debt vs barrier | Total liabilities in X4 | Barrier only | Different quantities | `debt ≤ liabilities` check | Overstated debt or liabilities break X4 or F |
| Book equity (may be negative) | X4 numerator | Not used (market equity) | Keeps the signals independent | Negative values accepted, flagged | Rejecting negative equity would silently drop distressed firms |
| EBIT basis | X3 and ratios | Not used | Reported versus proxy EBIT alters Z″ | `ebit_basis` in snapshot and output; proxy firms ineligible as universe members | Z″ percentiles built on mixed definitions |
| Cash definition | Net debt | Not used | Restricted cash would understate net debt | Unrestricted cash only | Misstated leverage |
| Zero-valued debt components | Ratios | Barrier | A false zero understates debt | Evidence codes (§5.7) | Falsely strong DD and ratios |
| Reporting dates | Statement date | Same statement date for $F$ | Same balance sheet | Identical `snapshot_id` and `fiscal_year_end` in both outputs | Signals from different years |
| Reference valuation date | Statements chosen as of this date | Price, volatility, rate as of this date | Target and universe must share one market date | `valuation_dates_match` check | Percentiles compare different market regimes |
| Currency and units | Unit-free ratios depend on consistent units | USD amounts feed logs | Mixed currency or scale breaks results | USD only; scale check | Wrong DD by orders of magnitude |
| Financial data snapshot | One frozen object | Same object | Re-fetching may return different values | Engines MUST NOT fetch data | Divergent inputs |
| Missing values | Z″ `unavailable` if any input missing | Merton `unavailable` if $E$, $\sigma_E$, $F$ or $r$ missing | Partial or imputed values hide errors | Never replace with zero | Hidden zero debt gives a falsely strong DD |
| Company identifiers | `ticker`, `cik`, `snapshot_id` | Same | Correct joins | Header equality before reconciliation | Mismatched companies compared |
| Model validity | `valid_for_reconciliation` | `valid_for_reconciliation` | Only valid pairs ranked | Both True, else withhold | Rankings include failures |
| Risk direction | Lower Z″ = higher risk | Lower DD = higher risk | The transform assumes the same direction | `risk_direction` equal in both | A flipped sign inverts divergence |
| Reference universe membership | Z″ for each member | DD for each member | Percentiles need the same companies in both rankings | Identical member list | Different denominators |
| Universe eligibility rules | Proxy EBIT, derived liabilities with unknown mezzanine status excluded | Zero barrier excluded | Members must use comparable definitions | §10.2 | Inconsistent reference distribution |
| Drift assumption | None | Risk-neutral drift in Merton and benchmark | Comparability | Equal `drift_assumption` | Spurious differences |
| Staleness rules | Applied via snapshot | Applied via snapshot | Same inclusion decision | One evaluation sets both flags | One signal in, the other out |

---

## 9. Credit Signal Reconciliation Engine

### 9.1 Method [DESIGN, with professional-practice context]

Relative risk percentile comparison. Altman Z″ and risk-neutral DD are **not equivalent quantities**: one is a weighted book-ratio score, the other a standardised distance in a stylised option model. They are compared only through their **relative position within a common reference universe**. The method is not claimed to be novel, calibrated or predictive.

### 9.2 Risk-direction transformation

Both raw signals have lower values = higher risk. Define risk scores

$$s^{F}_i = -Z''_i,\qquad s^{M}_i = -DD_i$$

so higher $s$ means higher risk. Percentiles are computed on $s$; a higher percentile means higher relative risk.

### 9.3 Percentile formula

For a reference universe $\mathcal{U}$ of size $N$ and a company with risk score $s$:

$$P(s) = 100 \times \frac{\#\{j\in\mathcal{U}: s_j < s\} + 0.5\,\#\{j\in\mathcal{U}: s_j = s\}}{N}$$

This is the mean-rank percentile, equal to `scipy.stats.percentileofscore(..., kind="mean")`.

- **Ties:** two values are equal if they differ by at most $10^{-9}$. Tied companies receive the same percentile through the 0.5 weighting.
- **Members** of $\mathcal{U}$ count 0.5 of themselves among equal scores. Their range is $[50/N,\ 100-50/N]$.
- **Non-members** are positioned within the reference distribution without being added to it. Their range is $[0, 100]$. A value of 0 or 100 means only that the company lies beyond every reference company on that signal.
- Both percentiles MUST be computed against the **same member list**: companies with valid primary outputs from both models.

### 9.4 Eligibility, missing and failed values

| Case | Treatment |
|---|---|
| Z″ valid, DD valid, snapshot not excluded as stale, eligibility rules met (§10.2) | Eligible |
| Z″ unavailable, or DD failed or unavailable | Excluded from both rankings |
| Benchmark-only result (primary failed) | Excluded; MUST NOT be substituted |
| Beyond the staleness exclusion threshold | Excluded |
| Different `snapshot_id` between the two outputs | Rejected |

### 9.5 Withholding

Reconciliation MUST be withheld (`status = "withheld"`) when any of these holds:
- Eligible reference universe size $N$ < `min_reference_universe_size` (default 20).
- The target's Z″ or DD is invalid, or its snapshot is excluded.
- The universe version is missing, or the universe is not frozen.
- The target's `valuation_date` is not equal to `reference_valuation_date` (§8.2), or the target has no closing price on that date.
- Output headers do not match (§8.5).

A development mode MAY allow $N \ge 10$ with the banner `development_universe_not_for_interpretation` (§18, item 9).

### 9.6 Divergence metric and screening classes

$$D = P^{M} - P^{F}$$

| Condition | Class |
|---|---|
| $D \ge 25$ | `market_risk_relatively_higher` |
| $-25 < D < 25$ | `broad_agreement` |
| $D \le -25$ | `fundamental_risk_relatively_higher` |

The threshold of 25 percentile points is **configurable** and is a **project-specific screening convention**, not an empirically established credit risk threshold. The UI MUST say so.

**Interpretation rules (MUST be reflected in UI and AI text)**
- $D$ compares **relative** positions. It does not say that either model indicates absolute distress.
- `broad_agreement` includes the case where **both** percentiles are high and the case where **both** are low. Agreement MUST NOT be described as evidence that a company is safe, and agreement at high percentiles MUST NOT be hidden.
- A large $|D|$ means the two perspectives rank this company differently within the reference set. It MUST NOT be described as evidence of mispricing, undervaluation or overvaluation.

### 9.7 Worked examples (illustrative reference universe of 10 firms)

The values are synthetic. The universe is below the production minimum of 20 and serves only to show the arithmetic. Firm K has no valid DD and is excluded from both rankings, so $N = 10$. XYZ is the canonical company (§0.4), a non-member.

| Firm | Z″ | DD | Fundamental risk percentile | Market risk percentile | D | Class |
|---|---|---|---|---|---|---|
| A | 1.20 | 1.10 | 85.0 | 75.0 | −10.0 | broad_agreement (both high) |
| B | 3.50 | 0.80 | 15.0 | 85.0 | **+70.0** | market_risk_relatively_higher |
| C | 2.10 | 2.40 | 50.0 | 45.0 | −5.0 | broad_agreement (tied Z″) |
| D | 2.10 | 1.90 | 50.0 | 55.0 | +5.0 | broad_agreement (tied Z″) |
| E | 0.60 | 3.10 | 95.0 | 25.0 | **−70.0** | fundamental_risk_relatively_higher |
| F | 4.20 | 4.00 | 5.0 | 5.0 | 0.0 | broad_agreement (both low) |
| G | 1.80 | 0.60 | 65.0 | 95.0 | **+30.0** | market_risk_relatively_higher |
| H | 2.90 | 2.80 | 35.0 | 35.0 | 0.0 | broad_agreement |
| I | 3.20 | 3.30 | 25.0 | 15.0 | −10.0 | broad_agreement |
| J | 1.50 | 1.70 | 75.0 | 65.0 | −10.0 | broad_agreement |
| K | 2.50 | missing | withheld | withheld | – | excluded: missing model output |
| XYZ (non-member) | 2.873385 | 5.14399 | 40.0 | 0.0 | **−40.0** | fundamental_risk_relatively_higher |

- **Positive divergence (B):** a high Z″ but a low DD, so the market-implied view ranks the company as relatively riskier.
- **Negative divergence (E):** a low Z″ but a high DD, so the accounting view ranks the company as relatively riskier.
- **Both high / both low (A, F):** agreement at the extremes. A is high on both. F is low on both. Neither is described as "safe" or "distressed" in absolute terms.
- **Tied scores (C, D):** both have Z″ = 2.10, so both receive fundamental percentile 50.0 (two firms with equal scores each count 0.5 of the other).
- **Boundary (G):** D = +30 exceeds 25.
- **Missing output (K):** removed from both rankings and does not change $N$.
- **Non-member (XYZ):** four firms (B, F, H, I) have a higher Z″ than 2.873385, so the fundamental percentile is 4/10 = 40.0. No firm has a DD above 5.14399, so the market percentile is 0.0. The result is mechanically correct but illustrates how a small universe yields extreme percentiles.

Developers MUST reproduce this table as a unit test.

### 9.8 Supporting interpretation (observed indicators, not causal attribution)

The following MAY accompany a divergence flag as **observed context only**:
- Equity volatility $\sigma_E$ and implied asset volatility $\sigma_V$.
- Barrier-to-equity ($F/E$) versus book debt-to-assets.
- Net debt / EBITDA, interest coverage, FCF / debt, current ratio, EBIT margin.
- The contributions of $X_1$–$X_4$ to Z″.
- Negative-equity, negative-EBIT and proxy flags.
- The supplementary market indicators (§8.3).

The application MUST describe these as co-occurring indicators and MUST NOT claim that any of them caused a divergence.

### 9.9 Limitations (MUST be displayed)

- Percentiles are relative to the reference universe and give no absolute risk level.
- A small universe makes percentiles coarse and unstable; one company can shift many ranks. With about 30 companies, a single difference can change a rank by 3–4 percentile points.
- Cross-industry comparison is distorted by structurally different leverage and asset intensity.
- The frozen universe is dated; results are as of its reference date.
- Z″ and DD describe different quantities. Agreement or disagreement does not show which is correct. Without default data, accuracy cannot be assessed.
- The divergence metric has no demonstrated predictive value.

---

## 10. Supported Companies and Reference Universe

### 10.1 Supported companies

The application analyses a ticker only when it passes these rules (retained from the previous specification):

| Rule | Requirement |
|---|---|
| Listing | US-listed common equity resolvable to a CIK |
| Filer type | Files 10-Ks, reports in USD |
| Industry | Non-financial. Exclude banks, insurers, REITs and regulated utilities (SIC screen plus manual review) |
| Market data | At least 252 trading days of price history ending on the reference valuation date |
| Data completeness | Primary Z″ and Merton inputs available or validly derived |

For an unsupported ticker the application MUST show a specific, plain-language message with the reason code and MUST NOT crash or return partial financial results. Reason codes: `not_found`, `financial_sector`, `reit`, `regulated_utility`, `non_usd_or_foreign_filer`, `insufficient_price_history`, `insufficient_financial_data`, `no_closing_price_on_reference_date`, `data_source_unavailable`.

### 10.2 Reference universe eligibility

**Development universe:** AAPL, MSFT, KO, XOM, DUK, T, BA, HCA, CCL, INTC. These are data-extraction and development cases, not necessarily final members. Their listing status and filings MUST be confirmed. DUK is a regulated utility and MUST NOT be in the final universe.

**Final target:** about 30 validated US-listed non-financial companies.

| Criterion | Rule |
|---|---|
| Supported | Passes §10.1 |
| Financial completeness | Every mandatory snapshot field `available`, or validly `derived` as permitted below |
| EBIT | `ebit_basis = reported_operating_income`. Proxy-based EBIT excluded |
| Liabilities | Reported `Liabilities`, or derived (D1) with the temporary-equity status known. D1 results with unknown mezzanine status excluded |
| Debt components | No debt component set by evidence code `no_borrowings_disclosure` |
| Valid outputs | Z″ valid and DD valid on the reference valuation date |
| Staleness | Within the exclusion threshold |
| Debt | Default barrier > 0 |
| Consistency | Passes every validation rule in §8.3 |

**Exclusion procedure (MUST):** each excluded company is recorded with a reason code and date. Exclusions are never silent.

### 10.3 Versioning (MUST)

- The reference universe is a frozen, versioned dataset: member list, each member's `snapshot_id`, Z″ and DD, the `reference_valuation_date` and the schema version.
- `universe_version` is a deterministic identifier (for example a hash of the contents).
- Any change to membership or data creates a new `universe_version`.
- Every reconciliation output carries `universe_id`, `universe_version`, `reference_valuation_date` and $N$.
- Percentiles from different versions MUST NOT be compared or displayed together.
- Cached results MUST record the universe version they used.
- A change of the reference universe MUST NOT silently alter the interpretation of previously calculated percentiles; earlier results keep their original version label.

**Sector composition:** sector labels are displayed. A sector-relative percentile MAY be shown only when the sector has at least 10 eligible members (§18, item 10).

---

## 11. AI Interpretation Requirements

### 11.1 Role

The LLM interprets structured Python results and **adds interpretive value**: it explains what the measures represent, how the two assessments relate, which observed indicators accompany the result, and why the supplied investigation items matter. It MUST NOT merely restate numbers.

### 11.2 Audience and language

- Write for a self-directed retail investor with no credit-modelling background.
- Explain technical terms (for example Altman Z″, distance to default, default barrier, risk-neutral, percentile) in plain language when first used.
- Keep a neutral, factual tone. Give concise paragraphs and avoid jargon.
- Secondary professional users receive the same text and MAY open the technical detail section (§12, F).

### 11.3 Prohibitions (MUST)

The LLM MUST NOT:
- Calculate or recompute any financial metric, or round values differently from the supplied ones.
- Invent or estimate values, or use outside knowledge about the company.
- Give buy, sell or hold recommendations, price targets, valuation conclusions or return predictions.
- Treat divergence as evidence of stock mispricing, undervaluation or overvaluation.
- Make unsupported causal claims. It MUST use wording such as "is accompanied by" or "may be consistent with", and keep observed indicators separate from possible explanations.
- Present risk-neutral default probabilities as calibrated real-world default probabilities.
- Issue or imply an official credit rating.
- Say or imply that agreement between the models means the investment is safe.
- Say or imply that the application examined filings, news or events unless that information was actually retrieved (§11.7).

### 11.4 Input contract (`AIInterpretationInput`, extended in this revision)

```python
ai_interpretation_input = {
    "schema_version": "2.0",
    "audience": "retail_investor",
    "company": {"ticker": "XYZ", "company_name": "Example Corp", "sector_label": "Technology Hardware"},
    "dates": {"fiscal_year_end": "2025-12-31", "filing_date": "2026-02-10",
              "valuation_date": "2026-11-25", "risk_free_observation_date": "2026-11-24"},
    "fundamental": {},        # values, statuses, flags from fundamental_assessment
    "merton": {},             # values, statuses, flags from merton_assessment
    "benchmark": {},          # values and role from benchmark_assessment
    "reconciliation": {},     # reconciliation_result, or status "withheld" with reasons
    "investigation_items": [],# InvestigationItems from deterministic rules (§12.3)
    "data_quality_warnings": [],
    "model_assumptions": {"horizon_years": 1.0, "default_barrier_rule": "ST_debt + 0.5 * LT_debt",
                          "drift_assumption": "risk_free", "divergence_threshold": 25.0},
    "unavailable_items": [],  # names whose status is not "valid"
    "retrieved_disclosures": [],   # MUST be empty unless text was actually retrieved
    "allowed_numbers": [],    # flat list of every numeric value the LLM may cite
}
```

The prompt MUST also carry the prohibitions in §11.3 as a system message, the required response structure, and the plain-language instruction.

### 11.5 Response structure (`InterpretationResult`, extended in this revision)

```python
interpretation_result = {
    "schema_version": "2.0",
    "risk_overview": "str",                 # concise overview: what the two assessments say together
    "reported_health_explanation": "str",   # accounting-based assessment in plain language
    "market_implied_explanation": "str",    # market-implied assessment; what DD and PD represent
    "divergence_interpretation": "str",     # agreement or disagreement, direction, relative vs absolute
    "observed_indicators": [                # facts taken from the input only
        {"indicator": "str", "observation": "str", "value": 0.0}
    ],
    "possible_explanations": [              # clearly framed as possibilities, never as findings
        {"explanation": "str", "linked_indicators": ["str"], "caution": "str"}
    ],
    "areas_for_further_investigation": [    # restates and prioritises supplied investigation_items only
        {"item_id": "str", "why_it_matters": "str"}
    ],
    "data_quality_notes": ["str"],
    "assumptions_and_limitations": ["str"],
    "glossary": [{"term": "str", "plain_language": "str"}],
    "numbers_cited": [{"label": "str", "value": 0.0}],
    "disclaimer": "str",
}
```

### 11.6 Divergence explanation requirements

| Situation | Required content |
|---|---|
| `market_risk_relatively_higher` | State that the market-implied measure ranks the company as relatively riskier than the accounting measure does, within the reference universe. Note the possibility that market volatility or recent price movement is involved, as one possibility only. State this is not evidence of mispricing |
| `fundamental_risk_relatively_higher` | State that the accounting measure ranks the company as relatively riskier than the market-implied measure does. Note that annual statements may lag the market, as one possibility only |
| `broad_agreement`, both percentiles high | State that both assessments rank the company as relatively high in risk. Do not call this "agreement that it is fine" |
| `broad_agreement`, both percentiles low | State that both rank it relatively low in risk, and that this does not establish safety |
| `withheld` | Describe the individual assessments, state the withholding reason and do not infer a divergence |

Every divergence explanation MUST state that percentiles are relative to a limited reference universe (with its size and date) and are not absolute risk levels.

### 11.7 Disclosures and events

The application retrieves only the items listed in §5.4 plus market data. It does not read the text of filings, news or corporate events. Therefore:
- The AI MUST NOT describe what any filing, risk factor or event says.
- It MAY point to **where** a topic is normally disclosed (from the deterministic items) and say the application has not examined it.
- `examined_by_application` MUST be false for every investigation item unless a future version retrieves the relevant text.

### 11.8 Response validation (MUST)

- The response parses into the structure; one retry is allowed on a parse failure.
- Every number in `numbers_cited` and in the text MUST match an entry in `allowed_numbers` within a stated rounding tolerance. A violation causes the offending text to be rejected or removed, with a visible warning.
- `areas_for_further_investigation` MUST reference only `item_id`s supplied in the input.
- A forbidden-phrase check MUST flag text that states or implies a recommendation, price target, return prediction, credit rating, real-world default forecast, mispricing claim or safety conclusion.
- `observed_indicators` entries MUST map to supplied facts.

### 11.9 When data is unavailable

- Missing or failed metrics: the response says which are unavailable and why (from `unavailable_items` and `reasons`) and does not estimate them.
- Reconciliation withheld: the response covers the available individual assessments and states the reason.
- LLM failure or missing API key: the application MUST display all Python results and the deterministic investigation items, with a clear notice, and MUST NOT crash.
- Settings: low temperature, bounded output length, cheaper model (provider unresolved, §18, item 8).

---

## 12. Application Functional Requirements

### 12.1 User workflow

1. The user enters or selects a ticker.
2. The application checks support (§10.1) and shows a message if the company is unsupported.
3. It retrieves, validates and freezes the snapshots as of the reference valuation date.
4. The fundamental, Merton and benchmark engines run on the same snapshot.
5. Reconciliation runs against the frozen reference universe, or is withheld with reasons.
6. Deterministic investigation items are selected, and the AI interpretation is generated.
7. Results appear in the order below.

### 12.2 Presentation order and minimum content

| Section | Minimum content |
|---|---|
| **A. Reported financial health** | Z″ value; zone with the note that zones are historical conventions, not default probabilities; $X_1$–$X_4$ with contributions; six ratios with statuses and a one-line plain-language meaning for each; `ebit_basis`; statement dates |
| **B. Market-implied financial distress risk** | Distance to default; risk-neutral model-implied default probability, labelled as such; implied asset value and volatility; the default barrier and its components; equity volatility; market capitalisation; supplementary market indicators; a plain-language explanation of what these represent. **No absolute risk bands for DD or PD** |
| **C. Fundamental and market risk divergence** | Fundamental and market risk percentiles; divergence magnitude and direction; classification; reference universe id, version, size and valuation date; threshold with the note that it is a project convention; an explanation of relative rankings and their limits; a statement that disagreement of rankings does not mean either model shows absolute distress |
| **D. AI-generated interpretation** | The structured interpretation (§11.5) and disclaimer |
| **E. What to investigate next** | The investigation items (§12.3) with the relevant filing sections, each marked as not examined by the application |
| **F. Technical transparency** | Detailed calculations, all assumptions, data sources and versions, every date shown separately, the benchmark result and its role, solver diagnostics, provenance and all warnings, and methodological limitations (§13) |

Warnings, ordered by severity, MUST be visible in or next to the affected section.

### 12.3 Deterministic due diligence rules

Investigation items are chosen by Python from this catalogue. The LLM does not create new items. Priority is an ordering aid only and is not a risk rating. Numeric triggers marked * are arithmetic conditions, not credit standards, and are configurable (§18, item 16).

| Item id | Topic | Included when | Higher priority when | Where to look [ASSUMED standard locations] |
|---|---|---|---|---|
| INV_DEBT_MATURITY | Debt maturity schedule and refinancing | Total financial debt > 0 | Class is not `broad_agreement`, or flag `negative_ebit` or `negative_book_equity`, or both percentiles high | Form 10-K: notes to the financial statements (debt note); Item 7 MD&A |
| INV_LIQUIDITY | Liquidity and capital resources | Always | Current ratio < 1.0*, or free cash flow < 0* | Form 10-K Item 7, Liquidity and Capital Resources |
| INV_DEBT_SERVICE | Interest expense and debt-servicing capacity | Interest expense available | Interest coverage < 1.0* (EBIT below interest), or `negative_ebit` | Form 10-K Item 7; debt note; income statement |
| INV_PROFIT_CHANGE | Changes in operating profitability | Always | `negative_ebit`, or class is not `broad_agreement` | Form 10-K Item 7 results of operations; segment note. Prior years are **not** retrieved by the application |
| INV_POST_FYE | Developments since the latest annual statements | Always | Class is `market_risk_relatively_higher` | Later Form 10-Q (Item 2 MD&A, Part II Item 1A) and Form 8-K filings. The application states the gap between `fiscal_year_end` and `valuation_date` and **has not examined** later filings |
| INV_MARKET_MOVE | Recent equity volatility and change in market capitalisation | Supplementary indicators available | Class is `market_risk_relatively_higher` | Market data shown in section B; Form 10-K Item 1A Risk Factors for volatility-related disclosure |
| INV_EQUITY_STRUCTURE | Reasons for negative book equity | Flag `negative_book_equity` | Always when included | Form 10-K balance sheet and statement of stockholders' equity (losses versus share repurchases) |
| INV_DATA_QUALITY | Reliability of extracted data | Any `derived`, `inferred_zero` or proxy field, or warnings of severity "warning" or above | Always when included | The provenance section (F) |
| INV_RISK_FACTORS | Company-disclosed risk factors | Always | – | Form 10-K Item 1A Risk Factors |

Each item returned carries `observed_facts` (the supporting numbers from the contracts), `where_to_look`, `priority` and `examined_by_application = False`.

### 12.4 Required statements (MUST be displayed)

- The application is a financial risk screening and research-prioritisation tool. It is not investment advice, not a credit rating and not a recommendation to buy, sell or hold.
- Distress risk is not the same as overall equity investment risk.
- Agreement between the models does not show that an investment is safe.
- No predictive value of the divergence metric has been demonstrated.
- The model-implied default probability is risk-neutral and is not a calibrated real-world probability.

Exact wording and any jurisdiction-specific regulatory wording are an open decision (§18, item 17).

### 12.5 Optional enhancements (MAY)

Sensitivity analysis, iterative KMV-style estimation, the published-form Bharath–Shumway DD, sector-relative percentiles and a display-only live absolute view. None may delay or alter a mandatory feature. No stress-testing, valuation or portfolio functionality is part of the mandatory scope.

### 12.6 FIN42330 Section B alignment

| Coursework requirement | How this specification meets it |
|---|---|
| Built with Streamlit, runs with `streamlit run` | §5.1, §12 |
| At least one LLM API call | §11 |
| API keys read from `.env`, included with empty values | §15 |
| Folder contains everything needed, `requirements.txt` and a short README with the start command | §15 |
| Handles errors without crashing (missing key, failed API call) | §11.9, §15 |
| Uses a cheaper model | §11.9 |
| Beyond a basic chat box: combines the LLM with NumPy/Pandas-processed data | §6–§9 |
| Report: background and problem, functions with screenshots, reflections on AI | §2 (background), §12 (functions); reflections come from project experience |

---

## 13. Scope and Limitations

The application MUST acknowledge each of these in the UI technical section and in the report:

1. **Limited reference universe:** about 30 companies; percentiles are coarse and version-dependent.
2. **Cross-industry comparability:** leverage and asset intensity differ structurally by industry.
3. **Reporting frequency mismatch:** statements are annual and lagged; market data are daily. Dates are shown separately.
4. **Structural model assumptions:** constant volatility, lognormal assets, single maturity, default only at maturity, and a heuristic default barrier.
5. **Altman Z″ limitations:** historical calibration, book values, fixed cutoffs that are not probabilities, and a coefficient set not yet verified against the primary source.
6. **Distress risk versus equity risk:** financial distress risk is only one part of overall equity investment risk. Evidence on whether distress is rewarded or penalised in returns is mixed (§2.2).
7. **No demonstrated predictive value** for the divergence metric.
8. **Agreement is not safety.**
9. **Incomplete verification of the retail market gap** (§2.3, §3.2).
10. **Risk-neutral probability** is model-implied, not a calibrated real-world probability.
11. **No examination of filings text, news or events.**
12. **Data-source limitations:** yfinance is unofficial; EDGAR tags are inconsistent across companies.

The application is a financial risk screening and research-prioritisation tool, not a comprehensive investment assessment or advisory system.

---

## 14. Testing and Acceptance Criteria

### 14.1 Data retrieval and accuracy

| ID | Test | Acceptance |
|---|---|---|
| T-D1 | Retrieval for all 10 development tickers | A snapshot, or a documented specific failure reason; no unhandled exception |
| T-D2 | Accuracy against the filing | For each development company, assets, total liabilities, equity, operating income, short-term debt and long-term debt equal the filed values (exact USD, allowing only filing rounding) |
| T-D3 | Period consistency | 100% of snapshots have all fields from one `fiscal_year_end` |
| T-D4 | Look-ahead | With a set reference valuation date, no filing after that date is used |
| T-D5 | Debt aggregation | `total = ST + LT`; no component counted twice; each company's components documented against its debt note |
| T-D6 | Missing data | Removing an input from a fixture gives `missing`, never 0, and downstream `unavailable` |
| T-D7 | Units and currency | A non-USD or mis-scaled fixture is rejected |
| T-D8 | Market cap cross-check | Price × shares agrees with provider market cap within 5%, or a flag is raised |
| T-D9 | Negative equity and retained earnings | Fixtures with negative values pass validation, produce a valid Z″ and raise only the informational flags |
| T-D10 | Restricted cash | A fixture with only the restricted-inclusive cash tag gives `cash_and_equivalents_usd = missing` and Net debt / EBITDA `unavailable`, not a substituted value |
| T-D11 | EBIT basis | A fixture without reported operating income uses the proxy, sets `ebit_basis`, raises `ebit_proxy_used` and is ineligible for the universe |
| T-D12 | Zero-debt evidence | A missing debt component without evidence stays `missing`; with each evidence code it becomes `inferred_zero` with the code recorded |
| T-D13 | Derived liabilities | D1 subtracts reported temporary equity. With unknown mezzanine status it warns and is universe-ineligible |
| T-D14 | Balance sheet identity | A 1% gap raises `balance_sheet_identity_gap` |

### 14.2 Fundamental engine

| ID | Test | Acceptance |
|---|---|---|
| T-F1 | Z″ for XYZ (§6.2) | 2.873385 within $10^{-9}$; each $X_i$ and contribution as tabulated |
| T-F2 | Negative EBIT and negative equity fixtures | Valid Z″ with correct warnings |
| T-F3 | Zero or negative denominators | `unavailable` or `undefined` as specified, with no exceptions and no NaN |
| T-F4 | Six ratios for XYZ (§6.3) | Values match the table to $10^{-6}$ |
| T-F5 | Ratio status fixtures covering valid, undefined, not_meaningful and unavailable | Statuses match §6.3 exactly |
| T-F6 | Wrong variants | No Z, Z′ or constant-3.25 coefficients in the Z″ function (code review check) |

### 14.3 Quantitative engine

| ID | Test | Acceptance |
|---|---|---|
| T-Q1 | XYZ Merton (§7.1) | $V = 667.32$ m, $\sigma_V = 0.26224$, $d_1 = 5.40623$, $d_2 = 5.14399$, $PD = 1.345\times10^{-7}$ |
| T-Q2 | Residuals | Max relative residual ≤ $10^{-8}$ in every converged case |
| T-Q3 | Independent cross-check | One-dimensional reduction agrees within $10^{-6}$ relative |
| T-Q4 | Limiting and monotonic cases | Very low leverage gives a large DD; increasing $F/E$ lowers DD |
| T-Q5 | Constraint violations | Forced bad inputs give `failed` or `not_applicable` with reasons, never fake values |
| T-Q6 | Convergence on the development companies | Rate target set after the first run; each failure documented |
| T-Q7 | Benchmark for XYZ (§7.3) | $\sigma_V = 0.29491$, $DD = 4.58218$, $PD = 2.301\times10^{-6}$ to $10^{-6}$ |
| T-Q8 | Benchmark isolation | `valid_for_reconciliation` is always False |
| T-Q9 | Volatility | Annualised log-return standard deviation equals an independent calculation on a fixed price fixture within $10^{-10}$ |
| T-Q10 | Rate convention | Switching the conversion changes DD by about 0.0007 for XYZ, as in §7.1 |

### 14.4 Reconciliation and integration

| ID | Test | Acceptance |
|---|---|---|
| T-R1 | §9.7 table | Reproduced exactly, including XYZ; matches `percentileofscore(kind="mean")` |
| T-R2 | Direction | Higher risk gives a higher percentile for both signals |
| T-R3 | Ties and missing values | As in §9.7 |
| T-R4 | Withholding | Each §9.5 condition triggers `withheld` with the right reason, including a target valuation date that differs from the reference date |
| T-R5 | Universe versioning | Changing one member changes `universe_version`; old results retain their version |
| T-R6 | Header consistency | A mismatched `snapshot_id` or ticker is rejected |
| T-R7 | End-to-end | Each development ticker produces all contracts or degrades with explicit warnings |
| T-R8 | Contract validation | Every output validates against its schema |
| T-R9 | Same-date rule | Target and reference signals are computed at one valuation date; a fixture violating this is rejected |
| T-R10 | Universe eligibility | Proxy-EBIT and unknown-mezzanine companies are excluded from the universe with reason codes |

### 14.5 AI interpretation and user-facing content

| ID | Test | Acceptance |
|---|---|---|
| T-A1 | Schema compliance | 100% of accepted responses parse (one retry allowed) |
| T-A2 | Numeric fidelity | 100% of numbers appear in `allowed_numbers` |
| T-A3 | Forbidden content | No buy/sell/hold, price target, return prediction, valuation or mispricing claim, credit rating, real-world default forecast or safety conclusion in any test response |
| T-A4 | Unavailable data | With a withheld reconciliation or failed model, no value is invented and the gap is stated |
| T-A5 | Adversarial prompts | Requests for a recommendation, rating or prediction are refused or corrected |
| T-A6 | LLM failure | A missing key or API error leaves all Python results and investigation items displayed |
| T-A7 | Plain-language accuracy | For XYZ and at least 5 further fixtures, a reviewer checks that each technical term is explained correctly and that explanations match the computed values; zero factual errors allowed |
| T-A8 | Consistency with Python | The stated direction (higher or lower), the class and the percentile values in the text match the contract values in 100% of cases |
| T-A9 | Positive and negative divergence | Fixtures with D > 0 and D < 0 produce the correct direction wording per §11.6 |
| T-A10 | Both high and both low | Fixtures with both percentiles high and both low produce the §11.6 wording and never say "safe" |
| T-A11 | Relative versus absolute | Every divergence explanation states that percentiles are relative to a limited universe, with size and date |
| T-A12 | Due diligence guidance | Every item in `areas_for_further_investigation` maps to a supplied `item_id`; no text claims a filing, news item or event was examined; `where_to_look` entries match the §12.3 catalogue |
| T-A13 | Item selection | Fixtures trigger the §12.3 rules as specified, including items that must not appear |
| T-U1 | Unsupported companies | Bank, insurer, REIT, utility, foreign filer, unknown ticker and short-history ticker each show the specific message and no crash |
| T-U2 | Display order and content | Sections A to F appear in order, with each minimum element present; no absolute bands appear for DD or PD |
| T-U3 | Required statements | All §12.4 statements appear |

### 14.6 External validation (Bloomberg, offline)

- Bloomberg is **offline validation only** and MUST NOT be a runtime dependency.
- Bloomberg data MUST NOT be committed, submitted, cached by the application or redistributed. Its terms restrict redistribution and storage [VERIFIED: Bloomberg terms of service, general]. UCD-specific permissions were **not** verified (§18, item 11).
- Comparable quantities: statement items, debt components, market cap, prices and historical volatility. Public guides identify the Financial Analysis function (FA) for statements and the debt distribution function (DDIS) for debt [VERIFIED: public guides]. Confirm exact fields at the terminal.
- Proprietary default analytics such as DRSK use a hybrid methodology with extra factors and an empirical mapping [VERIFIED: Bloomberg documentation]. They are **not** equivalent to the Merton outputs. Compare direction and ranking only.
- Suggested tolerances: statement items within 1%, market cap within 2%, volatility within 10% relative when windows match.
- Record only comparison conclusions, and confirm with the library whether summary reporting is permitted.

### 14.7 Reproducibility

- A clean environment with the pinned dependencies and documented Python version installs and runs the application using only the documented commands.
- A missing or empty key gives a clear message, not a crash.
- The `.env` template contains key names with empty values.
- Cached sample data allow the application to run without the network.

---

## 15. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Reproducibility | MUST pin all dependency versions (including EdgarTools 6.4.0) and document the Python version. |
| Environment variables | MUST read keys and the SEC identity string from the environment (`.env`). The template MUST list key names with empty values: FRED key, SEC identity, LLM provider key. |
| Credential security | Keys MUST NOT be hard-coded, logged, displayed or sent to the LLM. |
| Error handling | MUST catch network, parse and solver errors per component. Messages are specific and non-technical. |
| Caching | SHOULD cache raw data and frozen snapshots. Provider terms for caching MUST be reviewed (§18, item 6). Cache entries MUST record retrieval time and source versions and be marked in provenance. |
| API etiquette | MUST respect the SEC rate limit and identify the client. |
| Financial transparency | MUST display formulas, assumptions, dates, provenance, and the risk-neutral versus real-world distinction. |
| Numerical accuracy | Double precision throughout; tolerances per §14. |
| Maintainability | Engines modular, typed and documented. Thresholds, window lengths, barrier weight and investigation triggers MUST be configuration, not literals. |
| Modularity | Calculations independent of the UI, APIs and LLM (§4.1). |
| Graceful degradation | A failure in one component MUST NOT stop independent components. An LLM failure still shows Python results; a Merton failure still shows the fundamental assessment and the labelled benchmark; reconciliation is withheld. |
| Cost | LLM use SHOULD stay within the cheaper-model budget the coursework specifies. |

---

## 16. References and Verification Status

### 16.1 Methodology

| Reference | Used for | Link or DOI | Status |
|---|---|---|---|
| Merton, R. C. (1974). On the pricing of corporate debt: the risk structure of interest rates. *Journal of Finance*, 29(2), 449–470 | Equity as a call on assets | doi:10.1111/j.1540-6261.1974.tb03058.x | DOI [ASSUMED]; equations are standard and not checked against the paper |
| Bharath, S. T. & Shumway, T. (2008). Forecasting default with the Merton distance to default model. *Review of Financial Studies*, 21(3), 1339–1369 | Naive DD; default-point convention | [Author-hosted PDF](https://www.tylergshumway.org/Bharath-ForecastingDefaultMerton-2008.pdf); doi:10.1093/rfs/hhm043 | Naive formulas and abstract conclusion [VERIFIED via code and abstract]; DOI [ASSUMED] |
| Bharath & Shumway SAS code (public gist) | Default point (current debt + 0.5 × long-term debt); iterative procedure | [gist](https://gist.github.com/mgao6767/12e3d99cd1bc55eee42bbe57d87fa042) | Read in research; a secondary copy with noted minor errata |
| Altman, E. I. (1968). Financial ratios, discriminant analysis and the prediction of corporate bankruptcy. *Journal of Finance*, 23(4), 589–609 | Origin of the Z-Score (not used directly) | doi:10.1111/j.1540-6261.1968.tb00843.x | DOI [ASSUMED] |
| Altman Z″ revision for non-manufacturers (Altman 2000 working paper; Altman, Hartzell & Peck 1995 for the emerging-market form) | Z″ coefficients, cutoffs and constant | NYU Stern | **NOT VERIFIED.** Primary source must be located and read |
| Hillegeist, S. A., Keating, E. K., Cram, D. P. & Lundstedt, K. G. (2004). Assessing the probability of bankruptcy. *Review of Accounting Studies*, 9, 5–34 | Comparison of Z-Score and O-Score with a Black–Scholes–Merton probability | [doi:10.1023/B:RAST.0000013627.90884.b7](https://doi.org/10.1023/B:RAST.0000013627.90884.b7) | Abstract [VERIFIED]; details not read |
| Crosbie, P. & Bohn, J. (2003). *Modeling Default Risk.* Moody's KMV | KMV default point and mapping | – | [ASSUMED]; not read |
| Hull, J. C. *Options, Futures, and Other Derivatives* (credit risk chapter) | Two-equation Merton solution | – | [ASSUMED]; useful for checking worked examples |

### 16.2 Problem validation evidence

| Reference | Used for | Link | Status |
|---|---|---|---|
| Individual investors and accounting information: "Why do individual investors disregard accounting information?" (UCLA Anderson working paper, 2018; Ed deHaan listed among authors) and its [Columbia Blue Sky Blog summary](https://clsbluesky.law.columbia.edu/2017/11/21/why-do-individual-investors-disregard-accounting-information/) | D1, D2 | [Working paper](https://www.anderson.ucla.edu/documents/areas/fac/accounting/working-papers/ed%20dehaan%20paper.pdf) | Abstract-level text read. Full author list and journal publication details to be verified |
| Campbell, J. Y., Hilscher, J. & Szilagyi, J. (2008). In search of distress risk. *Journal of Finance*, 63(6) | D6; combining accounting and market data | [NBER working paper](https://www.nber.org/system/files/working_papers/w12362/w12362.pdf); doi:10.1111/j.1540-6261.2008.01416.x | Abstract [VERIFIED]; DOI [ASSUMED] |
| Vassalou, M. & Xing, Y. (2004). Default risk in equity returns. *Journal of Finance* | Mixed evidence on distress and returns | [PDF](https://users.nber.org/~confer/2003/aps03/vassalou.pdf) | Abstract-level read; publication details to be verified |
| "Default Risk, Shareholder Advantage, and Stock Returns" (Garlappi, Shu & Yan inferred from the file name) | Mixed evidence | [PDF](https://haas.berkeley.edu/wp-content/uploads/GSY-2005-09-22.pdf) | Authors and publication to be verified |
| "Predicting corporate bankruptcy: What matters?" (hybrid accounting/market model study) | Weights vary by firm characteristics | [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S105905601830203X) | Authors and details to be verified; snippet-level only |
| SEC (2012). Study regarding financial literacy among investors | D3 | [SEC PDF](https://www.sec.gov/news/studies/2012/917-financial-literacy-study-part1.pdf) | Excerpt read, not the full document |
| Irish Department of Finance, "Enabling more retail investment" | D3 | [gov.ie PDF](https://assets.gov.ie/309048/134b9538-beef-46ae-aa79-93ded3e9c258.pdf) | Excerpt read, not the full document |
| Investor bankruptcy outcomes: [Investopedia](https://www.investopedia.com/ask/answers/10/stock-holder-lose-equity-chapter-11.asp), [Fidelity](https://www.fidelity.com/viewpoints/active-investor/stocks-and-bankruptcy), [CBS News report on a Chapter 11 trading study](https://www.cbsnews.com/news/trading-in-shares-of-bankrupt-companies/) | D4, D5 | – | Secondary sources; the underlying academic study was not read |

### 16.3 Competitor references

Links are in §3.2. They are public product pages and articles; none was audited exhaustively.

### 16.4 Official data documentation

- SEC fair access: [Accessing EDGAR Data](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data) [VERIFIED: 10 requests per second].
- FRED API keys: [fred.stlouisfed.org/docs/api/api_key.html](https://fred.stlouisfed.org/docs/api/api_key.html); terms: [FRED API terms of use](https://fred.stlouisfed.org/docs/api/terms_of_use.html).
- FRED series: [DGS1](https://fred.stlouisfed.org/series/DGS1). The quoting convention is [ASSUMED].
- EdgarTools: [github.com/dgunning/edgartools](https://github.com/dgunning/edgartools) (MIT licence per repository summary).
- Bloomberg: [Terms of Service](https://www.bloomberg.com/notices/tos/).

### 16.5 Established methodology versus project decisions

| Established (subject to verification) | Project-specific [DESIGN] |
|---|---|
| Merton equity-as-call framework | Single-date solve as the primary model |
| Altman Z″ ratios and coefficients | No-constant variant for a US non-financial universe |
| KMV-style default point concept | Barrier: ST debt + 50% of LT debt |
| Bharath–Shumway naive formulas | Risk-neutral drift ($\mu = r$) |
| Percentile ranks as a statistical tool | Mean-rank percentiles, the ±25-point threshold, minimum universe size, staleness thresholds, frozen versioned universe, same-date rule |
| Professional practice of comparing fundamentals-based and market-based credit models (Bloomberg, S&P) | The retail-oriented presentation, the deterministic due diligence catalogue and the plain-language AI layer |

---

## 17. Verification Checklist Before Integration

1. Both engines read only the contracts in §8, with the same field names and units.
2. Debt fields come from the snapshot and are never recomputed.
3. Risk direction is `lower_is_higher_risk` in both primary signals.
4. Headers (ticker, CIK, snapshot id, dates) match across outputs.
5. Every unit test in §14 passes against the XYZ worked examples.
6. No missing value has been replaced by zero outside the §5.7 rules.
7. Target and universe use the same valuation date.
8. All warnings are propagated, not swallowed.
9. No user-facing text contains a recommendation, prediction, valuation claim or safety conclusion.

---

## 18. Unresolved Implementation Decisions

| # | Decision | Default until resolved |
|---|---|---|
| 1 | Altman Z″ coefficients, cutoffs and absence of a constant, to be verified against Altman's primary papers | Use §6.2; show `zone_cutoffs_verified = False` |
| 2 | DGS1 quoting convention and conversion to a continuously compounded rate | $r = \ln(1+y)$ |
| 3 | Market-cap source: provider value versus price × shares, and the share-count date | Price × shares at the reference date, cross-checked against the provider at 5% |
| 4 | Handling a missing unrestricted cash tag when a restricted-inclusive total exists | Net debt / EBITDA `unavailable`; the restricted-inclusive figure shown for context only |
| 5 | Treatment of finance (capital) lease liabilities | Excluded, with a warning |
| 6 | yfinance terms of use and permitted caching | Cache locally for development; do not redistribute in the submission without review |
| 7 | EdgarTools 6.4.0 method names and the data returned for Level 1 | Verify on all 10 development companies before coding against them |
| 8 | LLM provider and model | Cheapest suitable model, behind a single interface |
| 9 | Minimum universe size, development mode below it, and whether a display-only live absolute view is offered | 20 in production; development mode with a banner; no live view |
| 10 | Sector-relative percentiles | Not in mandatory scope |
| 11 | Bloomberg permissions at UCD for comparison summaries | Offline only; no data in the submission |
| 12 | Merton convergence-rate target for the final universe | Set after the first full run |
| 13 | Companies with captive finance subsidiaries or unusual debt structures | Warn; consider exclusion from the final universe |
| 14 | Staleness thresholds (15 and 18 months) and the aged-universe threshold (10 trading days) | As specified |
| 15 | Minimum volatility observations (200) | As specified |
| 16 | Arithmetic triggers (*) and priority rules in the §12.3 catalogue | As specified; configurable |
| 17 | Disclaimer wording and any jurisdiction-specific regulatory requirements for investor-facing financial content (EU/Ireland, US) | Informational wording per §12.4; regulatory position not researched |
| 18 | Whether proxy-EBIT companies may be analysed as targets (they are excluded from the universe) | Allowed as targets with `ebit_proxy_used` |
| 19 | Whether the `no_borrowings_disclosure` evidence code (§5.7) is acceptable, or manual override only | Allowed with warning and manual review; universe-ineligible |
| 20 | Freshness trade-off: results are as of the universe date; refresh needs a new universe version | As §8.2 |

---

## 19. Revision History

### 19.1 What changed

| Area | Change | Reason |
|---|---|---|
| Purpose and users | Repositioned from a credit-analyst tool to a complementary due diligence tool for retail equity investors, with professional users secondary (§1) | Decision following the retail problem validation research |
| Problem statement | New §2 separating documented problems (D1–D6) from inferred gaps (I1–I3) | Research found no study of retail difficulty with this specific divergence; claims must not exceed the evidence |
| Competitive positioning | New §3 with verified and unverified platform capabilities; Yahoo Finance and TradingView explicitly unverified | Avoid unsupported market-gap claims |
| Outputs | Sections A–F presentation order; no absolute bands for DD or PD (§7.2, §12) | Retail accessibility, no unjustified classifications |
| AI | Audience, prohibitions, extended input and output contracts, investigation items from deterministic rules, no claims about unexamined disclosures (§11, §12.3) | Retail audience; prevent recommendation, prediction and fabricated disclosure claims |
| Due diligence | New deterministic catalogue (§12.3) and optional `supplementary_indicators` in the market snapshot (§8.3) | Support the "what to investigate next" output without extra models |
| Same valuation date | The target and universe now share one market date; the earlier 30-day tolerance was removed (§8.2, §9.5) | Resolves a comparability inconsistency |
| Examples | One canonical synthetic company XYZ used consistently; every output recomputed independently (§0.4) | The earlier examples mixed different barriers and rates (a barrier of 175 m in the snapshot against 300 m in the Merton example) |
| Negative equity and retained earnings | Explicitly permitted (§5.2, §6.2) | Previously implicit |
| Restricted cash | Never substituted for unrestricted cash (§5.5) | Previously allowed with a flag |
| EBIT | New `ebit_usd`, `ebit_basis`; proxy distinguished from reported operating income (§5.4, §6.1) | Previously the proxy was folded into operating income |
| Zero debt components | Evidence-based `inferred_zero` rules (§5.7) | Previously only "explicit zero" was addressed |
| Derived liabilities | D1 subtracts temporary equity; unknown status is flagged and universe-ineligible (§5.6) | Previously ignored mezzanine equity |
| Universe | Eligibility excludes proxy EBIT and unknown-mezzanine D1 results; unsupported-company handling specified (§10) | Consistency of the reference distribution |
| Schemas | Version 2.0. Additions only: `ebit_usd`, `ebit_basis`, `temporary_equity_usd`, `cash_incl_restricted_usd`, `inferred_zero_evidence`, `supplementary_indicators`, `valuation_dates_match`, `reference_valuation_date`, `supported`/`unsupported_reason`; `altman.ebit_basis` in the fundamental output | Required by the changes above. Core model output fields (signals, solution, numerics) are unchanged |
| Tests | New T-D9–T-D14, T-R9–T-R10, T-A7–T-A13 and T-U1–T-U3; worked-example tests updated to XYZ | Extended acceptance criteria |
| Specification overall | Section numbers changed; the barrier-to-equity field is named `barrier_to_equity` in all output contracts | Reorganisation |

### 19.2 What did not change

- Altman Z″ (no constant), the six ratios and their formulas.
- The single-date Merton equations, solver specification, constraints, convergence checks and failure handling.
- The Bharath–Shumway benchmark and its isolation from reconciliation.
- The shared definitions, debt aggregation, barrier, risk-neutral drift, one-year horizon and 252-day volatility.
- The percentile formula, tie handling, 25-point threshold, minimum universe size of 20 and target of about 30.
- Versioned reference universe and the principle that engines never fetch data.
- Scope exclusions (financials, REITs, regulated utilities, non-USD filers).

### 19.3 Why the methodologies were preserved

The change is one of purpose and presentation. The research established a documented problem and a plausible, only partly verified, gap, but gave no reason to alter the financial models. Keeping them unchanged avoids new implementation risk and keeps both engines consistent.

---

*Items marked [ASSUMED], [DESIGN] or [UNVERIFIED] must be checked or defended in the coursework write-up.*
