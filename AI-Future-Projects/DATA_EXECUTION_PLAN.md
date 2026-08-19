# Data Execution Plan: AI Future Projects

**Opened:** 2026-08-19
**Scope:** P12, P13, P14, and the queued builds in `03_PROJECT_PORTFOLIO_PLAN.md`.

## Clock rule

Write down the clock the design needs and the clock each dataset ticks before any merge is written. Coarse-to-fine merges are infeasible. The recorded case in this registry is the source report pairing quarterly FR Y-9C data with daily Value-at-Risk claims, resolved in `Projects/P14_ConformalBankVaR/00_ACTION_PLAN.md` section 2 by making the outcome clock daily and the balance-sheet state a lagged quarterly step function.

Slow network with fast outcome is acceptable and must be declared. Fast state with slow outcome is not.

## Shared assets consumed

| Asset | Owner | Consumed by | Contract |
|---|---|---|---|
| market-index cache | existing registry | P12, P13, P14 | import with logged mtime and hash, never rebuild |
| treatment-assignment files | existing registry | P12, P13 | import, and register any new file below |
| insider firm-month panel | existing registry | P12 robustness cell only | import, read only |
| broker-exit file | existing registry | queued multimodal analyst-attention build | import, read only |

**Verification note.** The main Projects registry is not visible from the machine this plan was written on. Before the first import of any asset above, confirm the file exists, confirm its column contract, and record its mtime and hash in the consuming script's log. Contract deviations go to the owner in writing on the same day they are found.

## Shared assets created here

| Asset | Owner script | Consumers | Status |
|---|---|---|---|
| `deaths.parquet`, sudden independent-director deaths with expert flag | `Projects/P12_SiliconBoardWedge/code/07_build_death_file.py` | P12, and any future governance project | not built |
| `pda_exposure.parquet`, S7-12-23 comment-letter and text exposure | P13 code, to be numbered at build | P13 | not built |

Owner scripts are the only place a shared asset is written. Consumers import.

## Hydration order

1. Market-index cache and factor returns, once, before anything else.
2. P13 exposure file, since it is the cheapest and gates the fastest project.
3. P12 event universe and information sets, which are the largest storage commitment in this registry. Store information sets as dated document manifests plus content hashes, not as duplicated text, so the manifest is versionable and the text is regenerable.
4. P12 death file.
5. P14 bank panel.

## Point-in-time discipline

Any dataset fed to a language model carries a date stamp and passes through a loader that refuses documents dated on or after the event. Any financial statement variable fed to a model is point-in-time, never restated. Any model used on historical text has a pinned version, a recorded knowledge cutoff, and a hash written on every output row.

## Reproduction standard

Every headline result is reproduced by a second implementation before it is trusted. Stata is primary for the panel estimators, pyfixest is the mirror. Divergence beyond rounding is a defect, and it is recorded in the project plan's progress log where the next session will read it.
