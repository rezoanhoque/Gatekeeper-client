# Topic Dossier: the ten proposals under the pipeline standard

**Prepared:** 2026-08-19
**Inputs:** `00_sources/frontier_topics_report.pdf`, `00_sources/frontier_finance_ml_topics.xlsx`, `00_sources/ai_ml_llm_finance_papers.xlsx`
**Evidence base:** `01_NOVELTY_SWEEP_2026-08-19.md`

Every proposal below is scored on the four things that decide whether a paper survives a top-tier referee, in the order they kill projects:

1. **Clock.** What clock does the design need, and what clock does each dataset tick? A design that needs a finer clock than its data provides is dead before it starts. This is the lesson already recorded in the pipeline standard from the Subsidy Tracker case, where the data are year-only.
2. **Causal state.** Which rung does the paper sit on? Rung 1 is an assignment mechanism (statutes, courts, reforms, deaths, thresholds, size categories). Rung 2 is an event or exposure design with pre-trends and placebos. Rung 3 is measurement, prediction, or audit. All three publish. A rung 3 paper wearing rung 1 clothes is the desk reject.
3. **Crowdedness against the real denominator.** arXiv and CS proceedings, not finance-journal counts.
4. **Gate.** One afternoon of counting, with a numeric threshold written before the count.

---

## Ranking

| Rank | Proposal | Verdict | Realistic home | Gate cost |
|---|---|---|---|---|
| 1 | **P2 Agentic boards** (your pick) | **BUILD, after redesign** | JFQA / RCFS, submit first to RFS | 2 days |
| 2 | **P5 Conformal bank stress testing** | **BUILD** | JFQA / Journal of Financial Stability, submit first to RCFS | 1 afternoon |
| 3 | **P1 Multimodal analyst attention** | **BUILD, contingent on the audio gate** | JFQA / RoF, submit first to RFS | 1 afternoon |
| 4 | **P6 DML on R&D subsidies** | **BUILD, after data substitution** | JCF / JBF, submit first to JFQA | 1 afternoon |
| 5 | **P10 Supply-chain GNN and credit spreads** | **REFRAME then build** | JBF / JFQA | 1 day |
| 6 | **P8 LLM anomaly discovery** | **REFRAME hard, or park** | JFQA at best | 1 afternoon |
| 7 | **P9 Deep matrix completion event studies** | **PARK as a paper, ADOPT as a robustness layer** | not a standalone | n/a |
| 8 | **P4 Mamba macro-finance** | **KILL as framed** | n/a | n/a |
| 9 | **P3 Fiduciary RLHF** | **PARK until a data partner exists** | JFDS / Quantitative Finance | n/a |
| 10 | **P7 Federated GNN cross-bank** | **KILL for the finance market** | IEEE / fintech venue only | n/a |

A new entry that the report does not contain sits at rank 2.5 and is described in `03_PROJECT_PORTFOLIO_PLAN.md`: the SEC predictive-data-analytics proposal and withdrawal pair, which is the only clean rung 1 assignment mechanism anywhere in this topic space.

---

## P2. Agentic boards: simulating capital allocation and M&A via multi-agent LLMs

**Your pick. Build it, and not in the form the report describes.**

**Causal state as written:** rung 3 (measurement and audit) presented with rung 1 vocabulary. The proposal says "validating simulated board decisions against historical M&A announcements." Agreement between a simulation and history is a fit statistic. It licenses the verb "replicates," never the verb "causes," and never "explains." The report's phrasing would draw the desk reject described in the standard.

**Clock audit.** This is where the proposal as written fails first.

| Object | Clock it needs | Clock the data tick |
|---|---|---|
| Board decision | meeting date | not observed; DEF 14A gives meeting dates for shareholder votes only |
| Capital expenditure | quarter | Compustat quarterly, with restatement drift |
| M&A decision | announcement date and time | SDC / Capital IQ announcement date, usually clean |
| Board composition | director-year | BoardEx annual snapshots, appointment and resignation dates available but lagged |
| Information set the agent may see | daily, strictly point in time | this is the hard one, see below |

