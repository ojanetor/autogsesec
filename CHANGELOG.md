# Changelog

All notable changes to AutoGSESec are recorded here.
Format based on Keep a Changelog; versions follow `vMAJOR.MINOR.PATCH` (see docs/conventions.md).

## [Unreleased]

## [1.0.0] - 2026-12-07

Final release: evaluation complete.

### Added
- `evidence/peer-testing/`: form responses, app export, reviewer sessions, author audit, control check, hand checks, and a results summary against the acceptance criteria
- Final AI usage log section (Hard Stop 7)

### Changed
- The readiness rating now carries a qualification on the summary page, the report page, and the downloaded report: it shows agreement with this exercise's rubric, not an organization's overall preparedness
- Rubric mapping status changed from DRAFT to REVIEWED after the author audit and peer review of all 36 entries
- Known-answer file headers for sc02 and sc03 now disclose AI preparation and the hand recomputation
- README, evidence index, risk log, defect log, runbook, and peer-testing guide updated for v1.0.0

## [0.6.0] - 2026-11-23

Hard Stop 6: peer-testing release.

### Added
- Schema migrations (Flask-Migrate); `migrations/versions/0001_initial_schema.py`; CI checks that migrations build exactly the code's schema
- Optional understanding rating before decision 1; understanding and usefulness ratings after the summary (FR-10)
- Report download as a text file (FR-12)
- One exercise per scenario per browser; answers lock once scored
- `.github/workflows/uptime.yml`: checks `/health` every 30 minutes (availability record, NFR-02)
- `scripts/export_results.py`: anonymous peer-testing results to `evidence/peer-testing/`
- `docs/peer-testing-guide.md` and `docs/defect-log.md`
- 17 new tests (106 in total)

### Changed
- Production schema is created by `flask --app app db upgrade` in the Render start command; development and tests still create tables at startup
- Render Postgres recreated on November 23 after the first free database expired
- README, evidence index, and risk log updated for v0.6.0

### Removed
- Facilitator view (FR-11) descoped: its rationale already appears in every report, and it would add an answer key to a public site

## [0.5.0] - 2026-11-09

Hard Stop 5: hardening and reproducibility release.

### Added
- README rewritten for a new user: prerequisites, setup, run, expected outputs, evidence reproduction, configuration, data provenance and redistribution, troubleshooting
- `.env.example` listing every environment variable with safe placeholders
- `docs/runbook.md`: deployment pathway diagram, configuration map, deploy, warm-up, data clean-up, database recreation, release steps
- `docs/reproducibility.md`: clean-environment runs and friction log
- `maintenance.py` and `scripts/purge_sessions.py`: find and remove abandoned sessions or test data; dry run by default (issues I-12, I-17)
- Friendly error pages for unknown pages (404), expired forms (CSRF, 400), and unexpected errors (500)
- `scripts/benchmark.py --scenario --answers` to time any scenario
- 11 new tests (89 in total)

### Changed
- `python app.py` no longer starts Flask's debugger unless `FLASK_DEBUG=1` is set
- Evidence index, architecture, environment notes, and risk log updated for v0.5.0

## [0.4.0] - 2026-11-09

Three-scenario release.

### Added
- Initial Access scenario "The Helpful Caller" (sc02) and Impact scenario "Dark Screens" (sc03), with draft rubric mappings
- Nine NIST SP 800-53 Rev. 5 controls in `data/frameworks.json`: AC-2, AC-6, AC-17, AT-3, AU-6, CM-3, CP-2, CP-4, PS-4
- 14 hand-computed known-answer cases for sc02 and sc03 (21 in total)
- Tests cover all three scenarios: every answer path (192), determinism, walkthrough to report, module-to-tactic check, file-naming check (78 tests)

### Changed
- `scripts/collect_evidence.py` reports known answers for every scenario
- AI usage log completed for Hard Stop 4; architecture rows show scheduled weeks (full scope kept)

### Fixed
- Four content files had been saved with " copy" in their names (sc01 and sc02, in both folders). All tests still passed because content is loaded by the id inside each file; renamed, and a test now enforces the naming convention

## [0.3.0] - 2026-10-25

Hard Stop 4 technical evidence release.

### Added
- Scoring engine: correct = 2, partial = 1, incorrect = 0; readiness bands Prepared (80%+), Developing (50–79%), Unprepared (below 50%); gaps ordered by timeline
- After-action report page: readiness rating, decision review with rationale, recommended NIST controls grouped by implementation timeline
- Error page when a session cannot be scored; saved responses are kept
- CSRF protection on all forms; secure, HttpOnly, SameSite session cookies in production
- Production refuses to start without `SECRET_KEY` or `DATABASE_URL`
- Render deployment (gunicorn, one worker) with Render Postgres
- Seven hand-computed known-answer cases; tests for the report, security, and configuration (52 tests)
- `scripts/benchmark.py` and `scripts/collect_evidence.py`; dated evidence in `evidence/`
- `docs/ai-usage-log.md` running AI usage log

### Fixed
- Render ran on a temporary SQLite file because `DATABASE_URL` was not set; the app now refuses to start without it in production
- The benchmark script did not send a Referer header, so the HTTPS CSRF check rejected it; real browsers were never affected

### Known issues
See docs/risk-issue-log.md.

## [0.2.0] - 2026-10-11

Hard Stop 3 early validation release.

### Added
- Database persistence for exercise sessions and responses (SQLAlchemy 2.1, Flask-SQLAlchemy 3.1) — task T3
- `config.py`: reads `DATABASE_URL`; converts Render-style Postgres URLs for the psycopg 3 driver — task T4
- Postgres 16 test job in GitHub Actions alongside SQLite; both run every test on every pull request
- `/health` now reports database status, database engine, and SQLAlchemy version
- `scripts/inspect_db.py` to print stored sessions and responses
- `docs/environment.md`: environment variables, databases validated, known gaps
- Tests: persistence (6), configuration (4); 17 tests in total

### Changed
- Session cookie now holds only a random session ID; answers live in the database
- Re-submitting a decision replaces the earlier answer (one answer per decision, enforced by a database constraint)

### Fixed
- Timestamps were stored without a time zone and shifted by the server's offset on Postgres (I-09)

### Known issues
See docs/risk-issue-log.md (I-01, I-03, I-04, I-05, I-10 to I-14).

## [0.1.0] - 2026-10-03

Implementation Sprint I baseline.

### Added
- Dev container (Python 3.11) that builds the virtual environment automatically
- Flask application: scenario library, three-step decision flow, session summary, `/health`
- Content loader with fail-closed validation (`engine/content.py`)
- sc01 GPS spoofing scenario and mapping (draft, pending NFR-07 audit)
- Placeholder interfaces for the scoring engine and after-action report (`engine/scoring.py`, `engine/report.py`)
- Tests: 3 functional and 4 smoke tests; GitHub Actions runs them on every push to main and every pull request
- Documentation: architecture, engineering conventions, risk and issue log, changelog

### Changed
- Scenario content and rubrics stored as versioned JSON instead of database tables (Hard Stop 2, decision D2)
- Third scenario module corrected to Impact (TA0105)
- Dependencies split into runtime (`requirements.txt`) and development (`requirements-dev.txt`)
- README setup instructions rewritten for Codespaces and local installs

### Known issues
See docs/risk-issue-log.md.
