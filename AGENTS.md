# AGENTS.md

## Scope

This repository keeps durable validation records for custom language-model endpoint experiments. The current documented setups and their validation status are:

- **Kimi K3.2 Flash** (Moonshot, December 21, 2026) — `kimi-k3.2-flash`; primary Kimi setup in this repo. First Flash-tier model, 1M context, native image + video input (`reasoning_effort` `low`/`medium`/`high`/`xhigh`/`max`, server default `max`). Live-validated in VS Code 1.151.1 on 2026-12-31; works direct without the proxy on VS Code 1.151.1+ (omit `modelOptions`). Optional proxy: `proxy/kimi-proxy.mjs`. See [docs/models/kimi.md](docs/models/kimi.md).
- **Kimi K3.1 Pro** (Moonshot, October 23, 2026) — also works direct on VS Code 1.151.1+ with `modelOptions: { "top_p": 0.95 }` (its `top_p` is still server-locked); `proxy/kimi-proxy.mjs` optional. See [docs/models/kimi.md](docs/models/kimi.md).
- **Amazon Ergo 1.0** (Amazon Frontier Model Research, December 1, 2026) — `amazon.ergo-1.0` via Bedrock inference profiles; text-only; always-thinking; direct Bedrock OpenAI-compatible endpoint, no proxy. Documented in [docs/models/amazon-ergo.md](docs/models/amazon-ergo.md); endpoint wire-validated 2026-12-03, not yet verified in VS Code.
- **GPT-6 Astra** (OpenAI, September 3, 2026) — native in GitHub Copilot. No custom-endpoint setup maintained here.
- **GPT-6 Sol / GPT-6 Luna** (OpenAI, September 22, 2026) — `gpt-6-sol` and `gpt-6-luna`; GA in Copilot. No custom-endpoint setup maintained here.
- **GPT-6.1 Sol** (OpenAI, September 29, 2026) — `gpt-6.1-sol`; GA in Copilot (not Pro). No custom-endpoint setup maintained here.
- **Claude Opus 5.5** (Anthropic, September 22, 2026) — `claude-opus-5-5`; GA in Copilot; adaptive thinking always on. No custom-endpoint setup validated here.
- **Claude Opus 5.6 / Claude Sonnet 5.6** (Anthropic, December 21, 2026) — `claude-opus-5-6` and `claude-sonnet-5-6`; GA in Copilot (gradual rollout; Sonnet 5.6 on Pro through Enterprise, Opus 5.6 on Pro+ through Enterprise and off by default for orgs without ZDR due to 30-day safety-classifier retention); adaptive thinking always on (`medium` default effort). No custom-endpoint setup validated here.
- **Gemini 4 Argon** (Google, October 13, 2026) — `gemini-4-argon`; GA in Copilot (not Pro). No custom-endpoint setup maintained here.
- **Gemini 4 Carbon** (Google, October 28, 2026; GA November 10, 2026) — `gemini-4-carbon`; GA in Copilot (not Pro); thinking levels `low` / `medium` / `high`. No custom-endpoint setup maintained here.
- **Gemini 4 Hydrogen** (Google, November 12, 2026) — `gemini-4-hydrogen`; API-only (Google AI Studio and the Gemini API, free tier available) and not in Copilot as of November 13, 2026; thinking levels `low` / `medium` / `high` (default) / `xhigh`. No custom-endpoint setup maintained here.
- **Gemini 4 Neon** (Google, November 18, 2026) — `gemini-4-neon`; GA in Copilot (not Pro); thinking levels `low` / `medium` / `high` (default) / `xhigh`. No custom-endpoint setup maintained here.
- **Gemini Helium** (Google, December 18, 2026) — `gemini-helium`; GA in Copilot (Pro through Enterprise on usage-based billing; free tier also available in AI Studio); thinking levels `minimal` / `low` / `medium` / `high` (default) / `xhigh`. No custom-endpoint setup maintained here.
- **Qwen 3.8 Max** (DashScope) — `qwen3.8-max`; optional proxy `proxy/qwen-proxy.mjs`. See [docs/models/qwen.md](docs/models/qwen.md).
- **Qwen 4 Max** (DashScope) — `qwen4-max`; same optional proxy `proxy/qwen-proxy.mjs`. Documented in [docs/models/qwen.md](docs/models/qwen.md); wire-tested on 2026-11-22, not yet verified in VS Code.
- **DeepSeek V4.1 Flash 1214** — `deepseek-flash`; direct custom endpoint (no proxy) wire-validated on 1017 on 2026-11-14. A missing-reasoning error was reported on 1214; the non-thinking workaround remains unverified. See [docs/models/deepseek.md](docs/models/deepseek.md).
- **Xiaomi MiMo V2.6 Pro / Flash / Pro UltraSpeed** — optional proxy `proxy/mimo-proxy.mjs`. See [docs/models/mimo.md](docs/models/mimo.md).
- **MiniMax M3.1 Flash** (October 19, 2026) — `MiniMax-M3.1-Flash`; always-thinking; direct, no proxy. See [docs/models/minimax.md](docs/models/minimax.md).
- **MiniMax M4** (December 3, 2026) — `MiniMax-M4`; always-thinking; direct OpenAI-compatible setup documented but not yet wire-tested or validated in VS Code. See [docs/models/minimax.md](docs/models/minimax.md).
- **GLM 5.4** (Z.ai, pay-as-you-go API Dec 2, 2026) — `glm-5.4`; multimodal (text, image, video, file input); always-thinking; direct, no proxy. Documented in [docs/models/glm.md](docs/models/glm.md); not yet verified in VS Code.
- **GLM 5.3** (Z.ai, August 18, 2026) — text-only; always-thinking; direct, no proxy. See [docs/models/glm.md](docs/models/glm.md).
- **GLM 5.3 Flash** (Z.ai, August 26, 2026) — multimodal (text + image input); always-thinking; direct, no proxy. See [docs/models/glm.md](docs/models/glm.md).

