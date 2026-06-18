# Repo Architecture Review — ArchReview

A portable, multi-agent skill that performs a **deep architecture review** of a
full-stack repository across four dimensions and produces a single scored
Markdown report. **Diagnosis only** — it identifies and classifies problems, it
never edits code or suggests fixes.

| Dimension | Weight |
|---|---|
| Architecture & Design Patterns | 40% |
| Security Vulnerabilities | 30% |
| Performance & Scalability | 20% |
| Code Quality & Maintainability | 10% |

The output is an `ARCHITECTURE_REVIEW.md` at the repo root with an overall
health score, per-dimension grades (A–F), evidence-cited findings, a file-level
heatmap, and a dependency risk matrix.

## How it works

It runs as an **orchestrator + four parallel specialists**:

1. **Recon (orchestrator, inline).** Reads manifests, maps the tree, detects the
   stack, and writes a `RECON BRIEF` listing the key files to investigate.
2. **Parallel deep dive (four subagents).** One subagent per dimension reads real
   files and returns findings in a strict, mergeable format. They run
   concurrently so each gets a full context budget for deep reading.
3. **Merge + score (orchestrator, inline).** Deduplicates overlapping findings,
   grades each dimension, computes the weighted health score, and assembles the
   final report.

The recon brief is embedded into every subagent prompt so the four specialists
don't redo discovery — and because subagents can't see the parent conversation.

## Portability — why this works on any platform

This skill does **not** rely on pre-registered, platform-specific named
subagents. Each dimension's full instructions live as a plain **reference file**
in `dimensions/`, and the orchestrator injects that file's contents into
whatever **generic subagent** the host provides:

| Platform | Generic subagent used |
|---|---|
| Claude Code | Task tool → `subagent_type: general-purpose` |
| OpenCode | `task` tool → `general` subagent |
| Other hosts | their general-purpose / task equivalent |

Because the dispatch targets a generic subagent (which every host has) rather
than a custom registered agent, the same skill folder runs unchanged everywhere.

### Optional native fast path

If you prefer the host's native, permission-enforced subagents, you can register
agents named `arch-review-architecture`, `arch-review-security`,
`arch-review-performance`, and `arch-review-quality` and dispatch them by name.
The OpenCode-format definitions in `../../agents/` are exactly these. This is
optional — the reference-file route is the universal default and always works.

## Layout

```
repo-architecture-review/
├── SKILL.md                  # the orchestrator instructions
├── README.md                 # this file
└── dimensions/               # portable per-dimension reference briefs
    ├── architecture.md
    ├── security.md
    ├── performance.md
    └── quality.md
```

`dimensions/*.md` are plain instruction content with **no platform-specific
frontmatter**, which is what makes them injectable into any host's generic
subagent.

## Usage

Trigger it by asking your agent to review/audit a repository's architecture,
score repo health, or run a full-stack code review — e.g.:

> Run a full architecture review of this repo.

The skill auto-activates, runs recon, dispatches the four dimension reviewers in
parallel, and writes `ARCHITECTURE_REVIEW.md` to the repo root (also shown in the
reply).

## Scoring note

The numeric scores (e.g. 90% vs 40%) are an **ordinal signal**, not a precise
measurement: trust the buckets and the A–F grades, not the exact decimals. A
90 and a 40 are meaningfully different repos; a 90 vs an 87 is noise.

## Design principles

- **Evidence-based** — every finding cites `path/to/file.ext` and a line range
  where possible. No vague claims.
- **Balanced** — reports good decisions, not only problems.
- **Precise severity** — 🔴 Critical / 🟠 Major / 🟡 Minor, not inflated.
- **Framework-aware** — judged against each ecosystem's conventions.
- **No hallucinated files** — only files actually opened are referenced.
- **Diagnose, don't fix** — no code suggestions or refactors.
