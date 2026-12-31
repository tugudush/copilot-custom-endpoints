# Full example config

Here's a complete, real-world `chatLanguageModels.json` that combines **the `customendpoint` providers from the live `chatLanguageModels.json`**, plus the additional GLM models (`glm-5.3-flash`, `glm-5.3`, `glm-5.2`, `glm-5.1`) that are validated in [docs/models/glm.md](models/glm.md) but not present in every live config. Copy what you need, leave the rest out.

> **Amazon Ergo 1.0** is documented separately in [docs/models/amazon-ergo.md](models/amazon-ergo.md) and is **not** included below because it has not been live-validated in VS Code yet.

> **⚠️ Measured on VS Code 1.146 (both harnesses):** `modelOptions` is forwarded to the provider; **`requestBody` is silently dropped**. Provider-specific objects such as `thinking`, `reasoning_split`, `enable_thinking`, and `max_tokens` therefore cannot be set from this file — route those models through their proxy, or accept the provider defaults. See [the harness research](research/vscode-1.146-copilot-harness.md).

> **Harness check:** on the Copilot harness, custom-endpoint BYOK is experimental and requires `chat.agentHost.byokModels.enabled`; the Local harness is deprecated (removal planned February 2027) and needs no extra setting. See [README § Setup #0](../README.md#0-know-which-harness-you-are-on).

> **Utility models:** with a GitHub Copilot token, VS Code already uses its built-in utility models, so no extra setup is required. If you use BYOK without Copilot sign-in, set **Chat: Utility Model** and **Chat: Utility Small Model** (or `chat.byokUtilityModelDefault` → _Main Agent Model_). See the [main README](../README.md#4-configure-the-utility-small-model).

> **Note:** `apiKey` must be a **non-empty** string — VS Code's schema enforces `minLength: 1`, so `"apiKey": ""` shows _String is shorter than the minimum length of 1_. The snippets below use a `${input:...}` reference, and the reliable way to populate it is the **Chat: Manage Language Models** UI (Command Palette → provider group → **Update API Key**), which stores the key in the OS keychain and rewrites the value to `${input:chat.lm.secret.<id>}`. A key pasted directly into this file as a literal is not used on 1.146: the request goes out as `Authorization: Bearer` with an empty token and the provider rejects it.

> **After saving, open the Language Models editor once.** On 1.146 a provider added to this file stays invisible in the model picker until **Chat: Manage Language Models** (or the picker's **Add Models…**) has been opened in that window; the editor itself shows the provider immediately. If your provider's `name` matches an installed extension (for example `GLM` with the Z.ai extension installed), the picker merges them and your models hide behind the extension group — give the provider a distinct name.

> **Note:** The live config points Qwen at the local proxy (`:3458`) and MiMo at the local proxy (`:3459`). The proxies manage thinking dynamically, so no thinking-related configuration belongs in this file.

> **DeepSeek:** The example advertises `none` but does not select it. VS Code has rejected `none` in the provider-level `reasoningEffort` setting; for details and the unverified picker workaround, see [troubleshooting](models/deepseek.md#troubleshooting).

```json
[
  {
    "name": "Qwen",
    "vendor": "customendpoint",
    "apiKey": "${input:qwenApiKey}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "qwen3.8-max",
        "name": "Qwen 3.8 Max",
        "url": "http://127.0.0.1:3458/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "streaming": true,
        "maxInputTokens": 868928,
        "maxOutputTokens": 131072
      },
      {
        "id": "qwen4-max",
        "name": "Qwen 4 Max",
        "url": "http://127.0.0.1:3458/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "streaming": true,
        "maxInputTokens": 868928,
        "maxOutputTokens": 131072
      }
    ]
  },
  {
    "name": "Kimi",
    "vendor": "customendpoint",
    "apiKey": "${input:kimiApiKey}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "kimi-k3.1-pro",
        "name": "Kimi K3.1 Pro",
        "url": "http://127.0.0.1:3457/v1/chat/completions",
        "modelOptions": { "temperature": 1, "top_p": 0.95 },
        "supportsReasoningEffort": ["low", "high", "max"],
        "reasoningEffortFormat": "chat-completions",
        "thinking": true,
        "toolCalling": true,
        "vision": true,
        "streaming": true,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072
      },
      {
        "id": "kimi-k3.2-flash",
        "name": "Kimi K3.2 Flash",
        "url": "http://127.0.0.1:3457/v1/chat/completions",
        "modelOptions": { "temperature": 1, "top_p": 0.95 },
        "supportsReasoningEffort": ["low", "medium", "high", "xhigh", "max"],
        "reasoningEffortFormat": "chat-completions",
        "thinking": true,
        "toolCalling": true,
        "vision": true,
        "streaming": true,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072
      }
    ]
  },
  {
    "name": "MiMo",
    "vendor": "customendpoint",
    "apiKey": "${input:mimoApiKey}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "mimo-v2.6-pro",
        "name": "MiMo V2.6 Pro",
        "url": "http://127.0.0.1:3459/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "streaming": true,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072,
        "modelOptions": { "temperature": 1, "top_p": 0.95 }
      },
      {
        "id": "mimo-v2.6-flash",
        "name": "MiMo V2.6 Flash",
        "url": "http://127.0.0.1:3459/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "streaming": true,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072,
        "modelOptions": { "temperature": 1, "top_p": 0.95 }
      },
      {
        "id": "mimo-v2.6-pro-ultraspeed",
        "name": "MiMo V2.6 Pro UltraSpeed",
        "url": "http://127.0.0.1:3459/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "streaming": true,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072,
        "modelOptions": { "temperature": 1, "top_p": 0.95 }
      }
    ]
  },
  {
    "name": "MiniMax",
    "vendor": "customendpoint",
    "apiKey": "${input:minimaxApiKey}",
    "apiType": "chat-completions",
    "models": [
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
  },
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
  },
  {
    "name": "DeepSeek API",
    "vendor": "customendpoint",
    "apiKey": "${input:deepseekApiKey}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "deepseek-flash",
        "name": "DeepSeek V4.1 Flash",
        "url": "https://api.deepseek.com/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "streaming": true,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072,
        "modelOptions": { "temperature": 1, "top_p": 0.95 },
        "supportsReasoningEffort": ["none", "low", "high", "max"],
        "reasoningEffortFormat": "chat-completions",
        "thinking": true
      }
    ]
  }
]
```

## Per-model snippets

> **Context limits follow one rule:** VS Code treats `maxInputTokens + maxOutputTokens` as the model's total context window, and the sum must not exceed the provider's advertised window. Every entry above therefore declares `maxInputTokens = window − maxOutputTokens`:
>
> | Model                                 | Window (provider) | `maxOutputTokens` | `maxInputTokens` |
> | ------------------------------------- | ----------------- | ----------------- | ---------------- |
> | `qwen3.8-max`                         | 1,000,000         | 131,072           | 868,928          |
> | `qwen4-max`                           | 1,000,000         | 131,072           | 868,928          |
> | `kimi-k3.1-pro`                       | 1,048,576         | 131,072           | 917,504          |
> | `kimi-k3.2-flash`                     | 1,048,576         | 131,072           | 917,504          |
> | `mimo-v2.6-*`                         | 1,048,576         | 131,072           | 917,504          |
> | `MiniMax-M3.1-Flash`                  | 1,000,000         | 131,072           | 868,928          |
> | `glm-5.4`, `glm-5.3`, `glm-5.3-flash` | 1,048,576         | 131,072           | 917,504          |
> | `deepseek-flash`                      | 1,048,576         | 131,072           | 917,504          |
>
> Trade-off: a smaller `maxInputTokens` makes VS Code compact the conversation slightly earlier than the provider's raw input cap (for example 868,928 instead of DashScope's 991,000-token input maximum), which is the safe side of the constraint. Alternatively set `contextWindow` to the provider's window and let VS Code derive `maxInputTokens = contextWindow − maxOutputTokens`. Sources and derivation: [harness research § 4](research/vscode-1.146-copilot-harness.md#4-utility-models-and-context-limits).

If you only need one provider, jump straight to its setup guide:

- [Kimi K3.1 Pro / K3.2 Flash / K2.6 / K2.7 Code](models/kimi.md)
- [Qwen 3.8 Max / Qwen 4 Max](models/qwen.md)
- [Xiaomi MiMo (V2.6 Pro / Flash / Pro UltraSpeed)](models/mimo.md)
- [MiniMax M3.1 Flash](models/minimax.md)
- [GLM (5.4 / 5.3 Flash / 5.3 / 5.2 / 5.1)](models/glm.md)
- [DeepSeek V4.1 Flash](models/deepseek.md)

> **DeepSeek V4.1 Flash** is also available as the [DeepSeek for Copilot Chat extension](https://marketplace.visualstudio.com/items?itemName=Vizards.deepseek-v4-for-copilot). That route appears in `chatLanguageModels.json` as `vendor: "deepseek"` (not `customendpoint`) and is configured via the extension's settings block; the block above is the plain custom-endpoint route. Name the provider `DeepSeek API` rather than `DeepSeek` when the extension is installed, otherwise the custom endpoint hides behind the extension's picker group.
