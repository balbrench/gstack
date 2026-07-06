# gstack Solution Review — End-to-End Gaps + Install/Usability Improvements

**Date:** 2026-07-06 · **Version reviewed:** 1.58.5.0 (commit 11de390)
**Method:** Full-source audit across four dimensions (install/setup, first-run UX,
testing/CI/release, docs/architecture consistency), plus an empirical fresh-machine
install run in a clean Linux container (bun 1.3.11, node 22, restricted network —
a realistic corporate-proxy environment).

This review deliberately covers the *end-to-end process*: clone → setup → first
skill invocation → daily use → upgrade → uninstall, and the contributor loop
(test → CI → release) that keeps it healthy.

---

## Executive summary

gstack's skill content is deep and the generation pipeline has real guardrails
(freshness dry-run gate, token ceiling, per-host failure fatality, hermetic E2E).
The gaps cluster in four places:

1. **The install is all-or-nothing and fails ugly.** A single Playwright Chromium
   download failure aborts the entire install with a raw Node stack trace and
   **zero skills installed** — verified empirically. Most of gstack doesn't need
   a browser.
2. **Docs and reality have drifted.** README advertises `--host cursor`/`--host
   slate` that setup rejects; three hand-maintained skill catalogs disagree;
   CLAUDE.md/ARCHITECTURE.md describe components that no longer exist.
3. **There is no preflight, no release artifact, and no deterministic upgrade.**
   No `gstack-doctor`, zero git tags, everyone compiles locally, and upgrading is
   285 lines of agent-executed prose.
4. **CI has a striking blind spot:** the ~700-file free unit suite runs on **no
   Linux PR gate** — only a 13-file curated subset on Windows.

The highest-leverage fixes (fail-soft setup, `gstack-doctor`, generated
single-source catalogs, a Linux free-test workflow) are each small relative to
the codebase and would remove most of the first-run failure surface.

---

## Part 1 — Empirical fresh-install run (what a new user actually experiences)

Environment: clean Linux container, bun + node + git present, outbound network
via corporate-style proxy (Playwright CDN blocked). This is a common enterprise
setup, not an exotic one.

### E1. One blocked download = zero skills installed (HIGH)

`./setup` spent minutes successfully generating ~893K tokens of skill docs and
compiling five binaries, then hit `bunx playwright install chromium`
(`setup:483`), retried the download 5×, and **aborted before the skill-linking
phase ever ran**. Result: `~/.claude/skills/` empty, `~/.gstack/` never created.
Every non-browser skill (office-hours, review, ship, spec, investigate, cso —
the majority of the product) would have worked fine.

**Fix (SHIPPED on this branch):** Browser install is now non-fatal — setup
links every skill, prints a degraded-mode warning + recovery command, and
exits 0. `GSTACK_SKIP_PLAYWRIGHT=1` (previously set by windows-setup-e2e.yml
but read by nothing) is now honored.

### E2. The friendly error message is unreachable code (HIGH — confirmed bug)

Setup has a good failure message at `setup:507-515` ("gstack setup failed:
Playwright Chromium could not be launched"). It never prints. `set -e`
(`setup:3`) aborts the script the moment the `( cd ...; bunx playwright install
chromium )` subshell at `setup:481-484` returns non-zero — so the user's last
output is a raw Node stack trace from `browserFetcher.js`. Verified in both runs.

**Fix:** `bunx playwright install chromium || true` (the launch re-check at
`setup:507` is the real gate), or wrap in `if ! (...)`.

### E3. Setup doesn't detect an already-usable Chromium (MEDIUM)

The container had a working Chromium at `PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`,
yet setup still attempted the download. `ensure_playwright_browser`
(`setup:252-264`) swallows the launch error silently (`2>/dev/null`), so there's
no way to tell *why* the check failed (missing browser vs. missing system libs
vs. root-sandbox issue) — each has a different fix.

### E4. `./setup --host cursor` hard-fails despite README advertising it (HIGH)

Verified: `Unknown --host value: cursor (expected claude, codex, kiro, factory,
opencode, openclaw, hermes, gbrain, or auto)`. README's install table
(`README.md:114-124`) lists `--host cursor` and `--host slate` as supported;
`hosts/cursor.ts` and `hosts/slate.ts` exist and are registered in
`hosts/index.ts:21`, but setup's accept-list (`setup:104`) was never updated.
Root cause: setup reimplements host linking imperatively per host
(`setup:1085-1194`) instead of iterating the typed `HostConfig` registry.

### E5. `bun test` on a fresh clone fails without a browser download (MEDIUM)

CLAUDE.md and CONTRIBUTING pitch `bun test` as "free, <2s". On a fresh clone the
browse integration tests fail with Playwright's "Executable doesn't exist" box.
There is no documented `bun test --exclude browse` path for contributors who
haven't (or can't) download Chromium.

