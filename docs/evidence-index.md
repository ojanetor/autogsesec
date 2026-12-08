# Evidence Index — AutoGSESec v1.0.0

Every claim in the project reports maps to a file in `evidence/`. Times are UTC. Each run folder has a `manifest.json` with the exact commit, Python version, and package list.

## Final release (v1.0.0)

| Criterion | Threshold | Evidence | Result |
|---|---|---|---|
| Unassisted completion (NFR-03) | ≥ 80% | `evidence/peer-testing/form-responses.csv` | PASS: 5 of 5 |
| Usefulness (NFR-05) | Mean ≥ 4.0 | `evidence/peer-testing/reviewer-sessions.csv` | PASS: 4.33 (9 ratings) |
| Rubric validity (NFR-07) | ≥ 30% independently checked | `evidence/peer-testing/form-responses.csv`, `author-audit.csv`, `control-check.csv` | PASS: 36 of 36 reviewed and agreed; author audit 36 of 36; 15 of 15 controls |
| AI-prepared expected values | All rechecked | `evidence/peer-testing/hand-checks.csv` | PASS: 14 of 14 match |
| Availability (NFR-02) | ≥ 95% | GitHub Actions "uptime" history | PARTIAL: 35 of 35 passed; only 35 of about 670 scheduled checks ran |
| Defects (NFR-04) | 0 critical, ≤ 3 minor | `docs/defect-log.md` | PASS: 0 open |

## v0.6.0 (Hard Stop 6)

| Criterion | Threshold | Evidence | Result |
|---|---|---|---|
| All automated tests | All pass | `evidence/runs/v0.6.0/tests.txt` | PASS: 106 of 106 |
| Scores and reports match prepared answers, all three scenarios (FR-04, FR-07, FR-08) | 21 of 21 | `evidence/runs/v0.6.0/known_answers.md` | PASS: 21 of 21 |
| Every answer path scores consistently (FR-04) | 192 of 192 | `evidence/runs/v0.6.0/tests.txt` | PASS |
| Score page under 3 s, live and warm (NFR-01) | 20 of 20 | `evidence/benchmarks/render-warm-20261123T220651Z/` | PASS: 20 of 20; median 0.140 s, p95 0.169 s, max 0.302 s |
| After-action report, live and warm | Reference | same folder | Median 0.061 s, p95 0.083 s, max 0.106 s |
| Migrations build exactly the code's schema | No differences | `tests/test_migrations.py`; CI Postgres job | PASS |
| Ratings and report download (FR-10, FR-12) | Built and tested | `tests/test_peer_testing.py` | PASS (feature); rating data pending |

## v0.5.0 (Hard Stop 5)

| Criterion | Threshold | Evidence | Result |
|---|---|---|---|
| Clean-environment reproducibility: README followed from a brand-new Codespace | All tests pass; known answers match; no undocumented steps | `evidence/runs/v0.5.0-clean-codespace/`; `docs/reproducibility.md` | PASS (Python 3.11.18, commit `beccefc`) |
| Scores and reports match hand-computed answers, all three scenarios (FR-04, FR-07, FR-08) | 21 of 21 | `evidence/runs/v0.5.0-clean-codespace/known_answers.md` | PASS (21 of 21) |
| Every answer path scores consistently (FR-04) | 192 of 192 (64 per scenario) | `evidence/runs/v0.5.0-clean-codespace/tests.txt` | PASS |
| Same input gives identical score and report (NFR-06) | 10 of 10, each scenario | same `tests.txt` | PASS |
| Hardening: friendly error pages, debugger off by default, session clean-up, file-naming check | Tests pass | same `tests.txt` (`test_smoke.py`, `test_security.py`, `test_maintenance.py`) | PASS (89 of 89 tests) |
| Score page under 3 s, live and warm, after v0.5.0 deploy (NFR-01) | 20 of 20 | `evidence/benchmarks/render-warm-20261109T222224Z/` | PASS: 20 of 20; median 0.177 s, p95 0.196 s, max 0.248 s |
| First request after idle (cold start), v0.5.0 | Reference | warm-up line of the same run (not counted in the 20) | 32.2 s, consistent with 32.4 s at v0.3.0 |

## v0.4.0 (three scenarios)

| Criterion | Threshold | Evidence | Result |
|---|---|---|---|
| Known answers, all three scenarios | 21 of 21 | `evidence/runs/v0.4.0/known_answers.md` | PASS |
| All tests (78) | All pass | `evidence/runs/v0.4.0/tests.txt` | PASS (Python 3.11.16) |
| Random-guessing baseline | Reference | `evidence/runs/v0.4.0/score_distribution.txt` | Prepared on 6.2%, 7.8%, 6.2% of paths |

## v0.3.0 (Hard Stop 4)

| Criterion | Threshold | Evidence | Result |
|---|---|---|---|
| Known answers, sc01 | 7 of 7 | `evidence/runs/v0.3.0/known_answers.md` | PASS |
| Score page under 3 s, local | 20 of 20 | `evidence/benchmarks/codespace-local-20261019T015148Z/` | PASS (median 0.022 s) |
| Score page under 3 s, live and warm | 20 of 20 | `evidence/benchmarks/render-warm-20261026T013515Z/` | PASS (median 0.164 s, max 0.313 s) |
| Score page under 3 s, live after a cold start | Score page under 3 s | `evidence/benchmarks/render-cold-20261026T023445Z/`, `render-cold-20261026T030137Z/` | PASS for the score page (0.146 s, 0.181 s); **first page 32.4 s** both times (limitation) |
| Runs labeled "render-cold" that were not cold | — | `render-cold-20261026T021107Z` (two minutes after a redeploy), `render-cold-20261026T023602Z` (one minute after a cold start) | Kept and labeled; excluded |
| Live site rejects bad requests (NFR-08) | 400, 404, 302 | `evidence/benchmarks/render-probes-20261026.txt` | PASS |
| Production refuses to start without secret key or database | Clear startup error | configuration and security tests; first Render deploy | PASS |

## Not demonstrated

| Claim | Why not |
|---|---|
| The tool improves real-world incident response | Not tested; would need a comparison group and follow-up |
| Results generalize beyond these five reviewers | Small group known to the author |