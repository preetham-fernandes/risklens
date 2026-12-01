# RiskLens

**AI-Powered Fundamental and Market Risk Divergence Tool**

RiskLens is an investment due diligence application designed to identify and interpret disagreements between a company's accounting-based financial health and market-implied financial distress risk.

## Core Components

- Financial and market data acquisition
- Fundamental financial risk assessment
- Merton structural credit risk model
- Bharath–Shumway benchmark
- Risk signal reconciliation
- Gemini-powered financial interpretation
- Streamlit application

## Technology Stack

Python, EdgarTools, yfinance, FRED, NumPy, Pandas, SciPy, Pydantic, Google Gemini API and Streamlit.

## Project Documentation

Refer to `docs/PROJECT_SPECIFICATION.md` for the authoritative project requirements.

## Local Setup

### Tested Environment

The Stage 2A financial data extraction experiments were reproduced using:

| Component | Version |
|---|---|
| Python | 3.14.2 |
| pandas | 3.1.2 |
| EdgarTools | 6.4.0 |
| Operating system | macOS |

These are tested environment versions, not minimum compatibility requirements.

### Installation

Create and activate a Python virtual environment, install dependencies from `requirements.txt`, and configure environment variables using `.env.example`.

### Reproducing Stage 2A

Open `notebooks/01_financial_statement_extraction.ipynb` using the project's virtual environment as the Jupyter kernel.

Restart the kernel and execute all cells sequentially.

The notebook requires internet access for live SEC EDGAR financial statement extraction and downloading historical XBRL fixtures.

Section 11 reproduces the D2 proxy EBIT comparison using the financial extraction outputs.

Section 12 performs historical XBRL mapping regression checks using fixtures from EdgarTools v6.4.0. These fixtures are downloaded from GitHub at runtime and do not require live SEC EDGAR requests.

The historical fixture checks establish mapping consistency and reproducibility. They do not independently validate the financial definitions or the original filer's XBRL tagging decisions.

## Development Status

Currently establishing financial data requirements, verifying data availability and finalising shared data contracts.

## Academic Context

Developed as part of FIN42330 — Python for Financial Data Science, University College Dublin.

## Disclaimer

RiskLens is an educational financial risk assessment and investment research tool. It does not provide investment recommendations or financial advice.