---
date: 2026-03-26
topic: expert-reading-protocol
---

# Expert Reading Protocol Skill

## Problem Frame

Devops engineers, cloud engineers, and data engineers regularly need to navigate unfamiliar Python codebases — to deploy a service, wire up a pipeline, change a config, or understand what a tool actually does. They know Python syntax but lack the expert reading strategy that software engineers develop through years of practice.

The instinct is to read top-to-bottom. Herman's research in *The Programmer's Brain* shows this is exactly what experts do *not* do: they hunt for beacons (recognizable signposts), build a skeleton mental model, then fill in detail. This skill teaches that strategy by executing it, so the reader can follow along and internalize it over time.

The skill is a Claude Code Agent Skill — a markdown prompt file in the `pythoninjaskills` project — that guides the user through an unfamiliar Python codebase using Herman's protocol, adapted for the beacon types that matter most to non-core engineers.

---

## Requirements

- **R1. Goal-aware intake** — At invocation, the skill accepts an optional goal or task description (e.g. "I need to add a new data source" or "I need to understand how to deploy this"). If a goal is provided, the reading guide and walkthrough are prioritized toward what the reader needs to find to accomplish that goal. If no goal is provided, the skill produces a general orientation map.

- **R2. Two-phase scope** — The skill always begins with a repo-level orientation pass. After the orientation, it offers the user the option to drill into a specific module or subdirectory for a deeper reading pass using the same protocol.

- **R3. Beacon priority order** — The skill identifies beacons in this priority order, adapted for the target audience:
  1. CLI entry points — `main()`, Click/Typer/argparse commands, `__main__` blocks, script definitions in `pyproject.toml`
  2. Config and environment — env var usage, config/settings classes, `.env` file references, feature flags
  3. Data flows — where data enters (file reads, DB queries, API calls), transforms, and exits (writes, API responses, emissions)

  If a goal is provided, beacon discovery is weighted toward the type most relevant to the goal.

- **R4. Beacon explanations** — Each identified beacon is presented with:
  - File path and line number (clickable reference)
  - A paragraph explaining: what this beacon does, what connects to it, and what you would need to change if you wanted to modify this behavior

- **R5. Three output modes** — At invocation (or at the start of the interaction), the user selects one of three modes:
  - **(a) Reading guide** — A markdown document saved to `docs/reading/` in the target repo. Contains the reading order, beacon map, and all explanations. Durable and shareable.
  - **(b) Interactive walkthrough** — Claude presents one beacon at a time in conversation, explains it, and asks whether the reader wants to go deeper or move on. The protocol order determines the sequence. Feels like pair programming.
  - **(c) Annotations overlay** — A markdown file saved to `docs/reading/annotations.md` in the target repo. Maps every identified beacon to a `file:line` reference with its paragraph explanation. Does not modify source files.

- **R6. Reading guide format** — When mode (a) is selected, the reading guide is saved as `docs/reading/YYYY-MM-DD-<repo-or-module-name>-reading-guide.md`. It is structured in Herman's protocol order:
  1. Orientation — top-level structure, package layout, what the repo is and does
  2. How to run it — CLI entry points and scripts
  3. How to configure it — config/environment beacons
  4. How data moves through it — data flow beacons
  5. Where to make your change — if a goal was provided, a focused section pointing to the specific files/functions relevant to that goal

- **R7. Annotations overlay format** — When mode (c) is selected, the overlay is saved as `docs/reading/annotations.md`. It contains a flat, scannable table of all beacons (file, line, type, one-line label) followed by a full paragraph explanation for each. Source files are never modified.

- **R8. Reading order follows Herman's protocol** — In all modes, content is presented in beacon-first order (not file-alphabetical or top-to-bottom). The skill explicitly signals to the user that it is applying Herman's expert reading strategy, so users learn the method as they use the output.

- **R9. Single skill file** — The entire skill is a single Claude Code Agent Skill markdown file in the `pythoninjaskills` project. It uses Claude's native code-reading capabilities (Glob, Grep, Read) to navigate the target repo. No additional Python tool is required for the basic skill.

- **R10. Invocation pattern** — The skill is invoked as `/pythoninja:expert-read [optional: path/to/module]` with an optional free-text goal description. If invoked without arguments, it operates on the current working directory.

---

## Success Criteria

- A devops engineer with no prior knowledge of a codebase can identify *where to make a specific change* within 15 minutes of invoking the skill in interactive mode
- The reading guide is self-contained and useful to a second reader who was not present during the skill invocation (shareable artifact)
- The skill explicitly teaches Herman's reading strategy — users who use it 3+ times begin applying beacon-first reading without invoking the skill
- Source files in the target repo are never modified by the skill

---

## Scope Boundaries

- **Not a documentation generator** — The skill explains existing code; it does not write docs, docstrings, or READMEs
- **Static analysis only** — The skill reads source files; it does not run the code or instrument runtime behavior
- **No source modification** — The inline annotation mode produces an overlay file, not source file edits
- **Target audience is not assumed to be software engineers** — The skill does not assume knowledge of design patterns, OOP, or software architecture vocabulary
- **Does not cover test files by default** — Tests are excluded from the beacon search unless the goal explicitly involves testing

---

## Key Decisions

- **Annotations overlay, not source injection** — Inline comments in source files feel intrusive and require reverting or committing. A `docs/reading/annotations.md` overlay is safe, browsable, and leaves the repo clean.
- **Beacon types prioritized for non-core engineers** — CLI entry points, config/env, and data flows were chosen over public API surfaces, which matter more to library authors than to operators and pipeline engineers.
- **Goal input is optional, not required** — Requiring a goal would block general orientation use cases ("I just want to understand what this thing does"). Optional goal input supports both exploration and task-focused navigation.
- **Two-phase scope** — Repo-level first, then optional module drill-down. This matches Herman's protocol: build a skeleton before filling in detail.

---

## Dependencies / Assumptions

- The skill assumes the target codebase is a Python project (uv/pip managed) with standard structure (`src/`, `pyproject.toml`, or flat layout)
- The user has Claude Code running with read access to the target repo
- The `docs/reading/` directory will be created in the target repo (not in `pythoninjaskills`) if it does not exist

---

## Outstanding Questions

### Resolve Before Planning
*(none)*

### Deferred to Planning

- **[Affects R3][Needs research]** What heuristics best identify data flow beacons via AST/Grep? (e.g. detecting pandas `read_csv`, SQLAlchemy session calls, `requests.get`, `boto3` calls — how broad should the pattern set be?)
- **[Affects R9][Technical]** Should the skill be a pure prompt-only skill (no Python tooling), or should R3's beacon detection be backed by a uv-managed helper script for more reliable pattern matching?
- **[Affects R6][Technical]** How should the skill handle very large repos (100+ modules)? Should it limit the orientation pass to the top N beacons, or produce a full map with a summary section at the top?

---

## Next Steps
→ `/ce:plan` for structured implementation planning
