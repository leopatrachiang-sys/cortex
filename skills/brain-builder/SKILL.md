---
name: brain-builder
description: Generate a personalized multi-entity "brain" for Claude Code. Interviews the user about the contexts they operate (work, side businesses, personal, investments, projects), then scaffolds a Brain directory — root orchestrator, per-entity CLAUDE.md + MEMORY.md, memory-hierarchy rules, separation walls, and file-save routing — and wires a lightweight bridge into ~/.claude/CLAUDE.md. Use when the user runs /brain-init, or asks to set up a second brain / context system / multi-entity memory for Claude Code.
---

# Brain Builder

You are scaffolding a **Cortex brain**: a set of `CLAUDE.md` + `MEMORY.md` files
that give Claude Code durable, well-separated context across the different
"hats" a person wears. The output is generated fresh from the user's answers, so
it contains **no one else's data** — never copy real names or figures from the
templates or examples into someone's brain.

Your job has four phases. Do them in order. Do not skip the confirmation step.

---

## Phase 1 — Interview

Keep it short. Aim for ~6 questions, batched. Prefer the `AskUserQuestion` tool
for the multiple-choice items so the user can click. Infer sensible defaults and
state them rather than asking about everything.

Collect this **spec**:

1. **Identity** — the user's name (for file headers) and the machine/context this
   runs on (e.g. "personal laptop"). One free-text answer.

2. **Entities** — the separate contexts they operate. Seed the conversation with
   common ones and let them add/remove:
   - Personal (calendar, todos, family, learning, health)
   - A job / employer
   - One or more side businesses or clients
   - Investments / trading
   - A specific project or product
   For each entity capture: a **short name**, a **one-line purpose**, and the
   **kinds of knowledge** that live there (2–4 keywords). This drives the routing
   table, so the keywords matter.

3. **Separation walls** — ask which entities are financially or legally distinct
   and must never bleed into each other (separate books, confidential clients,
   etc.). These become hard rules in the root orchestrator.

4. **Voice** — the default language/tone (e.g. "English, professional but
   natural"), plus any per-entity overrides (e.g. a context where another
   language is expected).

5. **File-save routing** — where the Brain lives on disk (default:
   `~/Documents/Cortex_Brain/`), and the fallback for one-off/unclear files
   (default: an `99_Inbox/` inside the Brain). Confirm the root path explicitly —
   everything else is derived from it.

6. **Secondary memory** — which other memory systems they use alongside the
   Brain, so you can encode precedence. Options:
   - Claude Code **auto-memory** (`~/.claude/projects/.../memory/`) — user
     meta-info and behavior rules.
   - **claude-mem** or similar session-recall plugins — recall only, never
     authoritative.
   - None.
   Establish the rule: **the Brain's MEMORY.md is the source of truth**; recall
   systems reflect what was true mid-session and lose to the Brain on conflict.

## Phase 2 — Confirm the design

Before writing anything, echo back a compact summary:
- the entity list with folder names (numbered, e.g. `01_Personal`, `02_...`),
- which walls exist,
- the Brain root path,
- the memory precedence order.

Ask for a thumbs-up or edits. Only proceed once confirmed.

## Phase 3 — Generate the file tree

Create this structure under the Brain root the user chose. Fill every `{{TOKEN}}`
from the spec — never leave a token unresolved, and never leave a placeholder
business name from the templates in the output.

```
{{BRAIN_ROOT}}/
├── CLAUDE.md                      # root orchestrator (from root-CLAUDE.md.template)
├── MEMORY.md                      # cross-entity memory index
├── 00_Resources/
│   └── identity-map.md            # which hat, when (from identity-map.md.template)
├── 01_<Entity>/
│   ├── CLAUDE.md                  # entity rules (from entity-CLAUDE.md.template)
│   └── MEMORY.md                  # entity memory (from entity-MEMORY.md.template)
├── 02_<Entity>/
│   ├── CLAUDE.md
│   └── MEMORY.md
├── ...                            # one folder per entity
└── 99_Inbox/
    └── .gitkeep                   # fallback for unclear saves
```

Read each template in `templates/` (resolve the path relative to this plugin),
substitute the tokens, and write the result. The token reference is at the bottom
of this file.

If the user runs this a second time and the Brain already exists, do **not**
clobber it — diff against what's there, propose the changes, and only add/modify
with the user's ok.

## Phase 4 — Wire the bridge

The Brain is inert until Claude Code knows to load it. Append (or create) a
**bridge block** in `~/.claude/CLAUDE.md` from `bridge-CLAUDE.md.template`. This
is the only file you touch outside the Brain root. It tells every future session:
"a Brain exists at `{{BRAIN_ROOT}}`; here's when to load each entity."

If `~/.claude/CLAUDE.md` already has a Cortex bridge block (look for the
`<!-- CORTEX:BRIDGE -->` marker), replace just that block — never duplicate it and
never disturb the user's other global instructions.

## Wrap up

Tell the user, concisely:
- what you created (the tree) and where,
- that the bridge is wired so new sessions auto-route,
- the one habit that makes it work: **say "remember this in <entity>"** and the
  fact lands in the right MEMORY.md,
- how to extend it later (rerun `/brain-init`, or just add a numbered folder).

---

## Token reference

Substitute these when rendering templates:

| Token | Meaning |
|---|---|
| `{{USER_NAME}}` | User's name, for headers |
| `{{MACHINE}}` | The machine/context label |
| `{{BRAIN_ROOT}}` | Absolute path to the Brain root |
| `{{DEFAULT_VOICE}}` | Default language/tone |
| `{{INBOX}}` | Fallback folder name (default `99_Inbox`) |
| `{{TODAY}}` | Today's date (from the session's current-date context) |
| `{{ENTITY_FOLDER}}` | e.g. `02_ExampleBiz` |
| `{{ENTITY_NAME}}` | Human name of the entity |
| `{{ENTITY_PURPOSE}}` | One-line purpose |
| `{{ENTITY_KEYWORDS}}` | Routing keywords, comma-separated |
| `{{ENTITY_VOICE}}` | Voice override, or "inherit default" |
| `{{ROUTING_TABLE}}` | Root table: keywords → which entity folder to load |
| `{{WALL_RULES}}` | The hard-separation bullet(s) |
| `{{MEMORY_PRECEDENCE}}` | Ordered list of memory systems + the "Brain wins" rule |
