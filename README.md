# Bank Statement & Fixed Deposits Parser 🏦📊

A robust, regex-driven Python extraction engine that parses messy, heterogeneous bank statement PDFs to consolidate **Liquid Cash Balances** and **Fixed Deposit (FD) Portfolios** into a unified, dynamically formatted Excel dashboard.

## 🚀 Overview

Extracting financial data from Indian bank statements is notoriously difficult due to wildly inconsistent PDF layouts, invisible whitespace, varying date formats, and masked account numbers. 

This project solves that by decoupling the heavy lifting. The Python engine (`parse_statements.py`) handles the file processing, deduplication, and Excel generation, while all the extraction logic is housed in a dynamic configuration file (`templates.json`). 

## ✨ Key Features

* **Intelligent Bank Auto-Detection:** Uses a multi-point scoring system to accurately detect the issuing bank, preventing false positives from random transaction reference numbers.
* **Dual-Stream Architecture:** Handles multiple account layouts natively (e.g., Individual vs. HUF, Senior Citizen vs. Standard) via a branching `fd_variants` JSON architecture.
* **Bulletproof Extraction:** * Gracefully handles corrupted or unreadable PDF pages using `try/except` blocks without crashing the entire batch process.
  * Normalizes chaotic date formats (e.g., `18-JUN-26`, `03Feb27`, `12/05/2028`) into a uniform `DD-MMM-YYYY` structure.
  * Intelligently strips name prefixes (Mr., Mrs., Dr.) for clean family aggregation.
* **Smart Historical Deduplication:** Uses `pandas` to merge new batch runs with historical Excel data. It tracks `Bank Name`, `Account Number`, and `Account Holder` simultaneously to prevent data collision between family members with similar masked account numbers.
* **Automated Excel Dashboarding:** Uses `xlsxwriter` to output a premium, multi-tab report:
  * **Portfolio Summary:** Total liquid and FD assets by bank.
  * **FD Summary by Holder:** Total investments and expected maturity values per person.
  * **Maturing Next 30 Days:** A dynamic, red-highlighted tab featuring an automated column chart for upcoming maturities.

## 🏦 Supported Banks

The engine is currently configured via `templates.json` to successfully parse statements from 9 Indian banks:
* AU Small Finance Bank
* Axis Bank
* DCB Bank
* Deutsche Bank
* HDFC Bank
* ICICI Bank *(Balances Only)*
* IDBI Bank
* IDFC First Bank
* IndusInd Bank
* Jana Small Finance Bank

## 🛠️ Prerequisites

* **Python 3.8+**
* Required Libraries:
  ```bash
  pip install pandas pdfplumber openpyxl xlsxwriter
