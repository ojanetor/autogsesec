# AI Usage Log — AutoGSESec

Running record of every AI-assisted task in this project, kept in the
repository so it is versioned with the work it describes. Add an entry at the
end of every work session that used AI.

**Tool:** Claude (Anthropic), cited as Anthropic (2026). Other tools are named where used.
**Author:** O. Anetor. Every entry's "Decision" and "How I verified" columns are mine.

## How I decide whether to accept AI output

1. **Traceable:** the change serves a named requirement (FR or NFR) or a logged issue.
2. **Explainable:** I can explain what each changed line does before I commit it.
3. **Verified independently:** tests pass in my own Codespace *and* in both CI jobs (SQLite and Postgres); for scoring and mapping content, I check values by hand against the mapping file or the NIST and MITRE sources.
4. **Within constraints:** no paid services, no personal data, no proprietary AeroVect data, no exploitation detail.
5. **Honest in reporting:** AI-found results are labeled as such, and nothing is claimed as validated that I have not checked.

## How I work with AI

- I type or paste every change into the Codespace editor and commit it myself. I declined to give the AI push access to the repository.
- The AI reads the public repository to check its suggestions against the real files.
- I run every test, benchmark, and live check myself and give the output back for analysis.

---

## Hard Stop 7 and final release (November 24 – December 7, 2026)

Citation: Anthropic. (2026). *Claude* (December 7 version) [Large language model]. https://claude.ai

### Task log

| Date | Task | What the AI did | What was done and decided | How it was verified | Outcome |
|---|---|---|---|---|---|
| Nov 2026 | Hosting security notice | Checked dependencies and code for Ghostscript use | Decided no action was needed | No image or PDF libraries; no file uploads | Accepted |
| Dec 2026 | Hand checks | None | Recomputed the 12 remaining AI-prepared cases by hand (14 of 14 in total) | All match | Accepted |
| Dec 2026 | Author audit | None | Checked 15 controls on the NIST catalog and judged all 36 ratings and timelines | 15 of 15 OK; 36 of 36 defensible | Accepted |
| Dec 2026 | Results analysis | Read the Sheet and the app export; matched reviewer sessions to form submissions| Reviewed the matching and the exclusions | Each match fell on the tester's assigned scenarios | Accepted |
| Dec 2026 | Final report and repository | Drafted v1.0.0 documentation to cover updates and gaps | Edited the wording and interpretation; made every commit | Numbers checked against `evidence/peer-testing/` | Accepted with changes |

### Who prepared and who verified each expected value

| Cases | Prepared by | Verified by | Method | Outcome |
|---|---|---|---|---|
| Drifting Positions K1–K7 | Me, by hand | Scoring engine, every test run | Engine output compared with my values | 7 of 7 match |
| The Helpful Caller K1–K7 | AI-assisted | Me, by hand (K6 Nov 23; K1–K5, K7 Dec 7) | Recomputed from the mapping file | 7 of 7 match |
| Dark Screens K1–K7 | AI-assisted | Me, by hand (K3 Nov 23; K1, K2, K4–K7 Dec 7) | Recomputed from the mapping file | 7 of 7 match |

Dark Screens K4, used as the demo fallback, was verified before release: 5 of 6, Prepared, with its CP-10 long-term gap confirmed in my rubric audit.

### AI output corrected

| Output | Correction | Why |
|---|---|---|
| The app's summary file gave usefulness 4.0 and 39 completed sessions | Filtered to the 11 reviewer sessions: usefulness 4.33 | The raw export included benchmark runs and my own test sessions |
| The uptime design assumed a check every 30 minutes | Reported as partially supported: only 35 of about 670 checks ran | GitHub may delay or drop scheduled runs |

### Critical review of AI use (whole project)

**Reliable:** drafting code from my rules, diagnosing errors from output I supplied, keeping documents consistent, and doing repetitive work such as mapping tables to files.

**Wrong or risky:**
- It miscounted, named a wrong control once, and presented claims nobody had measured.
- It drew a figure that contradicted the text.
- It made a weak framework mapping, and it would have reported unfiltered results.

Each was caught by checking against files, catalogs, or raw data. The pattern is that the AI is fastest where I can check it and riskiest where its output sounds finished.

