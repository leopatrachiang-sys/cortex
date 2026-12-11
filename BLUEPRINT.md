# A Claude "second brain" — a blueprint

> A universal, public-safe write-up of a personal Claude ecosystem: the architecture, the patterns, and how to build your own. No private data, names, figures or identifiers. Adapt every name and number to your own setup.

**How to use this:** [Cortex](README.md) installs steps 1–2 (`/brain-init`) and
steps 3, 4 and 6 (`/brain-ops`). For anything further,
give this file to Claude Code and build one step at a time. It will write the
scripts and walk you through the parts only you can approve: app sign-ins,
OS permission prompts, networking between machines.

## The idea

Keep **one folder of plain markdown** — the *Brain* — as the shared memory for every Claude you use. Split it into **workstations** (one per business, project or area of life). Every Claude surface reads the same files, so whichever Claude you talk to already knows where things stand. Exactly **one** surface writes to git. A handful of small shell scripts keep it healthy on a schedule, and a daily alarm tells you when something stops.

It grows in stages: one notes file → per-area folders → scheduled jobs → a monitor → agents on other devices feeding it. You don't need all of it on day one.

## Architecture

```
            ┌──────────── Phone ─────────────┐
            │ Proactive agent (e.g. Duet)     │
            │ Plain chat (one-off questions)  │
            └───────────────┬─────────────────┘
                            │ relays your status updates
                            ▼
┌──── Main computer (orchestrator) ───┐       ┌──── Always-on machine (optional) ───┐
│ The Brain: git repo of markdown     │◄──────│ "Inbox" Claude Code session          │
│  CLAUDE.md  rules + routing          │  pull │   appends updates to ONE log         │
│  MEMORY.md  current state, per area  │──────►│ Read-only copy of the Brain          │
│  00_System/ ops scripts + protocols  │  sync │ Heavy coding / long-running work     │
│  01…NN_<area>/ workstations          │       └──────────────────────────────────────┘
│ Claude Code = the only git writer    │
│ Scheduled jobs (launchd / cron)      │──────►  Git host: private backup + "dead-man" check
└──────────────────────────────────────┘
```

## 1. The Brain (memory)

```
brain/
├── CLAUDE.md            # orchestrator: routing map, save rules, voice, hard rules
├── MEMORY.md            # cross-area rollup: one line per active item
├── 00_System/           # how the Brain runs: scripts, protocols, decisions log
├── 01_Personal/
├── 02_<Business-A>/     # each workstation has:
│   ├── CLAUDE.md        #   timeless rules (voice, who's who, what goes where)
│   └── MEMORY.md        #   current state: an "Active Projects" table
├── …
├── 99_Inbox/            # unclear items, generated reports, agent logs
└── _to_delete/          # a deletion bin: move, never delete; only you empty it
```

Rules that keep it sane:
- **Rules vs. state.** `CLAUDE.md` holds timeless rules only. Anything with a date, amount or whereabouts is *state* and belongs in `MEMORY.md`.
- **Routing map.** The root `CLAUDE.md` says "if the request is about X, load workstation Y", so every session loads only what it needs.
- **Hard wall between areas.** Never quote one business's figures in another's context.
- **Context tiering.** Hot `MEMORY.md` files hold what's true *now*. History moves to `MEMORY-<topic>-archive.md` files that load on demand. Always-loaded files cost context every session, so keep them lean.
- **Global bridge.** A small user-level `~/.claude/CLAUDE.md`, generated from a source file in the Brain, makes every Claude Code session Brain-aware, wherever it starts.
- **Rollup sync at write time.** When a workstation row changes, update the root rollup in the same edit.

## 2. Surfaces: who does what

