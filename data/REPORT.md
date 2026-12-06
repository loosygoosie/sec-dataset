# SEC dataset build — 2026-12-06T15:22:43Z

- filers scanned: 20641
- companies published: 14611
- of those, no longer filing (`active: false`): 7434
- tickers in map: 10341

A filer is published while it has filed within 15 years and marked
`active` while it has filed within 3. The second window was the first
until 15 Sep 2026, so a company that was acquired or failed left the dataset entirely and
every universe assembled from this file knew in advance who would survive. Inactive filers
carry no `sic` — the events build keeps 400 days and has already pruned them.

## Coverage by line item (companies carrying a value in a published annual row)

The question a consumer asks. A field can resolve a tag and still carry no figure in any
of the eight years this file publishes — see the tag count below, and NOTES §18.

- acquisition_cost_amort: 220
- acquisitions: 5650
- buybacks: 5941
- capex: 11047
- capitalized_software: 1057
- cash: 13148
- cash_and_short_term_investments: 915
- claims_incurred: 244
- commercial_paper: 293
- credit_loss_provision: 1445
- current_assets: 11152
- current_liabilities: 11110
- d_and_a: 11894
- debt_current: 5341
- debt_current_total: 1407
- debt_due_1y: 4692
- debt_due_2y: 4729
- debt_due_3y: 4592
- deposits: 1497
- dividends_paid: 4349
- eps_diluted: 9684
- finance_lease_liabilities: 2622
- goodwill: 6419
- gross_profit: 6465
- impairments: 7967
- income_tax: 11444
- intangibles: 5810
- interest_expense: 10909
- interest_income: 2003
- inventory: 5887
- loan_loss_allowance: 1259
- loans: 1910
- long_term_investments: 2045
- loss_reserves: 277
- lt_debt_current: 4923
- lt_debt_noncurrent: 5379
- net_income: 14580
- net_income_incl_nci: 8313
- net_income_parent: 14447
- net_interest_income: 3206
- operating_cash_flow: 14462
- operating_income: 11819
- operating_leases: 6226
- payments_for_intangibles: 3011
- pension_funded_status: 723
- premiums_earned: 248
- pretax_income: 11518
- rd_expense: 5362
- receivables: 8105
- retained_earnings: 12679
- revenue: 12044
- sga_expense: 4509
- shares_diluted: 12565
- shares_outstanding: 11469
- short_term_borrowings: 2840
- short_term_investments: 3687
- stock_comp: 10975
- tier1_capital_ratio: 553
- total_assets: 13649
- total_debt: 9974
- total_equity: 13233
- total_equity_incl_nci: 5824
- total_equity_parent: 13046
- total_liabilities: 12187

## Tag resolved anywhere in the filing history

The older count, under a name that says what it measures. A company that tagged a line
in 2012 and stopped is counted here and not above.

- acquisition_cost_amort: 244
- acquisitions: 6216
- buybacks: 6465
- capex: 11427
- capitalized_software: 1224
- cash: 14098
- cash_and_short_term_investments: 1095
- claims_incurred: 256
- commercial_paper: 345
- credit_loss_provision: 1629
- current_assets: 12049
- current_liabilities: 12014
- d_and_a: 12141
- debt_current: 5926
- debt_current_total: 1648
- debt_due_1y: 5207
- debt_due_2y: 5256
- debt_due_3y: 5099
- deposits: 1817
- dividends_paid: 4637
- eps_diluted: 10596
- finance_lease_liabilities: 2946
- goodwill: 7034
- gross_profit: 6977
- impairments: 8497
- income_tax: 11916
- intangibles: 6451
- interest_expense: 11438
- interest_income: 2230
- inventory: 6554
- loan_loss_allowance: 1409
- loans: 2145
- long_term_investments: 2548
- loss_reserves: 295
- lt_debt_current: 5413
- lt_debt_noncurrent: 5902
- net_income: 14600
- net_income_incl_nci: 9361
- net_income_parent: 14509
- net_interest_income: 3766
- operating_cash_flow: 14506
- operating_income: 12063
- operating_leases: 7121
- payments_for_intangibles: 3429
- pension_funded_status: 783
- premiums_earned: 256
- pretax_income: 11918
- rd_expense: 5546
- receivables: 9137
- retained_earnings: 13590
- revenue: 12451
- sga_expense: 4849
- shares_diluted: 13206
- shares_outstanding: 13604
- short_term_borrowings: 3672
- short_term_investments: 4274
- stock_comp: 11343
- tier1_capital_ratio: 575
- total_assets: 14547
- total_debt: 10066
- total_equity: 14139
- total_equity_incl_nci: 6490
- total_equity_parent: 13940
- total_liabilities: 13042

