# Agent handoff: fleet-standards-2026-12-16

- Status: complete
- Provider/agent: claude
- Objective: Close the fleet-standards gaps: a site check that runs before every land (robots tags, banned glyphs), a root CONTEXT.md with the class declaration, handoff enforcement, and a clean README
- Worktree and branch: `../lodestone-site-wt-2026-12-16-fleet-standards-2026-12-16`, `agent/claude/2026-12-16-fleet-standards-2026-12-16`
- Base and head commits: base `c92a622`; head recorded at merge.
- Owned paths: `tools/site_check.py`, `tests/test_site_check.py`, `CONTEXT.md`, `README.md`, `.agents/repository-policy.json`
- Changed paths: `tools/site_check.py` (new), `tools/CONTEXT.md` (new), `tests/test_site_check.py` (new), `tests/CONTEXT.md` (new), `CONTEXT.md` (new), `README.md`, `.agents/repository-policy.json`, `.gitignore`
- Canonical inputs: the fleet bar of 2026-12-16 (session kit 49) and the audit of this repo against it; `Core/frameworks/methodology-library/meta/harness-discipline-spec.md` section 2.5 for the class declaration; the root CONTEXT.md of the cast-site repo as the pattern for this one
- Generated outputs: none
- External reads: the harness discipline spec and the sibling site repos' CONTEXT.md files, read only
- External writes: none
- Checks and results: `python3 tools/site_check.py` exit 0 ("site check ok", 9 files read). The same check run on the tree before this change exits 1 and names the em dash in README.md, so the gate can fail on a real fault. `python3 tests/test_site_check.py` ran 27 tests, all passing, exit 0. `.agents/bin/portability-check` exit 0. `python3 .agents/bin/agent_repo_audit.py --check` exit 0, "OK: no findings".
- Decisions made: (1) The site check and its tests are the two `pre_land` commands, so a land that drops the robots tag, opens robots.txt or brings a banned mark back is refused. (2) The check skips `.agents/` and `.intent/`, which machines write, so a kit update or a retirement record can never be refused by it. (3) `"handoff": {"enforce": true}` is set in the policy, so a land with a blank handoff field is refused; robot sessions are filled and never refused. (4) The repo stays document-shaped: the only code is the lint and it runs only inside a land. (5) The ladder fields (exposure, loss, label) are left for the shared classifier to set, not typed by hand.
- Signal: none, each decision is written where the next reader meets it: CONTEXT.md (sections "What runs before every land" and "Why most tests, evals and telemetry do not apply"), the policy file and the check's own header comment.
- Unresolved risks or decisions: Making the page public is still an open decision for the owner; when it is made, the robots files and the site check change in one commit. The handoff of 2026-11-23 stays blank because a past handoff is a record.
- Safest next action: none needed here. If a later land is refused by the site check, read its findings and fix the page, never the check, unless the page is being made public on purpose.
