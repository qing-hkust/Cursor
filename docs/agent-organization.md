# Agent organization

## Categories (created in this workspace)

Each category has:

1. A **work folder** for files
2. A **Cursor subagent** at `.cursor/agents/<name>.md` (delegatable)
3. A nested **`AGENTS.md`** in that folder

| Category | Folder | Subagent |
| --- | --- | --- |
| Simulation | `simulation/` | `simulation` |
| Data analysis | `data-analysis/` | `data-analysis` |
| Literature | `literature/` | `literature` |
| Writing | `writing/` | `writing` |
| Course prep | `course-prep/` | `course-prep` |
| Chore | `chore/` | `chore` |
| Shared libs | `shared/` | (no primary agent) |

Specialized local roles can span categories without becoming new top-level folders:

| Role | Subagent | Relationship |
| --- | --- | --- |
| FEM / electrofilling | `fem` | Simulation, scientific evidence, and browser UI |
| Chen Group website | `website` | Deployment and live-site verification |

## How to use

- **Local / Cloud parent agent:** Task tool or `@` → pick `literature`, `data-analysis`, etc.
- **Cloud run:** point the run at this repo; ask it to use the matching category folder/subagent.
- **Dashboard cloud runs** cannot be filed into folders — organize by **which subagent/folder** you invoke, not by renaming historical runs.
- **Local-only sources:** treat documented `/Users/qingchen/...` paths as handoff metadata in Cloud. A Cloud agent must not imply that it accessed them.

## Starter synthesis from local agents

The initial audit covered five local roles: MECH1902 content, MECH1902 slides, literature, FEM, and website deployment.

- The two MECH1902 roles were synthesized into one reusable **teaching practice** plus course-specific constraints in `course-prep/AGENTS.md`. Content design and slide production remain distinct stages, but do not yet require separate permanent subagents.
- Literature practices live in `literature/AGENTS.md`, `.cursor/agents/literature.md`, and the scientific-evidence rule.
- FEM owns model behavior and numerical/browser verification. Website owns staging, explicit publication, and live verification.
- Add future audits incrementally. Promote a repeated behavior to the root only when it is useful across categories; otherwise keep it in a folder, scoped rule, or specialist agent.

## Local vs cloud

| Category | Prefer |
| --- | --- |
| Literature, course-prep, chore | Cloud |
| Data analysis | Mixed |
| Writing | Local (+ cloud drafts) |
| Simulation | Local / HPC (+ cloud for scripts) |

## File moves already done

| From | To |
| --- | --- |
| `scientific_plot.py` | `shared/scientific_plot.py` |
| Example plot | `data-analysis/` |

Moving more of your laptop files: copy them into the matching folder and push so Cloud agents can see them. Large raw data stays gitignored.
