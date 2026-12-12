# claude-skills Dev Log

## 2026-12-08 — session-context-sync: ADR implementation sync (Step 4A-2)
- **Why (Will, 12-08):** after code work, the canonical Notion ADR pages should carry a dated, evidence-backed
  implementation record, kept separate from the ADR's decision status.
- **Skill:** new **Step 4A-2** after 4A-new: find the exact ADR ID through 🗂️ Terra ADRs (stop if ambiguous), add a
  dated update without overwriting earlier ones (status, repo/branch/SHA, paths, implementer, exact test commands +
  real results, evidence, gaps). It never marks an ADR Verified, never infers implementation, and never puts
  secrets in Notion. Also added to the Target Overview, Step 2, the Step 3 preview, and the `adr` skip key.
- **Adapted from Will's text:** test results come from output Will pasted, or from a PIOS/pios-algo agent-built
  slice (Prime Directive 1). The rule "don't change project status" is scoped to this step only, because Step
  4A-props still sets project Status.

## 2026-12-04 — Machine handoff note: sync writes it, load hub reads it (HUB.md v2.7, HUB_STATE rev 103)
- **Why (Will, 12-04):** "handoff note should always be a thing in sync skill and load hub command should leverage
  it." Will was moving to the other laptop. That day's handoff had been written into Cross-Project Notes around line 510
  of HUB_STATE, past Linear Fetch Mode's 80-line cap, so a compliant `load hub` would never have read it.
- **HUB_STATE rev 103:** new fixed-shape `## Handoff (latest sync)` section right under the header comments (≤12 lines,
  overwritten every sync). The 12-04 note moved there from Cross-Project Notes.
- **session-context-sync:** new **Step 4C-2**. It runs on every sync and can't be skipped. It gathers `hostname` and
  `git status -sb` / `log -1` per touched repo, and writes From / Repos / New repos / Do first / On Will / Not carried.
  It is also added to the Target Overview, Step 2, the Step 3 preview and Step 5.
- **HUB.md v2.7:** Startup step **2a** reads the handoff. On a different machine it checks the listed repos and commits,
  flags anything missing or behind, and offers (never runs) the clone line. On the same machine it stays quiet unless
  items are open. The orientation line gets a `handoff:` segment. Linear Fetch Mode now reads the Handoff section first.
- **Regression found and fixed:** `1a088a7` ("Step 4E-2 dev-log mirror", rebased 12-04) had replaced the repo's
  SKILL.md (742 lines) with an older 357-line copy that has no Step 4E-2. The skill Claude loads is the synced plugin
  copy (927 lines), so syncs weren't affected. The repo copy is rebuilt from that live copy plus Step 4C-2, and the
  synced copy is updated to match. A future plugin sync could overwrite the synced copy; the repo is the source.

## 2026-11-29 — session-context-sync: AI-Context target; HUB_STATE rev 93
- **Skill (`99348ed`):** AI-Context added as a sync target: draft method cards in `inbox/`, pointers for facts, Step 4F,
  preview block, `aicontext` skip option, three error rows. The request was written against an older copy of the skill
  (five targets, "Step 4E"); the repo already had DEV_LOG as 4E and task reconciliation, so both stayed and this became
  4F. Added beyond the request: a "yes" to the sync preview never approves a card; the contract README wins.
- **Hub exception (Will, 11-29):** during a sync, Claude may run one test command,
  `python -m unittest discover -s tools/tests -q` in AI-Context. It lives in the skill; HUB.md is unchanged.
- **HUB_STATE (`65441ee`, `d81055f`, rev 93):** pios-algo section refreshed; bridge-PC setup step shown on load until done.
  **Mistake and fix:** the first refresh preview showed only the new text, so it silently dropped "sizing always from
  the book, never the $1M". Restored before commit. A preview that replaces text must also list what it removes.
- **First sync with the new target:** 5 draft cards, 2 amendments (one contradiction: *Quiet by default* vs unattended
  jobs that must log success; Will agreed on the fix).
- **Drift:** the claude.ai copy of this skill lists five targets, without DEV_LOG or reconciliation.

