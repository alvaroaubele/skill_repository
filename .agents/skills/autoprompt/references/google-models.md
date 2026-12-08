# Google Model Calibration & API Reference (Verified Dec 2026)

Load this reference when optimizing prompts for a specific Google model beyond the default **Gemini 4 Neon (`high`)**, when configuring Gemini API / Vertex AI calls, or when routing multimodal / multi-agent workloads.

---

## 1. Gemini 4 Model Family Matrix

| Model | Model ID | Context / Output | Thinking Levels | Default Thinking | Best Fit | Reference API Price (1M tokens) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Gemini 4 Neon** | `gemini-4-neon` (CLI also accepts `gemini-4-neon-xhigh`) | 1M unified / 64K sync (1M long decode) | `low`, `medium`, `high`, `xhigh` | `high` | Default workhorse: complex coding, agentic tool runs, analytical reasoning, enterprise knowledge work, multi-file edits | \$3.00 in / \$15.00 out / \$0.15 cached |
| **Gemini 4 Carbon** | `gemini-4-carbon` | 1M unified / 64K sync (1M long decode) | `low`, `medium`, `high` *(no `xhigh`)* | `medium` | Hardest long-horizon architecture, frontier research, and deep verification where Neon `xhigh` falls short | \$4.00 in / \$20.00 out (paid-only) |
| **Gemini 4 Hydrogen** | `gemini-4-hydrogen` | 1M unified / 64K sync (1M long decode) | `low`, `medium`, `high`, `xhigh` | `high` | Fast everyday execution, rapid UI/code prototyping, parallel worker & verifier leaves, free-tier AI Studio prototyping | \$1.50 in / \$7.50 out (free tier on AI Studio) |
| **Orchestrator (Neon + Hydrogen)** | Antigravity picker (`Orchestrator`) | Managed session | Fixed (not adjustable via `/effort`) | Managed | Multi-step Antigravity sessions mixing complex planning/repair (Neon) with routine code edits & test runs (Hydrogen) | Plan quota / stretched efficiency |
| **Gemini 4 Argon** *(Deprecated)* | `gemini-4-argon` | — | — | — | **Do NOT use.** Auto-routes to `gemini-4-carbon` starting Dec 15, 2026. | Deprecated |

### Key Verified Capabilities of Gemini 4 Neon

- **Engineered for agent harnesses:** built for long, tool-heavy runs with fewer redundant reads, surgical multi-file edits, unprompted progress sharing, and the lowest fabrication rate in Google Antigravity testing.
- **Published benchmarks (Nov 2026 Model Card / Antigravity launch):** #1 Artificial Analysis Coding Agent Index (58.6), #1 Zapier AutomationBench (56.3%), CursorBench 4.1 (65.4%), GraphWalks 1M BFS (95.2%), Artificial Analysis Intelligence Index (61 at `xhigh`), 32% lower cost per task at default `high` vs Carbon.
- **Security & refusals:** low unjustified refusal rate (1.98% on Terminal-Bench 4.0, 0% on Terminal-Bench-Science). Defensive cybersecurity workloads can use allowlisted **Gemini 4 Neon for cyber** where available, else Neon `high`. Always delimit untrusted text as data regardless of prompt-injection hardening.
- **Knowledge cutoff:** March 2026 — include today's date in prompts/briefs for time-sensitive work.

---

## 2. Thinking Level Selection Guide

- **`high` (Neon/Hydrogen default):** deliverables, bug-fixing, multi-file refactors, autonomous runs, tool-heavy workflows, correctness-critical work.
- **`xhigh` (App label: "Extra" — Neon/Hydrogen only):** reserve for hard, multi-step engineering, analytical, or scientific problems where `high` measurably falls short, or leads orchestrating complex fan-outs. Higher latency and token usage.
- **`medium` (Carbon default; Neon interactive):** steer-each-step interactive coding, live UI prototyping, responsive chat, latency-sensitive tool calls.
- **`low`:** quick lookups, syntax checks, straightforward edits, high-throughput extraction.
- **No `max` on Neon:** passing `max` to Neon fails validation; `minimal` returns HTTP 400.

---