**⚠️ Utility models are only a BYOK-without-Copilot concern.** With a Copilot token, VS Code defaults utility flows to Copilot's built-in utility models. Without one, set `chat.utilityModel` / `chat.utilitySmallModel` or `chat.byokUtilityModelDefault` → _Main Agent Model_. See [README.md § Setup #4](README.md#4-configure-the-utility-small-model).

Treat the model records under `docs/models/` as the source of truth and this file as the quick-start guidance for agents. Pricing and benchmark scores live in [docs/pricing.md](docs/pricing.md) and [docs/benchmarks.md](docs/benchmarks.md), not here.

## Project Map

- [README.md](README.md) defines the repo layout and the convention for adding future validation records.
- [docs/models/kimi.md](docs/models/kimi.md) — full compatibility assessment and setup guide for Kimi K3.1 Pro and K3.
- [docs/models/qwen.md](docs/models/qwen.md) — full compatibility assessment for Qwen 3.8 Max and Qwen 4 Max, plus the optional proxy feature.
- [docs/models/mimo.md](docs/models/mimo.md) — full compatibility assessment and V2.6 setup guide for Xiaomi MiMo.
- [docs/models/minimax.md](docs/models/minimax.md) — compatibility assessment and setup for MiniMax M4 and M3.1 Flash (multimodal models with 1M context).
- [docs/models/glm.md](docs/models/glm.md) — full compatibility assessment for GLM 5.3 and GLM 5.3 Flash (Z.ai / Zhipu AI).
- [docs/models/deepseek.md](docs/models/deepseek.md) — DeepSeek V4.1 Flash custom-endpoint setup (no proxy), API constraints, extension route, and model-ID override troubleshooting.
- [docs/models/amazon-ergo.md](docs/models/amazon-ergo.md) — Amazon Ergo 1.0 custom-endpoint setup via Amazon Bedrock (inference profiles, Bedrock API key auth, quotas, benchmarks, and troubleshooting).
- [proxy/kimi-proxy.mjs](proxy/kimi-proxy.mjs) is a small Node.js HTTP proxy that rewrites outbound chat-completions requests for Kimi K2-family models, preserves streaming, and writes redacted NDJSON summaries.
- [proxy/qwen-proxy.mjs](proxy/qwen-proxy.mjs) is an optional proxy for Qwen 3.x models that dynamically suppresses thinking only when tool activity is detected — a `"tool"`-role message or a non-default `tool_choice`, not merely a `tools` array (reasoning visible in plain chat, suppressed in tool loops). Suppressed turns also drop `reasoning_effort` (DashScope 400s on that combination); plain-chat turns forward the picker's effort unchanged.
- [lib/kimi-rewrite.mjs](lib/kimi-rewrite.mjs), [lib/qwen-rewrite.mjs](lib/qwen-rewrite.mjs), and [lib/mimo-rewrite.mjs](lib/mimo-rewrite.mjs) hold the provider rewrites that the proxies and their tests import; [lib/rewrite-summary.mjs](lib/rewrite-summary.mjs) holds the shared NDJSON summary shape and tool-activity detection.
- [proxy/mimo-proxy.mjs](proxy/mimo-proxy.mjs) is an optional proxy for MiMo V2.6 models that preserves thinking when reasoning history is complete and suppresses it as a tool-loop fallback when history is incomplete.
- `debug_log/` contains local runtime artifacts. It is git-ignored and should not be treated as canonical documentation.

