# P12. The Board Deliberation Wedge

**Working title:** Silicon Counterfactuals: Measuring the Discretionary Component of Corporate Capital Allocation
**Opened:** 2026-08-19
**Causal state, declared:** rung 3 measurement in Part A, rung 1 assignment in Part B. The paper states this in the abstract and never blurs the two.
**ID note:** the number P12 is provisional. Confirm against `MASTER_EXECUTION_BOARD.md` in the main Projects registry before the folder is created locally, since that registry is not visible from this machine.

---

## 1. The question

Boards observe an information set and produce a decision. Some of that decision is what any careful reader of the same documents would have concluded. The rest is discretion: private information, agency, persuasion inside the room, or error.

**Q:** How large is the discretionary component of corporate capital allocation decisions, does it predict ex-post value destruction, and does it widen when the board loses financial expertise?

This is the question the report's proposal was reaching for. The report asked whether LLM agents can replicate board decisions. Replication accuracy is a property of the model. The wedge between the benchmark and the decision is a property of the firm, and only the second one is an economic object.

## 2. Why the report's version does not survive a referee

1. "Validating simulated board decisions against historical M&A announcements" produces a fit statistic. It licenses "replicates" and nothing stronger. The standard calls this rung 3 wearing rung 1 clothes, and it is the desk reject.
2. Every frontier model in 2026 already knows how the 2015 deals turned out. Without a chronological firewall the headline is contaminated, and Glasserman and Lin, and Sarkar and Vafa, have already put that objection in print for a referee to cite.
3. The CS literature is ahead on the replication question. CEO-Bench, EnterpriseArena and FinBoardBench (2026) already benchmark agents on corporate resource allocation, and Garcia (2025) already tested agent behavior against human trading microdata and found systematic divergence.

The redesign keeps the agentic machinery, changes what it is for, and takes the identification from an assignment mechanism instead of from the simulation.

## 3. Hypotheses

- **H1 (measurement).** A chronologically bounded silicon board produces a capital-allocation recommendation that correlates with observable expected-investment benchmarks (analyst consensus capex, q-model predicted investment, CFO survey direction) at rho above 0.35. If it does not, the instrument measures nothing and the project stops.
- **H2 (affirmative headline).** The wedge, defined as realized decision minus silicon benchmark, predicts ex-post outcomes: lower announcement-window CAR, lower 3-year operating performance, higher subsequent divestiture probability.
- **H3 (assignment).** The wedge widens after the sudden death of a financially expert independent director, relative to the same firm before, and relative to firms losing a non-expert director.
- **H3c (contrast cell, two-sided design).** Sudden deaths of non-expert directors move the wedge by a magnitude the design can distinguish from the expert case. This cell is the paper's own falsification test, not a footnote.

## 4. Clock audit (do this before anything else, per rule 1)

| Object | Clock the design needs | Clock the data tick | Resolution |
|---|---|---|---|
| Decision event | announcement date | SDC / Capital IQ announcement date | native, usable |
| Information set fed to agents | strictly pre-announcement, document-dated | EDGAR acceptance timestamp, call datetime | filter on acceptance timestamp, not period end |
| Silicon benchmark | one draw per event | model call, deterministic seed and temperature 0 | fixed, logged |
| Realized capex program | quarter | Compustat quarterly, restatement drift | use point-in-time Compustat; if unavailable, restrict to announcement-level M&A outcomes and say so |
| Board composition | director-event date | BoardEx appointment and departure dates, annual snapshots | deaths dated from obituaries and 8-K, never from the annual snapshot |
| Director death | exact date | press and 8-K filings | hand-verified, one row per event with source URL and date |
| Outcomes (CAR) | daily | CRSP daily | native |
| Outcomes (ROA, divestiture) | annual | Compustat annual | native |

**Verdict:** no coarse-to-fine merge in the core design. The one hazard is Compustat restatement drift feeding the agent restated numbers that the board never saw. Mitigation: point-in-time Compustat, or restrict agent-visible financials to numbers appearing in filings dated before the event.

## 5. Design

### Part A: build the instrument

The silicon board is four agents with fixed roles (CEO, CFO, lead independent director, dissenting director) and a fixed deliberation protocol: independent initial positions, two rounds of exchange, a recorded vote, and a written rationale. Held constant across all firms and all events. The output is a scalar recommendation on the decision at hand (proceed or not, and a recommended size), plus the rationale text for the interpretability exhibit.

Three properties make it a measurement instrument rather than a demo:

