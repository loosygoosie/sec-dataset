# SEC dataset build — 2026-11-29T15:15:08Z

- filers scanned: 20629
- companies published: 14612
- of those, no longer filing (`active: false`): 7426
- tickers in map: 10400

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
- buybacks: 5941
- capex: 11048
- capitalized_software: 1057
- cash: 13149
- cash_and_short_term_investments: 915
- claims_incurred: 244
- commercial_paper: 293
- credit_loss_provision: 1445
- current_assets: 11153
- current_liabilities: 11111
- d_and_a: 11895
- debt_current: 5340
- debt_current_total: 1407
- debt_due_1y: 4692
- debt_due_2y: 4729
- debt_due_3y: 4592
- deposits: 1497
- dividends_paid: 4349
- eps_diluted: 9685
- finance_lease_liabilities: 2622
- goodwill: 6419
- gross_profit: 6465
- impairments: 7967
- income_tax: 11445
- intangibles: 5808
- interest_expense: 10910
- interest_income: 2003
- inventory: 5888
- loan_loss_allowance: 1259
- loans: 1910
- long_term_investments: 2045
- loss_reserves: 277
- lt_debt_current: 4922
- lt_debt_noncurrent: 5379
- net_income: 14581
- net_income_incl_nci: 8313
- net_income_parent: 14448
- net_interest_income: 3205
- operating_cash_flow: 14463
- operating_income: 11819
- operating_leases: 6226
- payments_for_intangibles: 3011
- pension_funded_status: 723
- premiums_earned: 248
- pretax_income: 11518
- rd_expense: 5363
- receivables: 8106
- retained_earnings: 12680
- revenue: 12044
- sga_expense: 4509
- shares_diluted: 12566
- shares_outstanding: 11470
- short_term_borrowings: 2840
- short_term_investments: 3686
- stock_comp: 10976
- tier1_capital_ratio: 553
- total_assets: 13650
- total_debt: 9974
- total_equity: 13234
- total_equity_incl_nci: 5825
- total_equity_parent: 13047
- total_liabilities: 12186

## Tag resolved anywhere in the filing history

The older count, under a name that says what it measures. A company that tagged a line
in 2012 and stopped is counted here and not above.

- acquisition_cost_amort: 244
- acquisitions: 6217
- buybacks: 6466
- capex: 11428
- capitalized_software: 1224
- cash: 14099
- cash_and_short_term_investments: 1095
- claims_incurred: 255
- commercial_paper: 345
- credit_loss_provision: 1629
- current_assets: 12050
- current_liabilities: 12015
- d_and_a: 12142
- debt_current: 5925
- debt_current_total: 1647
- debt_due_1y: 5207
- debt_due_2y: 5256
- debt_due_3y: 5099
- deposits: 1817
- dividends_paid: 4637
- eps_diluted: 10597
- finance_lease_liabilities: 2946
- goodwill: 7035
- gross_profit: 6978
- impairments: 8496
- income_tax: 11917
- intangibles: 6450
- interest_expense: 11439
- interest_income: 2230
- inventory: 6555
- loan_loss_allowance: 1409
- loans: 2145
- long_term_investments: 2548
- loss_reserves: 295
- lt_debt_current: 5412
- lt_debt_noncurrent: 5902
- net_income: 14601
- net_income_incl_nci: 9361
- net_income_parent: 14510
- net_interest_income: 3765
- operating_cash_flow: 14507
- operating_income: 12064
- operating_leases: 7121
- payments_for_intangibles: 3429
- pension_funded_status: 783
- premiums_earned: 256
- pretax_income: 11918
- rd_expense: 5546
- receivables: 9138
- retained_earnings: 13591
- revenue: 12452
- sga_expense: 4849
- shares_diluted: 13207
- shares_outstanding: 13604
- short_term_borrowings: 3671
- short_term_investments: 4273
- stock_comp: 11344
- tier1_capital_ratio: 575
- total_assets: 14548
- total_debt: 10065
- total_equity: 14140
- total_equity_incl_nci: 6491
- total_equity_parent: 13941
- total_liabilities: 13041

## Self-check: four quarters sum to the fiscal year (revenue, net income, operating cash flow, capex)

- ok: 13211
- off (one or more items miss by >3%): 158
- n/a (no fiscal year with four quarters on file): 1243

Readers treat an `off` company, or one whose latest quarter is more than 150 days old (a 10-K may lawfully take 90 days; anything older means the structured feed is behind the filing), as unmeasured on its quarterly metrics.

## Share counts (added 8 Sep 2026)

- diluted count on file: 9225
- basic count only: 325
- cover-page count only: 649
- none (multi-class filers tag by class; companyfacts drops dimensioned facts): 966
- **invalid (a share count of zero or less somewhere in the file): 901**

A reader does not drop a name on a per-share test it cannot run; `shares` in the manifest says which case applies.

## Share scale (added 9 Sep 2026)

- consistent: 11205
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
