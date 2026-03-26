---
title: "feat: Expert Reading Protocol Claude Code Skill"
type: feat
status: completed
date: 2026-03-26
origin: docs/brainstorms/2026-03-26-expert-reading-protocol-requirements.md
---

# feat: Expert Reading Protocol Claude Code Skill

## Overview

Build the first Claude Code Agent Skill in the `pythoninjaskills` project: `/pythoninja:expert-read`. The skill guides non-core engineers (devops, cloud, data) through an unfamiliar Python codebase using Felienne Herman's beacon-first reading strategy, adapted for the tools and concerns of operators rather than software engineers.

This involves two deliverables: (1) project scaffolding for the `pythoninjaskills` uv project, and (2) the `SKILL.md` file that implements the skill as a pure-prompt, Grep/Glob/Read/Write-powered agent.

## Problem Statement / Motivation

Devops and data engineers regularly need to navigate unfamiliar Python codebases without the expert reading strategy that software engineers develop by practice. They read top-to-bottom, get lost, and spend hours finding the one thing they need to change. Herman's research shows experts don't read this way — they hunt for beacons, build a skeleton model, then fill in detail. This skill makes that strategy executable for anyone.

_(see origin: docs/brainstorms/2026-03-26-expert-reading-protocol-requirements.md)_

## Proposed Solution

A single `SKILL.md` file under `.claude/skills/pythoninja-expert-read/SKILL.md` that instructs Claude to:

1. Accept an optional path and optional goal from the user
2. Ask the user to select one of three output modes
3. Run Grep-based beacon discovery in Herman's protocol order (CLI → config → data flows)
4. Produce the selected output (reading guide markdown, interactive walkthrough, or annotations overlay)
5. Offer a module drill-down after the repo-level orientation

No Python tool, no uv helper script, and no AST analysis for v1. Claude's native `Glob`, `Grep`, `Read`, and `Write` tools provide all needed capability.

---

## Technical Approach

### Project Scaffold

The following files must be created before or alongside the skill file. The project is currently empty except for `docs/`.

**`pyproject.toml`** — Establishes the project as uv-managed. Minimal for v1; no Python source or dependencies needed yet.

```toml
[project]
name = "pythoninjaskills"
version = "0.1.0"
description = "Elite Python skills via Ousterhout + Herman principles, exposed as Claude Code Agent Skills"
requires-python = ">=3.12"
readme = "README.md"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

**`README.md`** — One-paragraph description of the project and its philosophical grounding. Lists the seven planned skills with links to their ideation entries.

**`.claude/skills/pythoninja-expert-read/SKILL.md`** — The skill file (primary deliverable, detailed below).

### Skill File: `.claude/skills/pythoninja-expert-read/SKILL.md`

#### Frontmatter

```yaml
---
name: pythoninja:expert-read
description: >
  Guides a developer through an unfamiliar Python codebase using Felienne Herman's
  expert reading strategy: beacons first, then data structures, then control flow.
  Produces a reading guide, interactive walkthrough, or annotations overlay.
  Best for devops/cloud/data engineers who need to understand or modify code they
  did not write. Invoke with an optional path and optional goal.
argument-hint: "[optional: path/to/module] [optional: goal description]"
allowed-tools: Glob, Grep, Read, Write, Bash(mkdir -p *)
disable-model-invocation: false
---
```

`disable-model-invocation: false` is intentional — this skill should auto-trigger when a user asks "help me understand this codebase" or "where do I make this change."

`Bash(mkdir -p *)` is the minimum Bash scope needed to create `docs/reading/` in the target repo. Scoped narrowly to avoid broad shell access.

#### Skill Body Structure

The skill body is pure prose instructions to Claude, organized into named phases. Each phase is a markdown heading followed by precise instructions.

**Phase 0 — Intake and disambiguation**

```
Parse $ARGUMENTS as follows:
- If the first token looks like a filesystem path (starts with `/`, `./`, `../`, or matches
  a pattern like `src/`, `lib/`, `app/`, or an existing directory name), treat it as the
  TARGET_PATH. Everything after it is the GOAL.
- If no path-like token is present, TARGET_PATH = the current working directory.
- GOAL = all remaining text after the path token (may be empty).

Examples:
  `src/pipeline I need to add a new data source` → path=src/pipeline, goal="I need to add a new data source"
  `I need to understand how deploys work` → path=cwd, goal="I need to understand how deploys work"
  `src/api` → path=src/api, goal=""
  (empty) → path=cwd, goal=""
