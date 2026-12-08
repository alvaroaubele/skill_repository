# Google Antigravity Surfaces, Customizations & Cloud-First Mechanics

Load this reference when authoring Antigravity skills, rules, custom subagents, slash-command workflows, headless runs, or cloud-first Google Ecosystem automations.

---

## 1. Cloud-First Remote Agents (Primary Surface)

Antigravity Remote Agents run in a Google-managed Linux cloud VM with attached GitHub repositories and Google Workspace OAuth plugins.

### Automatic Customization Loading
- **Rules:** `AGENTS.md`, `GEMINI.md`, and `.agents/rules/*.md` committed in attached GitHub repositories load automatically in every remote conversation.
- **Repository Skills:** `.agents/skills/<skill-name>/SKILL.md` committed in attached GitHub repositories load automatically.
- **Personal Skills:** uploaded via **Customizations > Skills** (each folder contains `SKILL.md` plus optional `references/`, `scripts/`, `assets/`; max 2 MiB and 100 files per skill) and persist across all cloud conversations.
- **Connected Google Ecosystem CLIs:** `/opt/antigravity/bin` provides pre-authenticated CLIs (`gdrive`, `gdocs`, `gsheets`, `gslides`, `gcalendar`, `gmail`, `github`/`gh`) when their plugins are connected.

### Cloud Remote Agent Constraints
- **Subagent workspace mode:** always use `workspace: inherit`. Branched (`branch`) and shared (`share`) git worktree modes are **not supported** in remote sandboxes — coordinate parallel writers via disjoint file ownership instead.
- **Previews & web UIs:** never instruct the user to open `localhost:<PORT>` on their local machine (servers run inside the remote VM). Prefer self-contained `.html` artifacts (via `generative_ui`) or start long-running servers with `IsDaemon: true` and bookmark `http://localhost:<PORT>` in a `.url.json` artifact for the Preview pane.
- **Browser subagent:** runs without interactive user login/2FA/CAPTCHA takeover in remote sessions; use official OAuth plugins or API credentials for authenticated services.
- **Unavailable in CLI `--remote-agent`:** `--print`, `/fork`, `/rewind`, `/diff`, `/btw`, `/codesearch`, CLI `/voice`, and local-only MCP servers/skills.

---

## 2. Desktop App & Antigravity CLI (`agy`)

- **Voice input:**
  - Dictation into prompt box: `/voice dictate`, `/record`, or `F5` (streams live transcript for review/editing before submit).
  - Two-way spoken conversation: `/voice live` or `F6`.
- **Effort control:**
  - Interactive: App model picker or `/effort <level>` (persists as default; mid-run changes apply after the current turn).
  - Headless one-shot: `agy -p "<prompt>" --model gemini-4-neon --effort high --mode auto --output-format json --print-timeout 90m`.
  - **Headless soft-deny guard:** unobtainable interactive approvals in `-p` mode are soft-denied with **exit code 0** and a stderr notice. Pre-approve required tools via `permissions.allow` in `~/.gemini/antigravity-cli/settings.json` and grep stderr for soft-deny notices in CI/harnesses. Never use `--dangerously-skip-permissions` on unattended runs.
- **Local subagent workspaces:** `inherit`, `branch` (isolated git worktree), or `share`. Always land/merge changes from `branch`/`share` workers before killing them (killing deletes the isolated workspace).
- **Context hygiene:** use `/compact <next-step>` between milestones in long sessions, and write a structured `handoff.md` (goal, verified decisions, exact file paths, failing tests) at major phase transitions or when moving to a fresh session.

---

## 3. What Goes Where (Budgets & Limits)

