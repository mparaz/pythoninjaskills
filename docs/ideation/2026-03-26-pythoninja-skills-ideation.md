---
date: 2026-03-26
topic: pythoninja-skills
focus: Elite Python skills via Ousterhout + Herman principles, exposed as Claude Code Agent Skills using uv
---

# Ideation: PythoNinja Skills — Elite Python Tooling

## Codebase Context

**Project status:** Greenfield — empty directory at `/Users/mparaz/projects/python/pythoninjaskills`. No existing code, structure, or documentation.

**Target shape:** A collection of Claude Code Agent Skills (markdown prompt files) + uv-managed Python tools that help a developer achieve elite Python craftsmanship grounded in:
- **John Ousterhout** — deep modules, information hiding, strategic vs. tactical programming, fighting complexity at source
- **Felienne Herman** — cognitive load, working memory pressure, beacons, chunking, how expert programmers actually read code
- **uv** — modern Python project management: fast, deterministic, workspace-aware

**Notable gaps in existing tooling:**
- Linters (ruff, pylint) check style, not cognitive cost or design depth
- No tool operationalizes Ousterhout's "depth" metric for modules
- Herman's beacon/chunking framework has zero tooling counterpart in the Python ecosystem
- No Claude Code skills exist for the above
- uv project scaffolding has templates (copier/cookiecutter) but none encoding Ousterhout structurally

---

## Ranked Ideas

### 1. Brain-Science Code Reviewer
**Description:** A Claude Code skill (+ optional uv-managed analyzer) that audits a Python file or module for Herman-identified cognitive load signals: working memory pressure via nesting depth + scope count + identifier entropy; beacon presence and quality in complex functions; chunking violations (too many concepts per function); and naming cognitive decoding cost (semantic distance from context, inconsistent beacon vocabulary). Returns a prioritized report with concrete rename and restructure suggestions.

**Rationale:** No existing linter measures the neurological cost of reading code — only syntactic/style compliance. This directly operationalizes Herman's research, making the invisible working memory tax visible and actionable. Naming auditing folds in naturally as a sub-signal (poor names = increased identifier decoding cost). Chunking refactor suggestions are the "fix" output mode.

**Downsides:** "Cognitive load" must be operationalized as concrete measurable proxies or it becomes vibes with a number. The metric model needs rigorous definition before building. Risk of false precision.

**Confidence:** 85%
**Complexity:** High
**Status:** Unexplored

---

### 2. Module Depth CI Gate
**Description:** A uv-managed Python tool + Claude Code skill that computes Ousterhout's "depth" metric for each module: interface surface area (public API count, signature complexity, docstring lines) vs. implementation complexity (LOC, cyclomatic complexity, call fan-out). Flags shallow modules as first-class design smells. Integrates as a CI check where per-module depth budgets are declared in `pyproject.toml` and enforced with feedback messages citing the specific Ousterhout principle being violated.

**Rationale:** Shallow modules are the primary driver of cascading complexity in large Python codebases, yet no static analysis tool measures this. Making it a CI gate with design-principle feedback creates automated pressure to stay strategic. The metric is AST-tractable and has a precise enough definition to avoid hand-waving.

**Downsides:** Interface surface area calculation requires heuristics (what counts as "public"?). Team adoption requires buy-in on the metric formula. Risk of gaming (hide things behind private prefixes without actual design improvement).

**Confidence:** 90%
**Complexity:** Medium
**Status:** Unexplored

---

### 3. Expert Reading Protocol Skill
**Description:** A Claude Code skill that guides a developer through an unfamiliar Python codebase using Herman's expert reading strategy: exported names and public API surface first (orientation), then data structures and types (mental model scaffold), then call graphs and entry points (control flow skeleton), then hot paths and complex functions (detail). Produces a layered "reading order" guide with beacon annotations. Can be invoked as `/expert-read path/to/module`.

**Rationale:** Herman documents that experts do not read code linearly — they hunt for beacons and build a skeleton before filling in detail. This skill makes the expert strategy explicit and teachable, accelerating both onboarding and deep comprehension. It is the most differentiated idea on the list: no existing tool implements this protocol. Implementation cost is low (primarily prompt + code navigation).

**Downsides:** Risk of becoming a glorified `ctags` wrapper if beacon identification is too mechanical. The skill's value depends on the quality of the reading order heuristic. Best applied to moderately complex codebases; trivial code doesn't need the protocol.

**Confidence:** 95%
**Complexity:** Low
**Status:** Explored — brainstormed 2026-03-26

---

### 4. Working Memory PR Reviewer
**Description:** A Claude Code skill that scores a pull request diff for cognitive path cost using Herman's framework: context switches (how many conceptual domains are touched), scope expansion (how many new symbols must be loaded into working memory), renamed symbol density, and call chain depth exposed. Produces a "review cost estimate" score with specific callouts, and suggests PR splitting strategies to reduce cognitive load for reviewers.

**Rationale:** PRs are a forcing function — they must be reviewed. Making cognitive cost visible before review begins inverts the usual "reviewer figures it out" model. This has the highest adoption potential of all ideas: the workflow integration point (PR creation) is natural, the output is immediately actionable, and developers will use a tool that helps them get reviews approved faster.

**Downsides:** The cost score must correlate with actual review difficulty to avoid being dismissed after one sprint. Requires a credible scoring model, not just a line count proxy. GitHub/git integration adds complexity.

**Confidence:** 80%
**Complexity:** Medium
**Status:** Unexplored

---

