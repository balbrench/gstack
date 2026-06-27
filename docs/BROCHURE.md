# gstack

### Turn Claude Code into a virtual engineering team.

**One builder. A CEO, an eng manager, a designer, a reviewer, a QA lead, a security officer, and a release engineer. Twenty-three specialists and eight power tools. All slash commands, all Markdown, all free, MIT licensed.**

---

## Part One — The Pitch

### The problem

AI coding tools give you a faster typist. You still do all the thinking: framing the product, locking the architecture, catching the slop, finding the bug that passes CI and blows up in production, writing the tests, shipping the PR. A blank prompt is a blank page. The model will happily build the wrong thing, beautifully.

A real team doesn't work that way. A real team has roles. Someone challenges the scope. Someone owns the data flow. Someone refuses to merge code they haven't reviewed. The structure is what turns ten smart people into a shipping machine instead of ten sources of chaos.

### The answer

gstack gives the agent that structure. It is a set of slash-command skills that turn one Claude Code session into a full engineering org, each role with a job and a place in the sprint:

**Think → Plan → Build → Review → Test → Ship → Reflect.**

Each step feeds the next. `/office-hours` writes a design doc that `/plan-ceo-review` reads. `/plan-eng-review` writes a test plan that `/qa` picks up. `/review` catches bugs that `/ship` verifies are fixed. Nothing falls through the cracks, because every step knows what came before it.

This is not a copilot. It is a process you can run end to end, ten times in parallel.

### Who it's for

- **Founders and CEOs**, especially technical ones who still want to ship.
- **First-time Claude Code users** who want structured roles instead of a blank prompt.
- **Tech leads and staff engineers** who want rigorous review, QA, and release automation on every PR.

### Built by someone who ships

gstack is built by Garry Tan, President and CEO of Y Combinator, who has worked with thousands of startups from Coinbase to Instacart to Rippling, and who was an early engineer, PM, and designer at Palantir before cofounding Posterous. He uses gstack every day. It is his open-source software factory, shared because these tools should be available to everyone.

The premise is simple. With the right tooling, a single builder can move faster than a traditional team. gstack is how.

### What a sprint looks like

```
You:    I want to build a daily briefing app for my calendar.
You:    /office-hours
Claude: [asks about the pain, then pushes back on the framing]
        You said "daily briefing app." What you described is a personal
        chief of staff AI. [extracts 5 capabilities, challenges 4 premises,
        generates 3 approaches with effort estimates, writes a design doc]

You:    /plan-ceo-review     [challenges scope, runs a 10-section review]
You:    /plan-eng-review     [ASCII data-flow diagrams, test matrix, failure modes]
You:    Approve plan.        [writes 2,400 lines across 11 files in ~8 minutes]
You:    /review              [auto-fixes 2 issues, flags a race condition for you]
You:    /qa https://staging.myapp.com
                             [opens a real browser, finds a bug, fixes it, adds a test]
You:    /ship                [tests 42 → 51, opens the PR]
```

Eight commands, end to end. You said "app." The agent said "you're building a chief of staff," because it listened to your pain, not your feature request.

### The roles

| Skill | Your specialist | What they do |
|-------|-----------------|--------------|
| `/office-hours` | YC Office Hours | Six forcing questions that reframe your product before you write code. |
| `/plan-ceo-review` | CEO / Founder | Find the 10-star product hiding inside the request. Four scope modes. |
| `/plan-eng-review` | Eng Manager | Lock architecture, data flow, diagrams, edge cases, tests. |
| `/plan-design-review` | Senior Designer | Rate each design dimension 0-10, then edit the plan to get there. |
| `/design-consultation` | Design Partner | Build a complete design system from scratch. |
| `/design-shotgun` | Design Explorer | Generate 4-6 AI mockup variants, compare them in your browser, iterate. |
| `/design-html` | Design Engineer | Turn an approved mockup into production HTML that actually reflows. |
| `/review` | Staff Engineer | Find the bugs that pass CI but break production. Auto-fix the obvious ones. |
| `/investigate` | Debugger | Systematic root-cause debugging. No fixes without investigation. |
| `/qa` | QA Lead | Test your app in a real browser, fix bugs, generate regression tests. |
| `/cso` | Chief Security Officer | OWASP Top 10 and STRIDE threat model with concrete exploit scenarios. |
| `/ship` | Release Engineer | Sync, test, audit coverage, push, open the PR. Bootstraps test frameworks. |
| `/land-and-deploy` | Release Engineer | Merge, wait for CI and deploy, verify production health. |
| `/canary` | SRE | Post-deploy monitoring loop for console errors and regressions. |
| `/document-release` | Technical Writer | Update every doc that drifted, with a Diataxis coverage map. |
| `/retro` | Eng Manager | Team-aware weekly retro across all your projects and AI tools. |