**Independence:** all AI-prepared expected values were recomputed by hand, and the rubric was reviewed by three people and audited by me against NIST. The evidence for scoring correctness therefore no longer depends on the AI.

**Limits:** most code was AI-drafted from my rules. I can explain and defend every module, but I did not write each line from scratch.

**Not delegated:** the problem, requirements, scoring rules and thresholds, scope, scenario direction, tester selection, the audit judgments, and the interpretation of results.

---

## Hard Stop 6 (November 17–23, 2026)

Citation: Anthropic. (2026). *Claude* (November 23 version) [Large language model]. https://claude.ai

### Task log

| Date | Task | What the AI did | What was done and decided | How it was verified | Outcome |
|---|---|---|---|---|---|
| Nov 2026 | Peer-testing features | Wrote migrations, ratings, report download, per-scenario sessions, answer lock, uptime check, results export, and 17 tests | Chose to build migrations before testing; pasted, ran, and merged each change | 106 tests locally and in CI (both databases, including a migration check) | Accepted; pull request #19 |
| Nov 2026 | Render database recreation | Gave step-by-step instructions | Recreated the database; fixed my own setting error (start command entered as the build command) | Deploy log; `/health` shows Postgres; full exercise run on the live site | Accepted |
| Nov 2026 | Peer-testing guide and rubric review | Drafted the guide and the review tables from the mapping files | Chose four testers; split the rubric review across three reviewers so all 36 entries are covered | Tables generated from the mapping files, not retyped | Accepted with my changes; pull request #20 |
| Nov 2026 | v0.6.0 evidence run | Gave the commands | Ran the tests, the evidence script, and the live benchmark | 106 passed; 21 of 21 cases; 20 of 20 score pages under 3 s (median 0.140 s) | Accepted |
| Nov 2026 | Report revision | Revised the report against feedback| Edited, set wording, chose what to keep and cut; created the figures | Every number checked against `evidence/runs/v0.6.0/` and the benchmark; figure steps checked against Section 4.1 | Accepted with changes |
| Nov 23 | Defect log and documentation updates | Drafted the defect log and the v0.6.0 updates from the risk log and evidence | Reviewed and committed | Numbers match `evidence/runs/v0.6.0/` | Accepted |

### AI suggestions I rejected or corrected

| AI suggestion or output | What I did | Why |
|---|---|---|
| Rubric review by one tester covering 12 of 36 entries | Changed to three reviewers covering all 36 | Stronger independent evidence |
| Cut the facilitator view | Accepted, with the reason recorded (its rationale already appears in every report) | Scope decision is mine |

### Process slips

| What happened | How it was caught | Status |
|---|---|---|
| Start command pasted into the Render build-command field | Deploy failed with `flask: command not found` | Fixed; deploy succeeded |
| The GPS scenario is mapped to Command and Control, whose techniques do not describe positioning spoofing (AI-assisted mapping from Hard Stop 2) | Found while building the threat-mapping table | Kept as a stated limitation (my decision); Manipulation of View (T0832) noted as the closest alternative |

### Critical review of AI use (Hard Stops 5 and 6)

**Where the AI was reliable:** drafting code from rules I set, diagnosing errors from output I supplied, and checking the repository for stale or inconsistent documents.

**Where it was wrong or risky:** it miscounted twice, named the wrong NIST control once, drafted README statements nobody had measured, and drew a figure that contradicted the text. Its tests passed while four files had wrong names. An AI-assisted framework mapping from Hard Stop 2 is the weakest link in the rubric. Counts, control names, figures, and mappings are now checked against the files and the published catalogs.

**Expected results versus independent verification:** the AI prepared the expected values for 14 of the 21 known-answer cases. I recomputed two by hand, and both matched. The agreement shows the engine is consistent with those values; it is weaker evidence of independence. Independent evidence comes from the peer reviewers' review of all 36 rubric entries.

**Limits:** most code was AI-drafted from my rules. I can explain what each module does and why, but I did not write each line from scratch.

**Not delegated:** requirements, scoring rules, thresholds, scope, scenario direction and approval, tester selection, and the interpretation of results.

---

## Hard Stop 5 (November 9–10, 2026)

Citation: Anthropic. (2026). *Claude* (November 10 version) [Large language model]. https://claude.ai

