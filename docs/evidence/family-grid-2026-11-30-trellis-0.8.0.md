# System grid run on 2026-11-30 (UTC), trellis 0.8.0

Status `observed`. Trellis 0.8.0 (`4a57857`) ran `scripts/family.mjs` against clean `origin/main` checkouts of the five module repositories below. Operational probes ran each member's `npm test`. Every commit below matched its remote `main` when this run happened.

| Member | Version | Commit |
| --- | --- | --- |
| Seed | 0.12.0 | `3acc358` |
| Capillary | 1.3.0 | `477828a` |
| Myosotis | 1.2.0 | `a4def81` |
| Aestivation | 0.5.0 | `de803ba` |
| Drosera | 2.4.0 | `aacc589` |

| Member | Shape passes | Behavior passes | Consistency passes | Operational passes |
| --- | --- | --- | --- | --- |
| Seed | 1 | 11 | 1 | 1 |
| Capillary | 1 | 13 | — | 1 |
| Myosotis | 1 | 8 | — | 1 |
| Aestivation | 1 | 7 | — | 1 |
| Drosera | 1 | 9 | — | 1 |
| Cross-system | — | — | 3 | — |

The grid reported `pass` with 62 passing checks, zero fails, zero unknowns, and exit code 0. Trellis's standalone suite also passed 62 of 62 tests (`npm test`).

Running the same script against an empty workspace root (all five module checkouts absent) reported `unknown` for all five members (14, 15, 10, 9, and 11 `unknown` checks respectively, each with reason `checkout absent`) and `unknown` for cross-system grammar and vendor-list agreement (2 `unknown`, 1 static `pass`), returning `overall verdict: unknown` with exit code 2.

This note records one dated run, not a standing health claim.
