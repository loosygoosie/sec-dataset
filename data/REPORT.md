# SEC dataset build — 2026-12-20T11:48:06Z

- filers scanned: 21063
- companies published: 14624
- of those, no longer filing (`active: false`): 7445
- tickers in map: 10331

A filer is published while it has filed within 15 years and marked
`active` while it has filed within 3. The second window was the first
until 15 Sep 2026, so a company that was acquired or failed left the dataset entirely and
every universe assembled from this file knew in advance who would survive. Inactive filers
carry no `sic` — the events build keeps 400 days and has already pruned them.

## Coverage by line item (companies carrying a value in a published annual row)

The question a consumer asks. A field can resolve a tag and still carry no figure in any
of the eight years this file publishes — see the tag count below, and NOTES §18.

- acquisition_cost_amort: 220
- acquisitions: 5651
- buybacks: 5947
- capex: 11051
- capitalized_software: 1059
- cash: 13159
- cash_and_short_term_investments: 915
- claims_incurred: 244
- commercial_paper: 293
- credit_loss_provision: 1445
- current_assets: 11162
- current_liabilities: 11119
- d_and_a: 11900
- debt_current: 5341
- debt_current_total: 1407
- debt_due_1y: 4694
- debt_due_2y: 4730
- debt_due_3y: 4593
- deposits: 1497
- dividends_paid: 4349
- eps_diluted: 9688
- finance_lease_liabilities: 2623
- goodwill: 6423
- gross_profit: 6467
- impairments: 7968
- income_tax: 11450
- intangibles: 5814
- interest_expense: 10911
- interest_income: 2005
- inventory: 5889
- loan_loss_allowance: 1261
- loans: 1910
- long_term_investments: 2048
- loss_reserves: 277
- lt_debt_current: 4923
- lt_debt_noncurrent: 5380
- net_income: 14592
- net_income_incl_nci: 8319
- net_income_parent: 14459
- net_interest_income: 3207
- operating_cash_flow: 14471
- operating_income: 11826
- operating_leases: 6230
- payments_for_intangibles: 3013
- pension_funded_status: 723
- premiums_earned: 248
- pretax_income: 11524
- rd_expense: 5364
- receivables: 8111
- retained_earnings: 12690
- revenue: 12052
- sga_expense: 4511
- shares_diluted: 12570
- shares_outstanding: 11478
- short_term_borrowings: 2842
- short_term_investments: 3691
- stock_comp: 10980
- tier1_capital_ratio: 554
- total_assets: 13660
- total_debt: 9978
- total_equity: 13244
- total_equity_incl_nci: 5828
- total_equity_parent: 13056
- total_liabilities: 12198

## Tag resolved anywhere in the filing history

The older count, under a name that says what it measures. A company that tagged a line
in 2012 and stopped is counted here and not above.

- acquisition_cost_amort: 244
- acquisitions: 6216
- buybacks: 6471
- capex: 11431
- capitalized_software: 1225
- cash: 14109
- cash_and_short_term_investments: 1095
- claims_incurred: 256
- commercial_paper: 345
- credit_loss_provision: 1629
- current_assets: 12060
- current_liabilities: 12025
- d_and_a: 12147
- debt_current: 5926
- debt_current_total: 1648
- debt_due_1y: 5209
- debt_due_2y: 5257
- debt_due_3y: 5100
- deposits: 1817
- dividends_paid: 4638
- eps_diluted: 10604
- finance_lease_liabilities: 2947
- goodwill: 7039
- gross_profit: 6981
- impairments: 8500
- income_tax: 11922
- intangibles: 6456
- interest_expense: 11443
- interest_income: 2232
- inventory: 6557
- loan_loss_allowance: 1412
- loans: 2145
- long_term_investments: 2551
- loss_reserves: 295
- lt_debt_current: 5413
- lt_debt_noncurrent: 5903
- net_income: 14612
- net_income_incl_nci: 9369
- net_income_parent: 14521
- net_interest_income: 3766
- operating_cash_flow: 14517
- operating_income: 12071
- operating_leases: 7127
- payments_for_intangibles: 3431
- pension_funded_status: 783
- premiums_earned: 256
- pretax_income: 11924
- rd_expense: 5549
- receivables: 9143
- retained_earnings: 13602
- revenue: 12460
- sga_expense: 4852
- shares_diluted: 13213
- shares_outstanding: 13616
- short_term_borrowings: 3676
- short_term_investments: 4277
- stock_comp: 11348
- tier1_capital_ratio: 576
- total_assets: 14558
- total_debt: 10071
- total_equity: 14150
- total_equity_incl_nci: 6494
- total_equity_parent: 13950
- total_liabilities: 13053

