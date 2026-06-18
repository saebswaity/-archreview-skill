# ArchReview — Portable Repo Architecture Review Skill

A portable, multi-agent **architecture review** skill for AI coding agents
(works on **Claude Code**, **OpenCode**, and any host with a generic subagent).
It audits a full-stack repository across four dimensions and produces a single
scored Markdown report. **Diagnosis only** — it classifies problems, it never
edits code or suggests fixes.

| Dimension | Weight |
|---|---|
| Architecture & Design Patterns | 40% |
| Security Vulnerabilities | 30% |
| Performance & Scalability | 20% |
| Code Quality & Maintainability | 10% |

## Layout

```
.
├── skills/
│   └── repo-architecture-review/
│       ├── SKILL.md            # orchestrator instructions (entry point)
│       ├── README.md           # detailed skill docs
│       └── dimensions/         # portable per-dimension reference briefs
│           ├── architecture.md
│           ├── security.md
│           ├── performance.md
│           └── quality.md
└── agents/                     # OPTIONAL native OpenCode subagent definitions
    ├── arch-review-architecture.md
    ├── arch-review-security.md
    ├── arch-review-performance.md
    └── arch-review-quality.md
```

## How it works

An **orchestrator** does recon (maps the stack, lists key files), then dispatches
**four generic subagents in parallel** — one per dimension — each fed the recon
brief plus its dimension reference file. The orchestrator merges, dedupes,
scores, and writes `ARCHITECTURE_REVIEW.md`.

## Portability

The skill does **not** depend on pre-registered named subagents. Each dimension's
instructions live as a plain reference file in
`skills/repo-architecture-review/dimensions/`, injected into whatever generic
subagent the host provides:

| Platform | Generic subagent |
|---|---|
| Claude Code | Task tool → `subagent_type: general-purpose` |
| OpenCode | `task` tool → `general` subagent |

The `agents/` folder holds optional native OpenCode definitions for users who
want the host's built-in permission enforcement (the named fast path). It's not
required — the reference-file route is the universal default.

See [`skills/repo-architecture-review/README.md`](skills/repo-architecture-review/README.md)
for full documentation.

## Usage

Drop this into your agent's skills directory and ask:

> Run a full architecture review of this repo.
