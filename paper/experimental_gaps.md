# Experimental readiness audit (2026-12-07)

| Requirement | Status | Consequence |
|---|---|---|
| Real pNEUMA | Not integrated | No real-trace claim |
| Real MONA | Not integrated | No external-validation claim |
| NR-V2X Mode 2 PHY/MAC | Not implemented | Do not call prototype results NR-V2X results |
| Semantic object-level VoI | Placeholder (random novelty + speed proxy) | No semantic-optimality claim |
| Receiver information coverage | Missing | PRR can be biased by suppressed packets leaving denominator |
| True receiver AoI/Peak AoI | Missing; current metric is inter-success-gap proxy | No AoI claim |
| Radio latency/queueing | Missing; current delay is serialization + fixed 4 ms | No NR latency claim |
| Statistical uncertainty | Three seeds, 10 s synthetic runs; no CIs/tests | Descriptive software test only |
| Hardware | WSL2/Ubuntu reported; hardware unknown | Record CPU/RAM/GPU/OS for final campaign |

Next sequence: (1) obtain representative pNEUMA and MONA extracts and inspect schemas; (2) normalize to `time_s, vehicle_id, x_m, y_m, speed_mps, heading_rad, lane_id`; (3) calibrate mobility separately per dataset; (4) pin and validate compatible NR-V2X Mode 2 implementation; (5) implement object-level semantic state and receiver-side freshness/coverage; (6) pilot, freeze experiment design, then run sufficient repetitions with confidence intervals/effect sizes.

Do not use the current exploratory campaign numbers as evidence for the paper's central hypothesis.