The killing detail is the last row. A model asked in 2026 to act as a board deciding on a 2015 acquisition already knows whether the deal happened and how it performed. Every headline number in a naive version of this paper is contaminated. Glasserman and Lin, and Sarkar and Vafa, both document the bias; He, Lv, Manela and Wu built the fix. Any version of this project that does not run on chronologically bounded models plus a post-cutoff holdout is unpublishable, and worse, is unpublishable in a way that a referee at RFS will spot in the first reading.

**Crowdedness, corrected.** The report's "very wide open" is a finance-journal count. Against the real denominator: Garcia (SSRN 5901742, Dec 2025) already validates LLM agent trading against human microdata patterns and reports systematic failure; CEO-Bench, EnterpriseArena and FinBoardBench (all 2026 arXiv) already benchmark agents on corporate resource-allocation tasks. The "can agents replicate decisions" question has roughly twelve months of life left, and the people racing for it publish in weeks.

**What is actually open.** Not the simulation. The *wedge*. Nobody has used a chronologically firewalled silicon decision-maker as a measurement instrument for the gap between what the information set at date t supported and what the board actually did, and then attached that wedge to an assignment mechanism that moves governance. That is the paper. It is developed in full in `Projects/P1_SiliconBoardWedge/00_ACTION_PLAN.md`.

**Gate (2 days, thresholds set now).**
- G1: at least 500 firm-deal observations where a pre-announcement information set can be assembled entirely from documents dated before the announcement. PASS at 500, RELAX to a single-industry design at 300, KILL below 150.
- G2: chronologically bounded model available with a knowledge cutoff at least 24 months before the median event date, and a measured contamination rate below 10 percent on a name-masked recall probe. PASS below 10 percent, RELAX to 20 percent with masking, KILL above 20 percent.
- G3: at least 120 treated firms under the chosen assignment mechanism with usable pre-periods. PASS at 120, RELAX at 80, KILL below 50.

**Kill criteria, pre-committed.** Fail G2 and the entire agentic program is dead in this form, and the fallback is the rung 1 regulatory paper at rank 2.5, not a patched version of this one.

**Routing.** Realistic home JFQA or RCFS. Submit one tier above, to RFS, because the cost of a fast rejection is a free referee report and RCFS turns around in about 29 days.

---

## P5. Conformal prediction for bank stress testing and dynamic VaR

**Build. This is the highest ratio of publishable output to execution risk in the whole list, and it sits on your existing bank-risk expertise.**

**Causal state:** rung 3, declared honestly as measurement and audit. That is fine and it publishes, provided the paper never claims that conformal coverage causes anything.

**Clock audit.** The report's data list hides a coarse-to-fine merge. FR Y-9C is quarterly. The VaR and expected-shortfall claims it wants to make are daily. You cannot validate a daily bank-level tail bound against quarterly regulatory reports. Two clean resolutions, pick one and declare it:

- Daily market-based risk measures for listed bank holding companies, with Y-9C variables entering only as quarterly conditioning state (step function, lagged by the actual filing lag, not the quarter end).
- A quarterly-clock design where the outcome itself is quarterly, for example realized quarterly loss exceedances against the coverage the model promised.

The first is the better paper. The second is the safer one.

**The real contribution.** Not "conformal prediction applied to banks." The exchangeability assumption that split conformal needs is violated by exactly the thing bank risk cares about, which is volatility clustering and crisis-period dependence. The paper worth writing measures how badly coverage degrades precisely when it matters, quantifies it across the 2008, 2020, and 2023 episodes, and shows what adaptive conformal inference recovers. That is a finding regulators can use, and it is stated affirmatively rather than as a statement about a method failing.

**Gate (one afternoon).** Count listed BHCs with continuous daily returns and matched Y-9C filings across 2001-2025. PASS at 250 institutions, RELAX at 150, KILL below 80.

**Routing.** Realistic home JFQA, Journal of Financial Stability, or Journal of Banking and Finance. Submit first to RCFS.

---

## P1. Multimodal analyst attention: earnings-call audio, filings, and charts

**Build, and the whole project lives or dies on one gate you can run this week.**