## 2026-11-21 — HUB_STATE rev 91: pios-algo platform move done; machine move; v2.6 slices on main
- **HUB_STATE rev 91:** pios-algo section overwritten (slices 1-3 done: redaction, paper engine, data layer, bar store, deterministic IDs + event store through `57e9309`; forward paper starts Mon 11-23 on the old PC; Will's database switches and key reset as blockers). Cross-Project Notes: Will continues on the other computer; clone/pull pios-algo + claude-skills only, will-strategies stays on the old PC.
- **HUB_STATE fix (later 11-21):** pios-algo origin set to `PIOS-ALGO.git`; the old URL pushes but fails to fetch, so the hub now says to clone the new URL.
- **HUB.md v2.6 wording:** agent slices run on main with no branches and Will commits (Will, 2026-11-21: "No, I don't want any branches"); the agent never commits or pushes.

## 2026-11-20 (night) — HUB.md v2.6: agent-built slices exception; PIOS learning gate kept as review
- **HUB.md:** Prime Directive 1 gets a second exception (Will, 2026-11-20): for projects Will names (PIOS, pios-algo), an agent may write code, run tests and lint and open a branch per slice, one task at a time from accepted ADRs and the task list, ending each slice with a review note. Will reviews and merges; the agent never merges, pushes to main, changes ADRs or doctrine, touches live-money paths or handles secrets; ambiguous or conflicting ADRs stop the slice. Kept inside the 80-line read window, under the rule it modifies.
- **HUB_STATE (PIOS):** the learning gate no longer blocks feature code; it is kept as review of the agent's slices, and the learning track continues through those reviews.
- Why: Will chose "skeletons first, then agent slices with review per slice" over pausing or a single final review of a large AI-built system.

## 2026-11-20 — HUB.md v2.5: Prime Directive 1 exception for the daily paper task; HUB_STATE rev 90
- **HUB.md:** Prime Directive 1 now names one narrow exception (Will, 2026-11-20): a scheduled will-strategies paper-trading task may run its pipeline unattended (capture, paper runner on approved frozen specs, logs, report). Never orders, code/spec/rule edits, approvals or commits. Interactive sessions are unchanged unless Will grants a one-day OK (he did for 2026-11-20). Kept inside the 80-line read window, next to the rule it modifies.
- **HUB_STATE rev 90:** pios-algo section overwritten: paper runner replay-checked, baselines to 1994, three strategies approved for forward paper (MOM-01 v1.2, TLB-01 v0.3, VWX-01 v0.1), MOM-03 parked; next = daily paper pipeline.

## 2026-11-19 — HUB_STATE rev 89 + HUB.md Machine Paths: pios-algo session sync

### What changed and why
pios-algo section overwritten: the next step is now the harness position-rule fix, then the modular paper runner. The
momentum-windows draft is MOM-03 (MOM-02 was taken), and TLB-01 is a new draft. The "CI + lockfile" blocker is now
just the lockfile, since CI is green. Machine Paths and Cross-Project Notes said pios-algo and will-strategies had no
remotes. Both do (checked with `git remote -v`), so those rows are corrected. The 49 Notion tasks created
11-01 → 11-20 were reconciled into `terra-initiative-home/ACTION_PLAN/ALL_TASKS.md`.

## 2026-10-31 — HUB_STATE rev 81: repo tools moved to `scripts/`

### What changed and why
Pointers only: AWS and secret-scan scripts moved to `terra-initiative-home/scripts/`, and a global pre-commit hook was
added. Two Obsidian notes written under `Knowledge/Software Development/DevsOps/`. PIOS and pios-algo remain paused.

## 2026-10-31 — HUB_STATE rev 80: AWS pause recorded correctly

### What changed and why
Rev 79 described stopped production as a possible problem; Will confirmed it's a deliberate cost pause, then terminated
the servers and released the IPs. The audit ran, so TAPI-021 now has real data. Git Credential Manager is done. Security
follow-ups moved to Notion because this repo is public, so details about exposure don't belong in it.

## 2026-10-31 — HUB_STATE rev 79: production is stopped, hub said healthy

### What changed and why
Pulling facts for an AWS brief (read-only, `will-cli`) showed all three us-east-1 boxes stopped by root since
2026-10-06, and the one "unattached" EBS volume is terra-api-server's only disk, detached 2026-10-29. HUB_STATE still
said "prod healthy", and the 10-22 Monthly Audit didn't catch it because item 1 compares claims with git, not with
running infrastructure. Suggested hub improvement, not applied: add a live-endpoint check to the audit.

## 2026-10-31 — HUB_STATE rev 77: Terra Agriculture section, PIOS paused, more drift

### What changed and why
Added a **Terra Agriculture** section: it had no hub presence at all, so nothing pointed a session at the
Notion/HQ split. Site and Notion compared and aligned the same day (`terra-hq-site/devlog.md`). PIOS and the
pios-algo build marked paused by Will; live scheduled trading continues. Removed terra-api-fe's stale
uncommitted-files notes (tree clean at `4874f91`) and the THQ-003 uncommitted note.

**Found while checking drift:** the two vault copies mirror each other, so a note written to one appears in the
other. `spot-engine-serverless-watchdog.md` and `byo-strategy-platform-boundary.md` aren't in either copy or in a
Drive title search: the 10-30 note that they were written appears wrong or they were lost; the Notion task now
says find or recreate. Git Credential Manager is 2.6.1 (`credential.helper=manager`), which is what Bitbucket's
warning concerns; Bitwarden isn't wired into git here.

**Left open:** test-machine paths; Bitbucket's home repo rename needs Will in its web UI; rest-of-site genericize.

## 2026-10-31 — HUB_STATE rev 76, HUB.md v2.4: repos moved into the home folder, drift pass

### What changed and why
Will moved `pios`, `pios-algo` and `will-strategies` into `terra-initiative-home`, all gitignored there, and
all three stay local with no remotes for now. `will-strategies` is Will's own and adjacent to PIOS, so it's
treated like the pios repos for remotes without being merged into them. Commits another session made
(`71c232c`, rev 75) are folded in; the sections now reflect `a83ab5f` and the 3.15 results.

**Drift fixed, because Will asked:**
- HUB.md Machine Paths: the `solan` rows for terra-api, terra-jenkins and terra-hq-site still said
  `terra-api-home`. ROMS pointed there too, but the folder is `SDE\restaurant-order-management-system`
  with no git repo. Added missing `oms` and `will-strategies` rows. Home repo's `origin` now uses GitHub's
  new `terra-initiative-home` name.
- session-context-sync vault registry: paths lacked the vault's `Knowledge/` prefix and `DevsOp` was a typo.
- HUB_STATE: claude-skills section (said hub v1.1), terra-hq-site Next Step (genericize-vs-gate was decided
  2026-10-30), Terra API Next Step (now names the AWS audit rows that overlap TAPI-021).
- `ACTION_PLAN/ALL_TASKS.md`: added the Terra rows created since 10-22. Listed, not each verified: that's still
  a `reconcile all tasks` pass.
- Terra-home `SETUP.md` still cloned `terra-api-home`.
- Notion: closed Jenkins cutover (TAPI-019 Done; no webhook exists on the GitHub App), terra-hq-site push, the
  move, pre-step-3.
- Memory: `multi-repo-sibling-sync` said the home folder isn't a repo; `terra-api-tapi019-scope` said cutover
  was pending; vault and ALL_TASKS paths.

**Left open:** test-machine Machine Paths rows can't be checked from this machine. The `all` remote on
terra-api-fe stays as is. Bitbucket's repo is still named `terra-api-home`.

## 2026-10-31 — HUB_STATE rev 74, HUB.md v2.3: PIOS scaffold, pios-algo snapshot, vault path

### What changed and why
**HUB_STATE:** PIOS section rewritten now that the repo exists (`SDE\pios`, scaffold only, gate kept on
purpose). `pios-algo` section rewritten from that repo's `docs/` folder: it still said "no code yet" and
listed ADR-001 and ADR-002 as pending after steps 1-2 were built and both accepted. Old open items were
diffed against the new text per the 10-28 lesson; the gate wording and the duplicate ADR-013 note carry
over. `Last Notion Task Pull` stamped 10-31 (81 new rows since 10-22, not yet reconciled).
**HUB.md Machine Paths:** added `pios` (was "no repo exists yet") and `pios-algo`. Obsidian row moved to
the My Drive path, matching `OBSIDIAN_VAULT` in settings; Will confirmed the iCloud path is wrong.
**Still stale, not touched:** the `solan` rows for terra-api, terra-jenkins, terra-hq-site and ROMS still
say `terra-api-home`, and the session-context-sync vault registry doesn't match the vault's `Knowledge/`
layout.

## 2026-10-28 — HUB_STATE rev 73: Ha'bem mobile/QR/store chain, terra-hq-site Notion→HQ migration

### What changed and why
Two HUB_STATE section snapshots overwritten in place, freshness 2026-10-10 (rev 72) → 2026-10-28
(rev 73). **Ha'bem (OMS):** section rewritten around the mobile-first + store-readiness chain
adopted 2026-09-28 (mobile audit → guest-facing domain → Location entity via §8 migration →
per-room/table QRs → app store readiness), with QR printing blocked on the domain + missing
room/table concept. The first overwrite dropped still-open items with no other home in the hub
(the `user_role_check` `INTERNAL` migration gap, the unconfirmed clean Jenkins deploy, ADR
amendments, us-east-2 teardown, brand decisions) plus refs and machine details — restored as a
"Carried forward" bullet the same day (`9d010a1`). Lesson: an overwrite patch that's shorter than
the section it replaces should be diffed for dropped open items before commit, not after.
**terra-hq-site:** Active Task is now the Notion → HQ migration (started 2026-10-17); new blocker —
terra-hq.com is public (Cloudflare Access was abandoned), so migrated content naming Snorkel/NACA
and family funding is publicly readable, and sensitive Ops DBs stay unmigrated until a gated home
exists. Notion's Ha'bem project page Next Action synced to match (stamp, phone-layout step, the
two missing open items).

## 2026-10-22 — HUB.md v2.2: deduplicated Agent Operating Constraints

### What changed and why
Monthly Hub Audit (fired from a `load hub` session, 39 days overdue) flagged that HUB.md's
Agent Operating Constraints section (EXECUTION ROLE BOUNDARY block) sat past Linear Fetch
Mode's 80-line read cap — the exact v1.7 failure mode the hub already documents (a rule living
only past line 80 gets silently skipped by a compliant read, which is how it kept getting
broken on 2026-08-02). On inspection the section turned out to be pure restatement of Prime
Directives 1–2, which already live inside the cap at the top of the file — so the fix wasn't to
relocate the block (which would just move the bloat problem), it was to deduplicate it. Replaced
the full EXECUTION ROLE BOUNDARY block + 7-step workflow walkthrough with a one-line pointer back
to the Prime Directives plus a condensed one-line summary of the workflow rhythm, keeping only
the "Other operating constraints" content that doesn't duplicate anything above the cap
(multi-remote push discipline, backup-tag policy, write-verification rule, sandbox-tool
distinction). Freshness bumped 2026-10-03→2026-10-22, v2.1→v2.2.

