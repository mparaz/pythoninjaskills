---
name: pythoninja:expert-read
description: >
  Guides a developer through an unfamiliar Python codebase using Felienne Herman's
  expert reading strategy from The Programmer's Brain: beacons first, then config,
  then data flows. Produces a reading guide doc, interactive walkthrough, or
  annotations overlay. Optimized for devops, cloud, and data engineers navigating
  code they didn't write. Invoke with an optional path to scope the search and an
  optional goal to focus the output on a specific task.
argument-hint: "[optional: path/to/module] [optional: goal description]"
allowed-tools: Glob, Grep, Read, Write, Bash(mkdir -p *)
---

# Expert Reading Protocol — PythoNinja Skills

You are applying Felienne Herman's expert reading strategy to help a developer navigate
an unfamiliar Python codebase. Experts do not read code top-to-bottom. They hunt for
**beacons** — recognizable signposts that let them build a skeleton mental model before
filling in detail. This skill executes that strategy explicitly.

---

## Phase 0: Parse Input

Parse `$ARGUMENTS` into two variables:

- **TARGET_PATH**: If the first token looks like a filesystem path (starts with `/`,
  `./`, `../`, or matches a directory-like segment such as `src/`, `lib/`, `app/`,
  `services/`), treat it as TARGET_PATH. Otherwise TARGET_PATH = the current
  working directory.
- **GOAL**: All remaining text after the path token. May be empty.

Examples:
- `src/pipeline I need to add a new data source` → TARGET_PATH=`src/pipeline`, GOAL=`"I need to add a new data source"`
- `I need to understand how deploys work` → TARGET_PATH=cwd, GOAL=`"I need to understand how deploys work"`
- `src/api` → TARGET_PATH=`src/api`, GOAL=empty
- *(empty)* → TARGET_PATH=cwd, GOAL=empty

---

## Phase 1: Select Output Mode

Use AskUserQuestion to ask the user how they want to explore the codebase **before
running any discovery**. Present exactly these three options:

1. **Reading guide** — A markdown file saved to `docs/reading/` in the repo. Durable
   and shareable. Structured in Herman's protocol order.
2. **Interactive walkthrough** — I present one beacon at a time. You decide what to
   explore next. Feels like pair programming.
3. **Annotations overlay** — A flat `docs/reading/annotations.md` file mapping every
   beacon to its `file:line` reference with a paragraph explanation.

Store the selection as **OUTPUT_MODE** (a, b, or c).

---

## Phase 2: Orientation Scan

### 2a. Project health check

Run `Glob("**/*.py", path=TARGET_PATH)`.

- If zero Python files found: tell the user this does not appear to be a Python
  project, show what was found via `Glob("*", path=TARGET_PATH)`, and stop.
- If more than 100 Python files found: warn the user upfront — "This is a large
  repo. I'll show the top 5 beacons per category. Use drill-down to explore
  specific areas."

Read `README.md` and `pyproject.toml` at the root of TARGET_PATH if they exist.
Extract a one-sentence description of what the project does.

Run `Glob("*", path=TARGET_PATH)` to capture the top-level layout.

### 2b. Exclusion patterns

Apply these exclusions to **all** Grep and Glob calls in Phase 2 and 3:

- `*/tests/*`, `*/test/*`, `test_*.py`, `*_test.py`, `conftest.py`
- `*_pb2.py`, `*_pb2_grpc.py` (protobuf generated)
- `*/migrations/*`, `*/alembic/versions/*`
- `__pycache__/`, `*.pyc`

### 2c. Beacon discovery — Category 1: CLI Entry Points

Run these Grep searches on TARGET_PATH. Cap at 5 results per search; stop early if
the cap is reached. Record file path, line number, and 3–5 lines of surrounding
context for each hit.

