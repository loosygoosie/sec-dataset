# SEC dataset build — 2026-12-13T21:02:49Z

- filers scanned: 21013
- companies published: 14621
- of those, no longer filing (`active: false`): 7440
- tickers in map: 10338

A filer is published while it has filed within 15 years and marked
`active` while it has filed within 3. The second window was the first
until 15 Sep 2026, so a company that was acquired or failed left the dataset entirely and
every universe assembled from this file knew in advance who would survive. Inactive filers
carry no `sic` — the events build keeps 400 days and has already pruned them.

## Coverage by line item (companies carrying a value in a published annual row)

The question a consumer asks. A field can resolve a tag and still carry no figure in any
of the eight years this file publishes — see the tag count below, and NOTES §18.

- acquisition_cost_amort: 220
- acquisitions: 5649
- buybacks: 5946
- capex: 11052
- capitalized_software: 1057
- cash: 13156
- cash_and_short_term_investments: 915
- claims_incurred: 244
- commercial_paper: 293
- credit_loss_provision: 1446
- current_assets: 11158
- current_liabilities: 11116
- d_and_a: 11899
- debt_current: 5341
- debt_current_total: 1407
- debt_due_1y: 4693
- debt_due_2y: 4729
- debt_due_3y: 4592
- deposits: 1498
- dividends_paid: 4350
- eps_diluted: 9688
- finance_lease_liabilities: 2623
- goodwill: 6422
- gross_profit: 6467
- impairments: 7968
- income_tax: 11450
- intangibles: 5811
- interest_expense: 10912
- interest_income: 2005
- inventory: 5889
- loan_loss_allowance: 1261
- loans: 1911
- long_term_investments: 2047
- loss_reserves: 277
- lt_debt_current: 4923
- lt_debt_noncurrent: 5379
- net_income: 14589
- net_income_incl_nci: 8316
- net_income_parent: 14455
- net_interest_income: 3206
- operating_cash_flow: 14468
- operating_income: 11823
- operating_leases: 6230
- payments_for_intangibles: 3013
- pension_funded_status: 723
- premiums_earned: 248
- pretax_income: 11523
- rd_expense: 5364
- receivables: 8108
- retained_earnings: 12686
- revenue: 12051
- sga_expense: 4511
- shares_diluted: 12569
- shares_outstanding: 11476
- short_term_borrowings: 2841
- short_term_investments: 3689
- stock_comp: 10979
- tier1_capital_ratio: 554
- total_assets: 13657
- total_debt: 9977
- total_equity: 13241
- total_equity_incl_nci: 5828
- total_equity_parent: 13052
- total_liabilities: 12195

## Tag resolved anywhere in the filing history

The older count, under a name that says what it measures. A company that tagged a line
in 2012 and stopped is counted here and not above.

- acquisition_cost_amort: 244
- acquisitions: 6216
- buybacks: 6472
- capex: 11431
- capitalized_software: 1224
- cash: 14106
- cash_and_short_term_investments: 1095
- claims_incurred: 256
- commercial_paper: 345
- credit_loss_provision: 1630
- current_assets: 12055
- current_liabilities: 12020
- d_and_a: 12146
- debt_current: 5926
- debt_current_total: 1648
- debt_due_1y: 5208
- debt_due_2y: 5256
- debt_due_3y: 5099
- deposits: 1818
- dividends_paid: 4638
- eps_diluted: 10601
- finance_lease_liabilities: 2947
- goodwill: 7037
- gross_profit: 6980
- impairments: 8500
- income_tax: 11922
- intangibles: 6452
- interest_expense: 11443
- interest_income: 2232
- inventory: 6557
- loan_loss_allowance: 1412
- loans: 2146
- long_term_investments: 2551
- loss_reserves: 295
- lt_debt_current: 5413
- lt_debt_noncurrent: 5902
- net_income: 14609
- net_income_incl_nci: 9365
- net_income_parent: 14517
- net_interest_income: 3766
- operating_cash_flow: 14514
- operating_income: 12068
- operating_leases: 7127
- payments_for_intangibles: 3431
- pension_funded_status: 783
- premiums_earned: 256
- pretax_income: 11923
- rd_expense: 5549
- receivables: 9140
- retained_earnings: 13598
- revenue: 12458
- sga_expense: 4852
- shares_diluted: 13211
- shares_outstanding: 13614
- short_term_borrowings: 3674
- short_term_investments: 4276
- stock_comp: 11347
- tier1_capital_ratio: 576
- total_assets: 14555
- total_debt: 10070
- total_equity: 14147
- total_equity_incl_nci: 6494
- total_equity_parent: 13946
- total_liabilities: 13050

