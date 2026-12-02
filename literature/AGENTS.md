# literature/

Paper digests, reading lists, structured notes.

- **Agent:** `.cursor/agents/literature.md`
- **Prefer:** Cloud (async digests → markdown PR)
- Cite sources; one topic per run

## Evidence workflow

For literature reviews, mechanism discussions, related work, and citation-backed scientific claims:

1. Query the local lab knowledge base first when running on the user's Mac.
2. Always search current external literature afterward; local coverage is a starting point, not a stopping point.
3. Label sources **In library** or **Not in library** when the distinction is useful.
4. Compare agreement, disagreement, and gaps between the curated library and external evidence.
5. Never invent citations or treat an inaccessible source as verified. Mark inaccessible evidence **Not verified**.

Cloud agents cannot access the laptop-only Zotero service or OneDrive database. State that limitation and continue with reputable external sources rather than implying that the local search was performed.

Local KB command:

```bash
python3 "/Users/qingchen/Library/CloudStorage/OneDrive-HKUST/Projects/Proposal agent/zotero_kb/scripts/ask_kb.py" "SEARCH TERMS" -n 8
```

Reports use `literature/review/reports/<descriptive_topic>_review.md`.

## Math in markdown

Use GitHub-friendly delimiters so equations render on GitHub and in most previews:

- **Inline:** dollar-backtick form `$`...`$` (open with `$` then backtick, close with backtick then `$`).
  Example source: `` $`D_s`$ `` renders as inline math for D_s.
  Do **not** use plain `$...$` — GitHub treats `_` inside it as italics.
  Do **not** use `\(...\)`.
- **Display:** `$$...$$` on their own lines (not `\[...\]`).

See `.cursor/rules/quality/markdown-math.mdc`.
