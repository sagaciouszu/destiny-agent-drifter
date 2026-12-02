# v0.14.8 - Runtime leak guard and test registry

**2026-11-12**

## What's Changed

- New `tests/runtime-leak-guard.py` prevents runtime memory from leaking into
  published prompt material; 104 lines added to audit suite.
- `tests/suites.json` grows from 27 to 29 suites, adding the runtime leak
  guard check and updating manifest references.
- `tests/suite-manifest-test.py` refactored for single-suite registry loading.
- `ci.yml`: runtime leak check runs on every push, guard runs on fresh seeds.
- `setup.sh`: `--dry-run`, `GRIMOIRE_DB` local database, and dangling `lore/`
  recovery; keeps setup parallel without index build.
- `persona.json`: added `icon` field, stamped live schema version 1.13.0.
- `README.md`: distinct intros, corrected counts and demo labels; rebuilt around
  intro, demo and platform onboarding; corrected core-module and CI check counts.
- `INDEX.md`: added File locations section with absolute OpenCode paths.
- `TOOLS.md`, `AGENTS.md`: corrected stale coherency claims (C-001/C-003).
- Deep-tier token budget re-baselined to ~122K.
- `tests/master-audit.sh`: self-heals stale quote index before suites run.

## Verification

`bash tests/master-audit.sh` 29/29 suites, 68 database checks, 101 query
interface checks, 13/13 MCP contract checks.

---

# v0.14.7 - Fixture policy migration and test-name consolidation

> **Depends On:** INDEX.md
> **Token Estimate:** ~152 tokens
**2026-11-12**

## What's Changed

- All test fixtures (golden-voice, sample-conversation, multiturn, scenarios,
  tape-generator, test-suite) now use synthetic text scoring >= 55 on the
  persona voice scorer; none match canon (verify --exact: NOT FOUND).
- 8 persona-prefixed test scripts renamed to generic template slot names.
- `suites-lib.sh` retained as independent audit representation (cross-check).
- `golden-voice-test.sh` now calls renamed `voice-scorer/validate-response`.
- `README` audit-count claim corrected (Drifter 27/27, Eris 22/22).
- Accidental drift reconciled: `.gitignore`, `ci.yml` unified.

## Verification

- `bash tests/master-audit.sh`: Drifter 27/27, Eris 22/22.
- `python3 tests/persona-freshness.py`: rc 0.
- `python3 lore/tests/conformance.py`: PASS.