**Causal state:** rung 3 as written. It becomes a rung 2 paper the moment you attach it to your existing broker-exit assignment file, which is the reason this proposal ranks above P6 despite harder data.

**Clock audit.** Clean, and this is the proposal with the best clock in the whole report. Call audio is timestamped to the minute. I/B/E/S revisions are dated daily. CRSP returns are daily. Filings are timestamped by EDGAR acceptance. No coarse-to-fine merge anywhere. The one trap is EDGAR acceptance time versus the call time, since a call held after market close and a filing accepted at 17:40 belong to the next trading day.

**The gate, which is the whole project.** Earnings-call *audio* at scale is the binding constraint and the report is casual about it. Seeking Alpha publishes transcripts, not a licensed audio archive. Before any modeling:

- G1: assemble 300 calls with retrievable audio using only sources you are licensed to use. PASS at 300 in one week of collection, RELAX to a published research audio corpus at 200, KILL below 100 and fall back to the transcript-plus-tables version of the paper, which is still publishable and drops the novelty by roughly one tier.

**Incumbent risk.** Vocal cues in earnings calls are not new territory; Mayew and Venkatachalam established managerial vocal affect and its return relevance in the *Journal of Finance*. Your contribution sentence cannot be "we add audio." It has to be the joint object: what the audio says *conditional on* what the tables say, which is the interaction nobody has measured because nobody has had both encoders on the same event.

**Routing.** Realistic home JFQA or Review of Finance. Submit first to RFS.

---

## P6. Double machine learning on R&D subsidies and corporate investment

**Build, after one data substitution. You have already paid the tuition on this exact hazard.**

**Clock audit, and the recorded lesson.** The pipeline standard already carries the Subsidy Tracker finding: those data are year-only. The report compounds this by listing "IRS corporate tax credit filings," which are not public microdata. As written, the proposal cannot run.

**Substitution that makes it run.** State-level R&D tax credit variation, which is a genuine rung 1 assignment mechanism: statutory credit rates change by state and year through legislative action, the dates are public, firms differ in exposure through their establishment footprint, and the design is a standard staggered adoption with continuous dose. This puts the paper on a state-year clock throughout, with firm-year outcomes, and no coarse-to-fine merge.

**Causal state:** rung 1 after the substitution, which is a promotion from the rung 2 the report implies.

**Method discipline.** DML and causal forests estimate heterogeneity, they do not create identification. The identification comes from the statutory change. Run Callaway and Sant'Anna as primary with stacked twins, causal forests for the heterogeneity claim only, Rambachan and Roth bounds on the headline event study, continuous dose binned into terciles.

**Gate (one afternoon).** Count firm-years with establishment-level state exposure and at least 3 pre-periods and 3 post-periods around a credit change. PASS at 8,000 firm-years, RELAX at 4,000, KILL below 2,000.

**Routing.** Realistic home Journal of Corporate Finance or JBF. Submit first to JFQA.

---

## P10. Dynamic graph networks for supply-chain contagion and credit spreads

**Reframe then build.** The economics is sound and the report's version has two defects.

**Clock audit.** Compustat customer-segment files are annual. CDS and TRACE outcomes are daily. Slow network, fast outcome is the acceptable direction of a frequency mismatch, and the paper must say so explicitly: the network is treated as a predetermined annual state, and identification comes from the timing of shocks within the year, not from the network updating.

**Reframe.** Drop "predict credit spreads" as the headline, because prediction is rung 3 and the report already has too much of it. Use shocks with assignment properties, for example natural disasters and port disruptions hitting identified suppliers, and ask how far along the network the effect travels and where it stops. Distance-in-network becomes the dose. The classic hazard here is the peer-effects reflection problem, so apply the Manski and Leary-Roberts discipline the standard requires, with NAICS-4 by year fixed effects and TNIC3 preferred peers.

**Data cost.** CDS coverage is the expensive part. TRACE is cheap and covers more names. Build on TRACE first, add CDS only if a subscription already exists.

---

## P8. LLM-driven anomaly discovery from SEC footnotes