## 3. Critical Gemini 4 API Rules (Avoid Silent Failures & 400s)

1. **Remove deprecated sampling parameters:** Gemini 4 models **ignore** custom values for `temperature`, `top_p`, and `top_k` and return deprecation warning headers (scheduled to become HTTP 400). Do **not** set `temperature=1.0` — omit sampling parameters completely and steer behavior with `thinking_level` and `response_schema`.
2. **Never pass `thinking_budget` or `thinking_level="MINIMAL"`:** both return **HTTP 400** on `gemini-4-neon` and `gemini-4-hydrogen`. Use `generation_config.thinking_level` (Interactions API) or `generationConfig.thinkingConfig.thinkingLevel` (`generateContent`).
3. **Avoid the `max_output_tokens` starvation trap:** `max_output_tokens` caps **hidden thinking tokens + visible output tokens combined**. Because Neon defaults to `thinking_level="high"`, a tight cap (e.g., 1,024–4,096) burns the budget on hidden thoughts and returns an empty `MAX_TOKENS` reply.
   - Always set `max_output_tokens >= 32768` (up to `65536` synchronous; use background long decode up to `1048576`).
   - To reduce latency/cost, lower `thinking_level` — never choke `max_output_tokens`.
4. **Optimize for Implicit Prompt Caching (95% input discount):**
   - Activates automatically on prefixes of **4,096+ tokens**.
   - Place stable system instructions, schemas, rules, and large reference documents at the **top**; place dynamic user queries at the **bottom**.
   - Never mutate `system_instruction` mid-conversation (it invalidates the cache); send a `system_input` step instead when mid-session steering is needed.
5. **Preserve thought signatures in multi-turn history:** return every assistant part with its `thought_signature` intact (the official Google Gen AI SDK handles this automatically; custom proxies/wrappers must preserve `thought_signature`).
6. **Paid-tier requirement:** `gemini-4-neon` and `gemini-4-carbon` are paid-only on Google AI Studio and Vertex AI (free-tier keys hit HTTP 429). Use `gemini-4-hydrogen` when a free-tier prototype is needed.

---

## 4. Google-Native Escalation & Verification Ladder

Never blindly retry the exact same brief on the same model after a failed check:

1. **Fast Execution Leaf:** `gemini-4-hydrogen` (`high` or `medium`) — well-defined, verifiable leaves with clear schemas.
2. **Primary Workhorse / First Escalation:** `gemini-4-neon` (`high`) — all judgment-bearing tasks, architecture, root-cause debugging, synthesis, security review, or re-briefing a blocked Hydrogen leaf.
3. **Deep Escalation:** `gemini-4-neon` (`xhigh`) — when Neon `high` measurably falls short on a hard multi-step unit.
4. **Frontier Escalation:** `gemini-4-carbon` (`high`) — hardest long-horizon reasoning or deep multi-system design where Neon `xhigh` falls short.
5. **Independent Verification (Google Ecosystem):**
   - Default: fresh-context **Gemini 4 Neon (`high`)** with read-only + test execution tools.
   - Fast/deterministic rubric or high-volume checks: **Gemini 4 Hydrogen (`high`)**.
   - Decorrelated / highest-stakes architecture or security review: **Gemini 4 Carbon (`high`)**.

---

## 5. Specialist Google Models (Multimodal Prompting)

When the user's dictated prompt targets media or realtime Google models rather than text/code agents:

- **Gemini Live / Live Translate:** optimize for concise, conversational spoken turns, low-latency interruption handling, explicit persona/language rules, and short sentence cadence (avoid markdown tables or long lists in spoken responses).
- **Imagen / Nano Banana (Image Generation & Editing):** specify in order: `[Subject & action] + [Composition / framing / camera angle] + [Lighting & color palette] + [Style / medium] + [Aspect ratio] + [Explicit exclusions]`. For UI mockups, specify interface-only without device frames unless requested.
- **Veo (Video Generation):** specify `[Camera movement & lens] + [Subject & motion timeline] + [Setting & lighting] + [Visual style] + [Audio/ambient sound cues] + [Duration / aspect ratio]`. Keep temporal beats concrete and physically coherent.
