# P14. Distribution-free coverage in bank tail risk

**Working title:** When Coverage Fails: Distribution-Free Prediction Intervals for Bank Tail Risk Across Three Crises
**Opened:** 2026-08-19
**Causal state, declared:** rung 3, measurement and audit. The paper makes no causal claim and says so in the abstract.
**Role in the portfolio:** the second build, running on the bank-risk expertise already in the pipeline.

---

## 1. Question

Split conformal prediction promises finite-sample coverage under exchangeability. Bank returns are not exchangeable, and the failure of exchangeability concentrates in volatility clusters, which is precisely when a capital buffer has to hold. 

**Q:** How much coverage does a distribution-free interval actually deliver for bank tail risk during stress, how much of the shortfall does adaptive conformal inference recover, and how do both compare against the parametric intervals that regulatory practice relies on?

The affirmative headline is a measured recovery magnitude, not a statement that a method fails.

## 2. The clock trap, and how this plan avoids it

The source report pairs daily Value-at-Risk claims with FR Y-9C data. Y-9C is quarterly. A daily bank-level tail bound cannot be validated against a quarterly regulatory report, and attempting it is the coarse-to-fine merge the pipeline standard already has a recorded lesson about.

**Resolution, declared before any build:** the outcome clock is daily and market-based. Y-9C variables enter only as a quarterly conditioning state, lagged by the actual filing lag rather than the quarter end, and held as a step function between filings. Any specification that requires a Y-9C variable to move within the quarter is out of scope.

| Object | Clock needed | Data clock | Handling |
|---|---|---|---|
| Return and exceedance outcomes | daily | CRSP daily | native |
| Coverage evaluation windows | daily, in rolling blocks | derived | native |
| Balance sheet state | quarterly | FR Y-9C, filed with lag | step function, lagged by filing date |
| Crisis episodes | dated windows | 2007-2009, 2020, 2023 | hand-dated, sources logged |

## 3. Design

- Estimators: split conformal, adaptive conformal inference, and a parametric baseline (normal and Student-t GARCH) in the same table.
- Evaluation: realized coverage against nominal, unconditional and conditional, by episode and by bank size category.
- Size categories are a regulatory threshold, so the 50 billion and 100 billion dollar supervisory thresholds enter as a discontinuity cell and give the paper a rung 1 contrast at the margin, which lifts it above a pure audit.
- Two placebos: pseudo-time episodes drawn from calm periods matched on length, and a randomization-inference permutation of episode labels.

## 4. Gate (one afternoon)

Count listed bank holding companies with continuous daily CRSP returns and matched Y-9C filings, 2001 through 2025.
**PASS at 250 institutions. RELAX at 150, with the discontinuity cell dropped. KILL below 80.**

## 5. Kill criteria

- Fewer than 80 institutions with continuous coverage: shelve, since coverage evaluation needs the cross-section.
- Adaptive conformal recovers a coverage shortfall the design cannot distinguish from the split-conformal shortfall at 80 percent power: the paper has no affirmative headline and is not written. Do not headline the shortfall alone.

## 6. Exhibits (6 tables, 3 figures)

- Figure 1: nominal against realized coverage, by method, across the full sample and each episode.
- Figure 2: coverage over time with crisis windows shaded.
- Figure 3: coverage by size category around the supervisory threshold.
- Tables 1 to 6: sample, method comparison, episode breakdown, size-category discontinuity, placebos, robustness to score function and window length.

## 7. Routing

Realistic home: *Journal of Financial Stability*, *Journal of Banking and Finance*, or JFQA. Submit first to RCFS. Central bank and supervisory working-paper series are a legitimate parallel audience for this one, and a presentation there before submission is worth more than a workshop.

## 8. Progress log

- 2026-08-19: plan opened. Clock trap identified and resolved before any data work.
