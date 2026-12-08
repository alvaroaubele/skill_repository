# Skills Hub — Historical Changelog

Chronological log of skill additions, audits, revisions, and archival events across GitHub (`alvaroaubele/skill_repository`) and Google Drive (`Skills/`).

## 2026-12-08

### Added & Restructured
- **3-Zone Architecture established** across GitHub and Google Drive (`Skills/`):
  - Pure production skills: `.agents/skills/` (GitHub) ↔ `Skills/active/` (Drive).
  - Backups & deprecated files: `_archive/` (GitHub) ↔ `Skills/_archive/` (Drive).
  - Historical records & audits: `_history/` (GitHub) ↔ `Skills/_history/` (Drive).
- **`autoprompt` v1.1** (`.agents/skills/autoprompt/SKILL.md`):
  - Rebuilt natively for **Gemini 4 Neon** and the Google Ecosystem (with on-demand references `google-models.md` and `antigravity-surfaces.md`).
  - Configured **Compile & Execute — Silent** as default (compiles internally, executes immediately, returns synthesized output; shows compiled prompt only on explicit request or in Architect-Only mode).
  - Tested live via `/autoprompt`.

### Archived
- **`2026-12-08_claude-original-autoprompt`**: Archived the original Claude-authored `SKILL.md` Google Doc (Drive ID `1mP_urj6ZDr4yXW3nVGdxxTDB76e4lr996DHLFYavNSc`) and its raw text backup into `_archive/2026-12-08_claude-original-autoprompt/`. Full forensic findings recorded in `_history/2026-12-08_autoprompt-audit.md`.