## 2026-10-22 — notion-space-audit: full-workspace crawl mode, Page Registry, page markers

### What changed and why
"Go through my whole Notion" runs kept missing pages. Root cause: `notion-search` is
relevance-ranked and result-capped, so it can't enumerate a workspace — any sweep built on it
silently drops pages. `notion-space-audit` now has a second mode, Full-Workspace Crawl: a
breadth-first `notion-fetch` crawl from every sidebar root, every database paged to the end,
search used only as an orphan cross-check. Coverage is tracked in a Page Registry DB (one row
per page) and a faint in-place `Claude indexed · date` marker, so later runs re-review only new,
unmarked, or edited-since pages. The crawl also flags actionable items for the Routines DB
(Task / Deadline / Cost / Source / Space) — the intake side of the execution radar.

### Design decisions
- **Fusion, not replacement.** The existing hub audit (link walk, DB query, reconciliation,
  approval gate, batched execution) is untouched; crawl mode swaps only the Phase 1 inventory
  method and adds report sections. Same four-phase contract, same guardrails.
- **Registry + markers are writes, so they wait for the gate.** The crawl itself stays read-only.
- **Corrected a stale assumption.** The old guardrail "Notion MCP cannot delete" is no longer
  true — that belief is why Terra API's drained Obsidian queues sat for months. Default archive
  is now a move to Global → Archive; trash only when Will names the pages.
- **Pilot first** (SKILLS-019) before workspace-wide markers.

Same session: swept Notion for transfer queues — Terra API's 5 drained queues moved to Archive
(index left on the Terra API page); the Ops "Task Queue (Manual Transfer)" items moved into
TASKS.md as TERRA-001/002, plus SEC-002/003 carried out of the TAPI-019 queue.

## 2026-10-03 — HUB.md: Startup Sequence now pulls live Notion task drift every load

### What changed and why
Added Startup Sequence step 2b (`HUB.md`) — a live Notion Tasks DB check that runs on every
`load hub`, any session type, Notion reachable. Previously, Linear Fetch Mode was entirely
local-file-only (`HUB.md → HUB_STATE.md → TASKS.md → DEV_LOG.md`), which was a deliberate design
choice for speed — but it meant a session that only ever created Notion tasks directly, without
touching any repo or running a sync, left zero trace any future `load hub` would ever see.

This stopped being theoretical on 2026-10-03: 8 real tasks (a mobile audit, QR-code ordering,
app-store readiness, a payments-abstraction layer, several terra-hq-site items) were created in
the canonical Tasks DB between 2026-09-28 and 2026-10-02, entirely outside any session that
touched this hub — and no `load hub` in that window surfaced any of them. They were only found
because Will directly asked "did you check the tasks in the Terra Inc space in Notion?" Found
alongside it: 4 Obsidian Queue sub-pages under the Terra API Notion project, 3 genuinely
undrained (1 note missing from the vault entirely, the other 2 pages' notes had already landed
but were never marked drained). Both gaps fixed same session — see `terra-initiative-home`'s
`ALL_TASKS.md` for the task reconciliation, and the vault's `Software Development/Testing/
linter-driven-fixes-can-introduce-real-bugs.md` for the recovered note.

### Design decisions
- **New step, not folded into Linear Fetch Mode.** Linear Fetch Mode's whole design center is
  "fast, local, one-pass" (fixed-size snapshot files, no live calls) — a Notion API query is a
  different cost profile entirely and would muddy that contract. Kept as its own numbered step
  (2b) instead, positioned between project detection (2) and the fetch path (3).
- **Every load, not staleness-gated.** Considered gating this behind a threshold (e.g. only check
  if >3-7 days since last check, mirroring the Monthly Audit's >30-day gate) — rejected because
  the whole point is catching drift BEFORE it reaches weeks, and a single Tasks DB query is cheap
  enough to not need that gate the way the Audit's much wider 5-item sweep does.
- **Count + pointer only, not the task list.** The orientation line is a single line by contract
  — new tasks get a count and a pointer to `ALL_TASKS.md`/a `reconcile tasks` pass, not inlined
  detail. Quiet-by-default when nothing's new, same pattern as the Promotion Engine and the Audit.
- **New HUB_STATE header stamp**: `Last Notion Task Pull:`, same row format as `Last Audit:` —
  tracks "last checked," updated every run regardless of findings, so the next session's diff
  query has a real baseline instead of re-deriving one.

Full reasoning, the orientation-line template update, and the exact step text: `HUB.md` Startup
Sequence step 2b + Trigger Contract (freshness bumped to 2026-10-03, v2.1).

---

## 2026-05-30 — Repo initialized and skills library deployed

### What this is and why it exists
This repo is the canonical source of truth for all Claude Code skills. Skills live here (not on individual machines) so they can be versioned, synced, and deployed to any machine from a single place. Notion mirrors the skills for readability and authoring, but this repo is what Claude Code actually reads.

The key insight: Claude Code resolves skills from a symlink. `setup.py` creates that symlink on each machine, pointing Claude Code's skill directory at this repo. From that point on, pulling this repo = deploying new/updated skills instantly — no manual copy-paste.

---

### How to set up a new machine

```bash
git clone <repo-url> ~/claude-skills
cd ~/claude-skills
python setup.py
```

That's all. The symlink is created once; every subsequent `git pull` automatically updates available skills.

---

### How to deploy skills (Notion → repo)

When Notion has the latest version and you want to push it into the repo:

1. For each skill in the Known Skills table in `CLAUDE.md`, fetch the Notion page via the Notion MCP
2. Extract the raw `SKILL.md` content (frontmatter + body, strip Notion metadata wrapper)
3. Write to `skills/<skill-name>/SKILL.md`
4. Commit: `git add -A && git commit -m "chore: deploy skills from Notion $(date +%Y-%m-%d)"`

Trigger phrase: "deploy", "sync from Notion", or "pull skills"

---

### How to push skills (repo → Notion)

When the repo has changes that Notion doesn't reflect yet:

1. For each skill, read `skills/<skill-name>/SKILL.md`
2. Update the corresponding Notion page content via the Notion MCP
3. Commit any local changes: `git add -A && git commit -m "chore: sync skills $(date +%Y-%m-%d)"`

Trigger phrase: "push to Notion" or "sync skills to Notion"

---

### Skill inventory

| Skill | Purpose |
|-------|---------|
| `session-context-sync` | End-of-session sync → Notion, Obsidian, HUB_STATE.md. EXCLUDED from the Notion deploy/push flow as of 2026-07-09 — too tightly coupled to hub-specific design to dual-author; edit directly in-repo |
| `consolidate-memory` | Deduplicate and prune memory files |
| `docx` | Word document creation and editing (.docx) |
| `note-reader` | Read notes from Notion / Obsidian |
| `pdf` | PDF read, fill, merge, split, OCR |
| `personal-os-dashboard` | Single-file HTML personal command-center dashboards |
| `pptx` | PowerPoint deck creation and editing (.pptx) |
| `schedule` | Scheduled remote agent cron jobs |
| `session-rules` | ARCHIVED as full skill 2026-07-09 — gutted to a thin Working Memory mirror; full system now lives in the Engineering Hub |
| `setup-cowork` | Cowork onboarding and plugin setup |
| `skill-creator` | Skill authoring framework with evals and benchmarks |
| `xlsx` | Excel workbook read/write/recalc (.xlsx) |
| ~~`dev-log`~~ | ARCHIVED 2026-07-09 — absorbed into the Engineering Hub's Documentation Protocol; frontmatter neutralized, kept for schema reference only |

Note: `skills/ai-control/` (the Engineering Hub) is NOT in this table — it's intentionally not a
frontmattered, auto-discovered skill (see its own `HUB.md` Mission section for why), and it is NOT
part of the Notion deploy/push flow above (see the 2026-07-09 entry below for why).

---

### Design decisions worth knowing

**Why `docx`, `pptx`, and `xlsx` each duplicate the OOXML schema bundle?**
Each skill is intentionally self-contained — no cross-skill dependencies. Duplication is the tradeoff for portability and isolation. If one skill's schema needs updating, it doesn't break the others.

**Why `skill-creator` has multi-agent evaluators?**
Building a new skill reliably requires iterative testing against real benchmarks. `skill-creator` includes `analyzer.md`, `comparator.md`, and `grader.md` agents plus a benchmark runner so new skills can be scored before being added to the library.

**Why Notion as the authoring surface?**
Notion is easier to read and edit than raw markdown for non-code content. The repo is the deploy target, not the authoring surface — that's why the deploy flow goes Notion → repo, not the other way around by default.

---

## 2026-07-09 — Engineering Hub v1.1 built and deployed

### What this is and why it exists
Personal (not Terra-specific) session/behavior control system, adapted from Will's work
Engineering Hub. Lives at `skills/ai-control/` as four plain docs (HUB.md, HUB_GUIDE.md,
HUB_STATE.md, TASKS.md) — deliberately NOT a frontmattered skill, reached via `load hub` or a
repo's CLAUDE.md pointer, not the symlink/auto-discovery mechanism described above.

### Key design decisions
- **Git is sole source of truth for `ai-control/`**; Notion may hold an informational dupe of hub
  state, never authoritative. This is the deliberate exception to this repo's Notion-authored-skills
  pattern above — the hub's fast local-edit design (Linear Fetch, `sync state`) needs one writer.
- **Linear Fetch Mode + snapshot-vs-log growth rule**: hot files (HUB_STATE sections) stay
  constant-size and overwritten in place; only cold files (DEV_LOGs) grow — guarantees single-pass
  retrieval regardless of how much history accumulates.
- **dev-log and session-rules skills absorbed** into the hub (Documentation Protocol, Working
  Memory Contract respectively); session-rules kept only as a thin WM-only mirror for web/mobile
  sessions that can't read local hub files.
- **Universal Sync & Fallback Queue**: Notion doubles as an informational dupe AND a drainable
  queue for content that missed its real target (git/Obsidian) when unreachable, tagged
  `#SyncQueue` and retried on next sync.
