# Awesome X12 835 & 837 Samples (Zero-PHI Healthcare EDI Test Corpus)

> **Remit835** ([remit835.com](https://remit835.com)) is a browser-local EDI 835 and 837 reconciliation, downcoding, and underpayment recovery workbench for US medical billing companies and small clinics. All files run in browser RAM with zero ePHI uploaded and no BAA required.

A curated, **100% synthetic, zero-PHI** collection of **24 real-world healthcare EDI test files** (`X12 835 005010X221A1`, `837P 005010X222A1`, `837I 005010X223A2`, `837D 005010X224A2`, PM submitted-claims CSV, Bank Statement CSV, and BAI2) designed for testing EDI parsers, revenue cycle management (RCM) audit pipelines, and underpayment / downcoding detection engines.

- **Try any file locally right now (0 bytes uploaded):** Drag any `.835`, `.837`, `.csv`, or `.bai2` file from this repository into [app.remit835.com](https://app.remit835.com) or launch the [Live Closed-Loop Demo](https://app.remit835.com/?demo=1).
- **Zero PHI Guarantee:** Every patient name (`SAMPLE, AVERY`, `TESTCASE, JORDAN`, `MOCKWELL, FINLEY`), member ID, NPI (`1999999984`), TIN (`990000001`), payer ID, and trace number is 100% fabricated. Safe for CI pipelines, public bug reports, documentation, and LLM benchmarks.
- **License:** [CC0 1.0 Universal (Public Domain)](./LICENSE) — use freely in commercial or open-source test suites. Attribution back to [remit835.com](https://remit835.com) is appreciated.

---

## Core Reconciliation Math Tested

Every balanced 835 file in this corpus satisfies three penny-exact integer-cent invariants:

- **Service-line tie-out:** `SVC02 − ΣCAS(line) = SVC03`
- **Claim tie-out:** `CLP03 − ΣCAS(claim + lines) = CLP04`
- **Payment / EFT deposit tie-out:** `BPR02 = Σ(CLP04) − Σ(PLB)` *(positive `PLB` amounts reduce the deposit; negative `PLB` amounts such as `L6` prompt-pay interest increase the deposit)*

Machine-readable expected totals and assertions are included in [`manifest.json`](./manifest.json).

---

## Complete Scenario Matrix (24 Files)

### 1. X12 835 Electronic Remittance Advice (`835/`, 18 files)

| File | Scenario | `BPR02` | `ΣCLP04` | `ΣPLB` | Balanced | What It Tests |
|---|---|---:|---:|---:|:---:|---|
| [`835/01_clean_commercial_ach.835`](./835/01_clean_commercial_ach.835) | Clean commercial ACH payment | `$277.70` | `$277.70` | `$0.00` | ✅ | Standard multi-claim ACH tie-out (`BPR02 = ΣCLP04`) |
| [`835/02_medicare_sequestration_co253.835`](./835/02_medicare_sequestration_co253.835) | Medicare Part B + 2% `CO-253` | `$100.56` | `$100.56` | `$0.00` | ✅ | 20% `PR-2` coinsurance + `CO-253` sequestration (must NOT flag as underpayment) |
| [`835/03_algorithmic_downcoding_99214_to_99213_svc06.835`](./835/03_algorithmic_downcoding_99214_to_99213_svc06.835) | Algorithmic E/M downcoding (`99214 → 99213`) | `$62.00` | `$62.00` | `$0.00` | ✅ | `SVC06=HC:99214` paid as `SVC01=HC:99213` + `CARC 186` + `N22`, marked "Paid" |
| [`835/04_silent_downcoding_837_only_99215_to_99214.835`](./835/04_silent_downcoding_837_only_99215_to_99214.835) | Silent downcoding without `SVC06` (`99215 → 99214`) | `$98.00` | `$98.00` | `$0.00` | ✅ | Payer omits `SVC06`; only caught by matching against `837/01_submitted_claims_837P.837` |
| [`835/05_psychotherapy_downcoding_90837_to_90834.835`](./835/05_psychotherapy_downcoding_90837_to_90834.835) | Behavioral health downcoding (`90837 → 90834`) | `$78.00` | `$78.00` | `$0.00` | ✅ | 60-min psychotherapy downcoded to 45-min (`SVC06` vs `SVC01` + `CARC 186`) |
| [`835/06_co45_full_line_zero_pay.835`](./835/06_co45_full_line_zero_pay.835) | Full-line `CO-45` zero-pay | `$0.00` | `$0.00` | `$0.00` | ✅ | Entire charge written off as `CO-45` with `$0.00` paid (contract/credentialing error) |
| [`835/07_silent_underpayment_statistical_outlier.835`](./835/07_silent_underpayment_statistical_outlier.835) | Zero-config statistical underpayment | `$1,079.50` | `$1,079.50` | `$0.00` | ✅ | 8 baseline lines (`$142.50` allowed) + 2 low outliers (`$121.00`, `$118.50`) |
| [`835/08_plb_takeback_missing_fcn_and_wo.835`](./835/08_plb_takeback_missing_fcn_and_wo.835) | PLB takebacks (`WO` + missing-FCN `FB`) | `$154.40` | `$225.00` | `$70.60` | ✅ | Traced `PLB*WO` (`$45.60`) + untraceable `PLB*FB` (`$25.00` missing FCN) |
| [`835/09_plb_past_lookback_window_dispute.835`](./835/09_plb_past_lookback_window_dispute.835) | PLB recoupment past 12-month lookback | `$34.00` | `$98.00` | `$64.00` | ✅ | Fiscal period `2024-12-31` (>365 days before payment) triggers lookback dispute |
| [`835/10_plb_interest_l6_and_negative_credit.835`](./835/10_plb_interest_l6_and_negative_credit.835) | Negative `PLB*L6` prompt-pay interest | `$110.40` | `$98.00` | `-$12.40` | ✅ | Tests PLB sign inversion (`BPR02 = $98.00 − (-$12.40) = $110.40`) |
| [`835/11_reversal_and_reissue_clp02_22.835`](./835/11_reversal_and_reissue_clp02_22.835) | Claim reversal (`CLP02=22`) + reissue (`CLP02=1`) | `$14.00` | `$14.00` | `$0.00` | ✅ | Negative reversal paired with corrected reissue for net `+$14.00` |
| [`835/12_cob_forwarded_secondary_clp02_19_nm1_tt.835`](./835/12_cob_forwarded_secondary_clp02_19_nm1_tt.835) | COB forwarded to secondary (`CLP02=19`) | `$100.56` | `$100.56` | `$0.00` | ✅ | `NM1*TT` crossover carrier + `MOA` `MA18` remark for secondary follow-up |
| [`835/13_denials_co16_n290_m76_ma130.835`](./835/13_denials_co16_n290_m76_ma130.835) | Fix & rebill denials (`CO-16` + RARCs) | `$0.00` | `$0.00` | `$0.00` | ✅ | CAQH CORE Scenario 1 (`N290`, `M76`, `MA130` unprocessable — rebill, do not appeal) |
| [`835/14_denials_co197_co50_co97_co151.835`](./835/14_denials_co197_co50_co97_co151.835) | Appealable denials & partial denial | `$110.00` | `$110.00` | `$0.00` | ✅ | `CO-197+N54`, `CO-50+N115`, `CO-97+M15`, and partial denial `CO-151+N640` |
| [`835/15_denial_co29_timely_filing.835`](./835/15_denial_co29_timely_filing.835) | Timely filing expiration (`CO-29`) | `$0.00` | `$0.00` | `$0.00` | ✅ | Appealable only with `999`/`277CA` clearinghouse acceptance proof |
| [`835/16_envelope_defect_se01_off_by_one.835`](./835/16_envelope_defect_se01_off_by_one.835) | Envelope defect: `SE01` off by +1 | `$72.44` | `$72.44` | `$0.00` | ✅ | Non-blocking warning test — tolerant parsers must still reconcile amounts |
| [`835/17_envelope_defect_missing_bpr_bank_fields.835`](./835/17_envelope_defect_missing_bpr_bank_fields.835) | Envelope defect: missing `BPR12–BPR15` | `$78.00` | `$78.00` | `$0.00` | ✅ | ACH payment omitting optional receiver bank routing/account fields |
| [`835/18_multi_st_batch_and_out_of_balance_test.835`](./835/18_multi_st_batch_and_out_of_balance_test.835) | Multi-`ST` batch + intentional `$10.00` imbalance | `$150.00` | `$160.00` | `$0.00` | ❌ | `ST 0001` balanced + `ST 0002` intentionally `-$10.00` out of balance |

### 2. X12 837 Claim Submissions (`837/`, 3 files)

| File | Version | Scenario |
|---|---|---|
| [`837/01_submitted_claims_837P.837`](./837/01_submitted_claims_837P.837) | `005010X222A1` | Professional `837P` batch matching `835/01` & `835/04` (exposes silent `99215 → 99214` downcode) + 4 unpaid **Ghost A/R** claims (1 past timely filing) |
| [`837/02_institutional_837I.837`](./837/02_institutional_837I.837) | `005010X223A2` | Institutional `837I` replacement claim (`CLM05` bill type `137`, `SV2` revenue codes `0450`/`0250`, `DTP*434` span, `REF*F8` original ICN) |
| [`837/03_dental_837D.837`](./837/03_dental_837D.837) | `005010X224A2` | Dental `837D` claim (`SV3` CDT codes `D2740`/`D1110`, `TOO` tooth `#14`) |

### 3. Companion Reconciliation Files (`companion/`, 3 files)

| File | Format | Scenario |
|---|---|---|
| [`companion/pm_submitted_claims_simplepractice_style.csv`](./companion/pm_submitted_claims_simplepractice_style.csv) | CSV | Practice Management submitted-claims export for testing `PM CSV ↔ 835` matching without raw `837` files |
| [`companion/bank_deposits_statement.csv`](./companion/bank_deposits_statement.csv) | CSV | Bank statement matching `835/01`, `835/02`, and `835/08` by `TRN02` & `BPR02` + 1 orphan `$412.50` bank EFT deposit |
| [`companion/bank_deposits_sample.bai2`](./companion/bank_deposits_sample.bai2) | BAI2 | Standard BAI2 bank file (`01/02/03/16/49/98/99`) matching 3 EFT deposits by `TRN02` |

---

## Useful Free References (Zero PHI)

- [Interactive Browser-Local 835/837 Workbench](https://app.remit835.com/?demo=1) — Drop any file from this repo to inspect tie-out math, CARC/RARC explanations, PHI redaction, and 6-tab Excel export.
- [369 CARC & 1,112 RARC Denial Code Playbook](https://remit835.com/denial-codes) — Plain-English meanings, CAQH CORE scenarios, payer comparison tables, and appeal letter starters.
- [X12 835 Key Fields & 837P↔835 Matching Keys Cheat Sheets (CC BY 4.0 CSV)](https://remit835.com/docs)
- [Sourced US Payer Timely Filing & Appeal Deadlines](https://remit835.com/benchmarks/payer-appeal-deadlines)
