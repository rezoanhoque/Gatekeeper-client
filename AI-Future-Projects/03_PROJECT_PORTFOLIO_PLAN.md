# Project Portfolio Plan: what to build, in what order

**Prepared:** 2026-08-19
**Decision rule:** deployment runs as one continuous ordered sequence. No week tables. One submission per week when the queue has something ready. Coauthor items are same-day notifications, never gates.

---

## The portfolio in one paragraph

Build three papers off this report, not ten. The flagship is the redesigned Topic 1, which carries the highest ceiling and the highest execution risk, so it goes first and its gates run early enough that failing them costs two weeks rather than two quarters. Running beside it is a fast regulatory event study that shares the same intellectual territory and needs almost no infrastructure, which means the portfolio produces a submittable paper even if the flagship dies at its contamination gate. The third is a bank tail-risk audit that runs on expertise already in the pipeline and has the shortest distance between gate and draft. Everything else in the report is either a robustness layer inside these three, or it is parked with a written reason.

---

## Build order and the reasoning behind it

### Build 1: P12, the Board Deliberation Wedge (flagship, ceiling RFS)

Goes first because its kill gate is cheap and early. G2, the contamination probe, costs two days and decides whether any agentic paper is possible at all with the models available. Discovering that in week 1 is worth more than any other information in this portfolio, because a G2 failure kills the entire agentic direction and redirects effort into P13 and P14 immediately.

The redesign matters more than the execution. The report proposed asking whether LLM agents replicate board decisions. That question is a model property, the CS field is a year ahead on it, and the answer would not license a single causal verb. The redesign makes the divergence itself the measurement, and takes identification from sudden director deaths. Full plan in `Projects/P12_SiliconBoardWedge/00_ACTION_PLAN.md`.

### Build 2: P13, the SEC predictive-data-analytics rule (fast win, ceiling JFI)

Goes second because it is the only clean rung 1 assignment mechanism anywhere in this topic space and because it costs one afternoon to gate. A rule proposed on 2023-08-09 and withdrawn on 2025-06-12 gives two events with opposite predicted signs on the same exposed population. That structure carries its own falsification test, and it is the identification fallback if P12 fails G3. Full plan in `Projects/P13_PDA_RuleEvent/00_ACTION_PLAN.md`.

### Build 3: P14, bank tail-risk coverage (steady, ceiling JFQA)

Goes third because it has no dependency on the other two and can absorb time whenever a gate on P12 is blocking. It runs on bank-risk ground already covered in the pipeline, and its one real hazard, a quarterly-to-daily merge, is resolved in the plan before any data work. Full plan in `Projects/P14_ConformalBankVaR/00_ACTION_PLAN.md`.

---

## What the other seven proposals become

| Proposal | Disposition |
|---|---|
| P1 multimodal analyst attention | Fourth build, gated on audio access. If the audio gate passes at 300 calls, promote it above P14, because it is the strongest fit to existing analyst-attention work and it can consume the broker-exit assignment file already in the registry. If the gate fails, the transcript-plus-tables version stays available and drops one tier. |
| P6 DML on R&D subsidies | Fifth build, after substituting state R&D credit variation for the Subsidy Tracker and IRS data the report assumes. The substitution converts it from a rung 2 correlational design to a rung 1 statutory design, which is a promotion worth the rewrite. |
| P10 supply-chain GNN | Sixth, reframed away from spread prediction and toward network-distance dose response around identified disruptions. |
| P8 LLM footnote anomaly discovery | Reframe to a single accounting construct with a measurement-regime change date, or park. As a discovery machine it walks into Novy-Marx and Velikov. |
| P9 deep matrix completion | Not a paper. Becomes the third estimator in the robustness stack of P12 and P6. |
| P4 Mamba macro-finance | Killed as framed. Usable only as one baseline inside another paper. |
| P3 fiduciary RLHF, P7 federated GNN | Parked with written reasons in `02_TOPIC_DOSSIER.md`. Revisit only if a data partnership appears. |

---

## How these connect to work already in the pipeline

Four connections are worth making explicit, because reusing a built asset is worth more than a new idea:

1. **Broker exits** are an assignment mechanism already built and already understood. They are the identification half of the multimodal analyst-attention paper, and that pairing turns a rung 3 measurement project into a rung 2 design at no data cost.
2. **The insider firm-month panel** is the natural robustness cell for P12's hardest referee objection, which is that the wedge captures private information rather than discretion. If insider trading around the decision does not line up with the wedge, the private-information reading weakens.
3. **The market-index cache** is consumed by P13 and P14 for abnormal-return benchmarks. Import with logged mtime and hash. Do not rebuild.
4. **Bank risk work already done** is the reason P14 has the shortest gate-to-draft distance in the portfolio.

These references are written from the shared-asset list in the pipeline standard. The actual registry is not visible from this machine, so verify each asset exists and matches its contract before the first import, and record deviations to the owner in writing.

---

## Standing risks across the whole agenda

1. **Contamination is the field-level risk.** Every LLM-based finance paper written from now on will be refereed against the chronological-consistency standard set by ChronoBERT and ChronoGPT. Designing for it costs little at the start and cannot be retrofitted.
2. **Speed of the CS field.** The agentic literature publishes in weeks. Any paper whose contribution is "we built an agent that does X" will be scooped. Any paper whose contribution is "here is an economic quantity, measured with an agent, moved by an assignment mechanism" will not, because that is not what the CS field is racing on.
3. **The generated-report problem.** The source report contains four citation errors and at least two data sources that do not exist in the form described. Treat it as an idea generator. Every citation gets opened and confirmed before it enters a manuscript, and this rule is now recorded in the sweep file.
4. **Over-breadth.** Ten proposals is a market-year of work and none of it finished. Three builds with pre-committed kill criteria is a portfolio. The kill criteria are the point, and honoring them is what the pipeline already does.