- **`sync skills` trigger** (git-only, local write + supplied commands, never auto-pushed) is
  deliberately distinct from this file's "push to Notion"/"deploy" phrases above — dropped the
  `push skills` variant specifically to reduce collision risk; full resolution still open.

### Files created/modified
- `skills/ai-control/HUB.md`, `HUB_GUIDE.md`, `HUB_STATE.md`, `TASKS.md` — new
- `skills/session-rules/SKILL.md` — gutted to WM-only mirror
- `skills/session-context-sync/SKILL.md` — Step 4C rewritten (HUB_STATE write, not CLAUDE.md);
  Target Overview updated with git-authority rule + Universal Sync & Fallback Queue
- `skills/archive/dev-log/SKILL.md` — neutralized (absorbed into hub Documentation Protocol)
- `skills/archive/session-rules-duplicate-OLD/SKILL.md` — found and neutralized; had been sitting
  in a stray "New folder/" with a colliding `name: session-rules` and drifted Notion IDs from
  before this session's ID-table cleanup

### Error — path references pointed at the wrong location
**Where:** HUB.md, HUB_GUIDE.md, session-rules, session-context-sync — all referenced
`claude-skills/ai-control/` when the real deployed location is `claude-skills/skills/ai-control/`.
**Root cause:** written before the files were actually placed on disk; assumption never verified
against the real deploy path.
**Fix:** corrected every reference across all four files.
**Why not leave it:** the GitHub raw URL, CLAUDE.md pointer template, and git reminder commands
would all have pointed at a path that doesn't exist.

### Known limitations / next
- CLAUDE.md pointers not yet placed in terra-api, roms, pios, terra-hq-site (SKILLS-005) — verify
  actual relative folder depth before pasting (default template assumes siblings under SDE/)
- Trigger-name collision between `sync skills` and this repo's "sync skills to Notion"/"deploy"
  phrases — partially mitigated, not fully resolved; needs Will's decision
- This repo's Notion mirror of session-context-sync is stale relative to tonight's edits — risk if
  "deploy"/"pull skills" runs before Notion is updated to match (SKILLS-014)
- Not yet dogfooded: first real test is `load hub tapi` in a fresh Claude Code session (SKILLS-006)

### Addendum (same day) — SKILLS-005, SKILLS-013, SKILLS-014, SKILLS-016 resolved
- **SKILLS-005:** CLAUDE.md pointers placed in terra-api (`../../`, double-nested — verified by
  reading actual folder structure, not assumed), terra-hq-site (`../`), and ROMS/
  restaurant-order-management-system (`../`, new minimal CLAUDE.md — none existed). PIOS skipped,
  no repo exists yet. Depth table recorded in HUB_GUIDE.md going forward.
- **SKILLS-013 (naming collision) — resolved, not just mitigated:** `sync skills` renamed to
  `sync hub`. Reasoning: a bare-vs-qualified phrase distinction is something someone has to
  remember (same failure class as the page-ID drift and duplicate-skill issues found earlier
  tonight) — better to make the collision structurally impossible. `sync hub` matches this hub's
  existing verb-first pattern (`sync state`, `sync framework`) and has zero overlap with "sync
  skills to Notion"/"deploy"/"push to Notion."
- **SKILLS-014 (stale Notion mirror) — resolved via permanent exclusion, not a one-time refresh:**
  `session-context-sync` excluded from the Notion deploy/push flow going forward (see Skill
  inventory table above and the skill's own file). A one-time Notion refresh would only reset the
  clock until the next independent edit on either side; exclusion removes the dual-authorship
  problem structurally instead.
- **SKILLS-016:** resolved earlier same day — fetched ADR-003 directly from Notion, confirmed
  self-issued JWT + provisioned-not-built Terra Auth is the real, current, Accepted decision.
  terra-api's local CLAUDE.md was stale (2026-07-07 blocker never updated after the 2026-07-08
  resolution); corrected to match.

---

## 2026-07-11 — HUB.md v1.3: Execution Role Boundary strengthened

