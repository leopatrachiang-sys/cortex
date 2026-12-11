---
name: brain-ops
description: Install the self-maintenance layer for a Cortex brain — git backup to a private repo, a weekly sweep that commits per workstation and pushes, a daily health check that alerts only when something is wrong, and an off-machine dead-man check on GitHub that emails the user if the brain stops being pushed. Use when the user runs /brain-ops, or asks to back up, automate, monitor or "keep healthy" their brain. Run /brain-init first if no brain exists.
---

# Brain Ops

You are installing the maintenance layer for an existing Cortex brain. The
scripts in this plugin's `ops/` folder are generic: they find the brain from
their own location, so you copy them as they are and only render the few
templates that need paths or times.

This skill changes the user's system: it installs scheduled jobs and can create
a GitHub repository. **Every one of those changes is confirmed with the user
before you make it.** Nothing here ever makes a repository public, force-pushes,
or deletes the user's files.

Paths below are relative to this plugin's root (two folders up from this file).

---

## Phase 0 — Find the brain and check the machine

1. Find the brain root. Read `~/.claude/CLAUDE.md` and look for the
   `<!-- CORTEX:BRIDGE -->` block, which names it. If there is none, ask. If
   the folder has no root `CLAUDE.md`, stop and suggest `/brain-init` first.
2. Detect the OS (`uname`). macOS uses launchd; Linux uses cron. On anything
   else, install the scripts and the dead-man check, and tell the user the
   scheduler step is theirs to set up.
3. Check for `git` and, if they want a GitHub backup, `gh` signed in
   (`gh auth status`). Signing in is the user's step — never ask for a token.

## Phase 1 — The location trap (macOS)

On macOS, background jobs cannot read `~/Documents`, `~/Desktop` or
`~/Downloads` without Full Disk Access. A brain there makes the scheduled sweep
fail **silently** — the script never runs, nothing errors, and the backup just
stops. Folders under iCloud Drive (`~/Library/Mobile Documents`, or `~/Documents`
and `~/Desktop` when "Desktop & Documents" sync is on) add a second risk: iCloud
can corrupt a `.git` folder by syncing it mid-write.

If the brain lives in any of those places, explain this plainly and offer:

- **Move it (recommended).** For example to `~/Cortex_Brain`. Move with `mv`,
  then update the path in the bridge block in `~/.claude/CLAUDE.md`. Search the
  brain's own files for the old absolute path and update those too.
- **Keep it and grant Full Disk Access** to `/bin/bash` in System Settings →
  Privacy & Security → Full Disk Access. Say honestly that this grants every
  bash script that access, which is broader than it sounds.
- **Keep it and skip scheduling.** Scripts and dead-man check only; the user
  runs the sweep by hand.

The user decides. Do not move anything without a yes.

## Phase 2 — Interview

Short, with defaults stated rather than asked one by one:

| Setting | Default | Token |
|---|---|---|
| Weekly sweep: day and hour | Friday 18:00 | `{{SWEEP_WEEKDAY}}` (0 or 7 = Sunday, 5 = Friday), `{{SWEEP_HOUR}}` |
| Daily health check hour | 09:00 | `{{STATUS_HOUR}}` |
| Back up to a private GitHub repo? | yes, if `gh` is available | — |
| Dead-man limit in days | 8 (a weekly sweep plus a day of slack) | `{{DEADMAN_DAYS}}` |
| Inbox folder | the brain's `99_Inbox` | `{{INBOX}}` |

The dead-man limit must be longer than the sweep interval, or it will fire
every week. If the user picks a less frequent sweep, raise it to match.

## Phase 3 — Confirm the plan

List, before doing anything:
- every file you will write inside the brain,
- every scheduled job you will install, and where its definition goes,
- the GitHub repository you will create, with its name and **private**
  visibility,
- how to undo all of it (Phase 7).

Wait for an explicit yes.

## Phase 4 — Install into the brain

1. Copy `ops/bin/brain-status` and `ops/bin/brain-sweep` to
   `<brain>/00_System/bin/` and make them executable.
2. Render `ops/ops.conf.template` to `<brain>/00_System/ops.conf`.
3. Create `<brain>/00_System/logs/`.
4. Append `ops/gitignore.snippet` to `<brain>/.gitignore` unless its
   `>>> cortex-brain-ops >>>` marker is already there. Never rewrite the user's
   existing lines.
5. If the brain is not a git repository: `git init`, then make the first commit.
   Check `git config user.name` / `user.email` first; if unset, ask the user what
   to use — don't invent an identity.

## Phase 5 — Backup and dead-man (GitHub)

Skip if the user declined GitHub.

1. If there is no remote: `gh repo create <name> --private --source <brain> --push`.
   Then verify with `gh repo view <name> --json visibility`. If the answer is
   anything but `PRIVATE`, stop and tell the user at once — a brain holds their
   whole working life.
2. Render `ops/github/brain-dead-man.yml.template` to
   `<brain>/.github/workflows/brain-dead-man.yml`, commit and push it.
3. Run it once (`gh workflow run brain-dead-man.yml`), wait for it, and confirm
   it passed (`gh run list --workflow brain-dead-man.yml --limit 1`).
4. Tell the user how the alarm reaches them: when a scheduled run fails, GitHub
   emails whoever last edited the workflow's schedule — that's them. They
   should make sure Actions notifications are on in their GitHub settings.

## Phase 6 — Schedule, then prove it runs

**macOS.** Render both `ops/launchd/*.plist.template` files into
`~/Library/LaunchAgents/` (drop `.template`). Escape `&`, `<` and `>` in paths —
the files are XML. Check each with `plutil -lint`. Load each with
`launchctl bootstrap gui/$(id -u) <plist>`; if a job with that label is already
loaded, `launchctl bootout gui/$(id -u)/<label>` first.

**Linux.** Render `ops/cron/crontab.template` and merge it into the user's
crontab: remove any existing block between the `cortex-brain` markers, append
the new one, and install with `crontab`. Never touch the user's other lines.

**Prove it.** A job that is installed is not a job that works. Trigger the sweep
now (`launchctl kickstart gui/$(id -u)/com.cortex.brain-sweep`, or run the cron
command line by hand) and read `<brain>/00_System/logs/sweep.log`. You want to
see `pushed`. The usual failures, and what they mean:
- nothing in the log at all → the job could not read the folder (Phase 1);
- `push failed` → git can't authenticate from a background job. HTTPS with the
  system keychain usually works; an SSH key with a passphrase usually doesn't.

Then run `brain-status` directly and show the user the result.

## Phase 7 — Wrap up

Tell the user, briefly:
- what runs when, and that a healthy brain stays quiet: alerts only appear when
  something is wrong;
- the logs live in `00_System/logs/`;
- how to undo it:
  - macOS: `launchctl bootout gui/$(id -u)/com.cortex.brain-sweep` (and
    `…brain-status`), then delete the two plists from `~/Library/LaunchAgents/`;
  - Linux: delete the `cortex-brain` block from `crontab -e`;
  - GitHub: delete `.github/workflows/brain-dead-man.yml`;
  - the scripts in `00_System/bin/` are inert without a scheduler.
- what this does not cover yet: a job registry, agent inboxes and the other
  pieces in `BLUEPRINT.md`.