## Self-check: four quarters sum to the fiscal year (revenue, net income, operating cash flow, capex)

- ok: 13212
- off (one or more items miss by >3%): 159
- n/a (no fiscal year with four quarters on file): 1253

Readers treat an `off` company, or one whose latest quarter is more than 150 days old (a 10-K may lawfully take 90 days; anything older means the structured feed is behind the filing), as unmeasured on its quarterly metrics.

## Share counts (added 8 Sep 2026)

- diluted count on file: 9229
- basic count only: 326
- cover-page count only: 649
- none (multi-class filers tag by class; companyfacts drops dimensioned facts): 968
- **invalid (a share count of zero or less somewhere in the file): 903**

A reader does not drop a name on a per-share test it cannot run; `shares` in the manifest says which case applies.

## Share scale (added 9 Sep 2026)

- consistent: 11208
- **suspect: 2560** (`scale` — a diluted count more than fifty times its own outstanding count, or less than a fiftieth; `levels` — the quarterly series steps between levels more than once, so no per-share figure spans it)
- no share data at all: 856

`share_scale` says whether a company's share counts can all be true at once. It is not a reason to drop a name — it says the per-share metrics for that company are unmeasured. Both the flag and `shares` are in the manifest, so a reader need not open 7,411 company files to screen on them.

## Items added 8 Sep 2026

`current_assets`, `current_liabilities` (current ratio); `operating_leases` (beside `total_debt`; the gate treatment is a rule decision); `receivables`, `inventory`, `total_liabilities` (working-capital quality); `acquisitions`, `goodwill`, `intangibles`, `impairments`; `rd_expense`, `sga_expense`; `pension_funded_status`; `debt_due_1y/2y/3y`; bank items `net_interest_income`, `interest_income`, `deposits`, `loans`, `credit_loss_provision`, `loan_loss_allowance`, `tier1_capital_ratio` (thin — tagged by regulatory entity, which companyfacts drops); insurer items `premiums_earned`, `claims_incurred`, `acquisition_cost_amort`, `loss_reserves`. Segment revenue and per-class share data are dimensioned facts and cannot come from this file; the business briefs carry segments in words. Coverage per item is listed above — an item with low coverage is a tag most filers do not use, not a bug.

## Items added 23 Sep 2026

`short_term_investments`, `long_term_investments`, `cash_and_short_term_investments` (net cash beyond `cash`); `lt_debt_current`, `debt_current_total`, `short_term_borrowings`, `commercial_paper`, `finance_lease_liabilities` (the pieces `total_debt` is now built from, never counting one twice — `total_debt_basis` `components_exceed_tagged` marks a tagged total that was short of its own pieces, kept as `total_debt_tagged`); `capitalized_software` and `payments_for_intangibles` (their own fields, not in `capex`); per company `splits`, and per row `shares_diluted_filled` / `_source` / `_filed` and `shares_diluted_adj` (on the newest filing's basis). No existing key changed meaning; every as-filed value is untouched.
- rows where the pieces exceeded the tagged total: 530 companies (latest annual row)
- companies with at least one split found in their own share counts: 2519

## Stale-name fallback

- companies whose companyfacts quarterly series was behind their own filings: 110
- of those, patched from the filing's own XBRL this run: 69 (cap 600 filings)

A quarterly row carrying `"source": "filing"` was derived from the filing's own XBRL instance,
through the same tag map, picking rules and year-to-date differencing as every other row. A row
with no `source` came from the SEC's bulk companyfacts file. Only quarters missing from
companyfacts are added; the prior-year comparatives a filing also carries are left alone.
