# Project instructions

This file is the one set of instructions for every coding agent in this project.
CLAUDE.md and GEMINI.md are links to it; edit only this file.

## Project

<!-- What this project is, how to build and test it, conventions. -->

## Orchestration

State lives in files, not in any agent's memory: `.agents/state/` (tasks, decisions,
handoff) and `.agents/runs/` (worker output). Read and change it through the `agents`
MCP server (or the `agents` command), so that any model can take over at any time.

- Start a session as orchestrator with `get_briefing`; end it with `write_handoff`.
- Route work, don't do it: create tasks, `dispatch` them to the aliases in
  `.agents/config.json`, check the runs, review, mark tasks done.
- Record every decision that a later orchestrator must not undo with `add_decision`.
- Your own memory or notes system is a cache. If it disagrees with `.agents/state/`,
  the files win.
