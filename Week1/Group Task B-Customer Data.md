### Task Card B - Customers Data Summary — Nazma

#### Key Findings (`customers` Table)
- **Total records:** `3,105` customer rows in the database across 9 columns.
- **Missing contact data:** `380` records are missing an email address, limiting direct email reach.
- **Duplicate Emails:** `130` email addresses appear more than once across the table.
- **City formatting variations:** `12` actual cities appear as `54` distinct entries.

#### Biggest surprise
- Data across the board is incomplete and unstandardised, making current totals and reporting unreliable. 
E.g. 12 cities split into 54 entries ("Tallinn" vs. "TALLINN" vs. "  Tallinn").

#### Next Steps
- Standardise text formatting to unify the `54` city variations back into `12` clean cities.
- Deduplicate customer profiles and sales transactions before running revenue or regional marketing analysis.
- Handle missing values (`NULL` emails and customer IDs).
