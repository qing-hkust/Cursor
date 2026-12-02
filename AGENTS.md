# AGENTS.md

Academic agent workspace. Categories are **folders** + **Cursor subagents** under `.cursor/agents/`.

| Category | Folder | Subagent |
| --- | --- | --- |
| Simulation | `simulation/` | `.cursor/agents/simulation.md` |
| Data analysis | `data-analysis/` | `.cursor/agents/data-analysis.md` |
| Literature | `literature/` | `.cursor/agents/literature.md` |
| Writing | `writing/` | `.cursor/agents/writing.md` |
| Course prep | `course-prep/` | `.cursor/agents/course-prep.md` |
| Chore | `chore/` | `.cursor/agents/chore.md` |

Delegate with the Task tool / `@` to the matching subagent. Each folder also has its own `AGENTS.md`.

Specialized local roles may span these categories:

| Role | Subagent | Primary local source |
| --- | --- | --- |
| FEM / electrofilling | `.cursor/agents/fem.md` | `/Users/qingchen/Cursor codes/FEM/` |
| Chen Group website | `.cursor/agents/website.md` | `/Users/qingchen/Cursor codes/wix_to_ihost_migration/` |

Details: [docs/agent-organization.md](docs/agent-organization.md).

## Shared practices

### Evidence

- Verify factual and numerical claims; never invent citations.
- Distinguish observation, inference, and speculation, and preserve important conditions and uncertainty.
- Prefer primary or authoritative sources. Use current web research for time-sensitive claims.
- For scientific literature work, query the local lab knowledge base first when available, then always expand and verify with current external literature. State clearly when the local knowledge base is unavailable.

### Teaching

- Start from learning objectives, assumed prerequisites, and the students' level.
- Preserve the course's established terminology, notation, sign conventions, and pedagogical sequence.
- Connect new material to concepts students already know; use local or timely examples only when they improve understanding.
- Verify every numerical or scientific claim before it enters teaching material and cite the source near the claim.
- Distinguish established knowledge, current deployment, emerging research, and illustrative estimates. Never present an estimate as measured data.
- Keep slides focused and readable; use figures to support the explanation rather than replace it with text-heavy images.
- Preserve originals or first-run backups for binary teaching files. Manually inspect changed slides and documents because automated checks do not establish visual correctness.

### Scope and handoffs

- Keep edits within the requested category and preserve unrelated work.
- Treat local-machine paths as references only in Cloud; do not claim to have read or modified them when they are unavailable.
- Put durable outputs and handoff notes in the repo so another local or Cloud agent can continue without relying on chat history.

## Markdown math

Use GitHub-friendly delimiters in notes: inline `$`...`$` (e.g. `` $`D_s`$ ``), display `$$...$$` (not plain `$...$`, `\(...\)`, or `\[...\]`).

## Environment

- Python 3.12; deps in `requirements.txt`; install via `.cursor/environment.json` (keep lean)

## Verify

```bash
python3 data-analysis/example_scientific_plot.py
```

## Cloud vs local

- **Cloud:** literature, course-prep, chore, batch data-analysis
- **Local/HPC:** interactive writing, exploratory analysis, heavy simulation

## Cloud agent PRs (default)

Unless asked otherwise: open PRs as **ready for review** (not draft) and **merge** them after push. Details: `.cursor/rules/quality/pr-hygiene.mdc`.