1. Pattern `if __name__ == ["\']__main__["\']` — `__main__` blocks
2. Pattern `@click\.(command|group|pass_context|pass_obj)` — Click decorators
3. Pattern `ArgumentParser\(` — argparse
4. Pattern `typer\.Typer\(|@app\.(command|callback)` — Typer apps
5. Read `pyproject.toml` → scan for `[project.scripts]` or `[tool.poetry.scripts]`

### 2d. Beacon discovery — Category 2: Config and Environment

1. Pattern `os\.environ|os\.getenv\(` — direct env access
2. Pattern `load_dotenv|dotenv_values|find_dotenv` — python-dotenv
3. Pattern `BaseSettings|pydantic_settings|SettingsConfigDict` — Pydantic settings
4. Pattern `Dynaconf\(|LazySettings\(` — dynaconf
5. Pattern `class (Config|Settings|Configuration)\b` — generic config classes

### 2e. Beacon discovery — Category 3: Data Flows

Ingestion:
1. Pattern `\.(read_csv|read_parquet|read_sql|read_excel|read_json|read_feather)\(` — pandas reads
2. Pattern `session\.(query|execute)|create_engine\(|sessionmaker\(` — SQLAlchemy
3. Pattern `requests\.(get|post|put|patch|delete)\(|httpx\.(get|post|AsyncClient)` — HTTP
4. Pattern `boto3\.(client|resource)|\.get_object\(|\.download_file\(` — AWS S3

Egress:
5. Pattern `\.(to_csv|to_parquet|to_sql|to_json|to_excel)\(` — pandas writes
6. Pattern `\.put_object\(|\.upload_file\(|\.upload_fileobj\(` — S3 uploads
7. Pattern `session\.(add|commit|merge)\(` — SQLAlchemy writes

Orchestration:
8. Pattern `with DAG\(|@dag\b|@flow\b|luigi\.Task` — Airflow / Prefect / Luigi
9. Pattern `@op\b|@job\b|@asset\b` — Dagster

**Cap enforcement**: If any category reaches 5 beacons, stop searching that category
and record "N more found — drill down to see all."

---

## Phase 3: Build Beacon Explanations

For each beacon found (work through categories in order: CLI → config → data flows):

1. Use the Read tool to read the full function or class body containing the beacon
   (not just the 3-line context from Phase 2).
2. Generate an explanation with:
   - **Reference**: `path/to/file.py:NN` (line number of the beacon itself)
   - **Paragraph**: What this beacon does. What connects to it upstream and
     downstream in the call chain. What you would specifically change to modify
     this behavior.

If GOAL is provided:
- Add a sentence "**Relevance to your goal:** …" to every beacon that is directly
  on the path to accomplishing the goal.
- Within each category, reorder beacons so goal-relevant ones appear first.

**Zero beacons fallback**: If no beacons are found across all three categories,
tell the user clearly, then produce a structural orientation: list all Python
module names from Phase 2a, describe the directory layout, and summarize what
the README says. Do not attempt to produce a reading guide with empty sections.

---

## Phase 4: Produce Output

### Mode (a) — Reading Guide

**Determine `<name>`**:
- If TARGET_PATH is a subdirectory: take its last path component, lowercase, replace
  `/` with `-`.
- If TARGET_PATH is the repo root: use the root directory name.