| Artifact | Location | Loading & Budget | Authoring Rule |
| :--- | :--- | :--- | :--- |
| **Always-on rules** | `AGENTS.md`, `GEMINI.md`, or `.agents/rules/*.md` (`always_on`) | Loaded every turn; **20,000-token** aggregate rules budget; **24,000-byte** per-file limit | Keep ultra-lean (1 screen for global; only repo gotchas code cannot show). Never store append-only logs here. |
| **Situational rules** | `.agents/rules/*.md` with `trigger: model_decision` (+ `description`) or `glob` | Loaded only when trigger matches; invalid/missing frontmatter is silently ignored | Use for domain-specific rules, lessons (`lessons-*.md`), or path-scoped conventions. |
| **Agent Skills** | `.agents/skills/<name>/SKILL.md` (repo) or Customizations > Skills (cloud) | Progressive disclosure: `name` + `description` share a **20,000-token** customization budget (with subagents, workflows, MCP) — largest evicted first. Body truncates at **24,000 bytes** when preloaded. | Keep `description` crisp (include positive & negative triggers). Keep `SKILL.md` body < 500 lines / < 16 KB. Offload long docs to `references/` and repeatable commands to `scripts/`. |
| **Custom subagents** | `.agents/agents/<name>.md` or `~/.gemini/config/agents/<name>.md` | Frontmatter: `name`, `description`, `tools`, `model` (`inherit`/`flash`/`pro`), `commandExecutionPolicy` (`off`/`auto`/`eager`/`sandbox`), `skills`, `mcpServers`, `plugins` | Verify exact tool names (a misspelled tool name can hang a subagent). Keep judgment-bearing workers on `inherit` under a Neon `high` lead. |
| **Discovery manifests** | `.agents/skills.json`, `rules.json`, `agents.json`, `plugins.json` | Extends discovery to nested or non-standard paths | Use when organizing nested skill packs without breaking standard discovery. |
| **Turn prompt** | User message | Active turn only | Goal, target paths, acceptance criteria, runnable check, and `/goal` or delegation plan. |

---

## 4. Antigravity Slash Commands & Multi-Agent Topologies

- **`/plan`** — Build and review a step-by-step implementation plan before editing.
- **`/grill-me`** — Interactive design interview to resolve architectural decisions upfront.
- **`/goal <objective>`** — Autonomous loop that verifies deliverables against real output after each stop attempt. **Always include an explicit bound** (turn limit or wall-clock time) in the objective, plus `--print-timeout` if headless.
- **`/swarm`** — Parallel workers on a shared board for broad, independent tracks (coordinator orchestrates; include an independent verifier).
- **`/boost`** — Deep adversarial reasoning rounds for hard root causes, race conditions, or coupled refactors.
- **`/teamwork`** — Multi-day projects with milestone gates and sentinel coordination.
- **`/run-workflow`** — Python-scripted fan-out across dozens/hundreds of units with schema-enforced returns (each unit must catch and return its own failure as data so `parallel()` doesn't cancel siblings).
- **`/learn`** — Turn a session fix or workflow lesson into a clean rule or skill.
- **Built-in subagents (`invoke_subagent`):** `self` (full tools), `research` (read-only codebase/docs survey), `browser` (headless visual/interactive web testing, default `flash` model).

### Self-Contained Worker Brief Template

Workers start fresh without parent conversation history. Always provide:

```xml
<shared_inputs>Shared context identical across sibling workers.</shared_inputs>
<task>One concrete action-verb objective at the root problem.</task>
<context>Exact file paths, Drive IDs, prior decisions, today's date.</context>
<boundaries>Files/resources owned; sibling-owned files left untouched; no extra subagents.</boundaries>
<check>Runnable command(s) or acceptance criteria that prove completion.</check>
<return>Structured findings with evidence (path:line, command + exit code, URL/ID). Start line 1 with: "done", "partial: <open>", or "blocked: <why>".</return>
```

---

## 5. Permissions, Hooks & Safety

- **Permission precedence:** `Deny > Ask > Allow` over file, command, URL, and MCP actions.
- **Lifecycle hooks:** `.agents/hooks.json` (`PreToolUse`, `PostToolUse`) enforce deterministic guardrails (e.g., blocking `rm -rf`, `--no-verify`, or `.git/` writes) outside prompt instructions.
- **Cloud-first sync pattern:** store pure production skills in GitHub (`.agents/skills/<name>/`) for automatic Antigravity discovery, and mirror them into Google Drive under `Skills/active/<name>/`. Keep backups/deprecated originals in `_archive/` and changelogs/audits in `_history/` on both sides so active skills stay clean.