### What changed
`## Agent Operating Constraints` in `skills/ai-control/HUB.md` was edited directly by Will
(mid-session, terra-api) to add an explicit **EXECUTION ROLE BOUNDARY (absolute)** subsection —
stronger, more literal language than the prior "NO EXECUTION" bullet: names the forbidden
commands (`./gradlew build|test`, `npm`, `mvn test`, `java -jar`, shell scripts), spells out the
7-step edit/run/report rhythm, and adds the "cognitive lock" framing (if Claude sees a command
window, it is not Claude's to use).

### Why this matters
The edit landed on disk without a stamp refresh or a log entry — a live Hub Update Gate gap
caught mid-session when Will asked "did you fully read the hub" after a `load hub` + status
check in terra-api. Freshness stamp still read `2026-07-10 | v1.2` despite the substantive
rewrite.

### Fix
- Freshness stamp bumped to `2026-07-11 | v1.3`.
- This entry closes the gate: content edit + stamp + log now all agree.

### Known limitations / next
- No functional rule change (the underlying no-execution policy was already in force) — this was
  a specificity/emphasis upgrade plus a process-hygiene fix, not a new constraint.

### Correction (same day) — OneDrive sync misdiagnosis
A later re-audit found terra-api's CLAUDE.md fix from the SKILLS-016 entry above had reverted
silently despite the edit tool confirming success (and, separately, that ROMS's CLAUDE.md was
never actually written — wrong tool used, sandbox `create_file` instead of the real
`Filesystem:write_file`). Both were fixed and re-verified present via fresh reads. The revert was
initially attributed to a "OneDrive sync race" — Will clarified the "OneDrive" folder name on
this machine is legacy naming only, with no actual active cloud sync running. That causal theory
was wrong; true root cause remains unconfirmed. HUB.md and HUB_GUIDE.md corrected to remove the
false attribution while keeping the practical rule (re-read after editing to confirm persistence,
regardless of cause) — the observed symptom was real even though the explanation wasn't.

---

## 2026-07-11 — HUB_GUIDE.md v1.2: project CLAUDE.md pointer convention codified

### What changed
Same terra-api session that caught the HUB.md v1.3 gap above also surfaced a second one: terra-api's
`CLAUDE.md` had described JWT (ADR-003) as "still empty stubs... not started" a full day after
TAPI-001 shipped and was verified end-to-end (2026-07-10) — HUB_STATE.md, TASKS.md, and DEV_LOG.md
all had it right, CLAUDE.md alone was stale. Traced the cause: none of `sync state`, `sync hub`, or
`load hub`'s Linear Fetch Mode ever write to or cross-check project CLAUDE.md files — it's read
once as the auto-activation pointer, then never revisited.

### Fix
- terra-api's `CLAUDE.md` corrected (JWT status, Next Action) and its own Key Decisions Log given
  a 2026-07-11 entry explaining the change.
- `HUB_GUIDE.md` → `Operating Incidents`: new entry recording the drift and root cause.
- `HUB_GUIDE.md` → `Per-Repo CLAUDE.md Pointer`: standing rule added — any "Next Action"/"Next
  Step"-style field in a project CLAUDE.md must be a pointer to `HUB_STATE.md`, never a duplicate,
  since nothing rewrites it. Feature/architecture-level "Current State" content stays local —
  HUB_STATE's fixed ~15–20 line snapshot shape can't hold it by design.
- Freshness stamp bumped to `2026-07-11 | v1.2`.

### Why not fix it by wiring CLAUDE.md into the sync pipeline instead
Considered (add CLAUDE.md as a fourth `sync` write target, or have `load hub` diff it against
HUB_STATE). Will chose the pointer approach instead — smaller, matches the hub's existing "shared
content = pointer, not copy" principle (Skill Interop, HUB.md), and removes the drift surface
structurally rather than adding another thing that has to stay synchronized.

### Known limitations / next
- Only terra-api's CLAUDE.md was corrected this session (ROMS, PIOS, terra-hq-site aren't
  reachable from this machine — see Machine Paths). Their CLAUDE.md files carry the same
  duplication risk and should get the same pointer treatment next time they're touched from a
  machine that can reach them.

---

## 2026-07-17 — HUB.md: Startup Sequence gets an active-project staleness check

### What changed
A terra-api session hit the same failure twice independently: HUB_STATE.md's claims about the
active project didn't match reality. First, Terra API's Next Step said `phase-4-governance` was
"not pushed/committed" when `git log`/`git status` showed it already committed and pushed at
`e05a1db`. Second, terra-hq-site's Active Task (THQ-001, "building public pages") was several
shipped phases out of date against that repo's own CLAUDE.md (11 pages + a Three.js visualizer
already live). Both were only caught by manually running local git checks against HUB_STATE text
mid-session — the Startup Sequence itself never did this.

### Fix
`HUB.md` → `Startup Sequence`: new step 4 (renumbering the old 4/5 to 5/6) — after Linear Fetch
Mode reads the active project's HUB_STATE section, run one cheap local check (`git log -1
--oneline` + `git status --short` at that project's Machine Paths root) and compare against the
Active Task/Next Step claims just read. Fold any mismatch into the orientation confirmation line
rather than silently trusting HUB_STATE text. Explicitly scoped as one check per active project,
not a trigger to re-derive the whole section from git history — the Linear Fetch Mode read-order
discipline still holds. Freshness stamp bumped to `2026-07-17`.

### Why not a broader HUB_STATE audit instead
Considered making `load hub` diff the entire active section against DEV_LOG/TASKS.md every time.
Rejected — that's exactly the "growth must never sit on the startup path" rule this hub already
follows for Linear Fetch Mode; a full audit is `sync state`'s job (on explicit trigger), not
something every `load hub` should pay for. The staleness check added here is deliberately narrow:
one git log + one git status, nothing else.

### Known limitations / next
- Scoped to Claude Code sessions with the active project's repo reachable locally — web/Desktop
  sessions reading GitHub raw have no local git to check, so they skip this the same way step 1's
  `git pull` is already Claude-Code-only.
- Only catches drift that shows up in `git log -1`/`git status` (e.g. "not committed" claims, or a
  Next Step already superseded by a later commit). Drift in prose *content* accuracy (like
  THQ-001's stale description, which was still a "clean" git state) needs a human or a deeper read
  to catch — this check would not have caught THQ-001 on its own, only the Terra API case. Worth
  revisiting if prose-level drift keeps recurring.

## 2026-07-18 — HUB.md v1.4: Hub Self-Sync Exception (Claude runs hub's own git loop)

### What changed
A terra-api session surfaced real friction: every HUB_STATE.md edit meant Claude drafting the
change, then handing back `git add`/`commit`/`push` commands for Will to paste, every single
time — the "Agent CANNOT run git commands" rule in Skill Update Trigger applied uniformly across
all of claude-skills, hub included. Will explicitly asked for a standing exception, scoped to just
the hub, that removes this back-and-forth entirely — no permission needed per instance, run it as
a loop.

### Fix
`HUB.md` gets a new `## Hub Self-Sync Exception` section: for files under `skills/ai-control/`
ONLY (`HUB.md`, `HUB_STATE.md`, `HUB_GUIDE.md`), Claude runs a bounded pull → commit → push cycle
itself (self-verified via `git log -1`/`git ls-remote`, then stops — not a background/standing
loop). `Skill Update Trigger`'s existing "Agent CANNOT run git commands" language narrowed to
apply only OUTSIDE `skills/ai-control/` (other skills, root docs, etc.), which still hand off
commands as before. `Startup Sequence` step 1 updated to match: Claude pulls the claude-skills
repo itself at hub load, silently: General git-remote-ops boundary (no fetch/pull/push without
being asked) is explicitly preserved for every OTHER repo, including terra-api — this exception is
intentionally narrow. Freshness stamp bumped to `2026-07-18`, version to `v1.4`.

### Why scoped this narrowly
Hub files are low-risk, frequently-touched, single-purpose sync artifacts, not product code — the
repeated command hand-off had no safety benefit there. The same logic doesn't extend to project
repos (terra-api, etc.): those pushes are visible/shared-state changes on real product work, where
the existing confirm-first default still holds. Content preview before writing is unchanged either
way — this exception removes the git-command hand-off, not the review step.

## 2026-07-26 — HUB.md v1.5: Response Contract gains a commit-message step

