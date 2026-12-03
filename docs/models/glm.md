# GLM (Z.ai / Zhipu AI) — VS Code Custom Endpoint Setup Guide

> **TL;DR — Recommended: Direct (no proxy).** GLM works directly with VS Code's custom-endpoint provider — **no proxy needed**. The API is OpenAI Chat Completions compatible at `https://api.z.ai/api/paas/v4/chat/completions`, and Z.ai's default `thinking.clear_thinking: true` quietly strips `reasoning_content` from prior turns, which makes multi-turn tool loops stable even when VS Code doesn't preserve reasoning blocks.
>
> **Billing:** The PaaS API is **Pay-as-You-Go** (per-token). Z.ai also offers a **Coding Plan** subscription (Lite/Pro/Max, $18–$160/mo), but it uses a **different endpoint** (`/api/coding/paas/v4`) that is **locked to a curated list of coding tools** (Claude Code, Cursor, Cline, etc.) — it **cannot** be used from VS Code custom endpoints.
>
> **🆕 GLM VS Code extensions are available.** Three community extensions add reasoning visibility (collapsible thinking blocks), per-model thinking toggles, usage dashboards, and more — all impossible with custom endpoints. See [the full comparison](../research/glm-vscode-extension.md):

| Extension                             | Marketplace ID                                                                                                                             | Standard API | Coding Plan | Key feature                         |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | :----------: | :---------: | ----------------------------------- |
| **GLM for Copilot** (umbrella22)      | [`ikaros.glm-for-vscode-copilot`](https://marketplace.visualstudio.com/items?itemName=ikaros.glm-for-vscode-copilot)                       |      ✅      |     ✅      | Vision proxy, cost est., team mode  |
| **GLM Models for Copilot** (KiwiGaze) | [`yijiazhen-qi.glm-for-github-copilot-chat`](https://marketplace.visualstudio.com/items?itemName=yijiazhen-qi.glm-for-github-copilot-chat) |      ✅      |     ✅      | Quota dashboard, dual API           |
| **GLM Chat Provider** (zelosleone)    | _(pending)_                                                                                                                                |      ❌      |     ✅      | 14 models, per-model thinking tiers |

> **Live-validated 2026-11-13** (VS Code 1.146, both harnesses): `glm-5.3-flash` completed plain chat plus a multi-step tool loop with HTTP 200 on both harnesses, and `glm-5.3` (text) did the same on the Copilot harness. `reasoning_effort: "low"` and `max_completion_tokens: 131072` reached Z.ai with **no `thinking` object**, which is correct — the server forces deep thinking and `clear_thinking` handles history. No `reasoning_content` was replayed on the tool turn. Copilot sends 128 tools and Local sends 57; vision and long-context compaction were not tested. See [harness research § 9](../../research/vscode-1.146-copilot-harness.md#9-phase-3-live-provider-validation-2026-11-13).

## At a Glance

| Field            | Value                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------ |
| Recommendation   | **Direct — no proxy needed** (chat + tool loops live-validated 2026-11-13)                                         |
| Billing          | **Pay-as-You-Go** (PaaS API) — Coding Plan subscription exists but is **not usable** from VS Code custom endpoints |
| Vision           | ✅ Yes (`glm-5.4`, `glm-5.3-flash`)                                                                                |
| Tool calling     | ✅ Yes (native multimodal tool use on `glm-5.4` / `glm-5.3-flash`)                                                 |
| Context          | 1M (`glm-5.4` / `glm-5.3-flash` / `glm-5.3` / `glm-5.2` Solid Lossless Context)                                    |
| Max output       | 131072                                                                                                             |
| Supported config | `modelOptions` for sampling + `supportsReasoningEffort` + `reasoningEffortFormat: "chat-completions"`              |
| Endpoint (intl)  | `https://api.z.ai/api/paas/v4/chat/completions`                                                                    |
| Endpoint (China) | `https://open.bigmodel.cn/api/paas/v4/chat/completions`                                                            |
| Auth             | `Authorization: Bearer $ZAI_API_KEY`                                                                               |

### Models

| Model           | Vision | Context | Max output | Notes                                                                                                                                                                                                                               |
| --------------- | ------ | ------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `glm-5.4`       | ✅     | 1M      | 131072     | **New Loop Transformer flagship** (API Dec 2) — native multimodal (`Video / Image / Text / File`); always-thinking, `reasoning_effort` `low`/`high`/`max` (default `max`); not yet live-validated in VS Code ($1.40 / $4.40 per 1M) |
| `glm-5.3-flash` | ✅     | 1M      | 131072     | **Multimodal Flash** (Aug 26) — 320B/18B hybrid sparse+linear attention; AA **57.5**; always-thinking, `reasoning_effort` `low`/`high`/`max` (default `max`) ($0.15 / $0.50 per 1M)                                                 |
| `glm-5.3`       | ❌     | 1M      | 131072     | **New flagship** — ~50% coding gain over 5.2 on Z.ai Code Bench; always-thinking, `reasoning_effort` `low`/`high`/`max` (default `max`) ($1.40 / $4.40 per 1M)                                                                      |
| `glm-5.2`       | ❌     | 1M      | 131072     | Previous flagship — "Opus-level" long-context engineering & agentic coding; thinking `enabled` ($1.40 / $4.40 per 1M)                                                                                                               |
| `glm-5.1`       | ❌     | 200K    | 131072     | Previous flagship — long-horizon / 8h autonomous work; thinking `enabled` ($1.40 / $4.40 per 1M)                                                                                                                                    |

> Other GLM models (`glm-5`, `glm-5-turbo`, `glm-4.5-air`, etc.) are callable on the same endpoint but are intentionally **not** added to the default `chatLanguageModels.json` block below. Add them in the same shape if you need them. Note: `glm-4.6v-flashx` was previously in the default block but has been **removed** because live testing showed it is not reliable for tool calling.

## Quick Start

1. **Verify your account** at [z.ai/model-api](https://z.ai/model-api) or [open.bigmodel.cn](https://open.bigmodel.cn) to ensure the flagship models are active under your plan.
2. **Generate an API key** on the API Keys page of the platform.
3. **Edit `chatLanguageModels.json`** — add the GLM block below.
4. **Set the API key** via Command Palette → **Chat: Manage Language Models** → right-click **GLM** → **Update API Key**.
5. **Configure the Utility Small Model** — Open Settings → search **"Chat: Utility Small Model"** → pick your fastest model (e.g., DeepSeek V4.1 Flash or MiMo V2.6 Flash). [Why?](../../README.md#4-configure-the-utility-small-model)
6. **Restart VS Code** and select a GLM model from the picker.

## Setup

### 1. VS Code configuration

| OS      | Path                                                              |
| ------- | ----------------------------------------------------------------- |
| Windows | `%APPDATA%\Code\User\chatLanguageModels.json`                     |
| macOS   | `~/Library/Application Support/Code/User/chatLanguageModels.json` |
| Linux   | `~/.config/Code/User/chatLanguageModels.json`                     |

```json
{
  "name": "GLM",
  "vendor": "customendpoint",
  "apiKey": "${input:glmApiKey}",
  "apiType": "chat-completions",
  "models": [
    {
      "id": "glm-5.4",
      "name": "GLM 5.4",
      "url": "https://api.z.ai/api/paas/v4/chat/completions",
      "toolCalling": true,
      "vision": true,
      "streaming": true,
      "maxInputTokens": 917504,
      "maxOutputTokens": 131072,
      "modelOptions": { "temperature": 1, "top_p": 0.95 },
      "supportsReasoningEffort": ["low", "high", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true
    },
    {
      "id": "glm-5.3-flash",
      "name": "GLM 5.3 Flash",
      "url": "https://api.z.ai/api/paas/v4/chat/completions",
      "toolCalling": true,
      "vision": true,
      "streaming": true,
      "maxInputTokens": 917504,
      "maxOutputTokens": 131072,
      "modelOptions": { "temperature": 1, "top_p": 0.95 },
      "supportsReasoningEffort": ["low", "high", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true
    },
    {
      "id": "glm-5.3",
      "name": "GLM 5.3 (text)",
      "url": "https://api.z.ai/api/paas/v4/chat/completions",
      "toolCalling": true,
      "vision": false,
      "streaming": true,
      "maxInputTokens": 917504,
      "maxOutputTokens": 131072,
      "modelOptions": { "temperature": 1, "top_p": 0.95 },
      "supportsReasoningEffort": ["low", "high", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true
    }
  ]
}
```

> **Context budget:** `917504 + 131072 = 1048576`, the GLM 5.x window (input and output combined). VS Code uses that sum as the model's total context, so only raise `maxInputTokens` by lowering `maxOutputTokens`.

> **`apiKey` must be non-empty** — the file's schema enforces `minLength: 1`, so `"apiKey": ""` shows _String is shorter than the minimum length of 1_. Use the `${input:...}` placeholder shown above and set it through the Language Models UI, which stores it in the OS keychain and rewrites the value to a `${input:chat.lm.secret.<id>}` reference.
> If you signed up on `bigmodel.cn` (China), swap the `url` values in the block above to the regional endpoint `https://open.bigmodel.cn/api/paas/v4/chat/completions`.

### 2. API Key

1. Open the Command Palette (`Ctrl+Shift+P`).
2. Run **Chat: Manage Language Models**.
3. Find the **GLM** group → **Update API Key**.
4. Paste your Z.ai API key.

### 3. Regional endpoints

| Region                            | Endpoint                                                | Notes                                                      |
| --------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------- |
| **International** (default above) | `https://api.z.ai/api/paas/v4/chat/completions`         | [z.ai/model-api](https://z.ai/model-api) — USD billing     |
| China                             | `https://open.bigmodel.cn/api/paas/v4/chat/completions` | [open.bigmodel.cn](https://open.bigmodel.cn) — CNY billing |

## Notes

- **Sampling:** recommended `temperature: 1`, `top_p: 0.95` in `modelOptions`. Z.ai's `temperature` is **hard-capped at `1.0` server-side** — sending `> 1.0` will reject with a 400. On VS Code 1.146 `requestBody` is dropped, so `do_sample` and other provider keys cannot be sent from this file.
- **`tool_choice` only supports `auto`** — don't override it (VS Code's default is `auto`).
- **`clear_thinking` defaults to `true` server-side**, which strips historical `reasoning_content` from prior turns before sending to the model. This is what makes multi-turn tool loops stable. It cannot be changed from `chatLanguageModels.json` on 1.146 (`requestBody` is dropped) — leave it at the server default. Note: Z.ai's GLM-5.3-Flash docs recommend `thinking.clear_thinking: false` for clients that **do** preserve `reasoning_content` — e.g. Claude Code / agent SDKs — not for the VS Code custom-endpoint path.
- **GLM 5.4, GLM 5.3, and GLM 5.3 Flash are always-thinking** — `thinking.type` only supports `enabled`; disabling reasoning is **not supported**, and the provider thinks by default, so the dropped `requestBody.thinking` key changes nothing. `reasoning_effort` accepts `low`, `high`, or `max` (default `max`; `max` recommended for coding) and is exposed through the model picker via `supportsReasoningEffort`.
- **Vision** is supported on `glm-5.4` (multimodal flagship: text, image, video, and file input per Z.ai's docs) and `glm-5.3-flash` (native multimodal — text + image input, text output). `glm-5.3`, `glm-5.2` and `glm-5.1` are text-only. For turnkey VS Code video understanding, see [**Video Context MCP**](https://www.videocontextmcp.com/). **Validated 2026-08-28 on `glm-5.3-flash`:** both vision surfaces work through the custom endpoint — chat image attachments (base64 `image_url`) and the `view_image` tool on workspace files. Fine-grained text, layout, and image content were read correctly in both tests. (`glm-5.4` has not yet been live-validated in VS Code.)
- **Context caching** is automatic — `usage.prompt_tokens_details.cached_tokens` reports cache hits; cache writes are currently free. Cache reads for `glm-5.3-flash` are $0.03/M (list; $0.015/M during the launch promo).

## Troubleshooting

| Symptom                                                  | Likely cause                                                            | Fix                                                                         |
| -------------------------------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Model not in picker                                      | Config not reloaded, or JSON syntax error                               | Restart VS Code; validate JSON                                              |
| HTTP 400 on the first turn                               | Invalid `temperature` or `top_p` in `modelOptions`                      | Ensure `temperature ≤ 1.0` and `top_p ∈ [0.01, 1.0]`                        |
| `invalid temperature: only values ≤ 1.0 are allowed`     | Set `temperature > 1.0`                                                 | Lower it to `1.0` or below                                                  |
| Tool call succeeds but follow-up turn degrades           | Server-side `clear_thinking` behaviour with incomplete history          | Leave `clear_thinking` at its default; it cannot be set from this file      |
| `tool_choice: required` rejected                         | GLM only supports `auto`                                                | Don't override `tool_choice` (VS Code's default is `auto`)                  |
| `thinking.type: disabled` rejected on `glm-5.3`          | GLM 5.3 only supports enabled thinking; reasoning cannot be disabled    | Don't send `thinking`; lower `reasoning_effort` in the model picker instead |
| `Failed to download multimodal content` on a vision call | Z.ai's servers couldn't reach the image URL                             | Use a base64 `data:image/...` URI instead                                   |
| 401 Unauthorized                                         | Region mismatch (international key used on China URL, or vice versa)    | Match your key to the regional endpoint                                     |
| Upstream complains about `reasoning_content is missing`  | A client that sets `clear_thinking: false` without forwarding reasoning | Leave the server default (`true`); the key is not settable from this file   |
| 429 / "concurrency limit exceeded"                       | Too many in-flight requests                                             | Reduce concurrent agent sessions, or upgrade your Z.ai plan                 |

## Pricing

All prices are **USD per 1M tokens** (cache miss) on the Z.ai international platform. Per-model input/output rates are listed in the `Cost` column of the [Models](#models) table above.

> **Cache writes** are currently **Limited-time Free** for all models. Cached-input pricing is roughly 18–20% of the input price (e.g. `$1.40` input → `$0.26` cached for `glm-5.4` / `glm-5.3` / `glm-5.2` / `glm-5.1`; `$0.15` → `$0.03` for `glm-5.3-flash`).
>
> **GLM 5.3 Flash** launched **August 26, 2026** at **$0.15 / $0.03 / $0.50** per 1M (input / cached / output) — currently **50% off** (effective **$0.075 / $0.015 / $0.25**) through **September 9, 2026** (24:00 UTC+8). China platform (`bigmodel.cn`) prices in CNY; see the [China pricing page](https://bigmodel.cn/pricing). For the cross-provider comparison, see [docs/pricing.md](../pricing.md).