1. **Chronological firewall.** Models with a knowledge cutoff at least 24 months before the median event date. ChronoBERT and ChronoGPT (He, Lv, Manela, Wu 2025) are the reference implementation, with the instruction-tuned variant for the deliberation protocol. Every agent-visible document carries a date stamp, and the loader refuses any document dated on or after the event.
2. **Contamination probe.** Before any result, run a recall probe on a random 200 events: ask the firewalled model directly what happened to the firm after the event date and score whether it knows. Report the rate. A masked arm replaces firm names, tickers and distinctive numbers with pseudonyms and re-runs the whole pipeline; the paper reports both arms in the main tables, not the appendix.
3. **Determinism.** Temperature 0, fixed seeds, model version pinned and hashed, full prompt and response logs written to `code/logs/` with the model hash on every row. Nothing is regenerated silently.

**Wedge definition.** Wedge = realized decision minus silicon benchmark, standardized within event type and year. Positive means the board did more than the information set supported.

### Part B: the assignment mechanism

**Sudden deaths of independent directors** (the Nguyen and Nielsen design). Deaths are unanticipated, they change board composition without the firm choosing the timing, and they split cleanly into financial-expert and non-expert cases by the SEC audit-committee financial-expert definition and by career history.

- Estimator: Callaway and Sant'Anna as primary, with stacked twins.
- Overlays: Sun and Abraham, and the imputation estimator.
- Rambachan and Roth bounds on the headline event study, reported as a figure, not a sentence.
- Interaction pre-trends for the expert-versus-non-expert interaction. A failed pre-path demotes the interaction regardless of the post-period estimate.
- Randomization inference on death dates, since the treated count is small.
- Placebos: pseudo-time (shift each death 24 months earlier), never-plausible outcome (wedge on a decision made before the director joined), sign-flip cell (deaths of directors who had already announced retirement).

## 6. Gates, thresholds set before counting

**G1. Event supply (2 days).** Count decision events with a fully pre-dated information set assemblable from EDGAR and transcripts.
PASS at 500 events. RELAX to a single-sector design at 300. KILL below 150.

**G2. Contamination (2 days).** Recall-probe accuracy on post-event outcomes with the firewalled model.
PASS below 10 percent. RELAX to 20 percent with the masked arm promoted to primary. KILL above 20 percent, and the agentic program ends in this form.

**G3. Treated supply (1 day).** Sudden deaths of independent directors with 3 pre-period and 3 post-period firm-years and at least one decision event on each side.
PASS at 120 treated firms. RELAX at 80. KILL below 50, and Part B is replaced by the P13 regulatory design.

**G4. Instrument validity (1 day, runs after G1).** Correlation of the silicon benchmark with analyst consensus capex, q-model predicted investment, and the direction of the Jha, Qian, Weber and Yang investment score on the overlapping sample.
PASS at rho above 0.35 against at least two of the three. RELAX at 0.25. KILL below 0.20, because a benchmark that agrees with nothing observable is not a benchmark.

## 7. Kill criteria, pre-committed

- G2 fails: the paper is dead in this form. Do not patch with prompt engineering, and do not switch to a newer model, since a newer model has a later cutoff and is worse on this axis.
- G4 fails: the wedge is a model artifact. Publish nothing. The salvage is a methods note on contamination measurement, and that goes to a data-science venue, not a finance journal.
- H3 estimated with a pre-trend that Rambachan and Roth bounds cannot survive at the smallest non-trivial relative magnitude: Part B is demoted to a correlational section and the paper is re-routed one tier down, with the abstract rewritten to lead with H2.
- H2 and H3 both come back statistically indistinguishable from zero: the project is shelved. It does not become a paper about a method that did not find anything. The pipeline's null policy forbids that headline, and the design does not carry a bounded-fact claim worth stating on its own.

## 8. Exhibit blueprint (8 main tables, 3 figures)

- **Figure 1 (the identity figure).** Realized decision against silicon benchmark, binned scatter with the 45-degree line. The vertical distance is the wedge. A reader understands the paper from this figure alone.
- **Figure 2.** Event-study path of the wedge around expert-director deaths, Callaway and Sant'Anna point estimates with Rambachan and Roth bounds overlaid.
- **Figure 3.** Contamination probe: recall accuracy by years between model cutoff and event date, named and masked arms.
- **Table 1.** Sample construction and summary statistics.
- **Table 2.** Instrument validation against analyst consensus, q-model, and the investment-score benchmark.
- **Table 3.** Contamination probe and the masked-arm replication of the headline.
- **Table 4.** Wedge predicts ex-post outcomes: CAR, 3-year ROA, divestiture hazard.
- **Table 5.** Headline. Expert-director death on the wedge, Callaway and Sant'Anna with stacked twins.
- **Table 6.** Contrast cell: non-expert deaths, plus interaction pre-trends.
- **Table 7.** Placebos: pseudo-time, randomization inference, never-plausible outcome, sign-flip cell.
- **Table 8.** Robustness: Sun and Abraham, imputation, matrix completion, alternative model families, alternative wedge standardization.