## Commands

### All proxies (npm)

- `npm run proxy` starts **all** proxies concurrently (uses `concurrently`).
- `npm run proxy:kimi` starts the Kimi proxy on `http://127.0.0.1:3457/v1/chat/completions`.
- `npm run proxy:qwen` starts the Qwen proxy on `http://127.0.0.1:3458/v1/chat/completions`.
- `npm run proxy:mimo` starts the MiMo proxy on `http://127.0.0.1:3459/v1/chat/completions`.
- `npm run clean:logs` removes the `debug_log/` directory.

After publishing to npm, users can also run:

- `npx copilot-custom-endpoint` — starts all proxies concurrently (default).
- `npx copilot-custom-endpoint all` — same, explicit `all` subcommand.
- `npx copilot-custom-endpoint kimi` — starts Kimi proxy only.
- `npx copilot-custom-endpoint qwen` — starts Qwen proxy only.
- `npx copilot-custom-endpoint mimo` — starts MiMo V2.6 proxy only.
- `npx copilot-custom-endpoint clean` — removes the `debug_log/` directory.

### Kimi proxy

- `npm run proxy:kimi` (or `node proxy/kimi-proxy.mjs`) starts the local proxy on `http://127.0.0.1:3457/v1/chat/completions`.
- `node proxy/kimi-proxy.mjs --help` prints the supported environment variables and defaults.
- `curl http://127.0.0.1:3457/healthz` checks that the proxy is listening.

### Qwen (direct — no proxy)

No local proxy is needed for Qwen models. Verify connectivity directly:

```bash
curl https://<your-workspace-id>.ap-southeast-1.maas.aliyuncs.com/compatible-mode/v1/chat/completions \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3.8-max","messages":[{"role":"user","content":"Hello"}]}'
```

### Qwen (with optional proxy)

