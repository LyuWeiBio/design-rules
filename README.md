# design-rules

A concise, executable anti-slop design rulebook (`DESIGN.md`) for AI coding and design agents building **Web UI** and **Slide Decks**.

## What It Covers

[`DESIGN.md`](./DESIGN.md) defines scoped, constraint-leveled (`MUST` / `SHOULD` / `MAY`) rules across:
- **Core Rules** — anti-slop bans, WCAG AA accessibility & contrast, typography, color/spacing tokens, and copy discipline
- **Web UI** — type baselines, required UI states, layout stability, edge-case testing, and restrained motion
- **Slide Decks** — takeaway-first titles, whitespace defaults, flat data visuals, and evidence integrity for scientific/technical slides
- **Agent Workflow & Examples** — scale-matched draft exploration, two-pass refinement, a reusable subtraction prompt, and before/after examples

## How to Use with AI Coding and Design Agents

> **Important:** Most AI coding and design agents do **not** automatically load `DESIGN.md`. You need to reference it from your agent instruction file or your prompt so the agent reads it before generating UI or slides.

### Option 1: Reference in `AGENTS.md` (Recommended for Codex and multi-agent repos)
```markdown
## Design Rules
Before creating or modifying any web UI, CSS, frontend component, or presentation slide, read and follow `DESIGN.md`.
```

### Option 2: Reference in `CLAUDE.md` (Claude Code)
```markdown
## Design & Slides
Always read and follow `DESIGN.md` before designing or editing web UI or slide decks. Run the subtraction pass in `DESIGN.md` before presenting the final output.
```

### Option 3: Explicit Prompt Invocation (Works with any agent — Codex, Gemini, Claude, etc.)
```text
Read DESIGN.md first and follow all MUST/SHOULD rules for this task. Build the [screen / slide deck] using real data, then run the subtraction pass from DESIGN.md before finalizing.
```

## Files

- [`DESIGN.md`](./DESIGN.md) — Complete rulebook, workflow, subtraction prompt, and before/after examples
- [`README.md`](./README.md) — Usage guide and agent integration snippets
