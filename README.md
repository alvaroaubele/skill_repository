# Antigravity Skills Repository (Google Ecosystem · Cloud-First)

Canonical GitHub repository for reusable **Google Antigravity** Agent Skills, mirrored with the Google Drive `Skills/` folder for cloud-first workflows across the Google Ecosystem.

## How Antigravity Loads Skills from This Repo

Following the [Open Agent Skills standard](https://antigravity.google/docs/skills/), every skill lives in its own folder under `.agents/skills/<skill-name>/`:

```text
.agents/
└── skills/
    └── autoprompt/
        ├── SKILL.md
        └── references/
            ├── google-models.md
            └── antigravity-surfaces.md
```

- **Attached GitHub Projects (Cloud Remote Agents):** attach `alvaroaubele/skill_repository` to any Antigravity project and all skills under `.agents/skills/` load automatically.
- **Google Workspace / Drive-Only Projects:** mirror each skill folder inside the shared Google Drive `Skills/` folder (`Skills/<skill-name>/`).
- **Personal Account-Wide Skills:** upload any skill directory from `.agents/skills/<skill-name>/` under **Customizations > Skills** in Antigravity so it is available in every conversation without attaching this repo.

## Available Skills

| Skill | Command | Purpose |
| :--- | :--- | :--- |
| [`autoprompt`](.agents/skills/autoprompt/SKILL.md) | `/autoprompt` | Cleans and structures raw voice-dictated / stream-of-consciousness prompts for **Gemini 4 Neon** (and all Google models), then immediately executes them. Supports prompt-only architect mode on request. |

## Authoring Standards

1. **Google Ecosystem & Cloud-First:** design for Gemini 4 (`Neon`, `Carbon`, `Hydrogen`, `Orchestrator`), Google Antigravity Remote Agents, and Google Workspace plugins (`gdrive`, `gdocs`, `gsheets`, `gslides`, `gcalendar`, `gmail`, `github`).
2. **Progressive Disclosure:** keep `SKILL.md` concise (< 500 lines / < 16 KB, well below Antigravity's 24 KB truncation limit) with a crisp YAML `description` to stay lean inside the 20,000-token customization budget. Put long tables and model/API specs in `references/`.
3. **Zero Stale Placeholders:** no `[verify]` markers, no non-Google model promotions, and no deprecated Gemini API parameters (`temperature`, `top_p`, `top_k`, `thinking_budget`).