### Task log

| Date | Task | What the AI did | What was done and decided | How it was verified | Outcome |
|---|---|---|---|---|---|
| Nov 2026 | Initial Access and Impact scenarios | Drafted scenario text, options, ratings, controls, and rationales from my direction | Set the direction for each scenario; reviewed the drafts against my operator experience; approved them; confirmed no employer-specific content | Startup validator accepted both; tests pass | Accepted; v0.4.0. Mappings stay labeled draft until the final audit |
| Nov 2026 | Tests and known answers for three scenarios | Edited the tests and evidence script to cover every scenario; computed 14 new known-answer cases | Reviewed, tested, and ran every file; rechecked a sample of the cases manually | 77, then 78 tests passing; both CI jobs green | Accepted |
| Nov 2026 | Hardening code | friendly error pages, the debugger-off default, the session clean-up tool, benchmark options, and 11 tests | Reviewed, pasted, ran, and merged each change | 89 tests passing locally, in CI, and in the clean Codespace | Accepted |
| Nov 2026 | README, runbook, environment template, reproducibility log | Drafted all four from an audit of the repository | Reviewed and merged; followed the README step by step in a new Codespace to ensure the setup instructions work | Clean-Codespace run reached 89 passed with no undocumented steps | Accepted |
| Nov 2026 | Schema migrations | Recommended moving migrations from Hard Stop 5 to the first schema change | Accepted the move; target Nov 14–17 | Recorded in the risk and issue log | Deferred, not cut |
| Nov 2026 | Hard Stop 5 package | Edited the package from the repo evidence and checked it against the requirements | Included edits, fixed spelling, and reformatted the diagrams | Compared evidence with file contents and test output | Accepted with changes |

### AI suggestions I rejected or corrected

| AI suggestion or output | What I did | Why |
|---|---|---|
| README draft included two unmeasured claims | Removed before merge | Nothing is stated that was not measured |
| Counts given wrong twice (new controls as 10, clean-up tests as 9) | Corrected to 9 and 8 | Accuracy |
| Suggestion to propose cutting two features after the missed Nov 1 checkpoint | Rejected; kept full scope with a revised schedule | The decision is mine |

### Statement

Every requirement, threshold, scoring rule, scope decision, and interpretation is mine. The AI drafted and edited code and text, diagnosed errors from output I gave it, and checked the repository for consistency. Each change was verified and reviewed manually, by tests on two databases, by a clean-environment run, by live checks on the deployed site, or by comparison with the evidence files.

---

## Hard Stop 4 (October 12–26, 2026)

Citation: Anthropic. (2026). *Claude* (October 26 version) [Large language model]. https://claude.ai

### Task log