### 5. Interface-First Design Skill
**Description:** A Claude Code skill that, given a problem description or partial implementation, generates *only* the module interface — function signatures, type annotations, docstrings describing behavior (not implementation), and `Protocol` definitions — without any implementation. Then critiques the generated interface against Ousterhout's principles: is the signature surface too wide? Does the docstring hide or expose implementation details? Is this a deep module or a shallow one? Forces the designer to confront interface quality before writing a single line of logic.

**Rationale:** Ousterhout argues that design happens at the interface level and implementation is downstream. Most developers write implementation first and never revisit the interface. This skill creates a workflow intervention that forces the higher-leverage design step first, building the habit that separates strategic from tactical programmers.

**Downsides:** Requires the developer to articulate a problem description clearly — if they can't describe the problem, the skill produces poor interfaces. Works best for greenfield modules; less useful for refactoring existing code.

**Confidence:** 90%
**Complexity:** Low
**Status:** Unexplored

---

### 6. Teach-Back Skill
**Description:** A Claude Code skill that takes a Python file or function and generates a structured teach-back explanation at multiple abstraction levels: (1) what it does in one sentence, (2) how it works mechanically, (3) what design tradeoffs it made and why. Then asks the developer to identify which explanation is wrong or incomplete. Operationalizes the Feynman technique as a daily development practice. Pairs naturally with the Expert Reading Protocol (#3) as an onboarding/comprehension suite.

**Rationale:** Herman's research shows that inability to explain code in your own words is a reliable indicator of shallow chunking. This skill surfaces the gap between "I can read it" and "I understand it" — the exact gap that separates expert from intermediate developers. Implementation cost is minimal (primarily prompt engineering), but the effect on comprehension depth is high.

**Downsides:** Becomes a party trick if not integrated into a real workflow. Value depends on the developer actually engaging with the critique step, not just consuming the explanation. Should be paired with a workflow trigger (onboarding, code review, incident response).

**Confidence:** 85%
**Complexity:** Low
**Status:** Unexplored

---

### 7. Exception Leakage Analyzer
**Description:** A uv-managed Python tool that performs AST-level tracing of exception propagation across a codebase, mapping what each module catches, re-raises, swallows, or converts. Produces an exception contract map per layer: what each module is responsible for handling vs. what it passes up. Flags bare `except`, lost context re-raises, and exception leakage across information-hiding boundaries. Grounded in Ousterhout's information-hiding principle: exception behavior is part of the module interface and must be explicitly contracted.

**Rationale:** Exception discipline is systematically ignored in Python because there is no tooling enforcement. Pyflakes catches bare excepts; nothing maps exception contracts across module layers. This fills a genuine gap in the Ousterhout-aware tooling landscape. The analysis is AST-tractable and concrete.

**Downsides:** Exception tracing is incomplete without runtime analysis (dynamic dispatch, third-party library interactions). The contract map is a snapshot, not a live guarantee. Narrower use case than the other tools; higher payoff in production code than in scripts or exploratory projects.

**Confidence:** 75%
**Complexity:** Medium
**Status:** Unexplored

---

## Rejection Summary

| # | Idea | Reason Rejected |
|---|------|-----------------|
| 1 | Strategic vs Tactical Debt Detector | Commit classification from message + diff heuristics is astrology — commit messages are too noisy for a credible signal |
| 2 | uv Project Genesis Scaffold (standalone) | Well-covered by copier/cookiecutter; the uv-specific parts are a thin pyproject.toml template, not a project |
| 3 | Spaced Repetition Pattern Trainer | SM-2 + code idiom extraction has been tried in developer tooling and has near-zero daily-use retention |
| 4 | Complexity Autopsy Reporter | Preconditions (known bug + traceable path + existing annotations) are almost never met in practice |
| 5 | Personal Python Vocabulary Graph | Infrastructure-heavy, requires persistent state across projects, scope creep dressed as a feature |
| 6 | Claude Code Skill Forge | A template renderer that adds indirection without leverage; if skills are simple enough to generate, they're simple enough to write by hand |
| 7 | Strategic Decision Journal | Retroactive 30/90/180-day scoring requires 3 conditions that are unlikely to be met simultaneously in a greenfield project |
| 8 | Abstraction Layer Visualizer | Defining layer boundaries requires manual annotation; if annotation burden is high, adoption collapses |
| 9 | Naming Oracle (standalone) | Absorbed into Brain-Science Code Reviewer as a sub-signal; weaker as a standalone than as a cognitive load feature |
| 10 | Complexity Budget Enforcer (standalone) | Absorbed into Module Depth CI Gate as the enforcement mode of the same tool |
| 11 | Chunking-Aware Code Splitter (standalone) | Absorbed into Brain-Science Code Reviewer as the refactoring output mode |
| 12 | Read-First Python Corpus | Content project, not automatable as a skill; better as a curated docs artifact |
| 13 | Error Message Cognitive Gym | High complexity to automate well; unclear how to generate high-quality training tracebacks |
| 14 | PythoNinja Bootstrap Kit (combined) | Both components (#5 + #14) are thin; combining two weak ideas does not produce a strong one |

---

## Session Log
- 2026-03-26: Initial ideation — 48 raw candidates across 6 frames, merged to ~22 unique ideas, 3 cross-cutting combinations synthesized, adversarial critique produced 7 survivors + 14 rejections
- 2026-03-26: Brainstorming Expert Reading Protocol Skill (#3) — extended scope to non-core engineers (devops, cloud, data engineers) navigating unfamiliar codebases
