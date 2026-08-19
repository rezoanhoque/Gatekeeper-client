# AI Future Projects

Research registry for the frontier machine-learning-in-finance agenda, built from the three source documents dropped on 2026-08-19 and reviewed against the finance research pipeline standard.

## What is here

| File | What it is |
|---|---|
| `00_sources/` | the three uploaded files, unmodified, plus machine-readable extractions (CSV and text) |
| `01_NOVELTY_SWEEP_2026-08-19.md` | dated novelty sweep and citation audit of the source report. Four citation errors and two non-existent data sources found. Re-run after 2026-11-19 |
| `02_TOPIC_DOSSIER.md` | all ten proposals scored on clock, causal state, corrected crowdedness, and gate cost, with a verdict and journal routing for each |
| `03_PROJECT_PORTFOLIO_PLAN.md` | what to build, in what order, and what everything else becomes |
| `DATA_EXECUTION_PLAN.md` | clock rule, shared-asset contracts, hydration order, point-in-time discipline |
| `MASTER_EXECUTION_BOARD.md` | live status of every project and the immediate sequence |
| `Projects/P12_SiliconBoardWedge/` | the flagship, a redesign of the report's Topic 1. Action plan, review verdict and paper structure, folder scaffold |
| `Projects/P13_PDA_RuleEvent/` | the fast win. The only clean assignment mechanism in the topic space |
| `Projects/P14_ConformalBankVaR/` | the steady build, on existing bank-risk ground |

## The short version

The source report ranks Topic 1, agentic multi-agent models of markets and boards, as the highest-ceiling idea. That ranking is right and its proposed design is not. As written the project asks whether LLM agents replicate board decisions, which is a fit statistic about a model, licenses no causal verb, and races a computer-science literature that is roughly a year ahead and publishes in weeks.

The redesign in `Projects/P12_SiliconBoardWedge/` keeps the agentic machinery and changes what it is for. A chronologically firewalled silicon board produces a benchmark decision from the information available before the event. The gap between the realized decision and that benchmark is the wedge, and the wedge is a property of the firm rather than of the model. Part A shows the wedge predicts ex-post value destruction. Part B takes identification from sudden deaths of independent directors and shows the wedge widens when a board loses financial expertise, with non-expert deaths as the contrast cell.

Two gates decide the whole thing and both are cheap. The contamination probe costs two days and determines whether any agentic finance paper is possible with the models currently available. The instrument-validity check costs one day and determines whether the wedge measures anything outside the model. Both run before a word of the manuscript is written.

## How to use this

Start at `MASTER_EXECUTION_BOARD.md`. It names the next action for every project and the order to run them in. Nothing in this registry is a result. Everything in it is a plan with a pre-committed way to fail.
