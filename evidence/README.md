# Evidence

Dated, versioned evidence for AutoGSESec. Every folder here was produced by a
script in `scripts/`, so any result can be regenerated and compared.

| Folder | Produced by | Contents |
|--------|-------------|----------|
| `runs/<label>/` | `python scripts/collect_evidence.py --label <label>` | `manifest.json` (commit, tag, Python version, every package version, UTC time), `tests.txt` and `tests-junit.xml` (full test report), `score_distribution.txt` (all 64 sc01 answer paths), `known_answers.md` (expected vs actual for hand-computed cases) |
| `benchmarks/<label>-<UTC time>/` | `python scripts/benchmark.py --base-url <url> --runs <n> --label <label>` | `requests.csv` (every timed request), `summary.json` (median, 95th percentile, max per step; NFR-01 count) |

Labels name the release and the environment, for example `v0.3.0-codespace`,
`render-warm`, `render-cold`.

Screenshots for course submissions are not stored here; the text and CSV
records above are the source they are taken from.

# Peer-Testing Evidence (November 23 – December 7, 2026, release v0.6.0)

Five reviewers, identified only as T1–T5: two engineers who work with autonomous systems (T1, T5), one cybersecurity engineer (T4), and two graduate students (T2, T3). No names or emails were collected.

| File | Contents |
|---|---|
| `form-responses.csv` | Google Form answers: completion, problems, download, realism (1–5), suggestions, rubric review |
| `app-export-20261207/` | Raw export from the live database (`scripts/export_results.py`): every session since Nov 23, including benchmark runs and the author's own test sessions |
| `reviewer-sessions.csv` | The 11 sessions belonging to reviewers, matched by start time to each form submission (all matches fall on the tester's assigned scenarios). Excluded: 20 benchmark runs, the author's test and recording sessions, and two unattributed sessions on Dec 7 06:09 UTC |
| `author-audit.csv` | Author's audit of all 36 rubric entries |
| `control-check.csv` | Author's check of the 15 NIST SP 800-53 Rev. 5 controls against the online catalog |
| `hand-checks.csv` | Hand recomputation of the AI-prepared known-answer cases |

## Results against the acceptance criteria

| Criterion | Threshold | Result | Status |
|---|---|---|---|
| NFR-03 Unassisted completion | ≥ 80% | 5 of 5 reviewers (11 of 11 sessions completed) | Met |
| NFR-05 Usefulness | Mean ≥ 4.0 of 5 | 4.33 (9 ratings: six 5s, three 3s) | Met |
| FR-10 Understanding before/after | Collected | 3.22 → 4.33, mean change +1.11 (9 pairs) | Collected; self-reported, no comparison group |
| NFR-07 Rubric validity | ≥ 30% independently checked | 36 of 36 reviewed by T2, T3, T4; 36 of 36 agreed. Author audit: 36 of 36 ratings defensible, 27 of 27 timelines reasonable, 15 of 15 controls confirmed | Met |
| Expected-value independence | All AI-prepared cases rechecked | 14 of 14 recomputed by hand; all match | Met |
| NFR-02 Availability | ≥ 95% | 35 of 35 checks passed, but GitHub ran only 35 of about 670 scheduled checks | Partially supported |
| NFR-04 Defects | 0 critical, ≤ 3 minor open | No defects reported; 3 usability suggestions | Met |
| Report download | Works | 5 of 5 | Met |
| Realism | — | Mean 4.8 of 5 | — |

Usability suggestions (not defects): progress indicator and small illustrations (T2); clearer report page after a perfect score (T1); PDF download instead of text (T4).