All tables booktabs via the esttab template with self-contained notes. All figures grayscale-safe vector, no in-figure titles. Every number in the manuscript arrives through `numbers.tex`. Nothing is hand-typed.

## 9. Contribution sentence and the three named papers

Draft contribution sentence, no "also":
"We measure the discretionary component of corporate capital allocation by differencing realized decisions against a chronologically firewalled silicon benchmark, and we show that this wedge widens when boards lose financial expertise."

Positioned against exactly three papers:
1. **Jha, Qian, Weber, Yang**, *ChatGPT and Corporate Policies*. They extract a forward-looking investment signal from managerial language. We difference against a counterfactual decision rather than extracting a signal, and our object of interest is the residual they treat as noise.
2. **Horton (2023)**, *Homo Silicus*. He asks whether simulated agents reproduce human behavior. We take the divergence as the measurement, and we do not require the agents to be human-like for the wedge to be well defined.
3. **Nguyen and Nielsen**, sudden director deaths. They price the director. We price the deliberation the director was part of.

## 10. Five referee objections, pre-answered

1. *The LLM knows the future.* Table 3 and Figure 3. Firewalled models, dated document loader, recall probe, masked arm as a full replication.
2. *The benchmark is arbitrary; a different model gives a different wedge.* Table 2 for external validation, Table 8 for three alternative model families, and the pinned model hash in the replication package.
3. *This is prediction dressed as causal inference.* The abstract declares the two-part structure. Part A claims measurement and nothing more. Part B takes identification from death timing, not from the model.
4. *Sudden deaths are rare and the sample is small.* Randomization inference is the record, not the cluster-robust standard error, and G3 sets the floor before the count.
5. *Boards know things the documents do not contain, so the wedge is private information, not agency.* This is the strongest objection and it gets its own table. The contrast cell answers it: private information should not move systematically with the loss of a financially expert director, while the agency interpretation predicts exactly that.

## 11. Deploy pipeline (one ordered sequence, no week tables)

```
01_build_event_universe.py      inputs: SDC/CapIQ, Compustat  -> data/derived/events.parquet
02_assemble_information_sets.py inputs: EDGAR, transcripts     -> data/derived/infosets/  (date-filtered)
03_run_contamination_probe.py   inputs: infosets sample        -> output/tables/t3_probe.tex   [GATE G2]
04_run_silicon_board.py         inputs: infosets               -> data/derived/benchmark.parquet, code/logs/
05_build_wedge.py               inputs: benchmark, events      -> data/derived/wedge.parquet
06_validate_instrument.py       inputs: wedge, IBES, Compustat -> output/tables/t2_validation.tex [GATE G4]
07_build_death_file.py          inputs: BoardEx, 8-K, press    -> data/derived/deaths.parquet    [GATE G3]
08_estimate_partA.py            inputs: wedge                  -> t4, f1
09_estimate_partB_did.py        inputs: wedge, deaths          -> t5, t6, f2
10_placebos.py                                                 -> t7
11_robustness.py                                               -> t8
12_make_numbers_tex.py                                         -> manuscript/numbers.tex
```

Every script header states purpose, inputs, outputs, and dependencies. Every executed step appends a dated line to the progress log in section 13. Every headline result is reproduced by a second implementation (Stata primary, Python pyfixest mirror) before it is trusted.

## 12. Shared assets to register

Declare consumption in `DATA_EXECUTION_PLAN.md` before first use, with logged mtime and hash, and never rebuild a dataset another project owns:
- market-index cache (returns and factors)
- treatment-assignment files (this project adds one: `deaths.parquet`, and this project owns it)
- insider firm-month panel, if the private-information robustness cell is run

New owner script created by this project: `07_build_death_file.py` owns `deaths.parquet`. Any other project consuming it imports, and does not rebuild.

## 13. Progress log

- 2026-08-19: plan opened. Novelty sweep completed and filed at `../../01_NOVELTY_SWEEP_2026-08-19.md`. Design changed from the source report's replication framing to the wedge framing. Gates and kill criteria set. No data touched yet.
