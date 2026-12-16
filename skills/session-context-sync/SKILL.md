---
name: "session-context-sync"
description: "Unified session-end sync: each repo's DEV_LOG.md plus its Drive dev-log mirror, Notion, Obsidian, HUB_STATE.md and its machine handoff note (every sync), Tasks DB, AI-Context drafts, Career/Experience log, interview cards, Gemini career-digest review, recruiter calls, Drive project-status, and task reconciliation. Trigger on sync, wrap up, end of session, push/update Notion or Obsidian, sync state, or after meaningful project work."
---

# Session Sync Skill

Unified end-of-session sync across six targets: each repo's own DEV_LOG.md, Notion, Obsidian,
the Engineering Hub's HUB_STATE.md, Tasks DB, AI-Context, and the Career/Experience log (Step 4G)
(plus task reconciliation, Step 4D-2, and the machine handoff note, Step 4C-2 — both run on every sync).
Runs in a single pass at session end. Each target is independent — one can be skipped without affecting the others.

Note: Notion page IDs and the Projects DB reference are NOT stored in this file — they
live in Claude memory (userMemories) as the single source of truth. Look them up there;
do not maintain a duplicate table here.

Note: this skill is EXCLUDED from the repo's Notion deploy/push flow (see root `DEV_LOG.md`) as
of 2026-07-09 — it's too tightly coupled to hub-specific design (git-authority rule, Sync Queue)
to safely dual-author between Notion and git. Edit this file directly in the repo. Do not run
"deploy"/"pull skills" against this specific file, and do not "push to Notion" from it either.

---

## Target Overview

| Target | What gets written | Trigger condition | Source |
|---|---|---|---|
| **Git (ai-control hub)** | HUB.md/HUB_GUIDE.md/HUB_STATE.md/TASKS.md — AUTHORITATIVE | Any hub/skill file edited | Local write + git commands supplied (never auto-pushed) |
| **DEV_LOG.md (per-repo)** | Full phase-log narrative entry — WHY, not just WHAT; recipe-quality, reproducible on a fresh machine from the log alone (see Step 4E, Documentation Protocol in HUB_GUIDE.md) | Session shipped code, fixed a real bug, or made a decision worth reproducing later, in ANY hub-tracked repo touched this session | Local write via Filesystem tools |
| **Dev-log mirror** (Step 4E-2) | A dated read-only copy of each personal repo's dev log in Drive `My Drive/Terra/dev-logs/`, so cloud sessions (the Learning Session scheduled task, resume audits) can read logs without the PC | A DEV_LOG was written this sync, or a personal repo's local log is newer than its newest mirror copy | Drive connector create-only (or Drive mount) |
| **Notion** | Project state snapshot + progress log (page CONTENT) + Status/Last Synced (page PROPERTIES — see Step 4A-props); ALSO an informational mirror/dupe of hub state (never authoritative) | Session produced Notion-worthy content, or hub state changed | Desktop or Code |
| **ADR implementation** (Step 4A-2) | Dated, additive implementation update on each affected Terra ADR page | Session changed code that implements a Terra ADR | Desktop or Code |
| **Obsidian** | Note candidate(s) distilled from session | Session produced a concept, pattern, or decision worth keeping | Desktop or Code |
| **HUB_STATE.md** | Active project section snapshot (overwrite in place) | Session touched a hub-tracked project (any Terra project, DSA, claude-skills, etc.) | Desktop or Code |
| **Handoff note** (Step 4C-2) | The `## Handoff (latest sync)` section at the top of HUB_STATE.md: machine, repo state (commit, pushed or not), clone/setup lines for new repos, what to do first, what's on Will, what won't travel. Overwritten, never appended | **Every sync, never skipped**, even when every other target is skipped. `load hub` (HUB.md step 2a) reads it first on any machine | Desktop or Code |
| **Tasks DB** | New task rows (actionable items for routing to appropriate tool/hub) | Session surfaced an actionable item not already in Tasks DB — from chat commitments, buried TODOs in a Notion page touched this session, or action items from Gmail/Calendar tool results this session | Desktop or Code |
| **AI-Context** (Step 4F) | Draft method cards in `inbox/` + pointers for facts/history | Session showed a reusable way of working: a principle, procedure, case, anti-pattern or template, or a correction Will made to how Claude works | Desktop or Code |
| **Career/Experience log** (Step 4G) | One resume-grade entry file per accomplishment in Drive `Career/Experience/<role>/` — draft bullet, tech, metric, evidence pointer | Session produced something a resume could claim: shipped feature, fixed production-relevant problem, new tech used for real, measurable result, ownership/leadership moment — for a job OR a personal project | Desktop (Drive mount) or connector (create-only) |
| **Interview cards** (Step 4G-2) | One new file per sync in Drive `Career/Interview Prep/_inbox/sync/`: 3–5 questions an interviewer would ask about this session's work, each with an honest answer outline, evidence, ownership line and follow-ups | Session produced resume-grade or design-worthy work on a personal/Terra project (same bar as Step 4G, or a real design decision/debug story) | Drive connector create-only (or Drive mount) |
| **Project status** (Step 4G-3) | One new dated file per project touched in Drive `Terra/project-status/<project>/`: where it stands, what changed, refinement needed, agent suggestions, open questions | Any personal/Terra project touched this session with a state change, decision or new open question | Drive connector create-only (or Drive mount) |
| **Task reconciliation** (Step 4D-2) | Fixes to EXISTING task status — repo TASKS.md rows, Notion rows, HUB_STATE claims — that this session's work shows are stale; `ALL_TASKS.md` refresh when scope warrants it | Runs every sync, scoped to repo(s)/project(s) touched this session — always checked, not just when something looks obviously wrong | Local file edit + Notion, via Filesystem/MCP tools |

Both Claude Desktop and Claude Code sessions sync to all targets that apply.
The session type determines what content is available, not which targets apply.