| Surface | Role | Writes the Brain? |
|---|---|---|
| Claude Code (CLI / desktop app) | Ops, fixes, code. **The only git writer.** | Yes (commits + pushes) |
| A long-form workspace (e.g. Cowork / Projects) | Drafting, long projects, scheduled briefs | Edits files; never commits |
| Proactive phone agent (e.g. Claude Duet) | Morning brief from your apps, inbox/calendar watch, capture status updates | Only via an inbox log (below) |
| Plain chat | One-off questions | No — deliberately not Brain-aware |
| Artifacts | Live dashboards, guides, simulators | No |
| Remote Control | Lets your phone agent reach a Code session on another machine | — |
| Git host Actions / cloud agents | Checks that must survive your laptop being off | No |

**Why one git writer:** when two surfaces both commit, you get races and commits that bundle unrelated work. One writer gives you one coherent history.

## 3. The ops stack (self-maintenance)

Plain shell scripts in `00_System/bin/`, run by the OS scheduler. On macOS, background jobs that read protected folders need a small signed runner binary with Full Disk Access.

| Job | Schedule | What it does |
|---|---|---|
| **Sweep** | Weekly | Commits per area, pushes with retry, archives aged inbox files, mirrors out-of-repo files, generates the monthly review (with catch-up if the machine slept). Escalates on conflicts or failed commits instead of guessing. |
| **Watchdog** | Daily | Runs every check and shows one desktop alert a day while anything is wrong ("N days running"). Then collects agent inboxes and promotes new entries. **Fails closed:** an unreadable result is itself an alarm. |
| **Registry check** | Via watchdog | Every scheduled job has a row in `automations.md`: what it is and its *maximum allowed silence*. A job past its limit, or any scheduled job missing from the registry, is a problem. |
| **Status / hygiene** | Watchdog, sweep, pre-push | Uncommitted drift, push gap (oldest unpushed commit), stray root files, conflict markers, rollup drift. Warnings unresolved for 14 days escalate. Writes JSON the morning brief reads. |
| **Promoter** | Daily | Folds agent status updates into the right workstation's `MEMORY.md` and the rollup. Keeps a ledger, flags conflicts for you, and applies "newest dated statement wins". |
| **Mirrors** | Weekly | Version-controls things that live outside the repo: the assistant's auto-memory, scheduled-task prompts, the global bridge. |
| **Headless login probe** | Via watchdog | Unattended `claude -p` jobs depend on a sign-in that expires. Probe it daily and warn 5 days ahead, using the *earliest* expiry date reported. |
| **Git hooks** | On commit/push | Pre-commit blocks stray root files and conflict markers; pre-push runs the status check. |
| **Dead-man (off-machine)** | Daily, on the git host | Fails, and emails you, if the Brain hasn't been pushed for N days. It's the only alarm that survives your main computer being off. |

Make the morning brief's first line the monitor's heartbeat: `⚙️ Automations: 11/11 healthy`. Have the brief check the **age** of the health snapshot too, so a dead watchdog can't show a frozen "healthy".

## 4. Getting a phone agent's updates into the Brain

A cloud agent can't write to a folder on your computer. Give it **one narrow path**:

```
you → phone agent: "invoice 42 paid"
  → agent relays your exact words to an "Inbox" Claude Code session (Remote Control)
  → the session appends a dated entry with an ID (e.g. DU-2026-12-11-01) to ITS OWN log,
    routed to a workstation (or asks you if it can't tell)
  → the orchestrator pulls the log daily behind an append-only guard
  → the promoter updates MEMORY.md; the sweep commits
```

Design rules:
- **One writer per file.** The inbox machine never writes the Brain itself.
- **Proof, not "done".** The agent must quote back the entry ID. A bare "logged" isn't evidence. (In testing, an agent said "logged" without sending anything.)
- **Only your words.** The phone agent reads your email and web pages, so the inbox logs only messages carrying your relay prefix. Everything else is refused, which guards against prompt injection.
- **Hard permissions, not just instructions.** Ship the inbox session a `.claude/settings.json` that denies edits to the Brain, commits, pushes, SSH and `.env` reads.
- **Append-only guard.** If the remote log shrinks or an old entry changes, keep your copy and raise an alarm.

## 5. Connecting the pieces