---

## Part 2 — Install & lifecycle gaps

### I1. No preflight / doctor command (HIGH)

The only prerequisite checked up front is `bun` (`setup:6-15`). Git is required
(used at `setup:398`, `setup:1214`) but never checked. Node-on-Windows is
asserted only deep inside one branch (`setup:489-493`). There is no
`bin/gstack-doctor`; missing gh/codex/gemini/ngrok/OpenAI-key surface only at
the moment a skill fails.

**Fix:** Ship `bin/gstack-doctor` printing a green/red table: bun, git, node,
Chromium launch, `gh auth status`, `codex` auth, `gemini`, `ngrok`,
ANTHROPIC/OPENAI keys, disk space. Call it at the top of `setup`, reference it
in README Troubleshooting, and make it the Quick Start step 0 ("verify install").

### I2. Uninstall misses five hosts (HIGH)

`bin/gstack-uninstall` removes Claude, Codex, Factory, Kiro installs
(`bin/gstack-uninstall:164-192`) but has no block for OpenCode
(`~/.config/opencode/skills/gstack*`), Cursor, Slate, Hermes, or gbrain-host
installs. The README manual-removal fallback (`README.md:359-362`) has the same
omissions. It also leaves the `## gstack` / `## Skill routing` sections in every
project's CLAUDE.md (documented at `README.md:372-374`, but easy to miss — and
those sections were machine-injected by `gstack-team-init`, so the markers are
known and strippable).

**Fix:** Drive both setup linking and uninstall from `ALL_HOST_CONFIGS[].globalRoot`
so a newly registered host can never be forgotten. Offer CLAUDE.md block removal.

### I3. Upgrade is agent-executed prose, not a command (MEDIUM)

`gstack-upgrade/SKILL.md` is ~285 lines of bash Claude must faithfully execute:
6-branch install-type detection, `git reset --hard origin/main` (destroys local
changes; stash-warned), re-setup, migration re-run, vendored-copy sync.
Correctness depends on an LLM following prose. Additionally, migrations are
**silently skipped** whenever `~/.gstack/.last-setup-version` is absent
(`setup:1210-1212`) — a user who cleared their state dir skips all 10 repair
migrations with no warning.