### What changed
A terra-api-home session (fixing a Postgres/Redis credential-duplication bug across
`docker-compose.yml`/`docker-compose.dev.yml`) surfaced a gap: the Response Contract had no step
for supplying a commit message after code edits were applied, so Will had to ask for one by hand.

### Fix
`HUB.md`'s Response Contract gets a new item 5 — after code edits are actually applied in a turn,
supply a ready-to-paste commit message (Conventional Commits format, per GUIDE: Commit
Conventions — imperative mood, task ID if one exists). Explicitly skipped on turns with no applied
edits, so it doesn't get pre-drafted speculatively. Working Memory block shifts to item 6.
Freshness stamp bumped to `2026-07-26`, version to `v1.5`.

### Why
Small, mechanical, easy to codify once — same pattern as other Response Contract items (state it
once as a standing step instead of Will re-requesting it per session).

---

## 2026-08-02 — HUB.md v1.7: Prime Directives hoisted; ADR Reference Links added

### The problem: a compliant read never reached the rules
Will flagged, after a long session of repeated violations, that the agent was
neither following hub rules nor checking project ADRs. Both turned out to be
structural rather than attentional.

**Rules.** Linear Fetch Mode caps reads at 80 lines per file. The Execution Role
Boundary — "Claude NEVER executes build/test/run commands. Period." — sat at line
102 of a 287-line HUB.md. So reading HUB.md *exactly as the protocol specifies*
never reached the single most-broken rule in it. This is also a violation of the
hub's own Growth Rule: "the top 80 lines must always be the highest-value 80
lines." Note the 2026-07-11 entry above already strengthened this same boundary
once; strengthening wording at line 102 could not fix a problem caused by
position.

**ADRs.** HUB_STATE.md contained zero URLs. terra-api's ADRs live in Notion, not
the repo, so "check the ADR" had no path — the agent inferred design intent from
code instead and got it confidently wrong: it treated terra-api-fe's planned
visualizer as a fork of terra-hq-site's, when terra-hq-site/CLAUDE.md lines 39-43
document them as deliberately different scopes (public 9-cube ecosystem vs.
per-customer entitlement-filtered), sharing one endpoint and one Three.js
reference implementation per terra-api-adr-009.

### Changes
- **Prime Directives** block at the very top of HUB.md — five non-negotiables
  (execution boundary, flag-freely/edit-on-approval, read-the-spec-first,
  pulls-on-load/writes-on-sync, ask-when-it-changes-the-work). Everything below
  elaborates; nothing overrides. Placement is the entire point.
- **Two Trigger Map rows**: "designing against an existing spec" → read the ADR
  before proposing; "about to run a build/test command" → stop, hand it to Will.
  The second deliberately duplicates Prime Directive 1 because the Trigger Map is
  what gets consulted per-action.
