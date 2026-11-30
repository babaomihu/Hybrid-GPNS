# Hybrid-GPNS

Board-level experimental results for *Hybrid-GPNS: Automatic PCB Routing with Global Negotiation and Transactional Continuous Push-and-Shove*. The Hybrid-GPNS source code will be released in this repository after publication.

## Result files

Each CSV contains one row per board and method. Use `board_id` to match methods on the same input. All 40 boards in the PCBRouteAgent comparison also appear in the 559-board benchmark.

| File | Boards | Methods | Manuscript results |
| --- | ---: | --- | --- |
| [Matched benchmark](results/matched_559.csv) | 559 | Hybrid-GPNS, Freerouting, KRT, Pure-PNS, original layout | Tables 2 and 3. Board passes, violations, and paired routing costs |
| [PCBRouteAgent comparison](results/pcbrouteagent_40.csv) | 40 | Hybrid-GPNS, PCBRouteAgent-Astra, Freerouting, KRT | Table 7 and Section 7.6. Board passes by cohort, paired costs, and recorded model usage |

## Matched benchmark

The 559 distinct Specctra DSN inputs include 280 D3-B and 279 D3-C boards. Inputs with identical DSN file content were grouped by SHA-256 digest, retaining the first board ID in lexicographic order. The original layout is the archived routed design, scored under the same rules as the router outputs. Pure-PNS uses the KiCad push-and-shove kernel with a fixed automatic routing policy.

A strict pass requires a scorable saved layout, zero remaining opens, zero benchmark design-rule errors, and zero independently detected dimensional violations. A timeout with a scorable layout is graded on that layout. A missing or unscorable output counts as a failure and stays in the denominator. Blank measurement cells indicate unavailable or inapplicable values.

| Method | Scorable layouts | Strict passes / 559 |
| --- | ---: | ---: |
| Hybrid-GPNS | 559 | 469 |
| Freerouting | 510 | 286 |
| KRT | 540 | 321 |
| Pure-PNS | 559 | 95 |
| Original layout | 559 | 404 |

The nominal budget was 120 s per board. The general-purpose Hybrid-GPNS configuration used here had differential-pair routing and length tuning disabled. The comparisons used Freerouting 2.5.1-SNAPSHOT and KiCadRoutingTools (KRT) 0.23.7. Batch concurrency was six boards for Hybrid-GPNS and Freerouting and eight for KRT and Pure-PNS.

## PCBRouteAgent comparison

Core20 contains the 20 Hybrid-GPNS development boards and coincides with PCBRouteAgent’s published D3-B and D3-C test lists. Outside Core20, 15 two-layer and five four-layer boards were selected by initial open count without using routing outcomes. Board 0390 also appeared in model calibration. PCBRouteAgent-Astra used the upstream executor at revision `140f5150edf9` with gpt-6.2-astra at medium reasoning effort, three concurrent boards, a 300 s model-call timeout, and a 900 s worker limit per board.

| Method and time condition | Core20 / 20 | Outside Core20 / 20 | All / 40 |
| --- | ---: | ---: | ---: |
| Hybrid-GPNS, nominal 120 s | 19 | 13 | 32 |
| PCBRouteAgent-Astra, 900 s worker limit | 12 | 12 | 24 |
| Of those Astra passes, final layout saved within 120 s of executor entry | 10 | 3 | 13 |
| Freerouting, nominal 120 s | 12 | 7 | 19 |
| KRT, nominal 120 s | 12 | 8 | 20 |

Hybrid-GPNS times are archived routing-process wall times. Astra times run from executor entry to final save and include model calls. Snapshot construction, initial guide preparation, and independent scoring fall outside that interval. The 120 s cutoff uses the final output from the same Astra run. Intermediate layouts were not scored at that cutoff.

## Checking the reported comparisons

- **Pass counts.** Filter by method and sum `strict_pass`. For the Astra cutoff, sum `astra_pass_within_120s`. Joining the Hybrid-GPNS and Astra rows by board ID gives 22 boards passed by both, 10 passed only by Hybrid-GPNS, and two passed only by Astra.
- **Wirelength and vias.** Keep only boards passed by both methods. Sum each method’s measurements over those boards, then divide the Hybrid-GPNS sum by the baseline sum. Across the 22 shared Astra passes, Hybrid-GPNS used 6.3% less wirelength and 43.8% more vias.
- **Runtime.** On the same paired boards, compute Hybrid-GPNS wall time divided by baseline wall time for each board, then take the median. For Astra, this gives 0.0290. The reciprocal of the unrounded median is 34.5.
- **Inference cost estimate.** The 40 retained Astra runs logged 114 calls, 13,499,749 input tokens (including 1,215,488 cached), and 338,550 output tokens. Applying the study rates of USD 8.00 per million uncached input tokens, USD 0.40 per million cached input tokens, and USD 40.00 per million output tokens gives an estimated USD 112.30. This calculation includes recorded usage on failed boards and excludes calibration and earlier retries.

## Column definitions

| Column | Meaning |
| --- | --- |
| `board_id`, `dsn_sha256` | Board identifier and SHA-256 digest of its unrouted DSN input |
| `tier`, `layers`, `initial_opens` | D3 benchmark tier, copper layer count, and unrouted connection count before routing |
| `method` | Router or original-layout reference |
| `scorable`, `strict_pass` | Binary indicators (1 = yes, 0 = no) for availability of a scorable layout and strict board pass |
| `remaining_opens`, `non_open_drc_errors`, `dimensional_violations` | Remaining open connections, benchmark DRC errors excluding opens, and violations of the minimum trace width, via diameter, drill diameter, or annular ring |
| `wirelength_mm`, `via_count` | Total planar routed trace length in millimetres and via count in the scored layout |
| `wall_s` | Recorded routing wall time in seconds. A terminated run can have a process time even when no layout can be scored |
| `cohort`, `status` | In the 40-board file, cohort and recorded run outcome. A soft timeout can leave a scorable layout |
| `astra_pass_within_120s` | For Astra, 1 if the run passed and its final layout was saved within 120 s of executor entry, otherwise 0 |
| `model_calls`, `input_tokens`, `cached_input_tokens`, `output_tokens` | Recorded Astra calls and token usage. Cached input is included in total input |
| `drc_error_counts` | In the 40-board file, a JSON object giving benchmark error counts by type for a scored layout. An empty object means no reported benchmark errors |

## Upstream resources

- Board designs and evaluation engine: [PCBench](https://github.com/PCBench/PCBench) and [PCBWorld-Engine](https://github.com/LGAI-Research/PCBWorld-Engine).
- Baseline routers: [Freerouting](https://github.com/freerouting/freerouting), [KiCadRoutingTools](https://github.com/drandyhaas/KiCadRoutingTools), and [PCBRouteAgent](https://github.com/chip-ai-agent/PCBRouteAgent).
- Official PCBRouteAgent test inputs are identified in the [D3-B and D3-C board lists](https://github.com/chip-ai-agent/PCBRouteAgent/tree/140f5150edf989bc88cb999ec8f8503bd8c7ef35/configs/board_lists).
