# BankPulse 360 – Messy Datasets (1,000 rows each)

Each CSV in this package contains exactly 1,000 data rows (excluding the header).

## Files
- `customers_raw.csv` – customer demographics, tenure, income, credit score and status.
- `accounts_raw.csv` – accounts, account balances, branch links and account status.
- `customer_products_raw.csv` – customer banking products and usage.
- `branches_raw.csv` – branch reference records.
- `customer_financials_simulated_raw.csv` – simulated customer-level financial snapshots.

## Intentional data-quality issues
The raw files deliberately include missing values, duplicate IDs/rows, inconsistent capitalization and whitespace, invalid dates, mixed numeric/text values, outliers, invalid categories and unmatched customer/branch references. These are practice issues to investigate and document during cleaning. Do not assume every flagged value should simply be deleted; define and justify cleaning rules.

## Relationships to investigate
- `customers_raw.CustomerID` -> `accounts_raw.CustomerID`
- `customers_raw.CustomerID` -> `customer_products_raw.CustomerID`
- `customers_raw.CustomerID` -> `customer_financials_simulated_raw.CustomerID`
- `branches_raw.BranchID` -> `accounts_raw.BranchID`

Because these are intentionally messy raw files, some relationships will not match until identifiers and duplicates are cleaned.

## Important note
All records are synthetic and created for educational portfolio practice. The financial dataset is simulated and is not real bank financial information. Do not describe simulated values as actual bank profit or real customer outcomes.