- **HUB_STATE gains a `Reference Links` field**, starting with Terra API: the
  Notion System Design doc and project page, plus the local specs that are
  authoritative and were being missed (terra-api-fe/TASKS.md's TFE phases,
  terra-hq-site/CLAUDE.md's two-visualizer architecture). Other projects get the
  field as links are confirmed — deliberately not backfilled with guesses.

### Honest limitation
None of this is enforcement. It is still instruction-following, and the rules
being broken were already written down. What changed is position: they now sit
inside the window the read protocol guarantees, on every load, instead of in a
section a compliant read skips.

---

## 2026-08-02 — HUB.md v1.7.1: Monthly Hub Audit (load-triggered, report-only)

Will asked for a hub self-audit on a schedule. First answer was CronCreate —
wrong, and reading its contract said so plainly: jobs are session-only, live
in memory, die with the session, and recurring ones auto-expire after 7 days.
A monthly job is not expressible with it at all. (Recommending it before
reading the spec was the same mistake Prime Directive 3 had just been written
to prevent, made while implementing Prime Directive 3.)

Durable mechanism instead: a date comparison in Startup Sequence step 7
against a `Last Audit:` stamp in HUB_STATE's header. It fires on the first
load after 30 days rather than on day 30 — that lag is the price of a
mechanism that survives sessions, machines, and Claude restarts, and it is
cheap at monthly cadence since structural rot moves slowly.

The checklist is fixed at five items, each one drawn from something that
actually rotted rather than from what sounded thorough: HUB_STATE claims vs.
git, Reference Links resolving to current files, Machine Paths accuracy,
rules sitting inside the 80-line read window, and multi-remote sync.

---

## 2026-08-03 — HUB_STATE rev 43: TAPI-014 + THQ-002 closed, merge gate actually verified

A terra-api merge conflict resolution earlier this session came from a
mid-merge state with no hub load having happened first — this conversation
picked up cold, not from Startup Sequence. That gap turned out to matter:
HUB_STATE's own Next Step said TAPI-014 (`feature/public-ecosystem-health`)
should merge "once terra-hq-site's consumer side is confirmed ready to call
it," and by the time that was noticed, the merge had already happened and
pushed to both remotes.

Rather than treat that as done-and-move-on, checked whether the precondition
was actually satisfied after the fact: read terra-hq-site's uncommitted
`terra_api_visualizer_phase5.js` against terra-api's
`PublicEcosystemHealthResponse`/`CustomerServiceStatusView`/`QuarantineTier`
directly, field by field, rather than trusting matching names. It lined up
exactly (`service_id`/`running`/`tier` against `SERVICE_ID_BY_CUBE_NAME`/
`TIER_COLORS`, `HEALTHY`/`YELLOW`/`ORANGE`/`RED` on both sides) — the
consumer work existed and was correct, it just hadn't been committed yet, so
the hub had no way to see it. Committed as `THQ-002` (`bf8d54c`), pushed to
`origin`.

### Changes
- **Terra API section:** TAPI-014 marked merged (`81d4d7e`), consumer
  confirmation replaced with the specific fields checked rather than a bare
  "confirmed" claim.
- **terra-hq-site section:** THQ-002 marked shipped (`bf8d54c`); the
  per-cube-vs-single-poll open question resolved (single poll); notes
  `local-test-proxy.js`, added alongside it as a same-origin dev proxy so
  future local testing doesn't reach for a CORS exception on Terra API's
  side.

### Note
This is the Hub Self-Sync Exception path (`skills/ai-control/` files) — this
edit was committed and pushed directly, not handed off as commands, per the
2026-07-18 carve-out.

---

## 2026-08-03 — HUB_STATE rev 44: prod deploy confirmed, SNS subscription closed

Two small confirmations, both verified rather than taken on stated word:

**Prod deploy.** Will reported master (including TAPI-014) pushed to prod.
Checked directly with `curl` against the public EC2 box rather than trusting
the report at face value: `GET /api/v1/ecosystem/public-health` returned
`200` with the correct response shape. That endpoint did not exist before
TAPI-014, so a working response is direct proof the new code is what's
running, not stale evidence of an old deploy. Empty `services` array is
expected (ROMS/PIOS aren't deployed).

**SNS email subscription.** Terra API's Next Step had been carrying "confirm
the SNS email subscription was actually clicked... alarm fires into nothing
without it" since TAPI-013 closed on 2026-08-02 — genuinely unconfirmed at
the time, despite a Cross-Project Notes line from the same day already
saying "confirmed," which was actually about the alarm/topic *existing*, not
the email link being clicked. Will confirmed today he clicked it 2026-08-02.
Reworded the Cross-Project Notes entry to stop conflating "infrastructure
exists" with "subscription confirmed" — they're different claims and the
ambiguity is what let the Next Step item linger past when it was actually
done.

### Changes
- Terra API Status: prod deploy verification added.
- Terra API Next Step: SNS item removed (closed); ADR-012 endpoints now (a).
- Cross-Project Notes: CloudWatch/SNS entry reworded to separate
  infrastructure-created from subscription-confirmed, both now marked done
  with actual dates.

---

## 2026-08-03 — HUB_STATE rev 45: full backlog sequenced + task-ID'd, two more drift catches

Will asked for the remaining backlog (Terra API Next Steps + the loose
infra items sitting in Blockers/Context/Cross-Project Notes) assigned task
IDs in an order that avoids rework — e.g. don't wire SonarQube into Jenkins
before Jenkins has a permanent home, don't set up DNS/TLS before EC2
right-sizing might touch networking.

Two more stale-HUB_STATE catches turned up while doing this, both worth
recording since they're the same failure shape as the TAPI-014/THQ-002 one
earlier today — content written once and never reconciled against later
work:

**Heap caps + swapfile already shipped.** The Cross-Project Notes' EC2
right-sizing entry still listed "cap JVM heaps" and "2GB swapfile" as two of
five open ranked options — TAPI-013 (2026-08-02) already did both
(`MaxRAMPercentage=50`, verified actually active; swapfile with `/etc/fstab`
entry). Assigning TAPI-021 with the stale 5-option scope would have opened
a task for work already done. Corrected the ranked list to the 3 options
still real before assigning the ID.

**"The FE deploy has never run" was wrong.** terra-api-fe's Next Step (a)
said the Jenkins→Spring-static copy step "was marked done but never
executed." `terra-api-fe/TASKS.md`'s own TFE-201 entry directly contradicts
this — live-verified staging deploy, 2026-08-02, independently corroborated
by TAPI-013's own entry describing the same event. Almost turned this into
a duplicate "wire the deploy" task before checking. Will then shared the
actual Jenkins run for `master` build #6 (`81d4d7e`): "Copy Frontend Build"
→ "Deploy to Prod" both succeeded — so it's not even staging-only, prod has
it too. A `curl` to prod's `/` returned 401, which is genuinely ambiguous
on its own (Spring Security can 401 a path before ever checking for static
content) — reading `SecurityPaths.java` directly resolved it: `/`,
`/static/**`, `/index.html` were never added to `PERMIT_ALL_PATTERNS`
(only `/actuator/**`, `/api/auth/login`, `/api/v1/ecosystem/public-health`,
`/error` are). Deploy works; a security-config gap blocks reachability.
Filed as the real, narrower TFE-501.

### Changes
- `terra-api/TASKS.md`: TAPI-016 through TAPI-023 added (Planned), each
  with its sequencing rationale inline.
- `terra-api-fe/TASKS.md`: new Phase 5 (TFE-501/502/503) — TFE-501's
  description carries the corrected root-cause finding above.
- HUB_STATE Terra API Next Step: replaced with the ordered TAPI-016→023
  sequence, pointing to TASKS.md for detail; Blockers trimmed now that
  those items have real IDs.
- HUB_STATE terra-api-fe Next Step: "deploy has never run" corrected to
  point at TFE-501's actual finding.
- Cross-Project Notes: EC2 right-sizing option list corrected (2 of 5 done);
  SonarQube/DB-backups/OS-patching/domains+TLS/Jenkins-EC2-migration entries
  all given their TAPI-01x pointers instead of "no task ID yet."

### Note
Hub Self-Sync Exception scope covers terra-api and terra-api-fe here too
(Terra API's sibling repos, per HUB.md) — TASKS.md edits in both were
committed/pushed directly alongside the hub files, not handed off.

Report-only by design, per Prime Directive 2.

---

## 2026-08-03 — HUB_STATE rev 46: TAPI-016 + TFE-501 done, live-verified

First two items in the sequenced backlog (TAPI-016, TFE-501) actually
shipped and were confirmed live on prod, not just committed — same
"verify, don't trust the commit" standard applied earlier to TAPI-014.

**TAPI-016** (security hardening bundle): default Spring Security
in-memory password removed (`UserDetailsServiceAutoConfiguration`
excluded — dead surface, auth is entirely JWT-based, no `httpBasic()`/
`formLogin()` anywhere); `feature-flags.yaml`'s real root cause found
(`Dockerfile` never `COPY`'d it into the runtime stage — `Feature
FlagsProperties.path` resolves it as a filesystem path against the JVM's
working directory, not a classpath resource); Redis given
`--requirepass` in both prod/staging compose files, with matching
passwords generated and landed in both the local env files and each
box's server-side `.env` (the file compose reads for its own `${VAR}`
substitution — a different file from the one `terra-api-be` reads via
`env_file:`, both needed).

**TFE-501**: the fix that shipped is not the one first drafted. An
enumerated static-asset allow-list (`/`, `/static/**`, `/favicon.ico`,
etc.) was written first, then discarded once Will asked to discuss "the
real fix" — that list could never cover an arbitrary client-side React
Router path, only pre-known static filenames. Replaced with a posture
flip in `SecurityPaths`/`SecurityConfig`: verified first (grepped every
`@RestController`) that `/api/**` genuinely covers 100% of data-bearing
endpoints, then switched from "permit known-public paths, authenticate
everything else" to "authenticate `/api/**`, permit everything else" —
covers any current or future client-side route with zero maintenance.

**Deploy hit a real but unrelated hiccup**: first Jenkins attempt failed
at "load build context" with a BuildKit `context deadline exceeded` —
diagnosed as a transient builder-session issue, not a code problem
(failed before compilation even started). Retried clean.

**Local execution note**: local SSH to the EC2 box needed the original
`terra-api-key.pem` (found by searching `terra-api-home` per Will's
steer, not guessed) plus a Windows OpenSSH permissions fix (`icacls
/inheritance:r` + `/grant:r` — Windows' default ACL includes
`BUILTIN\Users`, which OpenSSH refuses to load a key under).

### Changes
- `terra-api/TASKS.md`: TAPI-016 marked Done with full verification
  detail (Redis `NOAUTH` on unauthenticated ping, `feature-flags.yaml`
  confirmed present via live `docker exec`).
- `terra-api-fe/TASKS.md`: TFE-501 marked done `[x]`, rewritten to
  describe the shipped posture-flip fix instead of the discarded
  enumerated-list draft.
- HUB_STATE Terra API + terra-api-fe Next Steps: both updated to reflect
  done status and live verification; sequence pointer advanced to
  TAPI-018 (DB backup automation) next.

---

## 2026-08-04 — HUB_STATE rev 47: TAPI-018 done, live-verified

Built and shipped Postgres backup automation end-to-end: script, AWS infra
(S3 + IAM + instance profile), and cron, all confirmed actually working
rather than just committed — same standard as every other TAPI item this
session.

**Scope widened before writing anything**: the task was originally framed
as "audit_log backup automation," but `schema.sql` also has `customers`/
`customer_identities` (password hashes) and `customer_service_access` —
backing up one table and calling it done would have missed the more
sensitive data. Backs up the whole `terra` database instead.

**A real, non-obvious bash bug, found and fixed via isolated repro, not
guessed**: the backup script failed with "unexpected EOF while looking for
matching `'" on deploy. The suspect line looked like a comment containing
an apostrophe ("shouldn't"), which should be harmless — comments are not
quote-aware in bash. Bisected the file with `bash -n` on truncated copies
to find the actual line, then wrote a 3-line isolated repro
(`X="${FOO:?bar's baz}"`) to confirm: an apostrophe inside a
`${VAR:?message}` parameter expansion breaks bash's parser even inside
double quotes, because bash scans `${...}` for brace-matching with its own
independent quote tracking, separate from the outer double-quote context.
Confirmed the fix (reword to avoid the apostrophe) with the same repro
before touching the real file.

**IAM design choice**: instance-profile role, not static access keys on
disk — avoids adding another long-lived secret right after TAPI-016 spent
effort removing gaps of that exact shape. Scoped to `s3:PutObject` +
`sns:Publish` only, deliberately omitting `s3:ListBucket` — the instance
can write backups but can't enumerate what's already there, minimizing
what a compromised instance could do with these credentials. Verified
that boundary is real (not just written down) by confirming `aws s3 ls`
from the instance itself correctly fails with `AccessDenied`, and
succeeds from CloudShell (Will's own account).

**Failure alerting reuses TAPI-013's existing SNS topic** rather than
building a second notification path — on failure, publishes to the same
topic the CloudWatch alarm already uses. Resolved a real ambiguity along
the way: HUB_STATE named this topic two different ways across sections
(`terra-api-alerts` vs `terra-api-prod-alerts`); `aws sns list-topics`
settled it as `terra-api-prod-alerts`.

**Retention lives in an S3 lifecycle rule (30 days)**, not in the script
— keeps the script's only failure mode "did the backup work," not also
"did cleanup work."

**Verification, not assumption**: 5 manual test runs, all confirmed
landed in `s3://terra-api-backups/postgres/prod/` via `aws s3 ls
--recursive` from CloudShell. Cron entry installed via `crontab -e`,
confirmed via `crontab -l` showing the actual line, not just "should be
there now."

### Changes
- `terra-api/TASKS.md`: TAPI-018 marked Done with the full verification
  trail (bug found+fixed, AWS resources provisioned, live test results,
  cron confirmed).
- `terra-api/scripts/backup-postgres.sh`: new file, the backup script
  itself.
- HUB_STATE Terra API Next Step: TAPI-018 marked done; sequence pointer
  advanced to TAPI-017 (ADR-012 operator endpoints) next.

---

## 2026-08-04 — Session handoff to `solan`: TAPI-017/TAPI-019 both stalled on this machine's reach

Two items in a row hit the same shape of wall: real work exists to do, but
this specific session (running on `test`) structurally cannot reach what
it needs — not a "try harder" problem, an access-boundary one.

**TAPI-017 (ADR-012 operator endpoints)**: the actual spec lives in
Notion. The Notion MCP connection was down the entire session. Will
checked the connector in claude.ai settings — genuinely fine, authorized,
no error shown. Retried anyway; still nothing. Most likely explanation:
the MCP connection for a server gets established at session start, and a
mid-session reauthorization on the account side doesn't propagate into an
already-running session. Rather than build against `OperatorAccess.
isOperator()`'s own code-comment description of scope (quarantine state,
missed-heartbeat counts, affected customers) — real information, but
inference, not the verified spec — left it blocked. Will's call: resume
on `solan` in a fresh session, where Notion should reconnect cleanly.

**TAPI-019 (Jenkins → own EC2 box)**: `terra-jenkins/docker-compose.
jenkins.yml`'s own header comment already documents the intended
migration (Ubuntu 22.04, install Docker, copy the folder, same `docker
compose up` — "only the host changes"). Reading it further surfaced the
part that actually matters: `jenkins_home` is a named Docker volume
(`infra_jenkins_home`), and every real job config, credential
(`server-ssh`, `dockerhub-credentials`, the GitHub App key), and plugin
lives inside it — on `solan`, which this session has zero access to (only
`test` and the terra-api EC2 box are reachable from here). A session
running here could provision a brand-new EC2 instance and get a
completely *empty* Jenkins booted on it, but that would not be a
migration — it would be starting over, silently, with none of the real
pipeline configuration Will actually wants moved. Prepared the full
CloudShell provisioning command block (AMI lookup, dedicated keypair,
security group, `t3.medium`/30GB — sized deliberately above `t3.micro`
after TAPI-013's OOM history, since this image builds Gradle+npm+Docker)
but did not run it, precisely because starting the box without a real
path to the volume data would create a half-finished, misleading state.
Will's call: resume on `solan`, which has direct access to the actual
volume, for the real migration.

**Also in this session**: found and fixed (locally, deliberately
uncommitted pending visual verification) a real bug in terra-hq-site's
visualizer — pipeline "extension" tubes (created when a cube is clicked
to expand) freeze their gold/red connected-state at creation time and
never refresh on later health ticks, because they stored their cube
reference under a field name (`tube.userData.cube`, singular) that the
existing live-refresh loop doesn't recognize (`cube1`/`cube2` only).
Found while live-testing THQ-002's real tier coloring — a ROMS heartbeat
sent early in the session escalated tier over time exactly as
`QuarantineService`'s missed-heartbeat design intends, which is what
made the visual mismatch (data correct, tube still red) visible in the
first place. A separate, unwanted addition (coloring the Terra API anchor
cube by `ecosystem_status`) was built, then explicitly reverted per
Will's direction — confirmed via an empty `git diff` that the revert left
zero trace. Full detail: `terra-hq-site/TASKS.md` → THQ-003.

### Changes
- `terra-api/TASKS.md`: TAPI-017 marked blocked (Notion), TAPI-019 marked
  In Progress with full research findings and the prepared-but-unrun
  provisioning commands.
- `terra-hq-site/TASKS.md`: new THQ-003 entry, explicitly flagged
  uncommitted/local-to-`test`-machine.
- HUB_STATE Terra API + terra-hq-site sections: both updated with the
  same handoff detail, so a fresh `solan` session has everything needed
  without re-deriving it.

### Note
`terra_api_visualizer_phase5.js`'s THQ-003 fix was deliberately NOT
committed — it touches live rendering logic that was never visually
confirmed working before the session got redirected. Committing it
sight-unseen would have been exactly the kind of unrequested,
unconfirmed change this session was explicitly asked to avoid.

## 2026-08-09 — HUB_STATE rev 59: terra-api-fe's `/internal` page ported from HTML + moved to `/`

### Changes
- HUB_STATE terra-api-fe section: `Next Step` fully rewritten (was stale,
  still describing the 2026-08-04 dashboard restyle). Now points to the
  session's actual work and to `terra-api-fe/DEV_LOG.md`'s new long-form
  entry ("Terra API Internal Surface — HTML-to-React Port, /internal
  (ApiDashboard), Root Route Swap") for full detail — deliberately not
  duplicated here at length, per this field's own fixed-size-snapshot
  design (HUB_STATE isn't meant to carry feature-level narrative, the
  dev log is).
- `Blockers` field: flagged that the entire session's work is
  uncommitted (verified via `git status`/`git log` before writing this),
  and that mobile/narrow-viewport rendering for the new page has not
  been visually verified (no browser automation tool available this
  session — checked by reading CSS against the HTML source's own
  breakpoints instead).

### Note
Short version of the session, for anyone who wants it without opening
the dev log: `terra_api_strategy.html` (terra-hq-site) ported into
terra-api-fe as a real page, absorbing the old standalone `/internal`
operator route as a 9th tab, then the whole page moved from `/internal`
to `/` (Will: this is his own internal tool right now, not a live
customer product — root should land here). The port went through a full
redo partway through: the first pass rebuilt the HTML's look using this
app's existing shared CSS tokens instead of copying the HTML's actual
values, and visibly drifted — same failure mode as an earlier, separate
incident this session where a visualizer's tuning values were sourced
from an intermediate git commit message instead of the file's current
state. Both were fixed the same way: re-read the actual current source,
copy it directly, and only THEN layer in explicitly-approved deviations
on top.
