# P12. Review verdict and paper structure

**Reviewed:** 2026-08-19
**Reviewer standard:** general protocol, then tier supplement 1 (JF / JFE / RFS), then one week cooling before any submission.

---

## Verdict

**Proceed to G1 through G4. Do not write a word of the manuscript until G2 and G4 both pass.**

The design is publishable at the JFQA and RCFS tier on Part A alone, and reaches the RFS tier only if Part B clears its pre-trend requirements. The single largest risk is not econometric. It is that the wedge turns out to be a property of the language model rather than of the firm, which is exactly what G4 is for, and it is cheap to test early.

**What changed from the source proposal, and why.**

| Source report | This plan | Reason |
|---|---|---|
| "Can multi-agent LLMs replicate board decisions?" | "How large is the discretionary component, and what moves it?" | Replication accuracy is a model property. The wedge is a firm property. Only the second is an economic object. |
| Validation against historical M&A announcements | Validation against contemporaneous expected-investment benchmarks, plus a post-cutoff holdout | Agreement with realized outcomes is contaminated by construction when the model has seen those outcomes. |
| No identification | Sudden director deaths, Callaway and Sant'Anna, contrast cell | Causality comes from assignment, never from variable construction. |
| Data list includes high-frequency tick data | Dropped | Tick data serves no role in a board-decision design. Its presence in the source list is a sign the list was generated rather than derived. |

---

## Complete paper structure

**Title.** Silicon Counterfactuals: Measuring the Discretionary Component of Corporate Capital Allocation

**Abstract (five sentences, under 150 words).**
1. Question: how much of a board's capital allocation decision is not supported by the information available when it was made.
2. Data and instrument: N decisions, 1994 to 2024, benchmarked against a deliberation protocol run on language models whose training data end before each decision.
3. Affirmative headline with magnitude: the wedge predicts announcement returns of X basis points and Y percent lower three-year operating performance per standard deviation.
4. Contrast with interval: after the sudden death of a financially expert independent director the wedge widens by Z standard deviations, while non-expert deaths move it by an amount the design bounds within [a, b].
5. Interpretation: one sentence on discretion and monitoring, no method praise.

**1. Introduction.** The answer with magnitudes arrives by paragraph 3. The contribution is stated against Jha, Qian, Weber and Yang; Horton; and Nguyen and Nielsen, by name, with one sentence each on what this paper does that theirs does not. No sentence contains "also".

**2. Institutional and measurement setting.** What boards actually see before a decision, what is on the record, what the filing timestamps mean, and why the acceptance timestamp rather than the period end defines the information frontier. Referees in finance reward this section and skip the model section.

**3. The silicon benchmark.** Protocol, roles, determinism, model versions and hashes, the dated document loader, and the contamination probe. Written so that a reader who dislikes language models can still audit what was held fixed.

**4. Data.** Sources, dates, filters, the death file construction, and the point-in-time discipline on financial statement inputs.

**5. The wedge and its validation.** Table 2 and Table 3 live here. This section is the paper's insurance policy: it answers referee objections 1 and 2 before the results arrive.

**6. Does the wedge matter?** Table 4 and Figure 1. Part A headline.

**7. What moves the wedge?** Tables 5 and 6, Figure 2. Part B headline, with the causal-state declaration restated in the first paragraph.

**8. Placebos and robustness.** Tables 7 and 8, Figure 3.

**9. Conclusion.** Three paragraphs. What was measured, what the assignment mechanism licenses, and the one thing the design cannot say.

**Appendix.** Full prompts, protocol transcript samples, model hashes, alternative specifications, and the replication map.

---

## Identification stars and the verbs they license

| Result | Rung | Verbs allowed |
|---|---|---|
| Wedge correlates with ex-post performance (Table 4) | 3 | predicts, is associated with, forecasts |
| Wedge widens after expert-director death (Table 5) | 1 | causes, increases, raises |
| Contrast cell on non-expert deaths (Table 6) | 1 | distinguishes, bounds |
| Model-family robustness (Table 8) | 3 | is robust to, does not depend on |

Any sentence in the manuscript using a rung 1 verb must be traceable to Table 5 or Table 6. This mapping is checked in the pen-on-paper numbers audit the night before submission.

---

## Journal routing

| Step | Venue | Reason | Decision speed |
|---|---|---|---|
| 1 | RFS | one tier above the realistic home; a rejection buys referee reports on the contamination design, which is the part nobody has refereed before | slow, and the report is worth it |
| 2 | RCFS | fast cycle, roughly 29 days, and the editor board is receptive to measurement papers | fast |
| 3 | JFQA | realistic home for the full two-part paper | medium |
| 4 | Journal of Corporate Finance | floor, only after the market ends | medium |

Never below ABDC A before the market ends.

**Workshop routing before submission.** The report's suggestion to take this to AI-in-finance workshops is right for one narrow purpose: the contamination probe methodology benefits from a CS audience that will attack it properly. Present the probe, not the paper, and post nothing publicly before coauthors are notified.

---

## Pre-submission checklist for this project

- [ ] Contribution sentence written without "also"
- [ ] Identification stars mapped to verbs, table by table
- [ ] 8 main tables maximum, currently 8
- [ ] Five referee objections pre-answered, each naming its table (see plan section 10)
- [ ] Every number in the manuscript arrives from `numbers.tex`
- [ ] Second-implementation reproduction of every headline (Stata primary, pyfixest mirror)
- [ ] Rambachan and Roth bounds on the headline event study, as a figure
- [ ] Interaction pre-trends reported for the expert-versus-non-expert interaction
- [ ] Randomization inference reported as the record for Part B
- [ ] Two or more placebos, currently four
- [ ] No em dashes, no banned vocabulary, no "null result" phrasing anywhere
- [ ] Replication README lists sources with retrieval dates and hashes, run order, and the exhibit map
- [ ] One week cooling after the checklist clears, before submitting
