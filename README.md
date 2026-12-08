# Antigravity Skills Repository (Google Ecosystem · Cloud-First)

Canonical GitHub repository for reusable **Google Antigravity** Agent Skills, synchronized with the Google Drive `Skills/` folder under a clean **3-zone architecture** that separates pure production skills from backups and historical logs.

## 3-Zone Folder Architecture

| Zone | GitHub Path | Google Drive Path | Purpose |
| :--- | :--- | :--- | :--- |
| **Pure Skills** | `.agents/skills/<name>/` | `Skills/active/<name>/` | Production-ready skills only. Auto-discovered by Antigravity Remote Agents from GitHub and clean for direct lookup in Drive. |
| **Backups & Legacy** | `_archive/<YYYY-MM-DD>_<slug>/` | `Skills/_archive/<YYYY-MM-DD>_<slug>/` | Original drafts, deprecated skills, and point-in-time backups. Isolated so Antigravity never loads stale skills. |
| **Historical Records** | `_history/` | `Skills/_history/` | `CHANGELOG.md`, forensic audits, migration notes, and decision records over time. |

```text
alvaroaubele/skill_repository/           Google Drive: Skills/
├── .agents/skills/                      ├── active/
│   └── autoprompt/                      │   └── autoprompt/
│       ├── SKILL.md                     │       ├── SKILL.md
│       └── references/                  │       └── references/
├── _archive/                            ├── _archive/
│   └── 2026-12-08_claude-original-*/    │   └── 2026-12-08_claude-original-*/
└── _history/                            └── _history/
    ├── CHANGELOG.md                         ├── CHANGELOG.md
    └── 2026-12-08_autoprompt-audit.md       └── 2026-12-08_autoprompt-audit.md
```

## Available Pure Skills

| Skill | Command | Purpose |
| :--- | :--- | :--- |
| [`autoprompt`](.agents/skills/autoprompt/SKILL.md) | `/autoprompt` | Cleans and compiles raw voice-dictated / stream-of-consciousness input internally for **Gemini 4 Neon** (and all Google models), then executes silently and delivers a synthesized result. Supports prompt-only architect mode on request. |

## Authoring Standards

1. **Google Ecosystem & Cloud-First:** native to Gemini 4 (`Neon`, `Carbon`, `Hydrogen`, `Orchestrator`), Antigravity Remote Agents, and Google Workspace CLIs.
2. **Progressive Disclosure:** keep `SKILL.md` under 16 KB (< 500 lines) with a concise YAML `description`; place detailed specs in `references/`.
3. **Clean Separation:** never mix backups or logs into `.agents/skills/` or `Skills/active/`. Log material changes in `_history/CHANGELOG.md`.