**Fix:** Move the deterministic core into `bin/gstack-upgrade`; the skill just
invokes it and narrates. Warn (don't silently skip) when the version marker is
missing but installed state exists.

### I4. No release engineering (MEDIUM)

Zero git tags, no release workflow, no prebuilt binaries — every user compiles
~58MB binaries locally, which is why bun is a hard prerequisite on all
platforms. There's no version→commit mapping for rollback ("what did v1.57
look like?" requires CHANGELOG archaeology).

**Fix:** Tag `main` on every VERSION bump (one small workflow). Optionally
attach prebuilt per-platform binaries to releases so `./setup` can download
instead of compile — this also removes the "Bun version drift" class of install
failures (bootstrap pins 1.3.10 at `setup:9`, README says "v1.0+" at
`README.md:45`, package.json says `>=1.0.0`).

### I5. Windows copies go permanently stale (MEDIUM, known but unmitigated)

On Windows without Developer Mode, `_link_or_copy` (`setup:43-64`) copies
instead of symlinking, so every `git pull` leaves stale skills until the user
remembers to re-run `./setup`. The only mitigation is a printed note.

**Fix:** Install a git `post-merge` hook during Windows setup that re-runs the
link phase, or attempt a real symlink first and only fall back when it fails
(Developer Mode users currently get copies they don't need).

### I6. "Install — 30 seconds" (LOW)

The header claim (`README.md:43`) omits `bun install`, a full binary build, a
~150MB Chromium download, and possible sudo font/brew installs. Realistic first
run is minutes. Under-promising here costs nothing; a broken promise costs trust.

---

## Part 3 — First-run and daily-use gaps

### U1. The skill catalog is triple-maintained and all three copies disagree (HIGH)

- The Step-1 install paste (`README.md:51`) omits `/spec`, `/diagram`,
  `/make-pdf`, `/health`, `/pair-agent`, `/sync-gbrain`, `/open-gstack-browser`,
  `/context-save`.
- The Troubleshooting paste (`README.md:480-486`) restores three of those but
  still omits `/spec`, `/diagram`, `/make-pdf`, `/health`.
- The README tables never mention 8 shipped skills (`/health`, `/context-save`,
  `/plan-tune`, `/skillify`, `/scrape`, `/landing-report`, `/benchmark-models`,
  `/model-overlays`).
- `AGENTS.md` (53 rows), `docs/skills.md`, and the generated `gstack/llms.txt`
  are each different again.

`/spec` — heavily featured in the router and the sprint narrative — appears in
*neither* CLAUDE.md paste a new user installs.

**Fix:** One registry (the same one feeding `llms.txt` and
`proactive-suggestions.json`) generates: the README tables, the CLAUDE.md paste,
`AGENTS.md`, and `docs/skills.md` index — with a freshness dry-run gate like the
SKILL.md one. Hand-curation guarantees drift at this scale (55 skills).

### U2. The router "front door" is invisible to the users who need it (MEDIUM)

The new router (commit 11de390) is exactly the right idea for 55 skills, but its
triggers are `gstack`, `which gstack skill`, `route this with gstack`
(`SKILL.md:10-13`) — a brand-new user doesn't know the word "gstack" is the
magic token, and the README never mentions the router at all.

**Fix:** Add natural-language triggers ("which skill should I use", "what should
I run", "help me choose") and make the router Quick Start step 0: "Not sure?
Type `gstack`." This also doubles as the missing "verify install worked" step.

### U3. No consolidated config reference for ~24 keys (MEDIUM)

`bin/gstack-config` defines ~24 keys (`bin/gstack-config:111-146`); the only
documentation is a comment header written into the user's own `config.yaml`
after their first `set`. The README mentions 3 keys. Notably invisible:
`explain_level` (built specifically for the README's stated "first-time Claude
Code users" audience) and `codex_reviews`.

**Fix:** Generate `docs/config.md` from the DEFAULTS table; link from README.

### U4. Paid-by-default behavior is undisclosed (MEDIUM)

`codex_reviews` defaults to `enabled` (`bin/gstack-config:125`): `/review`,
`/ship`, `/autoplan`, plan reviews, and `/document-release` will make paid Codex
calls whenever Codex is authenticated. Design skills need an OpenAI key
(`design/src/auth.ts:87-128`). The README Requirements block (`README.md:45`)
lists none of this.

**Fix:** A "Costs & auth" table near Install: skill → required login/key →
default → off switch (`gstack-config set codex_reviews disabled`, etc.).

### U5. ~5K tokens of always-loaded overhead, no lite profile (MEDIUM)

All 55 skills' frontmatter descriptions load into every Claude session (~5K
tokens) plus the ~1K-token CLAUDE.md paste the README mandates — before the
user types anything. Setup has no `--only`/`--profile` subset flag.

**Fix:** `./setup --profile core` (office-hours, spec, review, ship, qa, browse,
router) with the router lazily routing to uninstalled skills ("run `./setup
--profile full` to enable /design-shotgun"). Also trim the CLAUDE.md paste to
the two load-bearing lines (browse routing + never-use-chrome-MCP); native
frontmatter discovery already handles the rest.

### U6. First-run activation is consumed silently for non-git users (LOW)

`generate-first-run-guidance.ts:20-26`: for `nongit`/empty detection the
one-time nudge shows nothing yet still marks `.activated` — the onboarding
moment is permanently spent with zero output.

---

## Part 4 — Testing, CI, and release-gate gaps

### T1. The free unit suite runs on no Linux PR gate (HIGH)

~700 `*.test.ts` files run in CI only as: a hardcoded ~13-file subset on Windows
(`windows-free-tests.yml:108-123`), make-pdf tests (path-gated), and the *paid*
eval files. A regression in any other free test lands on main unless someone
happened to run `bun test` locally. This also silently disables several static
"tripwire" guards the architecture relies on (hermetic-wiring, setup-raw-`ln`,
diagram-render drift, CDP session cleanup) — they're free tests too.

**Fix:** One Linux workflow running the full free suite (shards already exist
via `scripts/test-free-shards.ts`) on every PR. This is the single
highest-value CI change available.

### T2. version-gate is path-gated and fails open (MEDIUM)

`version-gate.yml:4-8` triggers only when VERSION/CHANGELOG/package.json change
— a code-only PR bypasses it entirely, so nothing in CI forces a version bump or
CHANGELOG entry. `compare-pr-version.ts` fails open on error/offline
(`:30-38,:45-46,:60-63`) and never verifies a CHANGELOG entry exists.
VERSION↔package.json drift is checked only at /ship time and by a free test
(see T1 — which doesn't run).

### T3. Every PR pays for 13 eval runners even when nothing is selected (MEDIUM)

`evals.yml` has no `paths:` filter (`:2-5`): docs-only PRs still launch the
image build plus a 13-runner `ubicloud-standard-8` matrix, each doing
checkout+deps+full build before touchfile selection decides to skip everything.

**Fix:** A cheap pre-job runs `eval:select` against the diff and skips the
matrix (or individual shards) when zero tests are selected.

### T4. The setup script itself has no macOS/Linux CI (MEDIUM)

The 1,531-line `./setup` is exercised end-to-end only on Windows (and even
there, only `bun run build` + binary checks, `windows-setup-e2e.yml:60-63`).
E1/E2/E4 above — all real, all in setup — are exactly the class of bug a clean
`docker run ./setup && test -L ~/.claude/skills/qa/SKILL.md` job would catch.

### T5. Stochastic tests remain gate-tier (LOW)

`plan-ceo-review-plan-mode` sits at `gate` (`touchfiles.ts:533`) while the
adjacent comment measures its compliance at ~50-67%/run; `--retry 2` masks
rather than fixes, and a bad day reds unrelated PRs.

---

## Part 5 — Documentation & architecture consistency

### D1. Stale claims that actively mislead (MEDIUM)

- **CLAUDE.md:422-434** insists `browse/dist`/`design/dist` binaries "are
  tracked by git" and must never be staged. Verified false: `git ls-files`
  returns zero files there; they're properly gitignored. Contributors are being
  warned about a hazard that no longer exists.
- **ARCHITECTURE.md:94,176** describes the "sidebar-agent process" as the live
  security architecture; that component was deleted in v1.14.0.0 (the classifier
  now lives in `security-sidecar-entry.ts`). TODOS.md:1010-1043 still carries an
  open TODO against the deleted file.
- **docs/ADDING_A_HOST.md** documents 8 hosts; the registry has 10
  (`hosts/index.ts:21` adds hermes, gbrain).
- Vendoring: skills render "Vendoring is deprecated" while README still markets
  vendored-install sync (`README.md:234`).

**Fix:** Correct the four spots; add a cheap CI grep forbidding `sidebar-agent`
in `*.md` outside CHANGELOG (the repo already uses this static-tripwire pattern
extensively — apply it to docs).

### D2. No SECURITY.md; a real data-flow disclosure gap (HIGH)

README's Privacy section promises "code, file paths, prompts never sent"
(`README.md:449-450`) — about telemetry. Adjacent and undocumented: the
prompt-injection defense sends scanned page content/tool output to the
Anthropic API via the Haiku transcript classifier, and downloads ML models
(112MB TestSavantAI; optional 721MB DeBERTa). `/pair-agent` auto-starts a
public ngrok tunnel with only contributor-facing docs of what it exposes.
There is also no vulnerability-disclosure policy.

**Fix:** Root `SECURITY.md`: what leaves the machine and when, model downloads
and sizes, tunnel exposure summary (link `docs/REMOTE_BROWSER_ACCESS.md`), kill
switches (`GSTACK_SECURITY_OFF`, ensemble opt-in), disclosure contact. Link it
from the README privacy section.

### D3. TODOS.md backlog hygiene (LOW)

2,458 lines, 184 items, ~23 completed items unpruned, contradictory statuses
("v1 SHIPPED" + "Status: IN PROGRESS", TODOS.md:1024-1026), and two multi-phase
efforts (browser-skills Phases 2-4, plan-tune E1-E7) stalled across ~50
releases. Archive shipped items; track phased work as issues.

### D4. Generator hygiene (LOW)

`scripts/gen-skill-docs.ts:21` imports five helpers from
`resolvers/codex-helpers` then redefines all five locally (`:183,:193,:483,
:494,:608`) — two silently divergeable implementations. The same file repeats
one flag-parsing IIFE five times (`:78,:97,:113,:131,:151`).

---

## Prioritized roadmap

**Week 1 — stop losing installs (small, high yield) — SHIPPED on this branch:**
1. ~~Fail-soft setup: skills link first, browser optional, fix the `set -e`
   swallowed-error bug (E1, E2, E3).~~ Done — browser failure is now non-fatal
   with a clear warning; `GSTACK_SKIP_PLAYWRIGHT=1` honored.
2. ~~Wire cursor/slate into setup + auto-detect (E4).~~ Done — plus generic
   host linking/uninstall so future hosts can't be forgotten; the uninstall
   host-coverage gap (I2) and the real-directory Claude skill cleanup bug are
   also fixed.
3. ~~`bin/gstack-doctor` + Quick Start step 0 (I1).~~ Done — with `--preflight`
   mode called from setup; README Quick Start + Troubleshooting updated, the
   "30 seconds" claim corrected (I6).
4. ~~Linux free-test workflow on every PR (T1).~~ Done — 4-shard matrix in the
   prebaked CI image. Bringing the suite up on Linux immediately caught a real
   Linux-only product bug (gstack-codex-session-import imported an arbitrary
   cwd file on empty sessions dir — GNU vs BSD xargs) and one
   author-machine-only test.

**Week 2 — kill the drift class permanently:**
5. Generate all skill catalogs (README tables, CLAUDE.md paste, AGENTS.md,
   docs/skills.md) from one registry with a freshness gate (U1, D1).
6. Generate `docs/config.md` from the gstack-config DEFAULTS table (U3).
7. Drive setup linking AND uninstall from `ALL_HOST_CONFIGS` (E4, I2).
8. Fix the four stale-doc spots + docs grep tripwire (D1).

**Week 3 — lifecycle + trust:**
9. `SECURITY.md` + "Costs & auth" README table (D2, U4).
10. Deterministic `bin/gstack-upgrade`; git tags on VERSION bump (I3, I4).
11. `./setup --profile core` lite install; router NL triggers (U5, U2).
12. Clean-install setup E2E on Linux/macOS in CI; eval matrix pre-gate (T4, T3).

The pattern behind most findings: **anything maintained by hand in two places
has already drifted** (host lists, skill catalogs, version claims, architecture
prose), while everything driven from a single generated source (SKILL.md
pipeline, hermetic env, static tripwires) has stayed correct. The fix is almost
always "make the second copy generated" — a pattern this codebase already
executes well where it's been applied.