## Self-check: four quarters sum to the fiscal year (revenue, net income, operating cash flow, capex)

- ok: 13212
- off (one or more items miss by >3%): 159
- n/a (no fiscal year with four quarters on file): 1250

Readers treat an `off` company, or one whose latest quarter is more than 150 days old (a 10-K may lawfully take 90 days; anything older means the structured feed is behind the filing), as unmeasured on its quarterly metrics.

## Share counts (added 8 Sep 2026)

- diluted count on file: 9229
- basic count only: 325
- cover-page count only: 650
- none (multi-class filers tag by class; companyfacts drops dimensioned facts): 968
- **invalid (a share count of zero or less somewhere in the file): 903**

A reader does not drop a name on a per-share test it cannot run; `shares` in the manifest says which case applies.

## Share scale (added 9 Sep 2026)

- consistent: 11209
- **suspect: 2557** (`scale` — a diluted count more than fifty times its own outstanding count, or less than a fiftieth; `levels` — the quarterly series steps between levels more than once, so no per-share figure spans it)
- no share data at all: 855

`share_scale` says whether a company's share counts can all be true at once. It is not a reason to drop a name — it says the per-share metrics for that company are unmeasured. Both the flag and `shares` are in the manifest, so a reader need not open 7,411 company files to screen on them.

## Items added 8 Sep 2026

`current_assets`, `current_liabilities` (current ratio); `operating_leases` (beside `total_debt`; the gate treatment is a rule decision); `receivables`, `inventory`, `total_liabilities` (working-capital quality); `acquisitions`, `goodwill`, `intangibles`, `impairments`; `rd_expense`, `sga_expense`; `pension_funded_status`; `debt_due_1y/2y/3y`; bank items `net_interest_income`, `interest_income`, `deposits`, `loans`, `credit_loss_provision`, `loan_loss_allowance`, `tier1_capital_ratio` (thin — tagged by regulatory entity, which companyfacts drops); insurer items `premiums_earned`, `claims_incurred`, `acquisition_cost_amort`, `loss_reserves`. Segment revenue and per-class share data are dimensioned facts and cannot come from this file; the business briefs carry segments in words. Coverage per item is listed above — an item with low coverage is a tag most filers do not use, not a bug.

## Items added 23 Sep 2026

`short_term_investments`, `long_term_investments`, `cash_and_short_term_investments` (net cash beyond `cash`); `lt_debt_current`, `debt_current_total`, `short_term_borrowings`, `commercial_paper`, `finance_lease_liabilities` (the pieces `total_debt` is now built from, never counting one twice — `total_debt_basis` `components_exceed_tagged` marks a tagged total that was short of its own pieces, kept as `total_debt_tagged`); `capitalized_software` and `payments_for_intangibles` (their own fields, not in `capex`); per company `splits`, and per row `shares_diluted_filled` / `_source` / `_filed` and `shares_diluted_adj` (on the newest filing's basis). No existing key changed meaning; every as-filed value is untouched.
- rows where the pieces exceeded the tagged total: 530 companies (latest annual row)
- companies with at least one split found in their own share counts: 2518

## Stale-name fallback

- companies whose companyfacts quarterly series was behind their own filings: 105
- of those, patched from the filing's own XBRL this run: 63 (cap 600 filings)

A quarterly row carrying `"source": "filing"` was derived from the filing's own XBRL instance,
through the same tag map, picking rules and year-to-date differencing as every other row. A row
with no `source` came from the SEC's bulk companyfacts file. Only quarters missing from
companyfacts are added; the prior-year comparatives a filing also carries are left alone.
