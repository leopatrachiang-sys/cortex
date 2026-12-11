# Cortex

**Give Claude Code a brain that fits your life — generated in one command.**

> ### New to Claude? Start here
>
> 1. **Install Claude Code**: see [claude.com/claude-code](https://claude.com/claude-code).
> 2. **Open it in a terminal** (type `claude`) and paste these three lines, one at a time:
>    ```
>    /plugin marketplace add leopatrachiang-sys/cortex
>    /plugin install cortex
>    /brain-init
>    ```
>    Answer the questions about the parts of your life you want Claude to keep
>    track of (work, a side project, personal…). It builds everything for you.
> 3. **One habit:** whenever something is worth keeping, tell Claude
>    *"remember this in personal"* (or whichever area). It saves it in the right
>    place, and every future session will know it.
>
> That's all you need. Everything else below (`/brain-ops`, the blueprint) is
> for later, when you want more.

Most people use Claude Code with a single `CLAUDE.md` and hope it remembers
things. That breaks the moment you wear more than one hat: a job, a side
business, investments, personal life. Context bleeds. Facts about one thing
surface in the wrong place. "Did we decide that already?" gets asked every week.

Cortex fixes that with a small, opinionated structure — and a generator that
builds *your* version of it by interviewing you. No template to fill in by hand,
no one else's folders to delete.

```
/brain-init
```

That's it. Answer a few questions. Cortex scaffolds a multi-entity brain and wires
it into Claude Code so every future session routes itself.

---

## What you get

A `Brain/` directory tailored to the contexts *you* actually operate:

```
Cortex_Brain/
├── CLAUDE.md            # orchestrator: routes each task to the right context
├── MEMORY.md            # cross-entity memory index
├── 00_Resources/
│   └── identity-map.md  # which hat you're wearing, and what it optimizes for
├── 01_Personal/
│   ├── CLAUDE.md        # rules for this context
│   └── MEMORY.md        # source of truth for this context
├── 02_YourBusiness/
│   ├── CLAUDE.md
│   └── MEMORY.md
├── 03_Investments/
│   └── ...
└── 99_Inbox/            # fallback for "not sure where this goes"
```

…plus a lightweight bridge appended to `~/.claude/CLAUDE.md` so Claude Code loads
the right context automatically, in every session, without you pointing at it.

## The ideas it encodes

Cortex isn't just folders — it's a few patterns that are annoying to figure out
the hard way:

- **A memory hierarchy with explicit precedence.** Multiple memory systems
  (the Brain, Claude Code auto-memory, session-recall plugins) each have a job,
  and a clear rule for who wins on conflict — the Brain's `MEMORY.md` is the
  source of truth; recall systems are recall, not record.
- **Context routing.** A keyword table at the root sends each task to the right
  entity *before* Claude acts, so a wine-import question never gets answered with
  your trading book's numbers.
- **Separation walls.** Entities you mark as financially or legally distinct get
  a hard rule: never quote one's figures inside another's context.
- **Save routing.** Persistent artifacts land in the right folder; junk goes to
  the inbox instead of polluting everything.
- **An identity map.** The same question gets a different answer depending on
  which hat you're wearing. Cortex writes that down so advice stays honest.

## Keep it healthy: `/brain-ops`

A brain nobody maintains drifts: routing tables miss new folders, the inbox
fills up, and backups quietly stop. Run `/brain-ops` once and it installs:

- **Git backup** to a *private* GitHub repo (it checks the visibility after creating it).
- **A weekly sweep** that commits each workstation separately and pushes, with
  retries. It never force-pushes or resets, and it stops and alerts you on a conflict.
- **A daily health check** that stays silent while the brain is healthy and
  alerts you when something is wrong: unrouted folders, missing memory files,
  stray files, conflict markers, unfilled template tokens, stale inbox items, a
  backup that has stopped.
- **An off-machine dead-man check** on GitHub Actions that emails you if the
  brain hasn't been pushed in days, even when your computer is off.

It asks before installing any scheduled job or creating any repo, tests the
sweep end to end before it finishes, and tells you how to uninstall everything.
macOS (launchd) and Linux (cron).

## The bigger picture

Cortex automates the first two steps of a larger pattern: a shared markdown
"brain" that every Claude surface reads, one surface that writes git, a small
ops stack that keeps it healthy on a schedule, and narrow logged paths for
agents on other devices. [`BLUEPRINT.md`](BLUEPRINT.md) is the full write-up —
architecture, the self-maintenance jobs, the phone-agent inbox loop, and the
lessons that each cost something to learn. Start with Cortex; grow into the
blueprint only as far as you need.

## Install

```
/plugin marketplace add leopatrachiang-sys/cortex
/plugin install cortex
```

Then run `/brain-init` and follow the interview. When you want the brain to
look after itself, run `/brain-ops`.

> Prefer to look before you leap? See [`examples/example-brain/`](examples/example-brain)
> for a fully generated (fictional) brain.

## Why generated, not a template

Copy-a-template forces you to gut someone else's life out of the files — and
it's easy to leave a stray business name or path behind. Cortex generates from
your answers, so the output starts clean and personal. Nothing to scrub.

## Extending it later

- Re-run `/brain-init` — it diffs against what exists and proposes changes
  instead of clobbering.
- Or just add a numbered folder with its own `CLAUDE.md` + `MEMORY.md`; the
  orchestrator picks it up.
- Tell Claude **"remember this in `<entity>`"** and the fact lands in the right
  `MEMORY.md`. That one habit is what makes the whole thing compound.

## License

MIT — see [LICENSE](LICENSE).