Plus power tools: `/codex` (independent second opinion from OpenAI's Codex), `/autoplan` (CEO → design → eng review in one command), `/pair-agent` (share one browser across agents from different vendors), `/careful` `/freeze` `/guard` (safety guardrails on demand), and `/learn` (memory that compounds on your codebase across sessions).

### Why it works at scale

gstack is good with one sprint. It is transformative with ten running at once. The sprint structure is what makes parallelism possible. Without a process, ten agents is ten fires. With think-plan-build-review-test-ship, each agent knows exactly what to do and when to stop. You manage them the way a CEO manages a team: check in on the decisions that matter, let the rest run. Running 10 to 15 parallel sprints is the practical max today.

### What it costs

Free. MIT licensed. No premium tier, no waitlist, no seats. Fork it, improve it, make it yours.

### Install in 30 seconds

Requirements: Claude Code, Git, Bun v1.0+ (Node.js on Windows).

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git \
  ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

Then run `/office-hours` and describe what you are building. You will know inside one sprint whether this is for you.

---

## Part Two — The Technical Brief

This half is for the engineer evaluating gstack for a team. Everything below is in the repository and verifiable.

### What it actually is

gstack is not a monolithic application. It is three things in one repo:

1. **Skills** — each top-level directory (`office-hours/`, `review/`, `ship/`, `cso/`) is a slash command. Each contains a `SKILL.md` that is a prompt template read by the agent, not a script. The skill turns the model into a specialist with a defined methodology.

2. **Two compiled CLI binaries**, built with Bun:
   - `browse/` — a headless Chromium CLI on Playwright that gives the agent real eyes: clicks, screenshots, DOM inspection, roughly 100ms per command, plus a Chrome extension sidebar.
   - `design/` — a CLI over the GPT Image API for generating and comparing design mockups.

3. **A code-generation pipeline** — every `SKILL.md` is generated from a `.tmpl` template by `scripts/gen-skill-docs.ts`. You edit the template, run `bun run gen:skill-docs`, and the docs regenerate. Shared resolvers keep writing style, jargon glossing, and security documentation consistent across all 56 templates instead of copy-pasted.

### By the numbers

| Dimension | Value |
|-----------|-------|
| Tracked files | ~1,170 |
| TypeScript source files | ~700 |
| Test files | 434 (roughly 1.6 tests per source file) |
| Supported AI agents | 10 (Claude Code, Codex, Cursor, OpenCode, Factory, Slate, Kiro, Hermes, GBrain, OpenClaw) |
| License | MIT |

### Architecture highlights

**Platform-agnostic by design.** Skills never hardcode framework commands, file patterns, or directory structure. They read `CLAUDE.md` for project config. If a setting is missing, the skill asks once and persists the answer back to `CLAUDE.md`, so it never asks twice. The project owns its config; gstack reads it.

**Host abstraction.** Adding support for a new AI agent is one TypeScript config file in `hosts/`, zero code changes. The registry in `hosts/index.ts` derives the `Host` type from the configs.

**The browser binary.** `browse/` drives a real Chromium through Playwright with a dual-listener HTTP server. A local listener (127.0.0.1) exposes the full command surface and is never forwarded. A tunnel listener exposes a locked allowlist of 26 browser-driving commands behind a scoped token, with root tokens rejected over the tunnel. This is what lets `/pair-agent` share one browser across agents from different vendors with real isolation: scoped tokens, per-tab ownership, rate limiting, and activity attribution.

**Layered prompt-injection defense.** When the sidebar agent reads a hostile web page, six layers stand between that page and your session: content datamarking and hidden-element stripping (L1-L3), a bundled ONNX ML classifier scanning page content locally (L4), a Claude Haiku transcript vote on conversation shape (L4b), a random canary token that catches session exfiltration across text, tool args, URLs, and file writes (L5), and a verdict combiner that requires two classifiers to agree before blocking (L6), which suppresses single-model false positives on instruction-heavy pages like Stack Overflow. Thresholds are tuned and documented: BLOCK at 0.85 cross-confirmed, a higher 0.92 solo gate for label-less content classifiers. Opt into a DeBERTa-v3 ensemble for 2-of-3 agreement, or kill the scan with `GSTACK_SECURITY_OFF=1`.

**Redaction at every external sink.** A shared engine in `lib/redact-patterns.ts` and `lib/redact-engine.ts` scans the exact bytes headed for any external destination (Codex dispatch, a GitHub issue or PR body, a pushed commit) for credentials, PII, and legal content. Three tiers: HIGH credentials block, MEDIUM PII confirms interactively, LOW is informational. It is a calibrated guardrail, honest about being a guardrail and not airtight enforcement, designed to catch the 99% accident case without crying wolf.

**Memory that compounds.** Durable decisions and their rationale are captured in an append-only, event-sourced store per project so neither you nor the agent re-litigates a settled call. This works with the file store alone; optional GBrain semantic search layers on top for "where is X handled" and "what did we decide last time" queries.

### Testing and evaluation

gstack eats its own dog food on quality. The test system is tiered:

- **Free tests** (`bun test`, under 2 seconds): static skill validation, generator quality checks, and browse integration tests. Run before every commit.
- **Paid evals** (`bun run test:evals`): LLM-as-judge quality evals plus end-to-end tests that drive real `claude -p` sessions. Diff-based selection runs only the tests your change touches, capped around \$4 per run.
- **Two-tier CI:** gate-tier tests (safety guardrails, deterministic functional checks) block merge; periodic-tier tests (quality benchmarks, model-specific, external-service) run weekly.

End-to-end runs stream tool-by-tool in real time and persist to a local eval store with automatic comparison against the previous run.

### Engineering discipline baked into the repo

- **Hermetic local E2E.** Every runner spawns children through a scrubbed, seeded environment so local eval signal matches CI and operator state never leaks into tests.
- **Generated docs, single source of truth.** Skill documentation, the redaction taxonomy, and the jargon list flow from resolvers, so the docs cannot drift from the engine.
- **Commit hygiene.** The project standard is one logical change per commit, with mechanical refactors split from behavior changes, and a redaction guard on push.
- **Upgrade migrations.** On-disk state changes ship with migration scripts that the upgrade skill runs automatically.

### Honest engineering notes

This brochure was produced alongside a four-track code review of the repo. The review found a healthy codebase with strong test coverage, accurate internal documentation, and no critical architectural defects. It also found real, fixable issues worth knowing about: a handful of resource-cleanup tightenings in the browser server, a regex boundary case in the AWS-secret redaction pattern, and one dead dependency. None block adoption. We list them because a tool that runs your security audits should be honest about its own. The fixes are small and well-scoped.

### Get started

```bash
# Install
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git \
  ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup

# Team mode: teammates get gstack automatically, auto-updating, no vendored files
(cd ~/.claude/skills/gstack && ./setup --team)

# Try it
/office-hours      # describe what you are building
/review            # on any branch with changes
/qa <staging-url>  # open a real browser and find bugs
```

Documentation lives in `docs/skills.md` (deep dives for every skill), `ARCHITECTURE.md` (system internals), `BROWSER.md` (full browse reference), and `CONTRIBUTING.md` (dev setup and testing).

---

*gstack is free, MIT licensed, and open source. Fork it and make it your own.*

*We're hiring builders who want to ship at AI-coding speed and help harden gstack: ycombinator.com/software*
