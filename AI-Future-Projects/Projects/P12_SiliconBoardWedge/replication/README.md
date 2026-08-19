# P12 Replication

Populated as the project runs. Nothing below is filled in yet, because no data has been touched.

## Sources

| Source | Retrieval date | Access route | Hash | Notes |
|---|---|---|---|---|
| SDC / Capital IQ M&A | | | | announcement dates |
| Compustat, point in time | | | | never restated for agent-visible inputs |
| CRSP daily | | | | |
| BoardEx | | | | annual snapshots, deaths dated separately |
| SEC EDGAR | | | | acceptance timestamp defines the information frontier |
| Earnings call transcripts | | | | |
| ChronoBERT / ChronoGPT | | | | pin version, record knowledge cutoff and hash |

## Run order

See section 11 of `../00_ACTION_PLAN.md`. Scripts run in numeric order, 01 through 12. Gates fire inside 03, 06 and 07, and a failed gate halts the sequence.

## Exhibit map

| Exhibit | Produced by | Output path |
|---|---|---|
| Figure 1 | 08_estimate_partA.py | output/figures/f1_wedge_identity.pdf |
| Figure 2 | 09_estimate_partB_did.py | output/figures/f2_event_study.pdf |
| Figure 3 | 03_run_contamination_probe.py | output/figures/f3_probe.pdf |
| Table 1 | 01_build_event_universe.py | output/tables/t1_sample.tex |
| Table 2 | 06_validate_instrument.py | output/tables/t2_validation.tex |
| Table 3 | 03_run_contamination_probe.py | output/tables/t3_probe.tex |
| Table 4 | 08_estimate_partA.py | output/tables/t4_expost.tex |
| Table 5 | 09_estimate_partB_did.py | output/tables/t5_headline.tex |
| Table 6 | 09_estimate_partB_did.py | output/tables/t6_contrast.tex |
| Table 7 | 10_placebos.py | output/tables/t7_placebos.tex |
| Table 8 | 11_robustness.py | output/tables/t8_robustness.tex |

## Model provenance

Every language-model call logs model name, version string, knowledge cutoff, hash, temperature, seed, prompt hash, and response hash to `code/logs/`. A result whose log line is missing any of these fields is not reported.