```

**Phase 1 — Mode selection**

Use `AskUserQuestion` to present three output modes. Include a one-sentence preview of what each produces. Do this before any file discovery.

**Phase 2 — Orientation scan**

Run Grep-based beacon discovery against TARGET_PATH using the patterns below. Cap discovery at 5 beacons per category (15 total). For each category, if more than 5 are found, note "X more found — drill down into a specific module to see them all."

Exclude from all Glob/Grep patterns:
- `test_*.py`, `*_test.py`, `*/tests/*`, `*/test/*`, `conftest.py`
- `*.pyc`, `__pycache__/`
- `*_pb2.py`, `*_pb2_grpc.py` (protobuf generated)
- `*/migrations/*`, `*/alembic/versions/*`

**Category 1 — CLI entry points** (grep patterns):

```
# __main__ blocks
grep pattern: if __name__ == ["\']__main__["\']

# argparse
grep pattern: ArgumentParser\(

# Click commands and groups
grep pattern: @click\.(command|group|pass_context|pass_obj)

# Typer
grep pattern: (typer\.Typer\(|@app\.(command|callback))

# pyproject.toml console_scripts
Read pyproject.toml, look for [project.scripts] or [tool.poetry.scripts] sections
```

**Category 2 — Config and environment** (grep patterns):

```
# os.environ / os.getenv
grep pattern: (os\.environ|os\.getenv\()

# python-dotenv
grep pattern: (load_dotenv|dotenv_values|find_dotenv)

# Pydantic BaseSettings
grep pattern: (BaseSettings|pydantic_settings|SettingsConfigDict)

# dynaconf
grep pattern: (Dynaconf\(|LazySettings\()

# Generic settings/config classes
grep pattern: class (Config|Settings|Configuration)\b
```

**Category 3 — Data flows** (grep patterns):

```
# pandas ingestion / egress
grep pattern: \.(read_csv|read_parquet|read_sql|read_excel|read_json|read_feather)\(
grep pattern: \.(to_csv|to_parquet|to_sql|to_excel|to_json|to_feather)\(

# SQLAlchemy
grep pattern: (session\.(query|execute|add|commit)|create_engine\(|sessionmaker\()

# HTTP (requests / httpx)
grep pattern: (requests\.(get|post|put|patch|delete)|httpx\.(get|post|AsyncClient|Client))

# AWS boto3
grep pattern: (boto3\.(client|resource)|\.get_object\(|\.put_object\(|\.upload_file\()

# Pipeline orchestration
grep pattern: (with DAG\(|@dag\b|@flow\b|luigi\.Task)
grep pattern: (@op\b|@job\b|@asset\b)  # Dagster
```

For each beacon found: record file path, line number, and the surrounding 3-5 lines of context for use in the explanation phase.

**Phase 3 — Beacon explanations**

For each discovered beacon (in priority order: CLI → config → data flows), Read the file at that location and generate:
- File path and line number formatted as `path/to/file.py:NN`
- A paragraph explaining: what this beacon does, what connects to it upstream and downstream, and what specifically you would change if you needed to modify this behavior

If a GOAL was provided, prepend a "Relevance to your goal" sentence to beacons that are directly on the path to the goal. Reorder beacons so the most goal-relevant ones appear first within each category.

If zero beacons are found across all categories, inform the user and fall back to a top-level orientation: list module names from Glob, read the README if present, and provide a structural summary without beacon annotations.

**Phase 4 — Orientation output (mode-specific)**

*Mode (a) — Reading guide:*
- Determine `<name>`: use the last component of TARGET_PATH, lowercased, with slashes replaced by hyphens. If TARGET_PATH is the cwd, use the root directory name (from `Glob('.')` or `Glob('*')`).
- Construct path: `docs/reading/YYYY-MM-DD-<name>-reading-guide.md`
- Show the user the target path and ask for confirmation before writing
- If confirmed, `Bash(mkdir -p docs/reading)` then Write the file
- If the file already exists, inform the user and ask: overwrite, append as new section, or cancel

Reading guide structure:
```
# Reading Guide: <name>
> Generated by pythoninja:expert-read on YYYY-MM-DD
> Protocol: Felienne Herman's beacon-first reading strategy (The Programmer's Brain)
> [If goal provided] Goal: <goal text>

## About This Guide
One paragraph explaining Herman's expert reading strategy and why this order matters.
Explicitly names the three beacon types and why they are the right starting points
for operators and infrastructure engineers.

## 1. Orientation
Top-level structure summary: what the project is, its layout, and one-sentence purpose.

## 2. How to Run It
CLI entry points in order of importance. Each: file:line, paragraph explanation.

## 3. How to Configure It
Config/environment beacons. Each: file:line, paragraph explanation.

## 4. How Data Moves Through It
Data flow beacons. Each: file:line, paragraph explanation.

## 5. Where to Make Your Change  [only if GOAL was provided]
Specific files and functions relevant to the stated goal, with guidance on what to modify.
```

*Mode (b) — Interactive walkthrough:*
- Begin with a one-paragraph explanation of Herman's beacon-first strategy
- Present beacons one at a time, in protocol order
- After each beacon, ask: "Go deeper into this file?", "Move to the next beacon", or "Drill into a specific module"
  - "Go deeper into this file" = Read more of the file around this beacon (±20 lines or the enclosing function body), explain what you find
  - "Move to the next beacon" = advance to the next beacon in the discovery list
  - "Drill into a specific module" = transition to Phase 5 (module drill-down) targeting the module containing this beacon
- When all beacons are exhausted, ask if the user wants to save the walkthrough as a reading guide (offers to write mode (a) output with what was covered)

*Mode (c) — Annotations overlay:*
- Target path: `docs/reading/annotations.md`
- If file already exists, inform the user: "annotations.md already exists. This run will prepend a new dated section. The file becomes a running log of all annotation passes."
- Show target path and ask for confirmation before writing
- If confirmed, `Bash(mkdir -p docs/reading)` then Write the file

Annotations overlay structure:
```
## Annotation Pass: YYYY-MM-DD [<name>]
[If goal provided] Goal: <goal>

### Beacon Index
| File | Line | Type | Label |
|------|------|------|-------|
| path/to/file.py | 42 | CLI | Click command: process_records |
| ... | ... | ... | ... |

### Beacon Details

#### path/to/file.py:42 — CLI: process_records
[Paragraph explanation]

#### ... (one entry per beacon)

---
[Previous pass content preserved below]
```

**Phase 5 — Module drill-down offer**

After Phase 4 output is complete (for modes a and c) or at user request (for mode b):

Ask: "Would you like to drill into a specific module or subdirectory for a deeper reading pass?"

If yes: ask the user to specify which path. Then re-run Phases 2–4 with `TARGET_PATH` set to the specified module, using the same selected output mode. The reading guide for a drill-down is saved as `docs/reading/YYYY-MM-DD-<module-name>-reading-guide.md` (distinct from the repo-level guide). The annotations overlay appends a new pass section. Mode (b) continues the conversation.

Recursive drill-down is supported: the user may drill down multiple levels. Each level produces its own output section or file. Track depth level for the user ("Currently at depth 2: src/pipeline/").

### Beacon Detection Approach

**V1 design decision**: Pure Grep/Glob/Read via Claude's native tools. No Python helper script.

Rationale: The grep patterns above cover 85-90% of real-world beacon occurrences. The cases missed (import aliasing: `import pandas as pd; pd.read_csv()` detected by method name alone; `import requests as r; r.get()` missed unless method name is distinctive enough) are acceptable for v1 given the low-cost nature of the skill and the target audience (who don't need exhaustive coverage, just orientation).

V2 enhancement path: if false negatives become a pain point, add a `scripts/beacon_finder.py` uv tool that uses the AST alias-tracking patterns from research. This would be invoked via `Bash(uv run scripts/beacon_finder.py <path>)` in the skill body.

### Large Repo Handling

- Orientation pass: hard cap at 5 beacons per category (15 total). After reaching the cap, note: "Found N more [type] beacons not shown. Drill into a specific module to see them all."
- Module drill-down pass: no cap (the user has scoped the search; all beacons in the module are relevant)
- If TARGET_PATH contains more than 100 Python files: warn the user upfront ("This is a large repo — orientation will show the top 15 beacons. Use drill-down to explore specific areas.")

### SpecFlow Gaps Addressed in This Plan

| Gap | Resolution |
|-----|-----------|
| Argument parsing ambiguity (R10) | Natural language heuristic: path-like token first, remainder is goal |
| Write/Bash scope (R9 gap) | `Write` and `Bash(mkdir -p *)` added to `allowed-tools` |
| `<name>` undefined (R6) | Last path component, slugified; fallback to root dir name |
| annotations.md conflict (R7) | Prepend new dated section; file becomes running log |
| "Go deeper" ambiguity (R5b) | Three distinct options with different mechanics |
| Confirmation before writing | Show path, ask before creating files in modes (a) and (c) |
| Zero beacons edge case | Fallback to structural orientation without beacon annotations |
| Beacon count ceiling | 5 per category (15 max) with overflow note |
| Test file exclusion | Explicit exclude patterns in Glob/Grep phase |
| Teaching Herman's method | Dedicated "About This Guide" section in reading guide; opening paragraph in interactive mode |
| Mode (b) persistence | Offer to save walkthrough as reading guide when session ends |
| Non-Python repo | Detect absence of `.py` files and inform user gracefully |

---

## Acceptance Criteria

- [ ] `pyproject.toml` exists and is valid uv project syntax
- [ ] `README.md` exists with project description and skill list
- [ ] `.claude/skills/pythoninja-expert-read/SKILL.md` exists with correct frontmatter
- [ ] Skill is invocable as `/pythoninja:expert-read` in Claude Code
- [ ] Skill correctly parses path + goal from freeform `$ARGUMENTS`
- [ ] AskUserQuestion presents three output mode options before any discovery
- [ ] Grep beacon discovery runs for all three categories (CLI, config, data flows)
- [ ] Test files and generated files are excluded from discovery
- [ ] Each beacon is presented with file:line reference + paragraph explanation
- [ ] Mode (a) produces a reading guide at `docs/reading/YYYY-MM-DD-<name>-reading-guide.md`
- [ ] Mode (b) presents beacons one at a time with "go deeper / next / drill-down" prompts
- [ ] Mode (c) produces annotations overlay at `docs/reading/annotations.md` with table + details
- [ ] Files are not written without user confirmation
- [ ] annotations.md conflict produces a new dated section, not silent overwrite
- [ ] Beacon discovery capped at 5 per category with overflow note
- [ ] Zero-beacon fallback produces structural orientation
- [ ] Module drill-down is offered after orientation
- [ ] Reading guide "About This Guide" section names Herman's strategy explicitly
- [ ] Source files in target repo are never modified

---

## Success Metrics

_(see origin: docs/brainstorms/2026-03-26-expert-reading-protocol-requirements.md — Success Criteria)_

- A devops engineer with no prior knowledge of a codebase can identify where to make a specific change within 15 minutes using interactive mode
- The reading guide is self-contained and useful to a second reader who was not present during invocation
- Users who use the skill 3+ times begin applying beacon-first reading independently
- Source files in the target repo are never modified

---

## Dependencies & Risks

**Dependencies:**
- Claude Code v1 or later (for SKILL.md format, AskUserQuestion, allowed-tools)
- uv installed (for project management, even though no Python tools are built yet)
- Target codebases must be Python projects with readable source files

**Risks:**
- Grep-based beacon detection misses aliased imports (e.g., `import pandas as pd`) — acceptable for v1; method-name detection still finds most data flow beacons
- Large repos may exceed Claude's context window if beacon discovery returns many files — mitigated by the 5-per-category cap
- The skill auto-triggers (`disable-model-invocation: false`) which could be surprising if Claude misidentifies a user's request as needing this skill — monitor and adjust if needed
- Argument parsing heuristic may misclassify a goal that begins with a path-like word (e.g., "src is where I want to start") — acceptable edge case for v1

---

## Implementation Order

1. **Create `pyproject.toml`** — uv init establishes the project
2. **Create `README.md`** — minimal, links to ideation doc
3. **Create `.claude/skills/pythoninja-expert-read/` directory**
4. **Write `SKILL.md`** with full frontmatter and body per this plan
5. **Smoke test**: invoke `/pythoninja:expert-read` on an existing Python project (e.g., the pythoninjaskills repo itself, or any available Python codebase)
6. **Verify each output mode** produces expected artifacts
7. **Test edge cases**: zero beacons, large repo cap, annotations.md conflict, no-argument invocation

---

## Sources & References

### Origin
- **Origin document:** [docs/brainstorms/2026-03-26-expert-reading-protocol-requirements.md](../brainstorms/2026-03-26-expert-reading-protocol-requirements.md)
  Key decisions carried forward: annotations overlay (not source injection), beacon types for non-core engineers (CLI/config/data flows), goal input is optional

### Internal References
- Ideation doc with all 7 skills: [docs/ideation/2026-03-26-pythoninja-skills-ideation.md](../ideation/2026-03-26-pythoninja-skills-ideation.md)

### External References
- Herman, F. (2021). *The Programmer's Brain*. Manning Publications. — Beacon theory, expert reading strategy, chunking, working memory
- Ousterhout, J. (2018). *A Philosophy of Software Design*. Yaknyam Press. — Deep modules, information hiding (surfaces public interface as orientation layer)
- [Claude Code Agent Skills documentation](https://docs.anthropic.com/claude-code) — SKILL.md format, frontmatter fields, `allowed-tools`, `$ARGUMENTS`
- Beacon grep patterns: researched from Semgrep catalogs, ast-grep Python catalog, and Python AST module docs (see research notes in plan)
- [uv project structure](https://docs.astral.sh/uv/) — pyproject.toml conventions, src layout
