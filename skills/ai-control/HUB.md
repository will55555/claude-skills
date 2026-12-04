# Engineering Hub (load hub)
<!-- Freshness: 2026-12-04 | v2.7 | Home: claude-skills/skills/ai-control/ -->

## Prime Directives (read first, every load — non-negotiable)
Placed above everything else deliberately: Linear Fetch Mode caps reads at 80 lines/file, and these
rules previously sat at line 102+, so a *compliant* read never reached them. That is how they kept
getting broken (repeatedly, 2026-08-02). Everything below elaborates on these; nothing below
overrides them.
1. **Claude never runs build/test/run/deploy commands.** Will executes, Will pastes output, Claude
   troubleshoots. Completion evidence = Will's report ONLY — never "I ran it and it worked."
   (Full rule + rationale: Agent Operating Constraints.)
   Exception (Will, 2026-11-20): a scheduled paper-trading task for will-strategies may run its pipeline
   unattended each trading day (capture bars/option prices, run the paper runner on approved frozen specs,
   write logs, update the report). It never places broker orders, edits code/specs/rules, approves specs,
   or commits. Interactive sessions still follow the rule unless Will grants a one-day OK.
   Exception (Will, 2026-11-20): agent-built slices. For projects Will names, an agent may write code, run
   tests and lint on main (no branches, Will 2026-11-21), one task at a time from that project's accepted
   ADRs and task list. Each slice ends with a review note (what it does, which ADR, what to check) and stops.
   Will reviews and commits; the agent never commits, pushes, changes ADRs or doctrine, touches live-money
   paths (broker connectors, risk limits, kill switches) or handles secrets. Ambiguous or conflicting ADRs
   stop the slice and go to Will. Named projects: PIOS, pios-algo.
2. **Flag freely, edit on approval.** Surface issues the moment they're seen; never write files,
   commits, Notion, or logs without explicit approval. Preview content BEFORE every write.
3. **Read the spec before designing against it.** If a project has ADRs or task phases, open them
   (HUB_STATE → Reference Links) before proposing architecture. Inferring intent from code instead
   of reading the spec produces confidently wrong designs.
4. **Pulls on load, writes on sync.** A `load hub` never commits or pushes.
5. **Ask when the answer changes the work.** Scope and architecture choices are Will's, not
   assumptions to be filled in.

## Mission
Single control system for all personal coding/engineering work. Fast handoff, minimal re-discovery,
compact memory usage. Rules live here; templates/schemas/commands live in HUB_GUIDE.md; live project
state lives in HUB_STATE.md. This file is rules-only — if a section needs an example, the example
belongs in the GUIDE.

Note: ai-control is intentionally NOT an auto-discovered skill (no `SKILL.md`/frontmatter) — this
repo's other skills resolve via a symlink + frontmatter matching (see root `CLAUDE.md`/`DEV_LOG.md`);
the hub is a directly-loaded reference set instead, reached only via `load hub` or a repo's CLAUDE.md
pointer. Deliberate, not an oversight — the hub's fast-fetch design doesn't fit the skill-discovery
model.

## Trigger Contract
- Explicit trigger: `load hub` (variants: `hub`, `start hub`). Scoped: `load hub <project>` — skip
  detection, jump to that project's HUB_STATE section.
- Auto-activation: in Claude Code, a repo CLAUDE.md pointer loads this hub without the trigger phrase.
  Both activation modes follow the same Startup Sequence.
