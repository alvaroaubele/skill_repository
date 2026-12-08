# Repository Rules — Antigravity Skills Hub

- **Ecosystem:** All skills in this repository are native to **Google Antigravity** and the **Google Ecosystem** (Gemini 4 Neon / Carbon / Hydrogen / Orchestrator, Google Workspace CLIs, GitHub). Do not introduce Claude/OpenAI-specific instructions or route to non-Google models unless explicitly requested.
- **Directory layout:** Store every skill at `.agents/skills/<skill-name>/SKILL.md` with optional `references/`, `scripts/`, and `assets/` subdirectories so Antigravity Remote Agents auto-discover them.
- **Frontmatter & budgets:** Every `SKILL.md` must have valid YAML frontmatter (`---` ... `---`) with lowercase hyphenated `name` and a concise `description` (positive + negative triggers). Keep `SKILL.md` body under 16 KB (< 500 lines); place detailed specs in `references/`.
- **Gemini 4 hygiene:** State each rule once without conflicts; omit deprecated sampling parameters (`temperature`, `top_p`, `top_k`) and invalid `thinking_budget`/`minimal` settings; keep `max_output_tokens >= 32768` in API examples; never commit unresolved `[verify]` tags.
- **Cloud-first sync:** Remote Agent sandboxes only support `workspace: inherit` for subagents. When adding or updating a skill, keep `.agents/skills/<skill-name>/` in GitHub aligned with `Skills/<skill-name>/` in Google Drive.