## Self-check: four quarters sum to the fiscal year (revenue, net income, operating cash flow, capex)

- ok: 13210
- off (one or more items miss by >3%): 158
- n/a (no fiscal year with four quarters on file): 1243

Readers treat an `off` company, or one whose latest quarter is more than 150 days old (a 10-K may lawfully take 90 days; anything older means the structured feed is behind the filing), as unmeasured on its quarterly metrics.

## Share counts (added 8 Sep 2026)

- diluted count on file: 9224
- basic count only: 325
- cover-page count only: 649
- none (multi-class filers tag by class; companyfacts drops dimensioned facts): 966
- **invalid (a share count of zero or less somewhere in the file): 901**

A reader does not drop a name on a per-share test it cannot run; `shares` in the manifest says which case applies.

## Share scale (added 9 Sep 2026)

- consistent: 11204
- **suspect: 2556** (`scale` — a diluted count more than fifty times its own outstanding count, or less than a fiftieth; `levels` — the quarterly series steps between levels more than once, so no per-share figure spans it)
- no share data at all: 851

`share_scale` says whether a company's share counts can all be true at once. It is not a reason to drop a name — it says the per-share metrics for that company are unmeasured. Both the flag and `shares` are in the manifest, so a reader need not open 7,411 company files to screen on them.

## Items added 8 Sep 2026

`current_assets`, `current_liabilities` (current ratio); `operating_leases` (beside `total_debt`; the gate treatment is a rule decision); `receivables`, `inventory`, `total_liabilities` (working-capital quality); `acquisitions`, `goodwill`, `intangibles`, `impairments`; `rd_expense`, `sga_expense`; `pension_funded_status`; `debt_due_1y/2y/3y`; bank items `net_interest_income`, `interest_income`, `deposits`, `loans`, `credit_loss_provision`, `loan_loss_allowance`, `tier1_capital_ratio` (thin — tagged by regulatory entity, which companyfacts drops); insurer items `premiums_earned`, `claims_incurred`, `acquisition_cost_amort`, `loss_reserves`. Segment revenue and per-class share data are dimensioned facts and cannot come from this file; the business briefs carry segments in words. Coverage per item is listed above — an item with low coverage is a tag most filers do not use, not a bug.

## Items added 23 Sep 2026

`short_term_investments`, `long_term_investments`, `cash_and_short_term_investments` (net cash beyond `cash`); `lt_debt_current`, `debt_current_total`, `short_term_borrowings`, `commercial_paper`, `finance_lease_liabilities` (the pieces `total_debt` is now built from, never counting one twice — `total_debt_basis` `components_exceed_tagged` marks a tagged total that was short of its own pieces, kept as `total_debt_tagged`); `capitalized_software` and `payments_for_intangibles` (their own fields, not in `capex`); per company `splits`, and per row `shares_diluted_filled` / `_source` / `_filed` and `shares_diluted_adj` (on the newest filing's basis). No existing key changed meaning; every as-filed value is untouched.
- rows where the pieces exceeded the tagged total: 530 companies (latest annual row)
- companies with at least one split found in their own share counts: 2517

## Stale-name fallback

- companies whose companyfacts quarterly series was behind their own filings: 106
- of those, patched from the filing's own XBRL this run: 62 (cap 600 filings)

A quarterly row carrying `"source": "filing"` was derived from the filing's own XBRL instance,
through the same tag map, picking rules and year-to-date differencing as every other row. A row
with no `source` came from the SEC's bulk companyfacts file. Only quarters missing from
companyfacts are added; the prior-year comparatives a filing also carries are left alone.
