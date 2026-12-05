# MiniMax — VS Code Custom Endpoint Setup Guide

> **TL;DR — Direct (no proxy).** MiniMax's new flagship **MiniMax M4** and **MiniMax M3.1 Flash** support the OpenAI-compatible endpoint. M3.1 Flash was tested directly in VS Code; **M4's proposed configuration has not been validated in VS Code or wire-tested by this repo**. Both always think; use the effort picker (`low` / `medium` / `high` / `xhigh` / `max`, default `max`) to tune depth. MiniMax returns reasoning separately in `reasoning_content`. **`requestBody` is not forwarded by VS Code 1.146**, so use `modelOptions` and `supportsReasoningEffort` instead.
>
> MiniMax lists M4 and M3.1 Flash for both Pay-as-You-Go and [M Plan](https://platform.minimax.io/docs/m-plan/intro). Use the appropriate regional API key; M4 access through VS Code with either billing mode has not been tested here.
>
> **🆕 Try a MiniMax Copilot extension first** (no JSON editing):
>
> - **Subscription**: the [**klarkxy/minimax-vscode**](https://marketplace.visualstudio.com/items?itemName=klarkxy.minimax-vscode-copilot) extension offers reasoning visibility, usage dashboard, status-bar quota monitoring, and one-click region switching. Subscription keys required.
> - **Pay-as-You-Go** (Open Platform API Key): the [**tugudush/minimax-copilot**](https://github.com/tugudush/minimax-copilot) extension is a PAYG-native alternative — same Anthropic-compatible API surface, but designed for pay-as-you-go keys. Collapsible reasoning block, region auto-detection, walkthrough for first-time setup. See [docs/research/minimax-vscode-extension.md](../research/minimax-vscode-extension.md) for the full side-by-side comparison.
>
> Check the extension's model support before using M4. The manual setup below uses the OpenAI-compatible endpoint.

## At a Glance

| Field                    | Value                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------------------------------------- |
| Recommendation           | **Direct — no proxy**; M4 untested in VS Code, M3.1 Flash live-validated                              |
| Billing                  | **Pay-as-You-Go** or **M Plan**; M4 billing modes untested in VS Code                                 |
| Vision                   | ✅ API supports image + video; M4 VS Code input untested                                              |
| Tool calling             | ✅ API supports tools; M4 VS Code tool loops untested                                                 |
| Context                  | 1M                                                                                                    |
| Max output               | 131072 configured; M3.1 Flash API maximum 524288; M4 limit on MiniMax API unverified                  |
| Supported config         | `modelOptions` for sampling + `supportsReasoningEffort` + `reasoningEffortFormat: "chat-completions"` |
| Endpoint (international) | `https://api.minimax.io/v1/chat/completions`                                                          |
| Endpoint (China)         | `https://api.minimaxi.com/v1/chat/completions`                                                        |
| Auth                     | `Authorization: Bearer $MINIMAX_API_KEY` (PAYG key or M Plan API key, see [Setup](#setup))            |

> **M3.1 Flash live-validated 2026-11-13** (VS Code 1.146, both harnesses): plain chat plus a multi-step tool loop returned HTTP 200 on both turns on the direct route.
> `reasoning_effort: "medium"` and `max_completion_tokens: 131072` reached MiniMax, and no `thinking`/`reasoning_split` field was needed.
> `reasoning_content` was not replayed on the tool turn. Copilot sends 128 tools and Local sends 57; vision and long-context compaction were not tested. See [harness research § 9](../research/vscode-1.146-copilot-harness.md#9-phase-3-live-provider-validation-2026-11-13).

### Models

| Model                | Vision | Context | Max output                            | Notes                                                                                                  |
| -------------------- | ------ | ------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `MiniMax-M4`         | ✅ Yes | 1M      | 131072 configured; API max unverified | Flagship released December 3, 2026; VS Code and endpoint not yet tested by this repo                   |
| `MiniMax-M3.1-Flash` | ✅ Yes | 1M      | 131072 recommended (524288 max)       | Announced October 19, 2026; tunable thinking depth via `reasoning_effort`; open weights promised later |

M4's weights were not yet available at announcement; MiniMax says it plans to release them after safety evaluations. [Announcement](https://www.minimax.io/blog/m4) · [API documentation](https://platform.minimax.io/docs/api-reference/text-openai-api).

## Quick Start

1. **Edit `chatLanguageModels.json`** — add the MiniMax block below.
2. **Set your `MINIMAX_API_KEY`** via Command Palette → **Chat: Manage Language Models**.
3. **Configure the Utility Small Model** — Open Settings → search **"Chat: Utility Small Model"** → pick your fastest model (e.g., DeepSeek V4.1 Flash or MiMo V2.6 Flash). [Why?](../../README.md#4-configure-the-utility-small-model)
4. **Restart VS Code** and pick "MiniMax M4" or "MiniMax M3.1 Flash" in the chat picker.

## Setup

### Regional endpoints

> API keys are region-specific. Use the international or China endpoint that matches the key's region.

| Region        | Endpoint                                       |
| ------------- | ---------------------------------------------- |
| International | `https://api.minimax.io/v1/chat/completions`   |
| China         | `https://api.minimaxi.com/v1/chat/completions` |

### 1. VS Code configuration

| OS      | Path                                                              |
| ------- | ----------------------------------------------------------------- |
| Windows | `%APPDATA%\Code\User\chatLanguageModels.json`                     |
| macOS   | `~/Library/Application Support/Code/User/chatLanguageModels.json` |
| Linux   | `~/.config/Code/User/chatLanguageModels.json`                     |

```json
{
  "name": "MiniMax",
  "vendor": "customendpoint",
  "apiKey": "${input:minimaxApiKey}",
  "apiType": "chat-completions",
  "models": [
    {
      "id": "MiniMax-M4",
      "name": "MiniMax M4",
      "url": "https://api.minimax.io/v1/chat/completions",
      "toolCalling": true,
      "vision": true,
      "streaming": true,
      "maxInputTokens": 868928,
      "maxOutputTokens": 131072,
      "modelOptions": { "temperature": 1, "top_p": 0.95 },
      "supportsReasoningEffort": ["low", "medium", "high", "xhigh", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true
    },
    {
      "id": "MiniMax-M3.1-Flash",
      "name": "MiniMax M3.1 Flash",
      "url": "https://api.minimax.io/v1/chat/completions",
      "toolCalling": true,
      "vision": true,
      "streaming": true,
      "maxInputTokens": 868928,
      "maxOutputTokens": 131072,
      "modelOptions": { "temperature": 1, "top_p": 0.95 },
      "supportsReasoningEffort": ["low", "medium", "high", "xhigh", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true
    }
  ]
}
```

> **Context budget:** `868928 + 131072 = 1000000`, the documented window for both models. VS Code uses that sum as the model's total context. For M3.1 Flash the API allows up to 524288 output tokens; raise `maxOutputTokens` only by lowering `maxInputTokens` to keep the sum inside the window. The configured M4 limit is conservative; the maximum accepted by MiniMax's own endpoint has not been verified here.

> **Measured on VS Code 1.146 with M3.1 Flash:** `modelOptions` and the reasoning-effort metadata reach the provider; `requestBody` does **not**. Provider fields such as `thinking` and `reasoning_split` therefore cannot be set from this file. MiniMax documents separate `reasoning_content` by default for both models.

> **Model IDs are case-sensitive.** Use exactly `MiniMax-M4` or `MiniMax-M3.1-Flash`. Do not invent suffixed IDs: VS Code forwards each `id` as the upstream `model` parameter.

> If an installed extension uses the provider name `MiniMax`, choose a different provider `name` in this block so the custom provider does not hide behind the extension's picker group.

### 2. Select your billing mode

MiniMax lists both models for PAYG and M Plan and documents the OpenAI-compatible endpoint. The intended configuration uses the same URL and model IDs with the relevant key, but M4 and M Plan compatibility with VS Code has not been tested here.

| Billing mode  | Key name in console       | Where to get it                                                   | How usage is metered                                                                   |
| ------------- | ------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Pay-as-You-Go | **Open Platform API Key** | `platform.minimax.io/user-center/basic-information/interface-key` | Per-token, deducted from your account balance                                          |
| M Plan        | **M Plan API key**        | `platform.minimax.io/console/plan`                                | Subscription quota; see [M Plan limits](https://platform.minimax.io/docs/m-plan/intro) |

The keys are **not interchangeable** for billing: use the appropriate key for the account and plan whose usage you intend to consume.

### 3. API key source

#### Option A — Pay-as-You-Go key

1. Open the Command Palette (`Ctrl+Shift+P`).
2. Run **Chat: Manage Language Models**.
3. Find the **MiniMax** group → **Update API Key**.
4. Paste your **Open Platform API Key** from `platform.minimax.io/user-center/basic-information/interface-key`.

> **`apiKey` must be non-empty** — the file's schema enforces `minLength: 1`, so `"apiKey": ""` shows _String is shorter than the minimum length of 1_. Use the `${input:...}` placeholder shown above and set it through the Language Models UI, which rewrites it to a `${input:chat.lm.secret.<id>}` keychain reference.

#### Option B — M Plan API key

Use the same proposed model block and replace the secret stored under `${input:chat.lm.secret.<id>}` with your M Plan API key.

1. Subscribe to [M Plan](https://www.minimax.io/m-plan).
2. Open `platform.minimax.io/console/plan` and copy the **M Plan API key**.
3. In VS Code, run **Chat: Manage Language Models** → **MiniMax** group → **Update API Key** → paste the M Plan API key.

M4 counts only toward the weekly limit on all M Plan tiers; M3.1 Flash also counts toward a five-hour limit except on Scale. See [M Plan limits](https://platform.minimax.io/docs/m-plan/intro); check your account for current quotas and renewal rules.

### 4. Thinking depth on M4 and M3.1 Flash

Both models always think — MiniMax documents that `thinking: { "type": "disabled" }` and `reasoning_effort: "none"` return HTTP 400. **`reasoning_effort`** accepts `low` / `medium` / `high` / `xhigh` / `max` and defaults to `max` when omitted. Lower levels generally produce fewer thinking tokens at lower latency; `max` matches the M4 configuration Artificial Analysis benchmarked.

On VS Code 1.146 set this through the model picker's **Thinking Effort** control (backed by the `supportsReasoningEffort` metadata above), **not** through `requestBody` — that field is dropped before the request leaves VS Code.

`reasoning_split: true` keeps thinking out of `content` and on `reasoning_content`; it cannot be set from `chatLanguageModels.json` on 1.146, and both models already return thinking separately by default. MiniMax documents `temperature` and `top_p` as ignored (fixed at `1` and `0.95`); they stay in `modelOptions` only so every provider block shares the same shape.

## Notes

- **Thinking output is split by default:** the server returns thinking on `reasoning_content`, keeping `content` clean for VS Code. `thinking` is effectively fixed at `adaptive` (the server rejects `disabled`).
- **`reasoning_effort` controls thinking depth.** Values are `low` / `medium` / `high` / `xhigh` / `max`, default `max`; `none` is rejected. Choose it in the model picker, not in `requestBody`.
- **`temperature: 1`, `top_p: 0.95`** are accepted but **ignored** for both models; `top_p` must still be inside `(0, 1]` if you send it.
- **Interleaved thinking and tool loops:** MiniMax recommends sending the complete assistant message — including `reasoning_content` when present — back in history. Measured 2026-11-13 on both harnesses: VS Code did **not** replay `reasoning_content` on the M3.1 Flash tool turn. M3.1 Flash accepted that request, though reasoning continuity may suffer. M4's behavior with omitted history is **untested**, so do not assume agent loops will succeed. [MiniMax tool-use guidance](https://platform.minimax.io/docs/guides/text-m3-function-call).
- **Max output:** the example reserves 131072 tokens, including thinking. M3.1 Flash accepts up to 524288; M4's maximum on MiniMax's own endpoint is unverified.
- **M3.1 Flash rate limits:** 200 RPM / 10M TPM. Input tokens above 512K are available in limited quantity for a limited time. M4 limits have not been verified here.

## Troubleshooting

| Symptom                                    | Likely cause                                                                              | Fix                                                                                                                     |
| ------------------------------------------ | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Model not in picker                        | Config not reloaded, or wrong casing                                                      | Open **Chat: Manage Language Models**, restart VS Code, and verify `MiniMax-M4` or `MiniMax-M3.1-Flash`                 |
| Reasoning leaks into `content`             | Server did not split reasoning                                                            | `reasoning_split` cannot be set from `chatLanguageModels.json` on 1.146; check the provider response format instead     |
| 400 `requires adaptive thinking` (2013)    | `thinking: { "type": "disabled" }` or `reasoning_effort: "none"` sent to M4 or M3.1 Flash | Remove the override; lower `reasoning_effort` instead. Neither model supports disabling thinking.                       |
| 400 `reasoning_split` cannot be false      | `reasoning_split: false` sent to M4 or M3.1 Flash                                         | Use `reasoning_split: true` (or omit it); split output is mandatory on these models.                                    |
| 400 / 2013 with `service_tier`             | `service_tier` sent to M4 or M3.1 Flash                                                   | Remove `service_tier` — neither model supports that field.                                                              |
| 401 Unauthorized                           | API key region mismatch                                                                   | Use the endpoint that matches your key's region                                                                         |
| 401 `token is unusable` / 1004             | Wrong key type or region                                                                  | Switch the secret in **Chat: Manage Language Models** to the correct key and endpoint for your billing mode and region. |
| 402 / 429 after a burst of agent turns     | Subscription quota or PAYG balance may be exhausted                                       | Check account balance or plan limits; wait for quota reset, upgrade, or switch to a PAYG key.                           |
| 429 rate-limited                           | Concurrent sessions exceeded the model's rate limits                                      | Reduce concurrent agent sessions and check the account's current limits.                                                |
| Vision request returns 400                 | Vision is not supported on the legacy M2.x line                                           | Use `MiniMax-M4` or `MiniMax-M3.1-Flash`                                                                                |
| M Plan key works in curl but not VS Code   | VS Code is still resolving the old `${input:chat.lm.secret.<id>}` reference               | Re-open **Chat: Manage Language Models**, re-paste the M Plan API key, then restart VS Code                             |
| China account gets 401 on `api.minimax.io` | Key region is China but the URL points to international (or vice versa)                   | Switch the `url` to `https://api.minimaxi.com/v1/chat/completions` for China and use a key from the China account.      |

## Pricing

For the cross-provider comparison, see [docs/pricing.md](../pricing.md). MiniMax's [PAYG pricing](https://platform.minimax.io/docs/pricing/overview), verified December 5, 2026:

| Model      | Input (Cache Hit) | Input (Cache Miss) | Output     |
| ---------- | ----------------- | ------------------ | ---------- |
| MiniMax M4 | $0.05 / 1M        | $0.80 / 1M         | $3.10 / 1M |
| M3.1 Flash | $0.015 / 1M       | $0.15 / 1M         | $0.60 / 1M |

### M Plan (subscription)

MiniMax lists M4 and M3.1 Flash on the Go, Explore, Build, and Scale tiers. M4 counts only against the weekly limit; on Go, Explore, and Build, M3.1 Flash counts against both the five-hour and weekly limits. Scale has only a weekly limit. Actual usage depends on model and workload; check the [M Plan guide](https://platform.minimax.io/docs/m-plan/intro) and [subscription page](https://www.minimax.io/m-plan) for current limits and pricing.

M Plan is intended for individuals. M4's M Plan API key flow in VS Code remains untested here.