Each link below is one decision. Wire them in this order and stop wherever you
have enough.

**Claude Code → the Brain.** Put a short bridge in your user-level
`~/.claude/CLAUDE.md` that names the Brain's folder and its routing rules. Now
every Code session, started in any folder, knows the Brain exists and loads
the right workstation. Code is the one surface allowed to commit and push.

**A long-form workspace (e.g. Cowork) → the Brain.** Point the workspace at
the same Brain folder, so it reads and edits the very files Code reads. Give
it one rule in writing: edit files, never commit. The weekly sweep in Code
commits whatever it changed, so history stays in one writer's hands.

**Phone agent (e.g. Duet) → the Brain.** A cloud agent can't reach a folder on
your computer, so don't try to give it one. Give it a single relay instead: it
sends your words, through Remote Control, to a Claude Code session whose only
job is to append dated entries to its own log (section 4). The main computer
pulls that log; the promoter folds it into `MEMORY.md`.

**Always-on machine → main computer.** Optional, and only worth it once you
want work to happen while your laptop is closed. It keeps a *read-only* copy
of the Brain (pulled from git, or synced additively) and hosts the inbox
session. The two machines need a way to reach each other: a private network
between your own devices, or git itself as the transport. Never expose either
machine's shell to the open internet.

**Overnight coding on the always-on machine.** Start a Claude Code session
there in the *project's* repo, not the Brain, on its own branch. It commits to
that project only. From your phone, Remote Control lets you check progress or
answer a question it's blocked on. In the morning you review the branch or
pull request like any other change. Three rules make this safe:
- keep the machine awake (power settings), or long jobs die mid-run;
- ship the session a `.claude/settings.json` that denies edits outside the
  project, force-pushes and secret files;
- require proof, not "done": a passing test run or a pushed commit hash.

## 6. Extensions worth having
- **Memory/recall plugin** for cross-session history. Treat it as recall, not record: the Brain wins on conflicts.
- **A second model as reviewer** for high-stakes code. Writer and reviewer are always different models.
- **Skills** for recurring workflows: a domain skill that loads your framework, a "keep models current" skill, a periodic surface audit, a tutor.
- **Subagents** with narrow jobs: reviewer, minimal-change engineer, dashboard health, chief of staff.
- **Custom panes/mods** for state you check often: a task board, trackers.
- **Guard hooks** around anything that moves money or deploys: block risky git operations, and require a passing self-test before a push.
- **An install log.** Before adding any plugin, skill or MCP, check a log of past decisions, audit it, then record the verdict.

## 7. Lessons (each one cost something)
1. **Measure outcomes, not "the script ran."** One background job died silently for five weeks, another for twenty days. Every job now has a max-silence row, and a daily alarm reads it.
2. **Fail closed.** A monitor that can't read its own results must say so, not "all clear".
3. **Background jobs meet OS reality.** Privacy permissions need signed runners. Lid-closed maintenance wakes have no network, so retry before blaming anything. Missed calendar slots need catch-up windows. A pop-up can be killed when its script exits.
4. **Don't trust an agent's "done."** Require an ID, a hash or a test result.
5. **Sandboxes leak.** A "sandboxed" test still popped real alerts and reached a real machine. Build a dry-run switch *before* testing anything that alerts or connects.
6. **Mirror ≠ copy.** A "true mirror" sync would have deleted notes the other machine had written itself. Copy additively unless deletion is the point.
7. **Docs drift one fix at a time.** Systems built incrementally need a periodic two-angle audit (failure modes + architecture/drift), followed by one consolidation pass.

## 8. Start small
1. A Brain folder with root `CLAUDE.md` + `MEMORY.md` and 2–3 workstations.
2. A global bridge so every session finds it.
3. A git repo, and one surface that commits.
4. A weekly sweep plus a status check.
5. A registry and a daily watchdog once you have more than two scheduled jobs.
6. An off-machine dead-man.
7. Agents on other devices, each with one narrow, logged path in.
