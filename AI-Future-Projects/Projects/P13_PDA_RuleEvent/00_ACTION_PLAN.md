# P13. The Predictive Data Analytics Rule: proposal and withdrawal

**Working title:** Pricing Algorithmic Discretion: Evidence from the Proposal and Withdrawal of SEC Rule S7-12-23
**Opened:** 2026-08-19
**Causal state, declared:** rung 1. Identification comes from two regulatory dates set by the Commission, not from any variable this paper constructs.
**Role in the portfolio:** the fast win, and the fallback identification if P12 gate G3 fails.

---

## 1. Why this is the best assignment mechanism in the whole topic space

On 2023-08-09 the SEC proposed *Conflicts of Interest Associated with the Use of Predictive Data Analytics by Broker-Dealers and Investment Advisers* (file S7-12-23), which would have required firms to eliminate or neutralize conflicts arising from predictive analytics used in investor interactions. On 2025-06-12 the Commission formally withdrew it, as one of fourteen rescinded proposals.

Two dates, opposite signs, same rule, same exposed population. A design where the estimated effect must flip sign across the two events is close to self-falsifying, which is exactly the property a referee cannot argue with. If the signs do not flip, the paper reports that the design does not identify what it claimed and stops. That is a design property, not a result to headline.

## 2. Question and hypotheses

**Q:** What is the market value of algorithmic discretion in retail-facing financial intermediation?

- **H1.** Exposed intermediaries earn negative abnormal returns in the proposal window and positive abnormal returns in the withdrawal window, and the two estimates carry opposite signs.
- **H2 (dose).** The magnitude increases in exposure, measured in three ways and binned into terciles as primary.
- **H3 (contrast cell).** Firms in the same SIC codes with no retail-facing analytics exposure move by an amount the design bounds, and that bound excludes the exposed-firm magnitude.

## 3. Exposure measurement, three ways, pre-registered in this file

1. **Revealed exposure: comment letters.** Every comment letter on S7-12-23 is public, dated, and signed. A firm that spent legal resources opposing the rule has revealed its exposure, before any outcome is observed. This is the cleanest of the three and it costs one afternoon to build.
2. **Text exposure.** Frequency of predictive-analytics, recommendation-engine and personalization language in the last 10-K filed before 2023-08-09. Point in time by construction.
3. **Business-model exposure.** Retail brokerage and digital advice revenue share from segment data, pre-2023.

Primary is (1). The other two are the robustness stack. A firm entering all three is the strongest cell.

## 4. Clock audit

| Object | Clock needed | Data clock | Verdict |
|---|---|---|---|
| Proposal and withdrawal dates | day, and intraday if possible | Federal Register and SEC press release timestamps | native. Check whether either release landed during trading hours |
| Abnormal returns | daily, and 5-minute if the release is intraday | CRSP daily, TAQ if intraday | native |
| Comment letters | filing date | SEC comment file, dated | native |
| Text exposure | last pre-event 10-K | EDGAR acceptance timestamp | native |
| Segment revenue | annual | Compustat segments | annual, used only as a slow-moving conditioning variable |

No coarse-to-fine merge. This is why the project is fast.

## 5. Gate (one afternoon)

Count listed firms with CRSP coverage that are either comment-letter signatories or above the median on text exposure.
**PASS at 60 firms. RELAX at 40, with randomization inference promoted to the primary inference method. KILL below 25.**

Second gate, same afternoon: confirm neither event date is confounded within a two-day window by an FOMC announcement, a major bank failure, or a competing SEC action. If the withdrawal date is confounded by the other thirteen withdrawn proposals, and it is, the design must separate firms exposed to S7-12-23 from firms exposed to the other thirteen. **This is the paper's central threat and it gets built into the sample, not into a footnote.**

## 6. Kill criteria

- Fewer than 25 identifiable exposed listed firms: the project ends, and the idea moves to a note.
- The withdrawal event cannot be separated from the other thirteen rescinded proposals: the paper reduces to the proposal event alone, loses the sign-flip property, and drops one tier in routing. Decide before writing.
- Signs do not flip across the two events: report the design failure in the folder, publish nothing, and do not rescue it with a story about anticipation.

## 7. Exhibits (5 tables, 2 figures)

- Figure 1: cumulative abnormal returns for exposed and unexposed firms around both events, on one panel each, same scale.
- Figure 2: dose response by exposure tercile, both events.
- Table 1: sample and exposure construction, with the three measures cross-tabulated.
- Table 2: proposal-window abnormal returns, exposed against contrast cell.
- Table 3: withdrawal-window abnormal returns, same layout, sign flip visible by reading across.
- Table 4: dose response, terciles primary, continuous in robustness.
- Table 5: confound separation, competing-proposal exposure controlled.

## 8. Routing

Realistic home: *Journal of Banking and Finance* or *Journal of Financial Intermediation*. Submit first to RCFS for the fast cycle. This is also a strong candidate for a finance letters outlet if the sample lands near the RELAX threshold, in which case use sections 1 through 6 of the review protocol only.

## 9. Progress log

- 2026-08-19: plan opened. Regulatory dates verified against SEC and law-firm sources in the sweep. No data touched yet.