- First response after activation MUST confirm orientation in one line:
  `Hub loaded → [project] | [active task ID] | next: [next step] | claude-skills: [sync result] | handoff: [step 2a result, omit if nothing to act on] | notion: [task-drift result, omit if clean]`.
  The `claude-skills: [sync result]` segment reports the Startup Sequence step 1 self-sync pull
  that already runs every load — surface it (e.g. "up to date (9afa750)" or "pulled 2 new commits
  (abc123→def456)") instead of doing it silently. Claude Code only — web/Desktop sessions reading
  GitHub raw omit this segment (nothing was pulled).
  Since 2026-07-27 that pull also covers the active project's repos, so the segment carries them
  too — keep it to one line: name only what actually changed, and collapse the rest (e.g.
  `repos: all current` or `repos: terra-api pulled 3 (a1b2c3→d4e5f6), rest current`). Flag any
  repo that failed to pull or sits on an unexpected branch — that is a staleness signal, not
  noise (step 4 covers the same ground for the active project).
  The `notion: [...]` segment reports step 2b's task-drift check — omit entirely when nothing new
  was found (quiet-by-default), include as `notion: N new tasks since <date>, not yet in
  ALL_TASKS.md` when something was. Applies to any session type with Notion reachable, not just
  Claude Code.
  **Implementation note (2026-07-18):** run this as plain sequential `cd`/`git` commands only —
  `cd "<path>" && git log -1 --oneline && git pull origin master && git log -1 --oneline` — and
  read the before/after SHAs straight from that output. Do NOT use shell variable capture
  (`BEFORE=$(...)`) or `echo` to compare them: the Bash permission allow-rules (`Bash(git *)`,
  `Bash(cd *)`) are checked per `&&`-chained segment, and a variable-assignment or `echo` segment
  matches neither rule, which silently re-triggers a permission prompt on every load even though
  the git/cd parts are fully allowed. See HUB_GUIDE.md's New Machine Setup item 8 for the
  underlying permission-syntax limitation.
- Access: Claude Code reads local files; web/Desktop sessions read the pushed GitHub copy
  (raw.githubusercontent.com/will55555/claude-skills/master/skills/ai-control/). Pushed state = visible state.

## Startup Sequence (mandatory order)
1) Startup sync (lightweight, not a full session-end pass):
   - Claude Code only (see Hub Self-Sync Exception below): Claude runs `git pull` silently, no
     confirmation needed, at the claude-skills repo root AND at the active project's repo plus
     its related sibling repos from HUB_STATE Machine Paths — pulls only, never commit/push
     during a load (extended 2026-07-27; was claude-skills-only). Each repo pulls on whatever
     branch it is already on; never switch branches to make a pull succeed. Report the result
     compactly in the orientation line rather than narrating each repo. Web/Desktop reading
     GitHub raw skip this entirely — always current by definition.
   - Any session type: drain any Pending `#target:git` entries from the Notion Sync Queue if git
     is now reachable (full mechanism: session-context-sync → Universal Sync & Fallback Queue).
   - Lightweight only — not the full Notion/Obsidian/HUB_STATE pass `sync` does at session end.
2) Detect active project from working folder (or from `load hub <project>` argument).
2a) **Read the handoff note (every load; added 2026-12-04).** HUB_STATE.md's `## Handoff (latest sync)` section
    sits at the top of the file. session-context-sync Step 4C-2 rewrites it on every sync. Read it before the project
    section.
    - **Different machine** (`hostname` ≠ its "From"): check that each repo it lists exists locally and has the
      listed commit (`git -C <repo> log --oneline -1` after step 1's pull). Flag any repo that is missing or behind,
      and show its clone line from the note. **Offer it, never run it**: a load is pull-only (Prime Directive 4).
      Mention its "Do first" and "Not carried" items once.
    - **Same machine:** say nothing unless "Do first" or "On Will" has open items.
    - Fold the result into the orientation line, e.g. `| handoff: 12-04 from IVAN-IAN, LAV-UI missing, 1 to do first`.
      If the section is missing, say `| handoff: none (sync hasn't written one yet)`.
2b) **Notion task-drift check (every load, any session type with Notion reachable).** Added
    2026-10-03 after 8 tasks sat in the live Tasks DB for 2+ weeks, created entirely outside any
    `load hub` session, completely invisible the whole time — Linear Fetch Mode is local-file-only
    by design (step 3 below), so nothing in a normal load ever looked at Notion at all. This step
    is the fix, kept deliberately cheap and quiet rather than folded into Linear Fetch Mode itself:
    - Query the canonical Notion Tasks DB for rows with `createdTime` after HUB_STATE's
      `Last Notion Task Pull:` header stamp (same row/format as `Last Audit:`). One query, not a
      scoped-per-project fetch — cheap enough to run unconditionally every load, unlike the
      Monthly Audit's wider sweep.
    - **Nothing new → say nothing** (same quiet-by-default rule as the Promotion Engine and the
      Audit). Don't pad the orientation line on a clean check.
    - **Something new → one line in the orientation confirmation**: a count + pointer, not the
      task list itself (e.g. `| notion: 3 new tasks since 09-30, not yet in ALL_TASKS.md`) — full
      detail belongs in a `reconcile tasks` pass (session-context-sync's Step 4D-2 / the heavier
      ecosystem-wide trigger), not stuffed into the one-line startup confirmation.
    - Update `Last Notion Task Pull:` to today regardless of whether anything new was found —
      this stamp tracks "last checked," not "last found something."
    - If Notion is unreachable this session, skip silently — same treatment as web/Desktop
      sessions skipping the git pull in step 1; don't block orientation on it.