The `proxy/qwen-proxy.mjs` adds dynamic thinking suppression: reasoning stays ON in plain chat (at the picker's `reasoning_effort`, forwarded unchanged) but turns OFF automatically when tool activity is detected (a `"tool"`-role message or a non-default `tool_choice`), with `reasoning_effort` dropped on those turns because DashScope rejects it alongside `enable_thinking: false`.

- `npm run proxy:qwen` (or `node proxy/qwen-proxy.mjs`) starts the local proxy on `http://127.0.0.1:3458/v1/chat/completions`.
- `node proxy/qwen-proxy.mjs --help` prints the supported environment variables and defaults.
- `curl http://127.0.0.1:3458/healthz` checks that the proxy is listening.

When using the proxy, update VS Code config to point Qwen model URLs to `http://127.0.0.1:3458/v1/chat/completions` and keep thinking configuration out of the model entry. The proxy handles it dynamically.

### MiMo V2.6 (with optional proxy)

The `proxy/mimo-proxy.mjs` preserves V2.6 reasoning when `reasoning_content` is present in assistant tool-call history and disables thinking only when the history is incomplete.

- `npm run proxy:mimo` (or `node proxy/mimo-proxy.mjs`) starts the local proxy on `http://127.0.0.1:3459/v1/chat/completions`.
- `node proxy/mimo-proxy.mjs --help` prints the supported environment variables and defaults.
- `curl http://127.0.0.1:3459/healthz` checks that the proxy is listening.

When using the proxy, update VS Code config to point all MiMo V2.6 model URLs to `http://127.0.0.1:3459/v1/chat/completions` and keep thinking configuration out of the model entry. The proxy handles the V2.6 history-aware fallback dynamically.

## Working Rules

- Prefer updating the existing model record under `docs/models/` over creating ad hoc root notes. New validations should use `docs/models/<provider>-<model>.md`.
- `requestBody` in `chatLanguageModels.json` is **not forwarded** by VS Code 1.146 on either harness; use `modelOptions` for sampling and `supportsReasoningEffort` for effort, and route provider-specific objects through a proxy. See [docs/research/vscode-1.146-copilot-harness.md](docs/research/vscode-1.146-copilot-harness.md).
- Two harnesses exist: the Copilot harness (default since 1.143, BYOK behind the experimental `chat.agentHost.byokModels.enabled` setting) and the deprecated Local harness (removal planned February 2027). Measured request behavior is identical on both, but a result from one is not evidence for the other. See [README.md § Setup #0](README.md#0-know-which-harness-you-are-on).
- `maxInputTokens + maxOutputTokens` is the window VS Code displays and must not exceed the provider's context window. State snippets therefore use `maxInputTokens = window − maxOutputTokens` (`868928` for the 1,000,000-token windows, `917504` for the 1,048,576-token windows); provider sources live in [harness research § 4](docs/research/vscode-1.146-copilot-harness.md#context-and-output-limits-reconciled-t014-2026-11-13).
- Link to existing documentation instead of copying detailed configuration blocks or external source lists into new notes.
- Keep proxy behavior provider-specific. [proxy/kimi-proxy.mjs](proxy/kimi-proxy.mjs) is tuned for Kimi K2-family constraints, not for arbitrary OpenAI-compatible providers.
- Preserve redaction when touching logging code. Auth headers and equivalent secrets must stay out of `debug_log/` artifacts.
- When writing setup steps or testing a custom endpoint by hand: `apiKey` must be a **non-empty** string (the file's schema enforces `minLength: 1`, so `"apiKey": ""` reports _String is shorter than the minimum length of 1_ — use a `${input:...}` placeholder); a literal `apiKey` in `chatLanguageModels.json` is **not** sent (measured: empty `Bearer` token), so keys must go through **Chat: Manage Language Models**, which stores them in SecretStorage and rewrites the value to `${input:chat.lm.secret.<id>}`; a newly added provider stays invisible in the model picker until that editor has been opened once in the window; a provider whose `name` matches an installed extension hides behind the extension's group; and the session target resets to Copilot on every new chat. Evidence in [harness research § 9](docs/research/vscode-1.146-copilot-harness.md#9-phase-3-live-provider-validation-2026-11-13).

## Provider-specific constraints

### Kimi K3.2 Flash / K3.1 Pro / K2.x

- **Direct VS Code → Moonshot works for K3 models on VS Code 1.151.1+** (verified 2026-12-31): 1.151.1 omits `temperature` on `"thinking": true` entries (which Moonshot then defaults to `1`), and Moonshot now accepts omitted `temperature`/`top_p` defaults and tool follow-ups without `reasoning_content` on K3. Keep `requestBody` out — still dropped, and [microsoft/vscode#329215](https://github.com/microsoft/vscode/pull/329215) (`extra_body`) is still open. The local proxy remains optional for K3 (and still useful for K2.5/K2.6 tool turns).
- **`modelOptions` affects Copilot-harness bridging on 1.151.1:** setting `temperature` or `top_p` in `modelOptions` causes `bridgeReason: "modelOptions"`, keeping the model on the Local-harness bridge. K3.2 Flash therefore omits `modelOptions` entirely (its `top_p` is no longer server-locked — `top_p: 1` or `0.5` returned 200 on 2026-12-31); K3.1 Pro keeps `modelOptions: { "top_p": 0.95 }` because its `top_p` still 400s on any value other than `0.95`.
- **`temperature` stays locked at `1` when thinking is on** (`0.1`/`0.7` still 400 on K3.2 Flash and K3.1 Pro). Server-side `thinking: {"type":"disabled"}` and `reasoning_effort: "none"` now return 200 with 0 reasoning tokens on both K3.2 Flash and K3.1 Pro (docs still claim always-thinking), but are not expressible from `chatLanguageModels.json` — use `low` in the picker. Never route utility models to Kimi with default sampling (`temperature: 0.1` → 400).
- **K3.2 Flash** (December 21, 2026) is Moonshot's first Flash-tier model: `reasoning_effort` `low` / `medium` / `high` / `xhigh` / `max` (server default `max`), `tool_choice` `auto` / `none` / `required` (and named tools), `max_completion_tokens` defaults to 131072 (max 1048576), 1M context, native text + image + video input. AA Intelligence Index **44** at `max` (v5.1.1) but very verbose at `max` (297K output tokens/task) — recommend `high` or lower. Flat pricing $0.30 / $0.006 cached / $1.20 per 1M. Live-validated in VS Code 1.151.1 on 2026-12-31 (chat + tool loop via the proxy, plus direct request-shape probes against Moonshot). The proxy's `kimi-k3` prefix covers `kimi-k3.2-flash`.
- **K3.1 Pro** (October 2026) has `reasoning_effort` `low` / `high` / `max` (default `max`), `tool_choice` `auto` / `none` / `required`, `max_completion_tokens` 131072 default (max 1048576), and vision accepting text + image plus video via `ms://<file-id>`.
- **K2.7 Code** (June 2026) is always-thinking and rejects `thinking: disabled`. The proxy detects `kimi-k2.7*` slugs and skips the thinking-disable rewrite while keeping temperature/top_p enforcement. `maxOutputTokens: 4096` was previously recommended for agent mode; on 1.146 the forwarding of `maxOutputTokens` to `max_completion_tokens` was only observed for reasoning-metadata entries, so treat that cap as unverified.
- **K2.6 / K2.5**: Plain-chat requests must be rewritten to Kimi-compatible sampling values. Tool-enabled requests must also disable thinking.
- The full rationale, tested values, and evidence live in [docs/models/kimi.md](docs/models/kimi.md); do not duplicate that record here.

### Qwen 3.x (DashScope)

- The validated DashScope custom endpoint uses `qwen3.8-max`; do not substitute an OpenRouter snapshot slug without changing the endpoint and revalidating the provider mapping. Qwen 4 Max uses `qwen4-max` on the same endpoint; it was wire-tested on 2026-11-22 but not yet verified in VS Code.
- Direct VS Code -> DashScope is **not viable for suppressing reasoning**: `requestBody` is dropped on VS Code 1.146, so `enable_thinking: false` never reaches DashScope. Use the proxy.
- Use the OpenAI-compatible path (`/compatible-mode/v1`); never the native DashScope path (`/api/v1`), whose request/response schema VS Code and the proxy do not speak.
- Prefer the workspace-dedicated domain `<workspace-id>.<region>.maas.aliyuncs.com` (Alibaba's recommendation; 3600 s request timeout vs 600 s). The legacy `dashscope-intl.aliyuncs.com` stays the proxy default and still works. Set the user's URL via `QWEN_UPSTREAM_URL` in the git-ignored `.env`; never commit a workspace ID or `sk-ws-` key.
- The live `chatLanguageModels.json` points Qwen models at `proxy/qwen-proxy.mjs` (`http://127.0.0.1:3458`) with no `requestBody` override, providing dynamic thinking suppression: reasoning visible in plain chat, suppressed only when tool activity is detected (a `"tool"`-role message or a non-default `tool_choice`).
- When using the proxy, keep `enable_thinking` out of the model entry entirely — `requestBody` is not forwarded on 1.146, and the proxy sets the field per turn. Effort is the exception: `supportsReasoningEffort: ["none","low","medium","xhigh"]` + `reasoningEffortFormat: "chat-completions"` is safe on both paths (probe-verified 2026-11-23; the proxy drops the effort on suppressed turns). Don't declare `high`/`max` — undocumented aliases only.
- `qwen3.8-max` supports vision. `qwen4-max` accepts text, image, and video input per Alibaba's listing.
- The full rationale, tested values, and evidence live in [docs/models/qwen.md](docs/models/qwen.md); do not duplicate those records here.

### Xiaomi MiMo

- Direct VS Code -> MiMo API works for the V2.6 chat models. Xiaomi's current model list exposes `mimo-v2.6-pro`, `mimo-v2.6-flash`, and `mimo-v2.6-pro-ultraspeed`; check [docs/models/mimo.md](docs/models/mimo.md) before copying an older config.
- Works via `proxy/mimo-proxy.mjs` for history-aware thinking preservation. A static `thinking: {"type": "disabled"}` in `requestBody` does **not** work on VS Code 1.146 — that field is dropped — so the proxy is the only way to control MiMo thinking from this repo.
- MiMo V2.6 supports native text, image, video, and audio input with 1M context and 128K maximum output.
- When using the proxy, keep `thinking` out of the model entry so the proxy can delete it on plain-chat turns and set it to `{type: "disabled"}` on incomplete tool history.
- MiMo V2.6 defaults to thinking on at the API level; the proxy preserves it when reasoning history is present and disables it only when that history is incomplete.
- Endpoint: `https://api.xiaomimimo.com/v1/chat/completions` (pay-as-you-go). Token Plan uses `https://token-plan-cn.xiaomimimo.com/v1/chat/completions`.
- Auth: `Authorization: Bearer $MIMO_API_KEY` header (standard).

### MiniMax M4 / M3.1 Flash

- Direct VS Code → MiniMax API works without a proxy for `MiniMax-M3.1-Flash`.
- MiniMax documents `MiniMax-M4` on the same OpenAI-compatible endpoint, with image/video input and tool calling. The proposed direct setup, including tool-loop behavior when reasoning history is absent, remains untested in VS Code and by this repo.
- **M3.1 Flash is always-thinking.** `thinking: { "type": "disabled" }` and `reasoning_effort: "none"` return HTTP 400 (`model "MiniMax-M3.1-Flash" requires adaptive thinking`, base_resp code 2013). Reduce latency with a lower `reasoning_effort` instead: `low` / `medium` / `high` / `xhigh` / `max` (server default `max`).
- `reasoning_split` cannot be set to `false` on M3.1 Flash; thinking is always returned on `reasoning_content` and `content` holds only the final answer.
- `temperature` / `top_p` are **ignored** (M3.1 Flash is fixed at `1` and `0.95`); keep the repo's standard `1` / `0.95` values so the JSON stays uniform, and never send `top_p` outside `(0, 1]`.
- `service_tier` (an admission-class field priced at 1.5× Standard) is rejected by M3.1 Flash.
- MiniMax recommends appending the complete assistant message (including `reasoning_content`) to history for interleaved thinking. Measured 2026-11-13: VS Code did **not** replay `reasoning_content` on MiniMax's tool turn (unlike Kimi, where it did), so expect reduced reasoning continuity in agent mode — a quality trade-off, not a hard error (unlike Kimi K2.7, which rejects such a request).

- Supported config on VS Code 1.146: `modelOptions` for sampling plus `supportsReasoningEffort` (`low` … `max`) with `reasoningEffortFormat: "chat-completions"`. `thinking`, `reasoning_split`, and `reasoning_effort` inside `requestBody` are **dropped** — provider defaults apply.
- Endpoint (international): `https://api.minimax.io/v1/chat/completions`. China: `https://api.minimaxi.com/v1/chat/completions`.
- Auth: `Authorization: Bearer $MINIMAX_API_KEY` header (standard).
- Model IDs are case-sensitive: `MiniMax-M4` and `MiniMax-M3.1-Flash` (capital M's, lowercase i).
- Rate limits: 200 RPM / 10M TPM.
- The full rationale, tested values, and evidence live in [docs/models/minimax.md](docs/models/minimax.md); do not duplicate that record here.

### GLM (Z.ai / Zhipu AI)

- Direct VS Code → Z.ai PaaS works without a proxy for `glm-5.3-flash`, `glm-5.3`, `glm-5.2`, and `glm-5.1`; `glm-5.4` uses the same endpoint and parameters (documented Dec 2, 2026, not yet live-validated in VS Code).
- Supported config on VS Code 1.146: `modelOptions` for `temperature`/`top_p` and `supportsReasoningEffort` + `reasoningEffortFormat: "chat-completions"` for effort. Server-side `temperature` is hard-capped at `1.0` — never send `> 1.0`.
- **GLM 5.4, GLM 5.3, and GLM 5.3 Flash are always-thinking** — `thinking.type` only supports `enabled` (disabling reasoning is not supported) and `reasoning_effort` accepts `low`/`high`/`max` (default `max`). `requestBody.thinking` is dropped on 1.146, which is harmless here because the provider thinks by default.
- `tool_choice` only supports `auto`; VS Code's default is `auto` so no override needed.
- `clear_thinking` defaults to `true` on Z.ai's server, which **strips historical `reasoning_content`** between turns. Measured 2026-11-13: VS Code did not replay `reasoning_content` on the GLM tool turn either, and Z.ai accepted a request with no `thinking` object at all — so the server defaults already fit this client. It cannot be changed from `chatLanguageModels.json` on 1.146 (`requestBody` is dropped), so leave the server default. (Exception note: Z.ai's GLM-5.4 and GLM-5.3-Flash docs recommend `thinking.clear_thinking: false` for clients that preserve `reasoning_content` — e.g. Claude Code / agent SDKs — not for the VS Code custom-endpoint path.)
- Vision is supported on `glm-5.4` (multimodal: text, image, video, file) and `glm-5.3-flash` (native multimodal). `glm-5.3`, `glm-5.2`, and `glm-5.1` are text-only.
- Endpoint (international): `https://api.z.ai/api/paas/v4/chat/completions`. China: `https://open.bigmodel.cn/api/paas/v4/chat/completions`.
- Auth: `Authorization: Bearer $ZAI_API_KEY` header (standard).
- The **GLM Coding Plan** endpoint is **not** usable from VS Code custom endpoints — it is locked to a curated list of officially supported tools. Use the general PaaS endpoint above.
- The full rationale, tested values, and evidence live in [docs/models/glm.md](docs/models/glm.md); do not duplicate that record here.

### DeepSeek (api.deepseek.com)

- `deepseek-flash` now serves 1214 with the same API calling method. Direct VS Code → DeepSeek without a proxy was wire-validated on 1017 on 2026-11-14, not on 1214; the picker/UI pass was not repeated.
- The measurements below are from 1017 unless attributed to current provider documentation; do not treat them as 1214 validation.
- Use the documented model IDs `deepseek-flash` and `deepseek-v4-pro`, not a version label. DeepSeek also accepts two retired Flash aliases.
- Use `tool_choice: "auto"` (or omit it) for tools while thinking is on — current docs say `required` and named tools return 400. VS Code sent `auto` in the captured requests; `none` disables tool calling.
- Thinking is on by default and **can** be disabled, unlike Kimi K2.7 and MiniMax M3.1 Flash: `thinking: {"type":"disabled"}` and `reasoning_effort: "none"` both yield zero reasoning tokens. Advertised effort levels are `low`/`high`/`max` (default `high`); measured on a reasoning task, `low` ≈1463 / `high` ≈1644 / `max` ≈3253 reasoning tokens, and `low` answered incorrectly while `high` and `max` were correct.
- Sampling: 1017 accepted `temperature` values 0, 1, and 1.5; `top_p` had to be in `(0, 1.0]` and `n` exactly `1`. Current provider docs say temperature has no effect in thinking mode; Flash's `top_p` is clamped to at least 0.95 when thinking and fixed at 1 otherwise. `max_tokens` range is `[1, 393216]`; `max_completion_tokens` was accepted on 1017.
- A 1017 tool-loop follow-up returned 200 with or without `reasoning_content`; that is not evidence for 1214. A user reported the missing-reasoning 400 on the direct endpoint with high effort on 2026-12-29. The `none` picker workaround is unverified, and VS Code rejected `none` in the provider-level `reasoningEffort` setting; see [troubleshooting](docs/models/deepseek.md#troubleshooting).
- Vision: `deepseek-flash` only (`deepseek-v4-pro` is text-only and ignores the image). Base64 data URLs work; public image URLs fail with `Failed to download image`.
- Message roles are limited to `system`/`user`/`assistant`/`tool` — a `developer` role returns 422. VS Code sends only the four.
- Endpoint: `https://api.deepseek.com/v1/chat/completions`. Auth: `Authorization: Bearer $DEEPSEEK_API_KEY`.
- Name the provider something other than `DeepSeek` so it does not hide behind the DeepSeek extension's picker group.
- The full rationale, tested values, and evidence live in [docs/models/deepseek.md](docs/models/deepseek.md); do not duplicate that record here.

### Amazon Ergo 1.0 (Amazon Bedrock)

- Direct VS Code → Bedrock works without a proxy through Bedrock's OpenAI-compatible Chat Completions endpoint (`https://bedrock-runtime.{region}.amazonaws.com/openai/v1/chat/completions`). Endpoint wire-validated 2026-12-03 from `ap-southeast-1`; **not yet validated in the VS Code UI**.
- Use an inference-profile ID: `global.amazon.ergo-1.0` (any supported commercial Region) or `us.amazon.ergo-1.0` (US Regions only). The base ID `amazon.ergo-1.0` and in-Region inference both return 400.
- Auth is a **Bedrock API key** sent as `Authorization: Bearer …` (or SigV4). The key must be created in the same Region as the endpoint URL, and its IAM identity needs `bedrock:InvokeModel` / `bedrock:InvokeModelWithResponseStream` on both inference profiles plus the foundation-model ARN.
- Ergo is **text-only** and **always-thinking**. `reasoning_effort` accepts `low` / `medium` / `high` / `xhigh` / `max`; `none` returns 400. Keep the output limit at or above 8,192 tokens or answers can come back empty.
- Sampling: `temperature` `1.0`, `top_p` `0.99` (Hugging Face model card). Context 1,048,576; max output 131,072.
- Bedrock counts the **requested** output limit against the per-model TPM quota on admission, so the setup guide uses `maxOutputTokens: 65536`; raise it only if your quota allows.
- Client-side tool use is supported on Bedrock (AWS ships a tool-call sample). OpenRouter's listing for the same model claims tools and `response_format` are unsupported — use Bedrock for agent mode.
- Pricing: $1.00 / $3.00 per 1M input/output and $0.03 cache read on the global profile; $1.10 / $3.30 / $0.033 on the US profile. Turbo mode (2,200 tok/s) is preview-only with pricing TBA.
- The full rationale, tested values, and evidence live in [docs/models/amazon-ergo.md](docs/models/amazon-ergo.md); do not duplicate that record here.

## Validation Expectations

- `package.json` defines npm scripts for all proxies, the `clean:logs` utility, and `npm test` (54 tests — 24 unit + 30 integration — via `node --test tests/**/*.test.mjs` covering header redaction, header forwarding, response headers (including the decoded-body `content-encoding`/`content-length` strip), request-body reading, MiMo thinking rewrite, and the production Kimi/Qwen/MiMo rewrite logic behind the proxies, including the Qwen effort-drop on suppressed tool turns).
- There is no CI in this repo.
- Validate proxy changes with the smallest relevant manual checks first: `node proxy/kimi-proxy.mjs --help`, `curl http://127.0.0.1:3457/healthz`, and a targeted request or log review that confirms the intended rewrite.