| Date | Task | What the AI did | What was done and decided | How it was verified | Outcome |
|---|---|---|---|---|---|
| Oct 2026 | Scoring engine | Edited `engine/scoring.py` and its tests from my rules | Set the rules: correct 2, partial 1, incorrect 0; readiness bands at 80% and 50%; gaps ordered Immediate, Short-term, Long-term. Asked for whole-number comparison so boundary scores can't flip on rounding | Hand-computed 7 known-answer cases, including both boundaries; 64-path and 10-run tests; both CI jobs green | Accepted after review; pull request #5 (Oct 18) |
| Oct 2026 | After-action report | Edited `engine/report.py` and the report page | Chose to list each control once, at its earliest timeline, grouped by family | Known-answer cases compare gap order and recommended controls; report page test | Accepted; pull request #6 |
| Oct 2026 | Security and production settings | Edited CSRF protection, secure cookies, and the startup check that refuses to run without a secret key | Required that production fail closed rather than use a fallback key | Security tests; the first Render deploy stopped with "SECRET_KEY must be set in production", which showed the check works | Accepted; pull request #6 |
| Oct 2026 | Render deployment setup | Gave step-by-step setup for the Render service and gunicorn | Chose the free tier ($0 budget) and one worker | Site loaded; `/health` responded | Accepted, but see the temporary SQLite row |
| Oct 2026 | Benchmark and evidence scripts | Edited `scripts/benchmark.py` and `scripts/collect_evidence.py` | Required dated folders, a manifest with every package version, and a recorded label for every run | Ran both in my Codespace; compared output with test results | Accepted; benchmark later needed a fix (Oct 25) |
| Oct 2026 | Live site running on temporary SQLite | Explained why `/health` showed `sqlite`: no database address was set, so the app fell back silently. Drafted a startup check and a test as a corrective measure | Found the problem by checking `/health` on the live site. Set the Render database address. Decided production must refuse to start without it | `/health` now shows `postgresql`; new configuration test; both CI jobs green | Accepted; pull request #8. The silent fallback came from configuration code |
| Oct 2026 | Benchmark rejected with HTTP 400 on Render | Diagnosed the cause from my traceback: the HTTPS form check requires a Referer header, and the script sent none. Fixed the script | Confirmed that real users were safe by clicking through the live site in a browser to the report | Browser reached the report; fixed script got 20 of 20 under 3 s | Accepted |
| Oct 2026 | Warm and cold benchmarks | Suggested a run design for warm and cold; cold runs only after the site had been idle | Chose twenty warm runs and two cold runs instead of one; ran every benchmark | Two clean cold starts agree within 0.02 s (32.38 s and 32.39 s) | Accepted |
| Oct 2026 | Live probes | Suggested three probes | Ran probes on the live site: form without token, unknown scenario, report without a session | Got 400, 404, 302 as expected | Accepted |
| Oct 2026 | Evidence index, changelog, risk log, environment notes, README | Edited the text from the evidence files | Accepted corrections from edit; checked every number against `summary.json`, `known_answers.md`, and `tests.txt` | Numbers match the files | Accepted; tag `v0.3.0` and evidence record; published the GitHub Release |
| Oct 2026 | Hard Stop 4 package | Edited the package and compared content from the repo evidence and feedback | Kept full scope. Split open items across Assignments 9 and 10. Rechecked package against feedback and repo | Compared every number with the evidence files | Accepted with additional changes |

### AI suggestions that were rejected or corrected

| AI suggestion or output | What I did | Why |
|---|---|---|
| Delivering code changes as a zip file | Rejected; switched to editor text on a chase-by-chase basis | Makes identifying the edits and corrections clear |
| Editing files with terminal heredoc blocks | Rejected | Not a reliable editing format |
| Giving the AI push access to the repository | Declined | I make every change hands-on so I understand what is being pushed |
| Referring to requirements and issues by ID codes in instructions | Corrected: asked for plain names | For readability and context comprehension |
| First list of open items after Hard Stop 4 | Corrected: asked for re-verification against the repo, which found four missed items (three new controls, recruiting reviewers, clearing test data, recreating the database) | Accuracy |
| Package wording that reported open items only in Assignment 9 | Corrected to Assignments 9 and 10 | Matches my actual plan |
| Architecture rows saying "Not started" for planned features | Corrected to show the scheduled week | Conflicted with my no-cuts decision |
| Naming control PS-3 "Personnel Termination" | Correction pending: PS-3 is Personnel Screening and PS-4 is Personnel Termination; the correct control will be confirmed against the NIST catalog before the Initial Access scenario is written | Every control must be verifiable |

### Process slips (all caught before submission)

| What happened | How it was caught | Status |
|---|---|---|
| Configuration fell back silently to SQLite in production | Checked `/health` on the live site | Fixed; production refuses to start without the database address |
| Benchmark script sent no Referer header | HTTP 400 on the first live run | Fixed; real users never affected |
| Several pasted files were cut off partway (`report.py`, `collect_evidence.py`, this log); a missing function caused an ImportError | Line counts with `wc -l`; failing tests | Re-pasted; line count checked after every paste |
| Pull request #9 merged after one commit, before the rest of the work was in | Next commits needed a new pull request | Later work went into pull request #10; its redeploy is why one "cold" run was not cold |
| One commit's message does not match its contents (it holds the benchmark fix and warm data) | Review of history | Left as is, because rewriting published history is worse; recorded here |

### Statement

Every requirement, threshold, scoring rule, scope decision, and interpretation in Hard Stop 4 is mine. The AI tracked and edited code and text, diagnosed errors from output I gave it, and checked the repository for consistency. I verified each change by hand calculation, tests on two databases, live checks on the deployed site, or comparison with the evidence files. Where AI output has not yet been independently validated (rubric mappings, time estimates), the package says so.
