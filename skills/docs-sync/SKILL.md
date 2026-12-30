---
name: docs-sync
description: Set up, sync, or audit repository documentation and agent instructions against the code.
---

Sync agent docs
Keep docs true and short. The code is the source of truth.

Layout
README.md: for humans. What it is, how to install and run it.
AGENTS.md (root): router for agents. Global rules and where to go.
<module>/AGENTS.md: only what is specific to that module.
Each fact lives in one file. Others link to it.

A module is a folder with its own responsibility and its own rules, commands or pitfalls. A folder with nothing specific to say gets no file.

Pick the mode
Setup (no AGENTS.md yet): inspect the repo, propose the module list with one line each, wait for approval, then write.
Sync (docs exist): read the changes (git status, uncommitted diff, branch diff against the base). Update only docs those changes affect. If nothing is affected, say so and edit nothing.
Audit (asked, or no git): check every doc against the code.
Keep or cut
Keep a line only if an agent would likely get something wrong without it:

commands to build, test, lint and run
conventions that differ from the usual defaults
boundaries: generated files, what not to touch, what needs approval
non-obvious dependencies and pitfalls
Cut file trees, code walkthroughs, generic advice, history and anything obvious from the code.

Templates
Omit empty sections.

Root, aim for 60 lines or fewer:

```markdown

# <project>
<one sentence>

## Commands
## Rules
## Router
| When working on | Read |
|---|---|
| <task or area> | `<path>/AGENTS.md` |
Module, aim for 30 lines or fewer:

```markdown

# <module>
<its responsibility, one sentence>

## Commands
## Rules
## Pitfalls
Verify before finishing
Every path and link exists.
Every command matches a script or config in the repo. Run it only if it is safe and has no side effects; otherwise mark it as not run.
Every module AGENTS.md is in the router, and every router entry exists.
No fact is repeated across files.
Boundaries
Edit docs only. Report code problems, don't fix them.
Never invent a rule or the reason for one. If unsure, ask.
Preserve hand-written rules. If one contradicts the code, report it instead of deleting it: the code may be the bug.