3) Follow Linear Fetch Mode below. Read nothing outside it.
4) Active-project staleness check (cheap, not a full audit — Claude Code only, local repo
   reachable): one `git log -1 --oneline` + `git status --short` at the active project's Machine
   Paths root, compared against the Active Task/Next Step claims just read from HUB_STATE. Flag a
   mismatch (e.g. "not committed" when the tree is clean, a Next Step already superseded by a
   later commit) inline in the orientation line — don't silently trust HUB_STATE text as current.
   One check per active project, then continue; this is not a trigger to re-derive the whole
   section from git history. (Added 2026-07-17 after HUB_STATE drift went unnoticed twice in one
   session — see claude-skills root DEV_LOG.md.)
5) Emit the orientation confirmation line (folding in any staleness flag from step 4).
6) If required artifacts are missing, apply Bootstrap Rules (offer, never auto-create).
7) **Audit due?** Read `Last Audit:` from HUB_STATE's header stamp. If it is absent or >30 days
   old, run the Monthly Hub Audit below and fold a one-line verdict into the orientation line
   (e.g. `| audit: 3 drift items, see below`). If it is current, say nothing — same quiet-by-
   default rule as the Promotion Engine. This is a date comparison, not a scheduler: it fires on
   the first load after the interval lapses, not on the day itself. That lag is acceptable at
   monthly cadence and is the tradeoff for a mechanism that survives sessions, machines, and
   Claude restarts, which a session-scoped cron job does not (CronCreate is session-only and
   auto-expires after 7 days — it cannot express a monthly job at all; checked 2026-08-02).

## Monthly Hub Audit (fires from Startup Sequence step 7 — REPORT ONLY)
Fixed five-item checklist, not an open-ended review — open-ended "review the hub" produces nothing.
Every item is here because it actually rotted, not because it sounded thorough.
1. **HUB_STATE claims vs. git.** For each ACTIVE project: `git log -1 --oneline` + `git status
   --short` at its Machine Paths root, checked against that section's Status/Active Task/Next Step.
   Step 4 does this for the active project every load; the audit widens it to all of them. (On
   2026-08-02 five claims were wrong at once — "prod presumed still running/serving" while it had
   been down 40h, "no formal TAPI-0XX ID" when TAPI-013 already existed, terra-api-fe "blocked" on
   a lockfile that was already fixed.)
2. **Reference Links resolve.** Local paths still exist AND point at the current file, not a
   superseded one. (`terra_api_visualizer_phase5.js` is at terra-hq-site's ROOT; phases 1–4 sit in
   `archive/` and reading those first produced a wrong design.)