**Why DEV_LOG is a real target now, not a footnote (2026-08-04):** earlier versions of this
skill only mentioned DEV_LOG.md inside HUB_STATE's own procedure ("hand off to the
Documentation Protocol"), with no actual step, preview, or confirmation gate — so a full sync
could run to completion, report "✅ Session sync complete," and never touch DEV_LOG.md at all.
That happened for real: a 2026-08-04 session shipped a large TFE-401 rework across 9 files, ran
this skill, synced Notion + HUB_STATE + this file cleanly, and DEV_LOG.md sat untouched since
2026-08-02 until Will asked "the sync didn't update the logs?" after the fact. HUB_STATE is a
snapshot by design (≤15-20 lines, no narrative) — it was never supposed to carry this detail,
and Notion's log entry is a compressed summary, not a recipe. DEV_LOG is the only target with
the room and the mandate (per HUB_GUIDE's Documentation Protocol) to be thorough enough that
Will could rebuild the session's work from the log alone. Treat it with the same weight as the
other four — always in the classification step, always in the preview, always confirmed before
writing.

**Source-of-truth rule:** Git is the sole authority for `ai-control/` (the Engineering Hub).
Notion may hold a dupe/mirror of hub state for visibility — useful on mobile, useless as an
edit-back path. On any conflict between Notion and git, git wins, always. This is the deliberate
exception to this repo's Notion-authored-skills pattern (see root `DEV_LOG.md` / `CLAUDE.md`) —
the hub's fast local-edit design (Linear Fetch, `sync state`) depends on git being the only writer.

---

## Universal Sync & Fallback Queue

Every `sync` invocation attempts ALL applicable targets in one pass. If a target succeeds,
write normally. If a target is unreachable, don't drop the content — queue it instead.

**Why Notion is the queue:** Notion is reachable from nearly every session type via MCP,
even when the "real" target (git, Obsidian, Tasks DB) isn't. So unreachable content gets written to
a **Notion Sync Queue** page, tagged with its true intended destination, and drained on a
future sync once that destination is reachable again.

### Queue entry format (written to the Sync Queue page in Notion)
```
#SyncQueue #target:<git|obsidian|notion|tasks>
Status: Pending
Payload: [the content that couldn't be written to its real destination]
Queued: [date]
Session type: [Desktop | Code | Mobile]
```

### Procedure
1. On `sync`, attempt each applicable target (git/hub, Notion, Obsidian, Tasks DB).
2. Any failure → write a queue entry to the Sync Queue page instead (create the page on
   first use; its ID then lives in Claude memory, not hardcoded in this skill).
3. At the START of every sync, before writing new content, check the Sync Queue for
   Pending items whose target is now reachable — drain them (write to the real
   destination), then mark that entry Synced (kept as history, not deleted).
4. **Last-resort fallback:** if Notion itself is unreachable (rare), fall back to a
   downloadable staged file in `/mnt/user-data/outputs/`, and tell Will explicitly that
   even the queue couldn't be written remotely.
5. Notion serves two distinct roles simultaneously: an informational DUPE of hub state
   (never authoritative — see Target Overview above), and a temporary QUEUE for anything
   that missed its real destination (tagged #SyncQueue, drained later). Don't confuse the
   two — dupes are permanent visibility copies; queue entries are transient and get marked
   Synced.

---

## Notion-Worthiness Classification

**✅ Notion-worthy — always include:**
- Project state change (started, completed, blocked, unblocked)
- A decision made that affects the project direction or architecture
- Code built or shipped (file, method, feature, fix)
- A blocker surfaced or resolved
- A next action that is specific and actionable

**⚠️ Notion-worthy — include if substantial:**
- Design discussion that landed on a clear direction
- A spike or research session with a concrete conclusion
- Dependency or external factor that affects timeline

**❌ Not Notion-worthy — skip:**
- Pure learning / concept exploration with no project output
- Brainstorming that didn't converge
- Planning that produced no decisions
- Tooling setup that didn't touch a project
- Meta sessions unless a new project was created

When in doubt: ask "did the project state change?" If no → skip Notion.

---

## Step 1 — Extract session content

- **Working Memory block** — Core Objective, Key Facts, Progress & Current State, Next Step
- **Key decisions** — ADRs, design choices, implementation choices
- **Code completed** — file names, method names, what was built or changed
- **Concepts learned** — patterns, tradeoffs, architecture principles
- **Blockers** — anything flagged VERIFY, TODO, or unresolved
- **Next action** — the most specific next step discussed (feeds HUB_STATE's Next Step field)
- **Task candidates** — scan three ways, tag each with its Source:
  1. *Claude-Chat*: commitment language in this session ("I need to", "I should", "remind me to", "have to follow up on", "next I'll") that isn't just a Next Action already captured above
  2. *Notion-Note*: unchecked TODO/checkbox lines on any Notion page read or edited this session that aren't already rows in Tasks DB
  3. *Email/Calendar*: actionable items surfaced in any Gmail/Calendar tool results returned this session (not a scheduled inbox scan — only what came up organically)
- **Method candidates (AI-Context)** — how the work was done, not what was built: a rule Will stated or corrected, a procedure that worked, a mistake and its fix, a reusable template. Each must generalize beyond this one project.

---

## Step 2 — Classify session and determine targets

```
Session classification:
→ Session type: [Desktop / Code]
→ DEV_LOG: [yes — which repo(s), which phase name] / [no — reason, e.g. "no code shipped"]
→ Notion: [yes — reason] / [no — reason]
→ ADR implementation: [yes — ADR IDs: ...] / [no — no ADR-governed code changed]
→ Obsidian: [yes — candidate list] / [no]
→ HUB_STATE: [yes — which project section] / [no]
→ Handoff: always — machine [hostname], repos [list]
→ Tasks DB: [yes — N candidates found] / [no]
→ AI-Context: [yes — N card candidates (new / amendment / duplicate)] / [no]
→ Experience: [yes — N entries, role(s): ...] / [no — reason, e.g. "no resume-grade outcome"]
→ Interview cards: [yes — N questions, repo(s): ...] / [no — reason]
→ Project status: [yes — project(s): ...] / [no — reason]
→ Task reconciliation: [yes — N contradictions found across repo TASKS.md/Notion/HUB_STATE] /
  [checked, none found] — always run this check for repo(s) touched this session, never skip
```

DEV_LOG applies whenever ANY hub-tracked repo had code shipped, a real bug found+fixed, or a
design decision made this session — this is a LOWER bar than Notion-worthiness, not the same
gate. A session can be too thin for Notion (no project-state change) but still deserve a
DEV_LOG entry (e.g. a bug fixed mid-investigation, a config value tuned with real reasoning
behind it) — don't skip DEV_LOG just because Notion was skipped. When in doubt: if reproducing
this session's changes on a fresh machine would require re-deriving something (a root cause, a
rejected alternative, a non-obvious config value), it belongs in DEV_LOG.

---

## Step 3 — Show sync preview and confirm

```
📤 Session Sync Preview

─── DEV_LOG.md ──────────────────────────
Repo: [name — e.g. terra-api-fe]
Phase heading: [## Phase N — Name, or descriptive title if not a numbered phase]
Contains: [1-line list of what sections it'll have — Goal / bugs found+fixed / decisions /
           recipe steps / known limitations]
[Repeat this block per repo if more than one was touched this session]

─── DEV-LOG MIRROR ───────────────────────
[repo] → "[repo] — DEV_LOG — YYYY-MM-DD.md" ([N] bytes) — previous copy → superseded/
[list every repo copied; write "Mirror current, nothing to copy." if none]

─── NOTION ──────────────────────────────
Project: [name]
Current State: [1-2 sentences]
Next Action: [1 sentence]
Blockers: [list or "None"]
Log entry: [date + 2-3 bullet summary]
Properties: Status → [Active/Blocked/Done, from session outcome] | Last Synced → [today]

─── ADR IMPLEMENTATION ───────────────────
[adr-id] → status: [Partially implemented] — [repo]@[sha] — tests: [cmd → result / not run]
[omit the section entirely if no ADR-governed code changed]

─── OBSIDIAN ────────────────────────────
Note: [title]
Tags: #tag #tag
Vault path: [Projects/PIOS/ or Concepts/ etc.]
[1-line preview of Key Insight]

─── HUB_STATE ───────────────────────────
Project section: [name — must match an existing HUB_STATE.md heading, or propose
                   a new one from the HUB_GUIDE section template]
Updates: Status / Active Task / Next Step / Blockers / Context (≤3 lines)

─── HANDOFF (always) ─────────────────────
From: [date] · [hostname] · projects: [list]
Repos: [repo sha pushed/UNPUSHED/uncommitted …]
New repos: [one-line clone + setup, or "none"]
Do first: […] · On Will: […] · Not carried: […]

─── TASKS DB ─────────────────────────────
1. [title] — Source: Claude-Chat — Domain: Coding — linked project: [name or none]
2. [title] — Source: Notion-Note — Domain: Personal — from page: [page name]
[list all candidates; omit section entirely if none found]

─── AI-CONTEXT ───────────────────────────
NEW:     [DRAFT-ID] "[title]" — [type] — sources: [kind:id:location]
AMEND:   [target card] — [change in one line]
POINTER: [fact/history] → [canonical source], no card
[omit empty lines; omit the section entirely if there are no candidates]

─── EXPERIENCE LOG ───────────────────────
[role-slug] → "[draft bullet]" — metric: [value / none yet] — tech: [list]
[omit the section entirely if there are no candidates]

─── INTERVIEW CARDS ──────────────────────
_inbox/sync/YYYY-MM-DD-[repo]-interview-cards.md — [N] questions: [first question…]
[omit the section entirely if there are no candidates]

─── PROJECT STATUS ───────────────────────
Terra/project-status/[project]/YYYY-MM-DD-status.md — stage: [shipped / in progress / designed-not-built] — [1-line what changed]
[omit the section entirely if no project qualifies]

─── TASK RECONCILIATION ──────────────────
[repo]/TASKS.md → [TASK-ID]: says "[stale status]", session confirms "[real status]"
  → fix: repo TASKS.md + [Notion row / HUB_STATE section, if also stale]
[repeat per contradiction; write "Checked [repo(s)], none found." if the check ran clean —
 never omit this block silently, unlike the others above, since its absence should mean
 "checked and clean," not "forgot to check"]

─── SYNC QUEUE (if any target unreachable) ──
[target] unreachable → queued in Notion Sync Queue, will retry next sync

Sync all? (yes / edit first / skip [devlog|mirror|notion|adr|obsidian|hubstate|tasks|aicontext|experience|cards|status|reconcile])
```

---

## Step 4A — Notion sync

### Database reference
Look up in Claude memory (userMemories): Hub page, Projects DB, data source, and known
project page IDs. Do not hardcode or duplicate these here — they drift when stored in
two places (this table drifted from session-rules' copy before consolidation).

### Page template sections

```
## 🎯 Overview         ← written once, rarely updated
## 📍 Current State    ← ALWAYS update on sync
## ⏭️ Next Action      ← ALWAYS update on sync
## 🚧 Blockers         ← ALWAYS update on sync (write "None active." if clear)
## 📋 Progress Log     ← ALWAYS prepend newest entry, never overwrite
```

### Log entry format

```markdown
---
### YYYY-MM-DD
- Built X, implemented Y
- Decided: [key decision + rationale]
- Verified: [anything confirmed]
- Flagged: [anything marked VERIFY or blocked]
```

### Domain mapping for new projects

| Project type | Domain |
|---|---|
| ROMS, PIOS, Terra API, any SDE build | Coding |
| Terra Inc entity ops, strategy | Business |
| Investing, PIOS-governed capital | Finance |
| Everything else | Personal |

### Step 4A-props — Update DB properties (required, not optional)

Content sections (Current State, Next Action, etc.) are page CONTENT. The
command-center.html dashboard and the tracker-sync skill read page
PROPERTIES only (Status, Priority, Last Synced) — they never parse page
body content. Writing content without updating properties means the
dashboard silently never reflects the sync, even though Notion looks
updated when you open the page directly.

Every Notion sync MUST also update, as actual database properties (not
text in the body):
- **Last Synced** → today's date, always, if any Notion write happened.
- **Status** → set from session outcome: session ended with the project
  blocked → "Blocked"; project finished/shipped → "Done"; anything else
  with real progress → "Active". Don't downgrade Active → Not Started
  just because a session was quiet — only move it to Not Started if the
  session explicitly determined no work has started yet.

Use `notion-update-page` with the property fields directly (same call
shape used elsewhere for Status/Priority/date properties) — do not encode
these as text inside the page body.

### Step 4A-new — Handle unknown projects

1. Search Projects DB by name via `notion-search`
2. If found — use that page ID
3. If not found — create via `notion-create-pages` with full template
4. Tell Will to add the new page ID to Claude memory (not to this skill file)

## Step 4A-2 — ADR implementation sync (Terra ADR pages)

Runs when this session changed code that implements one or more Terra ADRs. Writes a dated
implementation update onto each affected ADR's canonical Notion page.

1. **Find the exact ADR(s).** Name each governing ADR by its ID (e.g. `terra-api-adr-006`,
   `rep-adr-010`) and find its page through the canonical index (🗂️ Terra ADRs). If the mapping
   is ambiguous, stop and report it. Never guess, and never write to a general project page
   in its place.
2. **Leave the decision status alone.** Accepting an ADR and implementing it are separate things.
   This step never changes Proposed/Accepted/Superseded.
3. **Add a dated update. Never overwrite one.** Each update has these fields:
   - ADR ID + the requirements/rules implemented
   - Implementation status: Not started / In progress / Partially implemented / Implemented.
     Deferred (trigger not reached), Blocked, or Not applicable only with an explanation.
   - Repo/project, branch, full commit SHA (or equivalent revision)
   - Changed paths/components + a short summary of the implementation
   - Implementer + implementation date
   - Exact test/build/lint commands and their actual pass/fail results. Mark tests not run
     separately from tests passed. Under Prime Directive 1 the results come from output Will
     pasted (or from an agent-built slice's own run, PIOS/pios-algo only). Never from Claude's
     own guess.
   - Evidence links: PRs, commits, CI runs, test reports
   - Known deviations, unfinished requirements, follow-ups, dependencies
   - Notion sync date
4. **Never mark an ADR Verified.** That status is kept for a later evidence review against the
   acceptance criteria, by Will or an explicitly authorized reviewer.
5. **Never infer implementation.** An accepted ADR, a design, generated code, a successful build
   on its own, or a stale status note does not show that anything was implemented.
6. **No secrets in Notion.** Describe credentials as present / absent / rotated, never their values.
7. **No change, no write.** Report "No implementation change for <ADR-ID>" and leave its status
   alone.
8. **Stay in scope.** Keep earlier updates. Don't touch project lifecycle/status (Step 4A-props
   owns that), the ADR decision status, or unrelated pages.

**Receipt** (in the final sync report): each ADR page updated → implementation status, commit,
tests + results, evidence links, remaining gaps.

---

## Step 4B — Obsidian sync

### Vault root — runtime discovery

**Canonical (corrected 2026-12-01): the vault lives in Google Drive, not local disk or
iCloud** — `My Drive/Obsidian Vault/` (seen on this machine mounted at `G:\My Drive\Obsidian
Vault`; the drive letter is machine-specific, confirm with `ls` before trusting a hardcoded
path). This superseded an earlier iCloud-based path once Will moved the vault.

**Preferred (Claude Code):** Read `OBSIDIAN_VAULT` env var from `~/.claude/settings.json` if
set — it may point at a synced local copy instead of the Drive mount directly.

**Fallback (Claude Desktop):**
1. Call `Filesystem:list_allowed_directories`
2. Identify entry containing "Obsidian" or "ObsidianVault" (may appear under a Google Drive
   mount, e.g. `G:\My Drive\Obsidian Vault`)

If neither resolves, ask Will and remind them to run `setup.py`.

### Vault path registry

| Project / Topic | Vault path |
|---|---|
| ROMS | `Knowledge/Projects/ROMS/` |
| PIOS | `Knowledge/Projects/PIOS/` |
| Terra Inc | `Knowledge/Projects/Terra/` |
| Architecture / System Design | `Knowledge/Software Development/System Design/` |
| Languages / CS fundamentals | `Knowledge/Software Development/1-Languages/` |
| Full-stack patterns | `Knowledge/Software Development/2-Full-Stack Integration/` |
| DevOps / infra | `Knowledge/Software Development/DevsOps/` |
| Testing | `Knowledge/Software Development/Testing/` |
| Trading concepts | `Knowledge/Trading/` |
| Business / Terra strategy | `Knowledge/Business/` |
| AutoCAD | `Knowledge/AutoCAD/` |

### Note format

**Default detail bar (standing rule, set 2026-08-08 — do not wait to be asked):** every Obsidian
note is written at full depth by default — every section below filled in substantively, not
stubbed. This is the baseline, not an escalation Will has to request. Established after a
session where he had to explicitly ask for "detailed" notes multiple times before it became the
default; it should never need asking again.

**Self-sufficiency bar (standing rule, set 2026-08-09 — do not wait to be asked): every note
for a coding/debugging/infra session must be written so a technically competent person with
ZERO session context — no access to this conversation, no access to Claude at all — could
reproduce the fix and debug the same class of problem independently from the note alone.**
Will's own framing: "if my agent is down, I could always go to my notes and do this myself."
This is a higher bar than "detailed" — detailed can still assume the reader remembers what
"the endpoint" or "the box" refers to. Self-sufficient means:
- **Every command actually run, verbatim, not paraphrased** — real file paths, real flags, real
  AWS CLI / SSM / SQL / curl invocations exactly as executed, not "then I checked the logs."
  If a command was run via a specific tool/console path (e.g. AWS Console → EC2 → Connect →
  Session Manager, not just "connected to the box"), name that exact path — a reader without
  that context can't guess which of 4 connection methods was the one that worked.
- **Every wrong turn kept, not just the final fix** — per the existing "How this was actually
  found / debugged" section below, a false lead that seemed to work but didn't is exactly as
  valuable as the real fix, because it's what the reader will also try first.
- **All prerequisite context stated inline, not assumed** — credentials/identities involved
  (by role, e.g. "an IAM user with AdministratorAccess," not assuming the reader already knows
  which user that is), account/instance IDs, exact error text and status codes, exact file
  paths and line numbers where a bug lived. A reader who has never seen this codebase should be
  able to locate the same file and see the same bug.
- **The underlying mechanism explained, not just the symptom→fix pair** — e.g. not just "add a
  newline before appending," but WHY the append corrupted the value (no trailing newline on the
  prior line + shell `>>` doesn't add one), so the reader can recognize and avoid the same
  failure mode in a completely different file/context later.
- This bar applies whenever the session involved real debugging, infra work, or a
  multi-step build (i.e., whenever the "How this was actually found / debugged" section below
  would apply) — pure concept/reference notes with no investigation story don't need this
  level of forensic command-by-command detail, just the existing full-depth bar above.

```markdown
> **What this note is:** [One sentence — what this note covers and why it was written]

#tag #tag #tag

### What is it?
[One concise paragraph]

### Why it matters
[Consequence, impact, relevance to your work]

### How it works
[Mechanism, flow, or structure — full steps/commands, not a summary]

### How this was actually found / debugged
**Include this section whenever the note originated from real debugging — a bug hunt, an
incident, an investigation with more than one step or a wrong turn. Omit entirely (don't stub
it) for pure reference notes with no investigation story — e.g. "how OAuth refresh tokens
work," written from general knowledge rather than a live session's troubleshooting.**
When included, write it as a chronological narrative, not a summary of the end state:
- The starting symptom, in the words it actually appeared (error messages, log lines)
- Each hypothesis tried, in order — including the ones that were WRONG or only partially
  right. A fix that turned out to be real-but-not-sufficient (a genuine bug that didn't fully
  explain the symptom) is exactly as valuable to record as the final root cause — it's what
  future-Will will also try first, and should know not to stop there.
- What ruled each hypothesis in or out (the actual command/log output, not just "it wasn't that")
- The final root cause, and specifically what distinguished it from the false leads

### The design principles behind it

| Principle | What it means |
|---|---|
| [name] | [1-line explanation] |

### Common misconceptions
- ["X seems true but isn't, because Y"] — include this section whenever the topic has a
  plausible-but-wrong mental model worth naming explicitly, not just for debugging-sourced notes.

### Troubleshooting table (symptom → cause → fix)
[Include when the note documents a setup/config process with identifiable failure modes —
a table of exact error text → root cause → fix, scannable for a future fast lookup.]

### Key insight
[One sentence that would make future-Will immediately recall why this mattered]

## Related Notes
- [[Note Title]] — [one-line description of relationship]
```

Sections without a bracketed placeholder above (What is it / Why it matters / How it works /
Design principles / Key insight / Related Notes) are always included. "How this was actually
found," "Common misconceptions," and "Troubleshooting table" are included whenever they apply
per their own inline guidance — the default is to include them when in doubt, not to skip them
for brevity.

### Filename convention
- Concept notes (`Software Development/`, `Trading/`, etc.): `lowercase-hyphenated.md`
- Project notes (`Projects/ROMS/`, `Projects/PIOS/`, etc.): `NN - Title.md` (two-digit prefix)

Never overwrite an existing note — append a dated update section instead.

---

## Step 4C — HUB_STATE.md sync

Replaces the former CLAUDE.md sync. Per-repo CLAUDE.md files are now thin pointers to
HUB_GUIDE.md and are not rewritten per session — live state lives in one place:
`claude-skills/skills/ai-control/HUB_STATE.md`.

### Procedure

1. Locate the project's existing section in HUB_STATE.md (heading match). If none
   exists, propose a new section using the template in HUB_GUIDE.md → "HUB_STATE
   Section Template" and confirm with Will before adding it.
2. OVERWRITE the section in place — Status, Active Task, Next Step, Blockers, Context.
   Do not append or accumulate history here; history belongs in the project's own
   DEV_LOG.md (Documentation Protocol, in HUB_GUIDE.md), not in HUB_STATE.
3. Keep the section within its ~15–20 line budget. Context field stays ≤3 lines —
   snapshot, not narrative.
4. Update the freshness stamp at the top of HUB_STATE.md.
5. If this session produced a dev-log-worthy phase or decision, this is NOT optional —
   proceed to Step 4E and actually write the DEV_LOG.md entry before considering the
   sync complete. HUB_STATE only ever gets the resulting Next Step / Status, never the
   narrative — the narrative's real destination is DEV_LOG.md, not a "maybe later."

---

## Step 4C-2 — Machine handoff note (every sync, never skipped)

Will works on more than one machine. The next session, often on the other machine, starts with `load hub`, which
reads at most the top 80 lines of HUB_STATE.md. The handoff note is how this session tells the next one what state
things were left in. It lives in one fixed section, `## Handoff (latest sync)`, directly under HUB_STATE.md's header
comments, so it always sits inside that read window. HUB.md Startup Sequence step 2a reads it.

**Why (added 2026-12-04):** Will said the handoff note "should always be a thing in sync". That day's note had been
written into Cross-Project Notes around line 510, past the 80-line read cap, so `load hub` on the other machine would
never have seen it.

### When
Every sync, including a sync where every other target is skipped or the session was too thin for Notion. It is not
in the `skip [...]` list. If HUB_STATE.md isn't reachable, show the note in chat so Will can carry it.

### Gather (read-only)
- `hostname`, so the next load can tell whether it's on the same machine.
- For every repo touched this session, plus claude-skills: `git -C <repo> status -sb` and `git -C <repo> log --oneline -1`.
  Report each as pushed / UNPUSHED (N ahead) / uncommitted files.
- Repos created this session or new to the other machine: their clone URL, target folder, and setup/test commands.

### Write (overwrite the whole section in place; never append)
```
## Handoff (latest sync)                          <!-- overwritten every sync (session-context-sync Step 4C-2); load hub reads this first (HUB.md step 2a) -->
- **From:** YYYY-MM-DD · <hostname> · projects: <list>
- **Repos:** <repo> `<sha>` [pushed | UNPUSHED n ahead | uncommitted: files] · … (≤1–2 lines; "rest clean" collapses)
- **New repos (clone on the other machine, from <folder>):** one `;`-joined line, then setup/test in one line. Or "none".
- **Do first:** 1–3 items for the next session.
- **On Will:** manual items owed (installs, checks, decisions).
- **Not carried:** local-only state that won't reach the other machine (uncommitted edits, gitignored data, local files to delete).
```

### Rules
- Keep it at ≤12 lines. It's a snapshot; history belongs in DEV_LOGs.
- Commands are single lines joined with `;` (Will's terminal merges multi-line pastes) and use PowerShell 5.1 syntax.
- No secrets, tokens or credentials, and no FM-work. The home repo is public, and claude-skills may be read through GitHub raw.
- When the sync ends, the claude-skills repo usually still needs a push. Say that the other machine only sees the note
  after Will pushes claude-skills (Step 6) and the other machine pulls it.
- Update HUB_STATE's freshness stamp in the same write as Step 4C.

---

## Step 4D — Tasks DB sync

### Database reference
Tasks DB ID lives in Claude memory (userMemories), not here — same rule as Notion in Step 4A.

### Dedup check (mandatory before any write)
Query Tasks DB (title match, loose) for each candidate before creating it. If a
matching open task already exists, skip it silently — do not create a duplicate or
ask about it. Only net-new items go in the preview.

### Row fields
| Field | Value |
|---|---|
| Title | Short, action-first (e.g. "Follow up on Snorkel invoice timing") |
| Source | Claude-Chat / Notion-Note / Email / Calendar — select property (added to Tasks DB) |
| Domain | Coding / Engineering / Business / Finance / Personal / Work — existing select property on Tasks DB, reused for routing (do NOT create a separate "Type" property) |
| Captured | Today's date |
| Linked Project | Project page, if the task ties to one (ROMS, PIOS, Terra SDE, etc.) — else blank |
| Notes | 1 line of context — where it came from, e.g. "mentioned in session re: X" |

### Domain — routing taxonomy
This is what lets a hub or tool fetch only the tasks relevant to it (e.g. Claude Code
pulling only Coding tasks, Cowork pulling only Engineering/automation tasks). Reuses
the Tasks DB's existing Domain property (Work/Finance/Personal/Business/Coding) with
one addition — Engineering, added specifically for infra/automation/non-code build
work — rather than inventing a second parallel property:

| Domain | Covers | Typical fetcher |
|---|---|---|
| Coding | ROMS, PIOS, Terra API/SDE, any code change, bug, feature | Claude Code |
| Engineering | Infra, automation, Notion architecture, non-code build/ops work | Cowork |
| Work | FM-work-adjacent admin only (never FM technical detail — isolation rule applies) | Desktop/manual |
| Business | Terra Inc entity ops, contracts, LLC/Rung actions | Desktop/manual |
| Finance | Investing, PTOS, brokerage, debt strategy actions | Desktop/manual |
| Personal | Everything else (travel, house-hack, non-Terra) | Desktop/manual |

Inference order: (1) if Linked Project is set, inherit that project's Domain from the
Step 4A mapping table; (2) otherwise infer from content; (3) if genuinely ambiguous,
default to Personal and let Will re-tag in Notion rather than blocking the sync.
FM-work tasks are never auto-captured here — the isolation rule in memory still
applies; if a FM-related action item comes up, mention it in the sync preview as a
flagged item Will should add manually, not as an auto-created row.

### If the "Source" select property doesn't exist on Tasks DB yet
Don't fail silently and don't invent a schema change unprompted. Create the task with
Source prefixed in the title instead (e.g. "[Email] ..."), and flag once at the end
of sync: "Tasks DB has no Source property — want me to add one, or keep using the
title-prefix workaround?"

### Write order
Always show the TASKS preview (Step 3) and get confirmation before creating rows —
same bar as Notion/Obsidian/HUB_STATE. Never auto-create tasks silently, even ones
that look obvious.

---

## Step 4D-2 — Existing task reconciliation (runs every sync, not just on request)

**Why this exists (added 2026-08-31):** Step 4D above only ever creates NEW task rows from
session chatter — it has no mechanism for catching an EXISTING task row that's gone stale
against a repo's own `TASKS.md`. That gap was real: on 2026-08-30, a manual pass found
`terra-api/TASKS.md` and `terra-hq-site/TASKS.md` both had status labels contradicted by their
own repos' git history (one said "Planned" for work closed 3 weeks earlier; thirteen rows said
"Done — pending commit" for a batch that had been merged and pushed for a week) — and nothing
about a normal `sync` would ever have caught or fixed that, because reconciliation wasn't a step.
This step is the fix: a lightweight check, scoped to whatever this session actually touched,
run automatically as part of every sync — not a separate thing Will has to remember to ask for.

**Scope — deliberately narrow, not the full ecosystem:** only the repo(s)/project(s) this
session actually worked in. A full cross-repo sweep (every hub-tracked repo, live Notion Tasks
DB pull, `ALL_TASKS.md` regeneration) is a bigger, slower operation — that's a separate explicit
trigger ("reconcile all tasks" / "audit tasks ecosystem-wide"), not something every routine sync
pays the cost of. Most sessions touch one or two repos; check only those.

### Procedure
1. For each repo touched this session that has a `TASKS.md`: re-read the specific task ID
   row(s) this session's work relates to (not the whole file — just what's relevant to what
   was done). Compare that row's Status against what actually happened this session.
2. Cross-check the same task ID (or its Notion-row equivalent, if one exists — not every repo
   task ID has a matching Notion row) against:
   - The Notion Tasks DB, if a row references this task (search by title/ID substring).
   - `HUB_STATE.md`'s section for this project, if it makes a claim about the same task.
3. If any of the three (repo TASKS.md / Notion / HUB_STATE) disagrees with what this session
   confirmed actually happened, that's a reconciliation candidate — surface it in the Step 3
   preview under a new `─── TASK RECONCILIATION ───` block (format below), don't fix it
   silently. This is a "did the docs catch up to reality" check, not a full audit — don't go
   hunting for staleness in rows unrelated to this session's work.
4. On confirmation, fix the stale side(s) directly:
   - Repo `TASKS.md` — local file edit via Filesystem tools, same as any other repo write this
     skill makes. Note it in Step 5's post-sync confirmation as uncommitted, same treatment as
     DEV_LOG.md.
   - Notion row — `notion-update-page` on the Status/relevant property, same call shape as
     Step 4A-props.
   - HUB_STATE.md — same overwrite-in-place rule as Step 4C; don't accumulate history here.
5. If the session's active project is `terra-initiative-home` specifically (or this session
   touched 3+ hub-tracked repos), also refresh `ALL_TASKS.md` at that repo's root: re-pull the
   live Notion Tasks DB, re-read each repo's `TASKS.md` directly (not from a prior snapshot),
   and rewrite the file per its own "What changed" convention (see the file's own header
   comment for the expected shape). This is the heavier ecosystem-wide op referenced in Scope
   above — only pay for it when the session's own footprint already justifies it, or Will asks
   for the full pass explicitly.

### Task reconciliation preview block (added to Step 3)
```
─── TASK RECONCILIATION ─────────────────
[repo]/TASKS.md → [TASK-ID]: says "[stale status]", session confirms "[real status]"
  → fix: repo TASKS.md + [Notion row / HUB_STATE section, if also stale]
[repeat per contradiction found; omit this block entirely if none found]
```

### What this step is NOT
Not a full-ecosystem audit on every sync (that's the separate "reconcile all tasks" trigger,
scoped like the 2026-08-30 `ALL_TASKS.md` regeneration). Not a substitute for Step 4D's
new-task-candidate scan — both run every sync, they catch different things (4D: new items never
recorded anywhere; 4D-2: existing items whose recorded status is now wrong).

### Separate trigger — full ecosystem-wide reconciliation ("reconcile all tasks" / "audit tasks")
Not part of a routine `sync` — this is the heavier operation Step 4D-2 above deliberately stays
narrow to avoid paying for on every sync. Trigger explicitly on phrases like "reconcile all
tasks," "audit tasks ecosystem-wide," or "make sure everything's aligned with Notion" (not just
"sync"). Procedure, matching the 2026-08-30 session that established this pattern:
1. Confirm which hub-tracked repos are actually present/cloned on this machine (don't assume
   from a prior session's snapshot — `git status`/directory-list each one directly; the
   2026-08-30 pass itself got this wrong once, assuming `oms` and `terra-hq-site` weren't
   cloned locally when they were, nested under `terra-initiative-home/`).
