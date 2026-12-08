# Auditoría Forense: `SKILL.md` original (Claude) vs. nueva skill `autoprompt` (Google Ecosystem · Gemini 4 Neon)

## Veredicto Ejecutivo

La skill original en Google Drive (`SKILL.md`, ID `1mP_urj6ZDr4yXW3nVGdxxTDB76e4lr996DHLFYavNSc`) **no cumplía tu propósito y tenía fallos críticos de diseño, formato, datos técnicos y sesgo hacia Claude**:

1. **Sabotaje funcional al objetivo principal:** Prohibía explícitamente ejecutar la tarea (`"Not for doing the task directly"`) y carecía por completo de un flujo para limpiar/estructurar dictado por voz ("corriente de la conciencia"). En vez de compilar tu prompt y ejecutarlo, devolvía un ensayo XML de 4 secciones y se detenía.
2. **Frontmatter YAML roto + autopromoción de Claude:** No tenía delimitador de cierre `---`, mezclaba `name:` y `description:` en un encabezado `##` (inválido para el parser de Antigravity) y cerraba la descripción promocionando otra skill de Claude (`"for Claude targets use prompt-architect"`).
3. **Al borde del truncamiento silencioso:** Pesaba **23,531 bytes** (a solo 469 bytes del límite de truncamiento de 24,000 bytes de Antigravity) y tenía una descripción inflada (~594 caracteres) que la volvía primera candidata a expulsión dentro del presupuesto compartido de 20,000 tokens.
4. **Sesgos anti-Google y errores técnicos verificados (diciembre 2026):** Recomendaba **Claude Opus 5.5** como verificador independiente, desincentivaba el uso de **Gemini 4 Hydrogen** contradiciendo la arquitectura oficial de **Antigravity Orchestrator**, dejaba **9 etiquetas `[verify]` sin resolver**, e incluía mitos obsoletos de Gemini 3 (como fijar `temperature = 1.0`, cuando Gemini 4 ignora y depreca `temperature`/`top_p`/`top_k`).

---

## Hallazgos Detallados de la Auditoría