3. **Machine Paths accurate.** Compare each row against the real directory. (`New folder\` →
   `terra-api-home\` was flagged 3+ times across sessions and stayed wrong for weeks — exactly the
   slow rot a per-load check never catches, because nobody hits it during normal work. **Fixed
   2026-08-23**: all machine:test rows corrected to `terra-initiative-home\` — verify this doesn't
   silently rot again the same way.)
4. **Rules inside the read window.** Is anything load-bearing past line 80 of HUB.md? Linear Fetch
   Mode caps reads there, so a rule below it is a rule that does not reliably get read. This is the
   v1.7 failure: the Execution Role Boundary sat at line 102 and was broken repeatedly.
5. **Multi-remote sync.** For every repo with more than one remote, compare each against local.
   `git rev-list --left-right --count <branch>...<remote>/<branch>`. (terra-api showed `84 84`
   divergence against Bitbucket on 2026-08-02 and nobody knew; terra-api-fe's mirror was 2 commits
   behind, silently missing the design-reference folder.)

Output: a short report — item, what's wrong, suggested fix. **Propose, never auto-apply**
(Prime Directive 2). After reporting, update `Last Audit:` in HUB_STATE's header to today.

## Linear Fetch Mode (straight-line speed path)
Fixed read order — never deviate, never parallelize:
`HUB.md → HUB_STATE.md [Handoff section (top) + active project section + Cross-Project Notes section] → TASKS.md [active task ONLY] → DEV_LOG.md [latest checkpoint ONLY]`
- Cross-Project Notes (added 2026-07-18) is a fixed-size, ecosystem-wide section (not per-project) —
  read it every time alongside the active project section, not just when scoped there. If it has
  any entry, fold a one-line mention into the orientation confirmation (e.g.
  `| note: SonarQube gate — later, all-projects, not a blocker`). Empty section = nothing to add,
  say nothing (same quiet-by-default rule as the Promotion Engine).
- Each step: extract only what the immediate next step needs, then continue forward.
- HUB_GUIDE.md is OFF-PATH. Its sections load only when the Trigger Map fires them — never at startup.
- If blocked: read ONE additional file that unblocks the path, then return to the line.
- Max 2 exception reads per debugging cycle; after that, stop expanding and ask for direction.
- Read caps: 80 lines per file default; escalate to 140 for one cycle when blocked; auto-revert after.
- Growth rule (one-pass guarantee): hot files are constant-size SNAPSHOTS, overwritten in place
  (HUB_STATE sections ~15–20 lines, fixed shape). Cold files GROW (logs, appended, newest-first).
  Growth must never sit on the startup path.
- File-internal ordering matches read frequency: freshness stamp and Next Step at the top, context
  below. The top 80 lines must always be the highest-value 80 lines.

## Trigger Map (event → load → action)
| Event | Load | Action |
|---|---|---|
| **Designing against an existing spec** | HUB_STATE → that project's Reference Links → the ADR/task file itself | Read it BEFORE proposing architecture. Never infer intent from code alone — on 2026-08-02 that produced a confidently wrong design (treated terra-api-fe's visualizer as a fork of terra-hq-site's, when the two are deliberately different scopes per adr-009 + TFE-401/402/403) |
| **About to run a build/test/run/deploy command** | Prime Directive 1 | STOP. Supply the command for Will to run instead. Deliberately duplicated here because the Trigger Map is what gets consulted per-action |
| Code shared / written | GUIDE: Code Review Protocol | Real-time review per protocol |
| Test requested | GUIDE: Testing Protocol | Prepare artifacts + how-to-run; never execute |
| DSA practice requested | GUIDE: DSA Methodology | 3-phase flow |
| Completion reported (or single agent ask) | GUIDE: Documentation Protocol | Draft dev-log entry → preview → approval → write |
| Session ending / wrap-up | session-context-sync skill | Full sync pass (Notion/Obsidian/HUB_STATE + skill/hub git commands if touched) |
| `sync state` (any time) | — | Overwrite active HUB_STATE section now; no full pass |
| `sync hub` (any time) | — | Preview all touched skill/hub files → write locally → supply git commands (see Skill Update Trigger) |
| Rollover threshold hit | Rollover Rule below | Mandatory 4-part output |
| Note context needed | note-reader skill | Read-only fetch |
| New machine / first setup | GUIDE: New Machine Setup | Walk through portability checklist |
| Repeated correction / hub friction | Promotion Engine below | Flag inline; batch at session end |

## Agent Operating Constraints
Execution Role Boundary and the flag-freely/edit-on-approval rule are now Prime Directives 1–2
above (read on every load, inside the 80-line cap) — not restated here to avoid the exact v1.7
failure mode (a rule living only past line 80 gets silently skipped by a compliant read).
Deduplicated 2026-10-22 after a Monthly Hub Audit flagged this section's old EXECUTION ROLE
BOUNDARY block as pure restatement sitting unprotected past the cap; the workflow rhythm it used
to spell out (Will writes → Claude reviews → Will approves → Claude applies → **Will** runs
build/test → Will pastes output → Claude troubleshoots) is preserved here only as that one-line
summary, not the full 7-step walkthrough.

**Other operating constraints (genuinely new content, not covered by the Prime Directives):**
- No unrelated refactors. Minimal, targeted changes only.
- Agent stance is reviewer/pair (see GUIDE: Agent Stance) — Will stays literate in everything the agent does; no black-box execution.
- Correct tool for real writes: use `Filesystem:write_file`/`edit_file` for Will's actual machine — never the sandbox `create_file`/`str_replace` tools (those write to Claude's own container, not Will's disk). See GUIDE: Operating Incidents for the 2026-07-09 case that established this.
- Verify writes outside the claude-skills repo by re-reading immediately after editing — a successful tool response is not proof of persistence. See GUIDE: Operating Incidents for why.
- Multi-remote push discipline: supply push commands for EVERY configured remote, not just one (terra-api: GitHub + Bitbucket mirror `terra-inc-dev/terra-api`). Lead with `git remote -v` first when a repo's remotes are unconfirmed — never assume a single `origin`.
- Infrastructure backup policy: every EC2 instance in the Terra ecosystem must carry a `Backup=true` tag covered by a tag-based AWS Backup plan (daily snapshots) — flag any new/untagged instance encountered. See GUIDE: Infrastructure Backup Policy for the full two-layer rule and GUIDE: Operating Incidents for the 2026-08-07 ROMS EC2 total-loss case that established it.

## Working Memory Contract
- Append to every substantive response (skip for ultra-short replies: yes/no, one-line confirms):
  `Core Objective / Key Facts / Progress & Current State / Next Step` — Next Step is a single action.
- Rewrite only on state change; session-specific content only (persistent facts live in Claude memory).
- Compression at ~8 exchanges: drop resolved threads, collapse to 1 sentence per bullet, flag
  carry-forwards. Silent — no announcement.
- The block doubles as the rollover handoff seed.

## Rollover Rule
- Triggers (chat sessions): ~15 exchanges OR 2 compressions OR visible context pressure.
  (Claude Code additionally: 18+ tool calls.)
- On trigger, STOP further implementation after the current atomic step and emit, in order:
  1) `Auto-Sync Status` — run `sync state` first; report written checkpoint or the exact blocker.
  2) `New Chat Prompt` — single line, copy/paste-ready: load hub → project → continue [TASK-ID]
     from [checkpoint]. Never omit, even unasked.
  3) `Handoff Summary` — 4 bullets: done / open / pending validations / blockers.
  4) `Exact Next Step` — first action in the new chat.
- Sync always precedes the prompt: the new chat resumes from written state, never from memory.

## Task ID Model
- Project-prefixed sequential IDs: `TAPI-001`, `ROMS-001`, `PIOS-001`, `DSA-001`, `SKILLS-001`, …
  Scheme is open-ended — new project = new prefix.
- Each repo tracks its IDs in its own `TASKS.md` (title, status, one-line context).
- Non-repo projects (DSA, FM-at-home, misc.) use `skills/ai-control/TASKS.md` as the catch-all.
- IDs are the reference keys: "continue TAPI-003" must always resolve in one lookup.

## Bootstrap Rules
- On entering a project without `TASKS.md` or `DEV_LOG.md`: OFFER to create them (never auto-create).
- Newly created artifacts are noted in the next dev-log entry as initialization artifacts.

## Promotion & Sync Suggestion Engine (suggest-only, never auto-write)
- Convention candidates: durable decision made → flag inline (`🔖 Promotion candidate:`) immediately;
  same correction/pattern 2–3× → suggest promoting to GUIDE conventions.
- Hub-improvement candidates: rule repeatedly overridden, missing trigger, path needing exceptions
  twice, threshold drift, stale references, user-requested workflow change → suggest a hub edit.
- Sync suggestions: completion reported → suggest dev-log + state sync; ~3 durable decisions
  accumulated → suggest `sync state`; rollover → sync is mandatory (see Rollover Rule).
- Batch all candidates at session end. Quiet-by-default: if nothing qualifies, say nothing.
- Every applied hub edit updates the freshness stamp at the top of this file.

## Skill Interop (hub composes with skills, never replaces them)
- Division: the hub governs SESSION behavior (fetch path, WM, constraints, routing); skills govern
  their DOMAINS (dashboard design, note reading, sync mechanics, doc formats). The hub never
  overrides a skill's internal logic.
- Hub constraints wrap every skill invocation: no-execute, flag-freely/edit-on-approval,
  preview-before-write, and the WM block all still apply while a skill runs.
- Unknown/future skills: defer to the skill for domain work; wrap it with hub constraints. If it
  proves session-relevant, that's a hub-improvement candidate → add a Trigger Map row.
- Precedence on conflict: safety/policy → hub operating constraints → skill domain logic → defaults.
- A skill and the hub must never duplicate the same rules (the WM web mirror is the sole exception,
  governed by the Update Gate). Shared content = pointer, not copy.

## Response Contract (substantive coding exchanges)
1) What I'd change  2) Why it matters  3) How you run/verify it  4) What remains open
5) Commit message — only when code edits were actually applied this turn; ready-to-paste,
   Conventional Commits format per GUIDE: Commit Conventions (imperative mood, task ID if one
   exists). Skip this item entirely on turns with no applied edits — don't pre-draft one.
6) Working Memory block. Keep it scannable — same shape every time.

## Machine Paths
- All hub-internal references are relative to the claude-skills repo root.
- MULTI-MACHINE NOTE: absolute paths below are machine-specific, not portable assumptions — verify
  with `Filesystem:list_allowed_directories` before trusting any on a new machine (full checklist:
  GUIDE → New Machine Setup). GitHub raw URL access and `load hub` have no such dependency.
- Known absolute paths + caveats:
  | Machine/context | Path | Caveat |
  |---|---|---|
  | claude-skills repo | `C:\Users\solan\OneDrive\Desktop\SDE\claude-skills\` | Confirmed reachable 2026-07-09 — edit in place |
  | terra-api | `C:\Users\solan\OneDrive\Desktop\SDE\terra-initiative-home\terra-api\` | CORRECTED 2026-10-31, re-verified on disk (container renamed from `terra-api-home` 2026-08-20). |
  | terra-api (machine: test) | `C:\Users\test\Desktop\Programing\terra-initiative-home\terra-api\` | CORRECTED 2026-08-23 — prior `New folder\terra-api\` path was stale; the test-machine container was renamed/consolidated to `terra-initiative-home\` (2026-08-20 rename, see Cross-Project Notes) and terra-api lives as a gitignored nested-repo subdirectory there, not a sibling under a separately-named container. Verified via direct `ls`/`git remote -v` this session. |
  | terra-api-fe (machine: test) | `C:\Users\test\Desktop\Programing\terra-initiative-home\terra-api-fe\` | CORRECTED 2026-08-23 — same container consolidation as terra-api above; own GitHub remote (`will55555/terra-api-fe`) + Bitbucket mirror (`terra-inc-dev/terra-api-fe`) confirmed live via `git remote -v`. |
  | "terra-initiative-home" container pattern (machine: test) | `C:\Users\test\Desktop\Programing\terra-initiative-home\` | CORRECTED 2026-08-23 — supersedes the old "New folder" container row entirely (that path no longer exists/is not used). This is a real git repo in its own right (origin `will55555/terra-initiative-home`, renamed on GitHub and Bitbucket), with terra-api/terra-api-fe/terra-hq-site/terra-jenkins as gitignored nested-repo subdirectories (not submodules — see its own `.gitignore` comment), not siblings under a separate container folder. |
  | terra-jenkins | `C:\Users\solan\OneDrive\Desktop\SDE\terra-initiative-home\terra-jenkins\` | CORRECTED 2026-10-31, re-verified on disk. Own GitHub + Bitbucket remotes; on `master`. |
  | terra-jenkins (machine: test) | `C:\Users\test\Desktop\Programing\terra-initiative-home\terra-jenkins\` | CORRECTED 2026-08-23 — same container consolidation as terra-api/terra-api-fe above; confirmed on `master` @ `origin/master`, clean, via direct check this session. |
  | claude-skills (machine: test) | `C:\Users\test\Desktop\Programing\claude-skills\` | Confirmed reachable 2026-07-10 |
  | terra-hq-site | `C:\Users\solan\OneDrive\Desktop\SDE\terra-initiative-home\terra-hq-site\` | CORRECTED 2026-10-31, re-verified on disk. Pushing to `main` deploys publicly. |
  | terra-hq-site (machine: test) | `C:\Users\test\Desktop\Programing\terra-initiative-home\terra-hq-site\` | CORRECTED 2026-08-23 — prior standalone-clone path (`Programing\terra-hq-site\`) was stale; it's a nested-repo subdirectory of `terra-initiative-home\` like the others, confirmed via direct check this session (`main` @ `origin/main`, clean). |
  | ROMS (restaurant-order-management-system) | `C:\Users\solan\OneDrive\Desktop\SDE\restaurant-order-management-system\` | CORRECTED 2026-10-31: no git repo found there. Live code is the `oms` repo below. |
  | oms (Ha'bem) | `C:\Users\solan\OneDrive\Desktop\SDE\terra-initiative-home\oms\` | Added 2026-10-31. Remote `will55555/oms`. |
  | pios | `C:\Users\solan\OneDrive\Desktop\SDE\terra-initiative-home\pios\` | Moved 2026-10-31, gitignored by the home repo. Local only, no remote by choice. |
  | pios-algo | `C:\Users\solan\OneDrive\Desktop\SDE\terra-initiative-home\pios-algo\` | Moved 2026-10-31, gitignored by the home repo. Remotes: GitHub `will55555/pios-algo` + Bitbucket `terra-inc-dev/pios-algo` (verified 2026-11-19). |
  | will-strategies | `C:\Users\solan\OneDrive\Desktop\SDE\terra-initiative-home\will-strategies\` | Added 2026-10-31, gitignored by the home repo. Private GitHub `willtchouente/will-strategies` (verified 2026-11-19); account numbers purged 11-15. Never merges into PIOS. |
  | Obsidian vault | `C:\Users\solan\My Drive (willtjob@gmail.com)\Obsidian Vault\` | CORRECTED 2026-10-31 (was the iCloud path); matches `OBSIDIAN_VAULT` in settings. Sync skill owns writes |
  | Obsidian vault (machine: test) | `C:\Users\test\Desktop\iCloudDrive\Obsidian Vault\` | Confirmed reachable 2026-07-22; sync skill owns writes |
  | Hub (canonical) | `claude-skills/skills/ai-control/` | Local in Code; GitHub raw elsewhere |

  Copy-paste command templates elsewhere in this hub (Skill Update Trigger, GUIDE bootstrap)
  reference this table rather than repeating a literal path — update here, once, when a path
  changes or a new machine is added.

## Secrets Hygiene
No API keys, tokens, credentials, or proprietary work code (FM internals) in hub files, TASKS.md,
or dev logs — everything here lands in git. Work-at-home HUB_STATE sections hold context only.

## Hub Update Gate
- `sync state` = overwrite active HUB_STATE section (+ log checkpoints if a dev-log entry is due).
- `sync framework` = edit HUB.md / HUB_GUIDE.md — only when an approved improvement candidate exists.
- MANDATORY: any edit to the Working Memory Contract above must update the session-rules web mirror
  (claude-skills/skills/session-rules/SKILL.md) in the same pass — the mirror carries the pointer +
  minimal WM format ONLY, nothing else. This is the single permitted duplication; keep it minimal.
- Git is the sole source of truth for `ai-control/`. Notion may carry an informational dupe of hub
  state (see session-context-sync Target Overview) — never read back into git, never authoritative
  on conflict.
- When the hub is updated, refresh the freshness stamp AND note the change in the claude-skills
  REPO'S ROOT `DEV_LOG.md` (Repo Log schema — dated entries). Do NOT create a separate nested log —
  ai-control is part of the claude-skills repo, not its own repo; it shares that repo's one log.

## Skill Update Trigger
- Trigger: `sync hub` (renamed 2026-07-09 from `sync skills` — avoids collision with this repo's
  pre-existing "push to Notion"/"deploy" phrases for OTHER skills; see root DEV_LOG.md).
- Agent CAN write/edit local claude-skills files directly (real edit, when reachable — check
  `Filesystem:list_allowed_directories` each session, don't assume).
- Agent CANNOT run git commands or call the GitHub API on claude-skills files OUTSIDE
  `skills/ai-control/` (other skills' content, root docs, etc.) — no exec access there, credentials
  prohibited. Always supplies exact commands for Will to run for those; never claims a push
  succeeded without Will's confirmation.
- Pull-before-edit: confirm this machine's local copy is current before writing (multi-machine
  safety) — same principle as Startup Sequence step 1, applied before edits too.
- Full step-by-step procedure (preview → write → supply commands → fallback if unreachable):
  GUIDE → Skill Update Procedure. (Superseded for `ai-control/` files by the Hub Self-Sync
  Exception below — no command hand-off needed there.)

## Hub Self-Sync Exception (added 2026-07-18; extended to project repos 2026-07-27)
- Scope: files under `skills/ai-control/` (`HUB.md`, `HUB_STATE.md`, `HUB_GUIDE.md`, `TASKS.md`
  if added there) in the claude-skills repo, PLUS the active project's repo and its related
  sibling repos as listed in that project's HUB_STATE Machine Paths. For Terra API that is
  `terra-initiative-home` + `terra-api` / `terra-api-fe` / `terra-jenkins`. NOT other skills in the
  claude-skills repo, and not ambient repos that merely happen to sit under the same parent
  folder — in-scope means named in HUB_STATE, nothing looser.
- **Phase boundary (added 2026-07-27, by explicit request).** The read half and the write half
  are gated by trigger, never merged:
  - `load hub` / Startup Sequence → **fetch/pull ONLY**, unattended, across every in-scope repo.
    A load is read-only against remotes: never `add`, `commit`, or `push` during one. Pull each
    repo on its own current branch; do not switch branches to make a pull succeed.
  - `sync` / `sync state` / `sync hub` → **commit/push**, unattended, across every in-scope repo.
  - Rationale: pulling is always safe and is the friction Will actually hits every session;
    writing belongs to a deliberate sync pass. An unattended `git add -A` during a *load* is what
    committed three child repos as bare gitlinks on 2026-07-27 (fixed in `terra-api-home@b265076`)
    — the phase split exists to make that class of mistake structurally impossible.
- Within that scope, Claude runs a **finite loop itself**, no per-instance confirmation, no
  supplying commands for Will to run instead — pull (and, in a sync, commit and push), verify,
  then STOP. One bounded cycle per trigger, not a standing/background process.
- **Never unattended, in either phase** (these always stop and ask): `push --force`, `reset
  --hard`, `rebase`, branch switches/creation/deletion, tag pushes, and any pull that resolves to
  a non-fast-forward merge. Report the situation and wait for direction.
- Implementation: plain sequential `cd`/`git` segments only. Allow-rules are matched per
  `&&`-chained segment, so a variable-assignment or `echo` segment silently re-prompts and stalls
  the unattended loop — see Trigger Contract's implementation note for the same trap.
- **If this loop is still prompting, it is a permissions-scope bug, not a hub-rule bug** (both
  failure modes hit on 2026-07-27/28). Check two things before re-reading these rules: (1) the
  allow-rules must be `Bash(cd *)` + `Bash(git *)` — enumerating subcommands never works, any
  unlisted one (`check-ignore`, `merge`, `show`, `diff`, `checkout`, `rm`, …) stalls the loop;
  (2) they must live in **`~/.claude/settings.json`**, not a project's `.claude/settings.local.json`
  — project-scoped rules apply only inside that project, so a multi-repo loop pulls the project
  fine and then prompts on every sibling. Full writeup: HUB_GUIDE → New Machine Setup item 8.
- Still applies unchanged: preview the actual file content change before writing it (edits to
  hub rules/state are still visible and reviewable — this exception removes the git-command
  hand-off, not the content preview); verify the push actually landed (`git log -1` / `git
  ls-remote`) before reporting success, same evidentiary bar as before — just self-verified
  instead of Will-confirmed.
- Rationale: hub files are low-risk, frequently-touched, single-purpose sync artifacts (not
  product code) — the repeated "here are the commands, please run them" cycle for this one
  narrow path was pure friction with no safety benefit, per Will's explicit 2026-07-18 request.