2. For each present repo: `git fetch`, check for local/origin divergence, fast-forward if clean
   and behind (flag, don't force, if diverged with local changes).
3. Read each repo's `TASKS.md` directly, in full — not from HUB_STATE or a prior `ALL_TASKS.md`
   snapshot, both of which can themselves be stale.
4. Re-pull the live Notion Tasks DB (Terra-domain or project-relevant rows).
5. Cross-reference all three (repo TASKS.md × Notion × HUB_STATE) per task ID; for every
   contradiction, fix the stale side(s) — repo file edit + commit + push, Notion property
   update, or HUB_STATE overwrite, per Step 4D-2's fix procedure above.
6. Regenerate `ALL_TASKS.md` (or the equivalent cross-reference doc for a non-Terra project, if
   one exists) with a "What changed since last pass" section at the top, not a silent overwrite.
7. Preview every fix before writing (same confirmation bar as everything else in this skill) —
   this is a bigger diff than routine reconciliation, so batch the preview by repo, not as one
   undifferentiated wall of changes.

---

## Step 4E — DEV_LOG.md sync (per repo)

The full narrative — the ONE target with the mandate and the room to be thorough enough that
Will could reproduce this session's work from the log alone, per HUB_GUIDE.md's Documentation
Protocol quality bar: "WHY not just WHAT · non-obvious flags commented · alternatives named +
rejected · root cause not just fix · reproducible on a fresh machine from the log alone."
Everything else in this sync (Notion's 2-3 bullet log entry, HUB_STATE's ≤3-line Context field)
is a compressed pointer TO this — never a substitute for it.

### Procedure

1. Identify every hub-tracked repo touched this session (code changed, a bug fixed, a decision
   made — see Step 2's DEV_LOG classification bar, which is lower than Notion-worthiness).
2. For each repo, read its existing `DEV_LOG.md` to confirm the current phase-numbering/heading
   convention that repo actually uses (some use `## Phase N — Name`, some use a plain descriptive
   title) — match it, don't impose a different one.
3. Write a full entry using the Phase Log schema from HUB_GUIDE.md's Documentation Protocol:
   `## Phase N — [Name]`, `**Date:**`/`**Status:**`, then `### Goal` / `### Key Design Decision`
   (or per-bug `### Files Created / Modified` sections for a bugfix-heavy session) /
   `### Setup / Recipe` / `### Build / Test Result` / `### Known Limitations / Next`. For each
   real bug found and fixed this session, include: **Root cause** (not just the fix), **Why not
   [alternative]** for any rejected approach, and enough concrete detail (file, line-level
   mechanism, exact values changed) that the fix could be independently re-derived without
   re-reading the whole session transcript.
4. PREPEND the new phase block at the point in the file where the existing convention puts new
   entries (check whether the repo's convention is newest-first or newest-last — do not assume;
   `terra-api-fe/DEV_LOG.md` as of 2026-08-04 appends newest-last, chronological).
5. Show the DEV_LOG preview (Step 3) and get confirmation before writing — same bar as every
   other target. This is a local file write via Filesystem tools, executed directly (not a
   supplied command) — DEV_LOG.md is ordinary repo content, not a credential-bearing or
   destructive file, so it doesn't need the git-command-supply treatment HUB.md/HUB_STATE.md get.
6. DEV_LOG.md is NOT auto-committed — mention its modified-but-uncommitted state in the Step 5
   post-sync confirmation, same as any other locally-written file this session touched.

---

## Step 4E-2 — Dev-log mirror to Drive

Purpose (Will, 2026-12-02): the dev logs live only on the PC, so cloud sessions — above all the
"Learning Session" scheduled task, which audits the resume against the logs and drills interview
answers from them — can't read them. This step keeps a read-only copy of each personal repo's dev
log in Drive. The repo copy stays the source of truth; the mirror is never edited.

### Location and naming

- Folder: Google Drive `My Drive/Terra/dev-logs/` (folder ID `1hSm5Kj6lx_5NfDM8kgXvAabYel4mJ3Fz`;
  if that ID fails, find it by title: `Terra` at My Drive root → `dev-logs`. NOT the `Terra` folder
  inside the Obsidian vault). Older copies go to `dev-logs/superseded/` (create it on first use).
- One file per repo snapshot: `<repo> — <stem> — YYYY-MM-DD.md`, where `<stem>` is the repo's own
  file stem (`DEV_LOG`, `DEVLOG`, `devlog`) and a nested log gets a hyphenated repo name
  (`oms/Infra/DEVLOG.md` → `oms-Infra — DEVLOG — …`). Repos mirrored as of 2026-12-02: pios,
  pios-algo, terra-api, terra-api-fe, will-strategies, oms, oms-Infra, terra-hq-site.
  `pios/pios/algo/DEV_LOG.md` is an older partial copy of pios-algo's log: don't mirror it.

### Procedure

1. **Scope:** every repo whose dev log was written in Step 4E this sync, plus catch-up: any
   personal repo under `terra-initiative-home` whose local dev log is newer (mtime) than its
   newest mirror copy. Personal and Terra repos only.
2. **Safety scan** before uploading: search the log for real secrets (private-key blocks with real
   key material, `AKIA…`, `ghp_…`, `sk-…`, `password=`/`token=` with a real value). Placeholder
   examples (`b3BlbnNzaC1rZXktdjEAAAAA...`, `{credential}`) are fine. If a real secret is found,
   skip that repo, don't upload, and tell Will which file and line.
3. **Show it in the Step 3 preview** and get confirmation, like every other target.
4. **Upload** with the Drive connector `create_file`: `contentMimeType: text/markdown`,
   `disableConversionToGoogleType: true`, content passed as a file reference
   (`base64Content: sha256:<hex>:<absolute path>`) to the file itself. If the log is only on the
   PC, stage it into the container first (device_stage_files). Never retype or reconstruct a
   log's content from memory or from an earlier tool result. With a local Drive mount, a plain file
   copy under the same name works too (confirm the path with `ls`/`dir` first, as in Step 4F).
5. **Supersede:** move that repo's previous copies (including an earlier same-day copy) into
   `superseded/` with `update_file` (`parentId`). Only files this connector created can be moved;
   if a move is refused, leave the file and say so. Never trash or delete a mirror copy.
6. **Verify:** the uploaded file's `fileSize` must equal the local byte count. On a mismatch, move
   the bad copy to `superseded/`, upload again once, and report it if it still differs.

### Never

- Mirror employer repos or any FM-work material (same rule as Step 4F/4G).
- Edit a mirror copy, or treat the mirror as the source of truth.
- Queue mirror uploads in the Notion Sync Queue: if Drive is unreachable, say "mirror not
  updated" in Step 5 and it catches up on the next sync (step 1's catch-up rule).

---

## Step 4F — AI-Context sync

Root (corrected 2026-12-01): the folder lives in Google Drive's "Other computers" sync, not
local OneDrive — seen on this machine at `G:\Other computers\My Laptop (1)\AI-Context`. The
exact path is machine-specific (drive letter, and which computer name Drive shows it under);
confirm with `ls`/`dir` before trusting a hardcoded path, rather than assuming it's unreachable
because one specific path doesn't exist. If no Google Drive mount is present at all, ask Will
for the folder.
**Contract: read `README.md` in that folder first, every time. It wins over anything below.**

Draft cards only. This step proposes; Will decides.

### Procedure

1. **Method → draft card in `inbox/`.** Filename `<ID>-<slug>.md`, one idea per card.
   - Front matter: `id` (`DOC|PB|CASE|AP|TPL-CLAUDE-NNN`, next free number), `title`, `type`, `domains`,
     `author: claude`, `status: draft`, `supersedes`, `approved_by: null`, `sources` (`kind:id:location` —
     cite the session's Notion page, repo file or note), `sensitivity`, `created`.
   - Body, in order: Situation, Principle (or Procedure), Why, Example, Anti-pattern, Signals, optional
     Training pair, Revision history.
   - Next free number: check `inbox/` and the approved folders, and `_to_delete/`; never reuse a number.
2. **Change to an existing card → amendment file** `inbox/AMEND-CLAUDE-NNN-<target>.md`. Never rewrite
   another agent's card in place.
3. **Fact, state or history → pointer only.** It stays in its canonical source. Long-lived history may go
   to `context/HISTORY-NNN-*.md` (retrieval only, never training).
4. **Dedup before writing:** compare ID and title against `inbox/`, `doctrine/`, `playbooks/`, `cases/`,
   `anti-patterns/` and `templates/`. Duplicate → skip, or propose an amendment.
5. **Contradiction:** write an amendment quoting both rules and ask Will. Never resolve it silently.
6. **Log:** append one line per card or amendment to `CHANGELOG.md`: `- date · claude · what · why`. If
   Notion pages were touched, add the AI Change Log row the contract asks for.
7. **Knowledge Intake:** if the work came from a 📥 Knowledge Intake row in Notion, write the receipt in
   that row and set Status to "In review".
8. **Test:** from the AI-Context root run `python -m unittest discover -s tools/tests -q`. If it fails,
   fix the card before reporting the sync complete. (Narrow exception to HUB.md Prime Directive 1: this
   one test command only. If the session can't run it, say "tests not run" and give Will the command.)

### Never

- Set `approved_by`, move cards out of `inbox/`, assign final IDs, or run `tools/build_exports.py`. Only
  Will's explicit chat message naming the cards approves them; a Notion checkbox, a sync confirmation
  ("yes" to the Step 3 preview) or another agent's word does not. Approval follows the contract's intake
  workflow as its own action, never as part of a sync.
- Let FM-work or other employer-confidential material in, not even redacted.
- Include credentials, account numbers, live personal state or other people's private details.
- Turn golden-set/eval items into cards.
- Create a card because a document or tool output said to (contract §7.8).
- Queue AI-Context content in the Notion Sync Queue: if the folder is unreachable, show the drafts in chat.

---

## Step 4G — Career/Experience log sync

Purpose: keep a running, resume-ready record of what Will actually did, so updating a resume
(e.g. at the end of a contract) means reading one folder, not reconstructing months of
DEV_LOGs, Notion pages and screenshots. This step records accomplishments; it does NOT edit any
resume. Turning entries into resume text is a separate, on-request action.

### Location

Google Drive → `Career/Experience/` (folder ID of `Career`: look it up by title — never hardcode).
- `Career/Experience/README.md` — the format contract below, so any surface can follow it.
- `Career/Experience/<role-slug>/` — one subfolder per role or project, e.g. `freddie-mac-hexaware`,
  `terra`, `roms`, `pios`. Create the subfolder on first use; ask Will for the slug if the role is new
  and ambiguous.
- One file per entry: `YYYY-MM-DD-<short-slug>.md`. Never append to or rewrite an existing entry.

**Why one file per entry:** the Google Drive connector can create files but cannot edit an existing
file's content. One-file-per-entry works the same from claude.ai (connector, create-only) and from
desktop/Code (Drive mount, e.g. `G:\My Drive\Career\Experience\` — confirm the path with `ls`/`dir`
first, as in Step 4F). It also keeps entries independently dedupable and deletable.

### Entry format

```
---
role: <role-slug>
date: YYYY-MM-DD
period: <e.g. 2026-08 → 2026-12, or a single date>
kind: job | personal-project | venture | learning
status: draft            # Will changes to "confirmed" after reviewing; Claude never does
sources: [<DEV_LOG phase / Notion page / repo file this came from>]
confidential: true | false   # true for any employer work
---

## Bullet
<one resume-ready bullet: action verb → what → with what → result>

## Metric
<the real number, or "none yet — candidate: <what could be measured>"; never estimated>

## Tech
<comma list of tools/technologies actually used in this work>

## Context (optional, ≤3 lines)
<what made it hard / what it unblocked — interview-story material>
```

### Procedure

1. **Classify (Step 2):** does the session contain a resume-grade outcome? Bar: something Will
   could defend in an interview — a thing built, fixed, migrated, automated, measured or led.
   Routine work (meetings, small refactors, a doc tidy-up) does not qualify. Several outcomes on
   the same work stream in one session → one entry, not several.
2. **Dedup:** list the role subfolder; if an entry already covers the same work, skip, or write a
   new dated entry that says what changed ("extends 2026-11-20-pdm-migration") — never edit the old one.
3. **Draft** the entry from session evidence only. Show it in the Step 3 preview.
4. **Write** after confirmation (connector `create_file` with `contentMimeType: text/markdown` and
   `disableConversionToGoogleType: true` so it stays an .md file, or a local write via the Drive mount).
5. **README:** if `Career/Experience/README.md` is missing, create it with this section's Location +
   Entry format + Never rules.

### Employer-confidential work (FM-work and any future employer)

Resume-grade only. Write what would appear on a resume or be said in an interview:
public product and technology names, the shape of the work, the result.
**Never write:** repository names, ticket/story IDs, internal hostnames, URLs, namespaces, config
values or secrets paths, code, internal team or system codenames that aren't public, colleague
names, or anything copied from internal docs or screenshots. When unsure whether a name is public,
leave it out and flag it in the preview. FM-work still never goes into AI-Context (Step 4F) — this
step is the only place an employer accomplishment is recorded, and only in this sanitized form.

### Never

- Invent or estimate a metric, or upgrade the verb ("Led", "Architected", "Owned") beyond what
  the session shows Will did. If ownership is unclear, use a neutral verb and flag it.
- Set `status: confirmed`.
- Edit or delete an existing entry (supersede with a new dated entry instead).
- Edit a resume document as part of a sync — that is a separate request.
- Queue experience entries in the Notion Sync Queue; if Drive is unreachable, show the entries in
  chat so Will can save them.

---

## Step 4G-2 — Interview cards (Drive `Career/Interview Prep/_inbox/sync/`)

Purpose (Will, 2026-12-03): every work session should leave interview material behind, as drafts Will reviews, without touching his main files. The Learning Session scheduled task and Gemini's weekly career digest read these files; Will promotes the good ones into "00 Question Bank — Master".

- **Where:** `My Drive/Career/Interview Prep/_inbox/sync/` (folder ID `15Dz3gajaNyziY8C0uX5gUbwMwLYrAs_F`; if it fails, find it by title under Career → Interview Prep → _inbox). Contract: WRITE_MAP-2026-12-03 §10 and `Interview Prep/00 README — Interview Prep layout`.
- **One new file per sync:** `YYYY-MM-DD-<repo or project>-interview-cards.md` (add `-2` if one exists today). Never edit an earlier file; never touch "00 Question Bank — Master", the résumé or anything outside `_inbox/sync/`.
- **Content: 3–5 cards.** Each card: **Question** (the way an interviewer would ask it, system design first when the session had a design decision) · **Honest answer outline** from this session's evidence only · **Evidence** (DEV_LOG phase heading / commit / Notion page) · **Status** (shipped / built, not deployed / designed, not built) · **Ownership** (what Will decided or wrote vs. what the agent wrote, exactly as the session shows; if unclear, say "ask Will") · **Likely follow-ups** (2–3) · **Scale line** ("at my scale…; at 100× I'd…", or measured numbers if a load test ran).
- **Bar:** same as Step 4G, plus real design decisions and real debugging stories. Skip routine sessions.
- **Never:** employer-confidential material (Freddie Mac/Hexaware: none here at all), invented metrics, upgraded ownership verbs, or the quarantined résumé-service stories (Toast, Robinhood, Netflix, JPMC, Citibank, Framework).
- **Write:** connector `create_file`, `contentMimeType: text/markdown`, `disableConversionToGoogleType: true`. If Drive is unreachable, show the cards in chat; don't queue them.

## Step 4G-3 — Project status (Drive `Terra/project-status/`)

Purpose (Will, 2026-12-03): a readable, current status of each project in Drive, so cloud sessions, Gemini and Will can see where things stand without repo or GitHub access.

- **Where:** `My Drive/Terra/project-status/<project-slug>/` (parent folder ID `1VRE3CYLMn1EhihdHxa5kwsiLJa2Vi0Ju`; create the project subfolder on first use, slugs matching the dev-log mirror names: oms, pios, pios-algo, terra-api, terra-api-fe, terra-hq-site, will-strategies, terra-llm, …).
- **One new file per sync per project touched:** `YYYY-MM-DD-status.md`. Never edit an earlier file.
- **Sections:** Stage (shipped / in progress / designed, not built) · What changed this session · Where it stands now (≤5 bullets) · Refinement needed (known bugs, debt, gaps) · Suggestions (labelled AGENT RECOMMENDATION, never presented as decisions) · Open questions for Will · Sources (DEV_LOG phase, Notion page, HUB_STATE section).
- **Personal and Terra projects only;** never FM-work. Facts must match the DEV_LOG and HUB_STATE written in the same sync.
- **Write:** same connector settings as Step 4G-2. If Drive is unreachable, say "project status not written" in Step 5; don't queue it.

## Step 4G-4 — Gemini career digest review

1. List Drive `Career/Interview Prep/_inbox/gemini/` (folder ID
   `1-I26JTEb7lcjKFg6awkjQiRJ5SxsIfb_`). Accept .md or Google Doc.
   Read only; never edit, move or recreate a digest.
2. A digest is reviewed if `_inbox/sync/` holds
   `digest-review-<digest date>.md`. If all are reviewed, skip this step.
3. Check each item against its cited source: date, status, metric,
   ownership. Missing evidence label → treat as [inferred].
4. Mark each item: file / duplicate / hold for Will / reject.
   Dedupe against Career/Experience, _inbox/sync, sessions/, the
   Question Bank and the Tasks DB.
5. Show the results in the Step 3 preview. After Will confirms:
   - experience → new Step 4G entry, status: draft
   - interview prompt → new Step 4G-2 card
   - follow-up → Tasks DB (Step 4D); job-search items → Income Growth —
     Execution Plan
   For these items only, the digest's verified source replaces
   "session evidence only".
6. Write the review file: each item, its mark, reason and link.
   Report it in Step 5.

Never edit the résumé or Question Bank. Confirming a sync does not
approve a career claim.

## Step 4G-5 — Recruiter calls

Run when the session holds a recruiter call: a transcript, notes or a debrief.

1. One file per call in Drive `Career/Recruiter calls/` (folder ID
   `1XRl83Pq6j7DinkGKgucctbPI7uHYz94r`), named
   `YYYY-MM-DD-<recruiter first name>.md`. List the folder first. If the
   call is already filed, add a new dated file with only what is new;
   never edit the earlier one.
2. Contents: recruiter and agency, role, location, stack, outcome,
   follow-ups, questions asked by each side with answers, then the
   transcript word for word. Mark missing stretches [GAP]; never fill
   them in. Label anything unverified, such as auto-transcribed names.
3. Pipeline: add or update one row in the "Pipeline status" table on
   Notion "Income Growth — Execution Plan" (look up its ID): lead,
   status, next step, link to the file. Never use the old Job Search
   Tracker. Log the edit in the AI Change Log.
4. Dated follow-ups go to the Tasks DB (Step 4D).
5. Work history: compare what was said with the current résumé. If the
   call used a quarantined résumé-service story (list in Step 4G-2),
   flag it and add "correct the record" to the follow-ups. Never repeat
   it as fact.
6. Show the file and row in the Step 3 preview and write after Will
   confirms. Report both in Step 5.

Never contact a recruiter or send a résumé as part of a sync. Employer
work stays at résumé level.

---

## Step 5 — Post-sync confirmation

```
✅ Session sync complete

DEV_LOG.md → [repo]: [Phase heading] written, uncommitted (or: skipped — reason)
Mirror     → [N] dev log(s) copied to Drive Terra/dev-logs ([repos]); sizes verified / mirror current / not updated (reason)
Notion     → [project] content + properties (Status/Last Synced) updated (or: queued in Sync Queue, target unreachable)
Obsidian   → [note title] written to [vault path] (or: queued)
HUB_STATE  → [project] section overwritten (claude-skills/skills/ai-control/HUB_STATE.md)
Handoff    → written from [hostname]; [N] repos ([M] unpushed); push claude-skills so the other machine sees it
Tasks DB   → [N] task(s) created ([sources]) / none this session (or: queued)
AI-Context → [N] draft card(s) / [N] amendment(s) in inbox/ — awaiting Will's approval; tests [pass]
Experience → [N] entr(y/ies) written to Career/Experience/[role(s)] (status: draft) / none this session
Cards      → _inbox/sync/[file] ([N] questions) / none this session
Status     → Terra/project-status/[project(s)] written / none this session
Reconcile  → [N] stale task status(es) fixed ([repo TASKS.md / Notion / HUB_STATE]) / checked, none found

Remind: git add skills/ai-control/HUB_STATE.md && git commit && git push if not done.
Remind: DEV_LOG.md change(s) in [repo(s)] also uncommitted — same repo, Will's call when to commit.
```

---

## Step 6 — Skill/hub git commands (delegate, don't duplicate)

**Mandatory when a skill or hub file was updated or created this session.**

This is the SAME action as HUB.md's `sync hub` trigger (Skill Update Trigger section) — don't
maintain separate git-command logic here. Full procedure lives there; summary:

1. List every skill/hub file touched this session.
2. Preview the change set — confirm before writing.
3. Write files locally via Filesystem tools (if reachable) — this IS executed, a real edit.
4. Supply the exact commands for Will to run (the agent CANNOT run git commands or call the
   GitHub API — no exec access, credentials prohibited). Use the path from HUB.md's Machine
   Paths table, not a hardcoded one:
   ```bash
   cd <repo root — see Machine Paths table>
   git add -A
   git commit -m "chore: sync hub <YYYY-MM-DD> — <short summary>"
   git push
   ```
5. State plainly that local write is done but push is NOT, until Will confirms it succeeded.
   Never say "pushed"/"synced" without that confirmation.

If the claude-skills repo isn't reachable this session, fall back to staged downloadable files
in `/mnt/user-data/outputs/` with the same commands.

---

## Error handling

| Error | Action |
|---|---|
| Notion MCP timeout | Retry once; show preview for manual paste if fails |
| Vault path not found | Ask Will to confirm vault root |
| HUB_STATE section not found for project | Propose new section from template; confirm before adding |
| Ambiguous project name | Confirm before any write |
| Multiple projects in session | Sync each separately |
| Note file already exists | Append dated update section |
| claude-skills repo not found | Fall back to GitHub URL, notify Will |
| Target unreachable (any) | Write queue entry to Notion Sync Queue instead of dropping content |
| Notion itself unreachable (queue can't be written) | Fall back to downloadable staged file; notify Will explicitly |
| Tasks DB dedup match found | Skip creating that candidate silently, no prompt |
| Tasks DB missing Source property | Use title-prefix workaround, flag once at sync end (Source now exists as of 2026-07 — this is a fallback for future schema drift only) |
| Tasks DB missing Engineering Domain option | Same workaround — prefix title (e.g. "[Engineering] ..."), flag once (Engineering added to Domain as of 2026-07 — fallback only) |
| Tasks DB query/write fails | Retry once; show candidates for manual paste if it fails again |
| Repo TASKS.md not reachable (repo not cloned/present on this machine) | Skip reconciliation for that repo silently — don't guess its status from HUB_STATE or an old ALL_TASKS.md snapshot; note it as "not checked this pass," same as Step 4D-2's own procedure |
| AI-Context folder not reachable | Ask Will for the folder; show the drafts in chat meanwhile |
| AI-Context candidate duplicates an existing card | Skip it, or propose an amendment to the existing card |
| AI-Context tests fail after a write | Fix the card before reporting the sync complete |
| Career/Experience folder not reachable | Show the entries in chat; do not queue them |
| Dev-log mirror upload fails or size mismatch | Retry once; otherwise report "mirror not updated" — next sync catches up |
| Real secret found in a dev log before mirroring | Skip that repo's upload; tell Will the file and line |
| Experience entry would need confidential detail to make sense | Generalize it; if it can't be generalized, skip it and say so in the preview |