**Reframe hard, or park.** The report cites Novy-Marx and Velikov as the foundation for this proposal. That paper, now published in the *Journal of Economic Literature* (64(1), 2026, 5-37), mined over 30,000 accounting signals, kept 96 that survived a stringent protocol, and then had LLMs write 288 complete papers supplying different theories for the same signals. It is a demonstration that AI makes post-hoc economic justification cheap. Proposing an LLM footnote-mining factory in 2026 and citing that paper approvingly is walking into a referee who will quote it back.

**The version that survives.** Pick one accounting construct with a prior, one economic reason it should be mispriced, and one date on which its measurement changed. Off-balance-sheet lease commitments before ASC 842 adoption is the clean example: the disclosure regime changed on a known date, the pre-period construct is buried in footnote text where an LLM genuinely adds measurement ability, and the post-period is on the balance sheet where it can be validated. That is a measurement paper with a validation date built in, not a discovery machine.

---

## P9. Deep matrix completion for corporate event studies

**Park as a standalone, adopt as a layer.** Athey, Bayati, Doudchenko, Imbens and Khosravi established matrix completion for panel data, and the incremental claim "now with a deep autoencoder" is a methods contribution that econometrics journals will judge against econometricians, and that finance journals will not reward on its own. Its correct use in your pipeline is as a third estimator in the robustness stack of P1 and P6, alongside Callaway and Sant'Anna and the imputation overlays the standard already requires.

---

## P4. Mamba state space models for long-horizon asset pricing

**Kill as framed.** The proposal is a horse race: does Mamba beat LSTM and transformers on CRSP. Three reasons it does not become a paper.

1. The report's own roadmap says never let the model drive the question, and this proposal is the model driving the question.
2. Crowdedness is inverted. The finance-journal count is low; the actual field is thick with MambaStock, FinMamba, SAMBA, Graph-Mamba, MambaLLM, and 2026 Mamba-transformer comparisons. Priority is already taken.
3. The economic content is missing. Gu, Kelly and Xiu (RFS 2020) set the bar for what an ML asset-pricing paper must deliver, and it is not a better forecast, it is a statement about which economic characteristics carry the predictability.

If you want the architecture in your toolkit, use it as one baseline inside another paper, never as the paper.

---

## P3. Fiduciary-aligned RLHF for algorithmic trading

**Park.** The barrier is not difficulty, it is the absence of an outcome you can observe. The proposal needs client risk profiles and portfolio transaction logs; neither exists in any academic dataset. Without them the paper reduces to a simulation of a constrained agent against its own reward function, which is an engineering result. Home would be the *Journal of Financial Data Science* or *Quantitative Finance*. Revisit only if a broker or robo-advisor data partnership appears.

---

## P7. Federated graph networks for cross-bank contagion

**Kill for the academic finance market.** The data line in the report reads "simulated or anonymized multi-bank loan portfolios." A contagion claim estimated on simulated networks tells the reader about the simulation. There is no path from this design to a finance journal without a supervisory data agreement, and if such an agreement appeared, federation would no longer be needed, since the regulator holding the data can pool it. The privacy-preserving angle is a real engineering problem with a real audience, and that audience is in IEEE and fintech venues.

---

## Cross-cutting rules for anything in this space

1. **Chronological firewall is mandatory.** Any paper using an LLM on historical text must run on models with a knowledge cutoff preceding the sample, report a contamination probe, and hold out a post-cutoff period. ChronoBERT and ChronoGPT exist for this reason. Expect this to be referee objection number one on every submission, so pre-answer it in the design and name the table that answers it.
2. **Classical baselines in the same table.** OLS with fixed effects, Fama-MacBeth, and the standard IV go in the main table beside the ML estimate, not in an appendix.
3. **The model is never the contribution.** The contribution sentence names an economic object. If the sentence needs the word "outperforms," rewrite it.
4. **Null policy.** When an ML method fails to beat a baseline, that is not a headline. It becomes a bounded fact only when the design detects an effect of stated size at 80 percent power and the interval rules out effects larger than a stated magnitude, and it is written that way.
5. **Two placebos minimum per paper**, drawn from pseudo-time, randomization inference permutation, never-plausible outcomes, neutral arms, and sign-flip cells.
