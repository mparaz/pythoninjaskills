# pythoninjaskills

Elite Python skills grounded in two frameworks:

- **John Ousterhout** — *A Philosophy of Software Design*: deep modules, information hiding, fighting complexity at source
- **Felienne Herman** — *The Programmer's Brain*: cognitive load, working memory, beacons, how experts actually read code

Each skill is a Claude Code Agent Skill — a markdown prompt file that Claude Code can invoke. The project is managed with [uv](https://docs.astral.sh/uv/).

## Skills

| # | Skill | Invoke | Status |
|---|-------|--------|--------|
| 1 | Brain-Science Code Reviewer | `/pythoninja:code-review` | Planned |
| 2 | Module Depth CI Gate | `/pythoninja:depth-audit` | Planned |
| 3 | Expert Reading Protocol | `/pythoninja:expert-read` | **Active** |
| 4 | Working Memory PR Reviewer | `/pythoninja:pr-review` | Planned |
| 5 | Interface-First Design | `/pythoninja:interface-first` | Planned |
| 6 | Teach-Back Skill | `/pythoninja:teach-back` | Planned |
| 7 | Exception Leakage Analyzer | `/pythoninja:exception-audit` | Planned |

## Using the Skills

Skills live in `.claude/skills/`. Claude Code picks them up automatically from any project that has this directory in scope, or you can install them globally by placing them in `~/.claude/skills/`.

## Philosophy

These skills exist because the best tools don't just automate tasks — they teach the strategy behind the task. Every skill in this project is designed so that using it three times makes you better at the underlying skill without needing the tool.

See [docs/ideation/2026-03-26-pythoninja-skills-ideation.md](docs/ideation/2026-03-26-pythoninja-skills-ideation.md) for the full ranked idea set and rationale.