| Categoría | Qué hacía la skill de Claude | Problema real / Evidencia (Docs Google dic. 2026) | Corrección aplicada en `autoprompt` |
| :--- | :--- | :--- | :--- |
| **Propósito central** | `"Not for doing the task directly"`; entregaba 4 bloques XML y paraba. | Contradice el flujo **Voz → Prompt estructurado → Ejecutar**. | **Modo A (Default): Compile & Execute** (limpia voz, muestra prompt compacto y ejecuta de inmediato). **Modo B: Architect Only** solo cuando lo pides explícitamente. |
| **Dictado por voz** | Inexistente. | No limpiaba muletillas, autocorrecciones a mitad de frase, Spanglish ni errores fonéticos de transcripción (ej. "Google Neon"). | Pipeline dedicado **Step 1 — Ingest & Denoise** (last-intent-wins, normalización contra repo/Drive, resolución de contexto implícito). |
| **Frontmatter YAML** | `## name: ... description: "..."` sin `---` de cierre; 594 chars; mencionaba `prompt-architect` de Claude. | Antigravity no parsea correctamente el manifiesto; la descripción gigante consume el presupuesto de 20K tokens. | YAML válido (`name: autoprompt`), descripción concisa con triggers positivos/negativos, cero referencias a Claude. |
| **Tamaño y arquitectura** | Monolito de **23,531 bytes** como Google Doc en la raíz de `Skills/`. | A 469 bytes del límite de 24,000 bytes donde Antigravity trunca el cuerpo; Google Docs escapa sintaxis Markdown al exportar. | **Divulgación progresiva:** [`SKILL.md`](file:///home/antigravity/alvaroaubele/skill_repository/.agents/skills/autoprompt/SKILL.md) de **9,971 bytes (126 líneas)** + referencias bajo demanda en `references/` en Markdown plano. |
| **Ecosistema Google vs. Claude** | Tabla de 12 filas comparando con Claude Opus 5.5; recomendaba **Opus 5.5** como verificador; citaba `FrontierCode 2.0` donde Opus 5.5 ganaba por 1.1% omitiendo el **#1 Coding Agent Index (58.6)** de Neon. | Viola el requisito **"100% Google Ecosystem"**, desperdicia contexto en cada turno y sesga contra Neon/Hydrogen. | 100% Google Ecosystem: matriz verificada de **Gemini 4 Neon, Carbon, Hydrogen, Orchestrator** y modelos multimodales (**Gemini Live, Imagen/Nano Banana, Veo**). |
| **Parámetro `temperature`** | `"Leave at 1.0; lower values can loop or degrade reasoning (Gemini 3 guide) [verify for 4]"`. | **Error técnico:** Gemini 4 **ignora** `temperature`, `top_p` y `top_k` y emite headers de deprecación (futuro HTTP 400). | Documentado en [`google-models.md`](file:///home/antigravity/alvaroaubele/skill_repository/.agents/skills/autoprompt/references/google-models.md): omitir siempre parámetros de sampling; usar `thinking_level` y `response_schema`. |
| **Trampa `max_output_tokens`** | Omitida por completo. | En Gemini 4, `max_output_tokens` limita **thinking oculto + salida visible**. Con `high` por defecto, un límite bajo devuelve respuestas vacías `MAX_TOKENS`. | Regla explícita: mantener `max_output_tokens >= 32768` y bajar `thinking_level` en lugar de recortar tokens de salida. |
| **Modelo deprecado / Hydrogen** | Bloqueaba el uso de Hydrogen y no advertía sobre `gemini-4-argon`. | `gemini-4-argon` queda deprecado el 15 dic. 2026 (auto-ruta a Carbon); **Orchestrator (Neon + Hydrogen)** es la arquitectura oficial de Antigravity. | Escalera nativa de Google: `Hydrogen` → `Neon high` → `Neon xhigh` → `Carbon high`, más soporte directo a **Orchestrator**. |
| **Cloud-First / Remote Agents** | Asumía CLI local `agy`, `~/.gemini/antigravity-cli/settings.json` y `workspace: branch`. | En **Antigravity Remote Agents (cloud)**, `workspace: branch`/`share` no están soportados (solo `inherit`), y las skills se descubren desde `.agents/skills/` del repo conectado o `Customizations > Skills`. | Referencia [`antigravity-surfaces.md`](file:///home/antigravity/alvaroaubele/skill_repository/.agents/skills/autoprompt/references/antigravity-surfaces.md) separando claramente Cloud Remote Agents vs. App/CLI local. |
| **Bloque `<operating_doctrine>` (A2A)** | Bloque de ~3,400 bytes que incluía un monólogo adversario anti-rechazos en `A2A` (~1,500 chars) + 9 tags `[verify]`. | Consume presupuesto de razonamiento en cada turno y puede generar fricción innecesaria en Gemini 4. | Destilado a principios de ingeniería nítidos y constructivos (causa raíz, evidencia verificable, tono experto sin sermones ni relleno, entregas paso a paso cuando el usuario debe actuar). |

---

## Qué se construyó y sincronizó

### 1. Repositorio GitHub (`alvaroaubele/skill_repository`, rama `main` — commit `20f133a`)
- [`README.md`](file:///home/antigravity/alvaroaubele/skill_repository/README.md) — Documentación del hub cloud-first de skills y sincronización GitHub ↔ Drive.
- [`AGENTS.md`](file:///home/antigravity/alvaroaubele/skill_repository/AGENTS.md) — Reglas livianas (7 líneas) para mantener futuras skills del repositorio.
- [`.agents/skills/autoprompt/SKILL.md`](file:///home/antigravity/alvaroaubele/skill_repository/.agents/skills/autoprompt/SKILL.md) — Skill principal (126 líneas, 9,971 bytes).
- [`.agents/skills/autoprompt/references/google-models.md`](file:///home/antigravity/alvaroaubele/skill_repository/.agents/skills/autoprompt/references/google-models.md) — Especificaciones verificadas de la familia Gemini 4 y modelos multimodales de Google.
- [`.agents/skills/autoprompt/references/antigravity-surfaces.md`](file:///home/antigravity/alvaroaubele/skill_repository/.agents/skills/autoprompt/references/antigravity-surfaces.md) — Mecánica de Remote Agents (cloud), Desktop App, `agy` CLI, presupuestos y delegación.

### 2. Google Drive (`Skills/autoprompt/`)
Espejo en Markdown plano (`text/markdown`) dentro de tu carpeta `Skills/`:
- Carpeta `autoprompt/` (ID: `1tOX_v7sV77cGMMrOJwuHuHfrU2LGJd-y`)
  - `SKILL.md` (ID: `10QSw8e-wPpJ0LQyeVN_qzQRwww365Tti`)
  - `references/google-models.md` (ID: `1jZL9toeqa59t0aoCNpvXUS21QHNXAel5`)
  - `references/antigravity-surfaces.md` (ID: `1bW8nSHD2dTBdrR67OAOTYTQLKbseJ0VY`)

> [!NOTE]
> El Google Doc original `SKILL.md` (ID `1mP_urj6ZDr4yXW3nVGdxxTDB76e4lr996DHLFYavNSc`) se mantuvo **intacto** como respaldo para no ejecutar borrados irreversibles sin tu confirmación.

### 3. Antigravity Personal Skills
La skill `autoprompt` quedó registrada y verificada directamente en Antigravity (con sus dos archivos en `references/`), lista para invocarse vía `/autoprompt` o automáticamente al dictar prompts no estructurados.
