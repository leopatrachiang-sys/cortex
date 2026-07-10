---
description: Interview me and scaffold a personalized multi-entity brain for Claude Code
---

The user wants to build (or rebuild) their Cortex brain.

Invoke the `brain-builder` skill and follow its workflow end to end: run the
interview, confirm the design back to the user, generate the file tree, and wire
the lightweight bridge into `~/.claude/CLAUDE.md`.

If the user passed any arguments after the command, treat them as hints about
their contexts and skip the questions you can already answer:

$ARGUMENTS