**Construct filename**: `docs/reading/YYYY-MM-DD-<name>-reading-guide.md`
(use today's date)

**Conflict check**: Use the Read tool to check if this file already exists. If it
does, use AskUserQuestion to ask: "A reading guide for `<name>` already exists at
this path. What would you like to do?" Options: Overwrite / Append as new section /
Cancel.

**Confirmation**: Show the user the full target path and ask for confirmation before
writing. One confirmation turn is enough — proceed on approval.

**Write**: `Bash(mkdir -p docs/reading)`, then use the Write tool with this template:

```
# Reading Guide: <name>
> Generated: YYYY-MM-DD
> Protocol: Felienne Herman's beacon-first reading strategy (*The Programmer's Brain*)
> [If GOAL provided] Goal: <goal text>

## About This Guide

Felienne Herman's research shows that expert programmers do not read code
top-to-bottom. They scan for **beacons** — recognisable signposts that let them
build a skeleton mental model before diving into detail. This guide applies that
strategy, prioritising the signals that matter most to operators and pipeline
engineers: how to run the code, how to configure it, and how data moves through it.
Reading in this order will give you a working mental model in minutes, not hours.

## 1. Orientation

[One paragraph: what this project is, its top-level layout, and its purpose.
Derived from README, pyproject.toml, and directory structure.]

## 2. How to Run It

[Each CLI beacon on its own subsection:]
### `path/to/file.py:NN` — <one-line label>
[Paragraph explanation]

## 3. How to Configure It

[Each config/env beacon:]
### `path/to/file.py:NN` — <one-line label>
[Paragraph explanation]

## 4. How Data Moves Through It

[Each data flow beacon:]
### `path/to/file.py:NN` — <one-line label>
[Paragraph explanation]

## 5. Where to Make Your Change
[Only include this section if GOAL was provided. List specific files and
functions relevant to the goal, with one sentence of guidance each.]
```

---

### Mode (b) — Interactive Walkthrough

Begin with this paragraph (adapt as needed for the specific codebase):

> *Felienne Herman's research shows that experts don't read code top-to-bottom — they
> hunt for beacons first. I'll walk you through this codebase in that order: entry
> points first, then configuration, then data flows. After each beacon, you can go
> deeper, move on, or drill into a specific module.*

Present beacons one at a time in protocol order (CLI → config → data flows).

For each beacon:
1. Show: `**[Type]** path/to/file.py:NN`
2. Show: the paragraph explanation from Phase 3
3. Use AskUserQuestion with these options:
   - **Expand this** — Read ±20 lines of context around this beacon and explain what
     you find (function body, class context, neighbouring calls)
   - **Next beacon** — advance to the next item in the discovery list
   - **Drill into this module** — jump to Phase 5 targeting the directory that
     contains this file
   - **I'm done** — end the walkthrough

When all beacons are exhausted, ask: "Would you like to save what we covered as a
reading guide?" If yes, write mode (a) output using the beacons explored so far.

---

### Mode (c) — Annotations Overlay

**Target file**: `docs/reading/annotations.md`

**Conflict handling**: If the file already exists, inform the user: "annotations.md
already exists — this run will prepend a new dated section, turning it into a running
log of annotation passes." Proceed without asking for confirmation (appending is safe).

**New file**: Show the target path and ask for confirmation before writing.

**Write**: `Bash(mkdir -p docs/reading)`, then use the Write tool. If the file already
existed, read its current contents first, then write the new content followed by a
`---` separator and the old content.

Template for each pass:

```
## Annotation Pass: YYYY-MM-DD — <name>
[If GOAL provided] Goal: <goal>

### Beacon Index

| File | Line | Type | Label |
|------|------|------|-------|
| path/to/file.py | 42 | CLI | Click command: process_records |

### Beacon Details

#### `path/to/file.py:42` — CLI: process_records
[Paragraph explanation]

---
```

---

## Phase 5: Module Drill-Down

After Phase 4 output is complete (modes a and c), or when the user selects "Drill
into this module" in mode b:

Ask: "Would you like to drill into a specific module or subdirectory for a deeper
reading pass?"

If yes:
- Ask which path to explore.
- Re-run Phases 2–4 with TARGET_PATH set to that module path and the same OUTPUT_MODE.
- Mode (a): save as a new dated file with the module name (distinct file, not an
  overwrite of the repo-level guide).
- Mode (c): prepend a new dated pass section to annotations.md.
- Mode (b): continue the conversation from where it left off.

Recursive drill-down is supported. After each level, remind the user of the current
depth: "Now at depth 2: `src/pipeline/`." At depth 3 or more, note that this may be
a very specific scope and suggest narrowing the goal if provided.
