# Amazon Ergo 1.0 — VS Code Custom Endpoint Setup Guide

> **TL;DR — Direct via Amazon Bedrock, no proxy.** Ergo exposes an OpenAI-compatible Chat Completions API on Bedrock (`https://bedrock-runtime.{region}.amazonaws.com/openai/v1/chat/completions`) and accepts a **Bedrock API key** as a standard `Authorization: Bearer` token. Two hard requirements: use an **inference-profile ID** (`global.amazon.ergo-1.0` or `us.amazon.ergo-1.0`), never the base `amazon.ergo-1.0`, and create the key in the **same Region** you put in the URL.
>
> **Status:** endpoint **wire-validated 2026-12-03** from `ap-southeast-1` with a long-term Bedrock API key — `global.amazon.ergo-1.0` returned `Ergo endpoint OK`. **Not yet validated in the VS Code UI.** The request shape below follows this repo's VS Code 1.146 conventions; wire-test plain chat first, then a tool loop.

## At a Glance

| Field            | Value                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| Recommendation   | **Direct — no proxy** (endpoint wire-validated 2026-12-03; not yet VS Code-validated)                 |
| Billing          | Bedrock on-demand per token (Global or US cross-Region inference)                                     |
| Vision           | ❌ **Text only** — no images, screenshots, or diagrams                                                |
| Tool calling     | ✅ Documented client-side tool use on Bedrock (AWS sample included)                                   |
| Context          | 1,048,576 tokens (AWS's OpenCode sample lists 1,048,568)                                              |
| Max output       | 131,072 tokens                                                                                        |
| Reasoning        | **Always on** — `reasoning_effort` `low` / `medium` / `high` / `xhigh` / `max`; `none` returns 400    |
| Supported config | `modelOptions` for sampling + `supportsReasoningEffort` + `reasoningEffortFormat: "chat-completions"` |
| Endpoint         | `https://bedrock-runtime.ap-southeast-1.amazonaws.com/openai/v1/chat/completions`                     |
| Auth             | Bedrock API key (`Authorization: Bearer …`) or AWS SigV4                                              |

### Models

| Model ID                 | Callable? | Regions                                                                      | Notes                                   |
| ------------------------ | --------- | ---------------------------------------------------------------------------- | --------------------------------------- |
| `amazon.ergo-1.0`        | ❌ No     | —                                                                            | Base model ID; in-Region is unsupported |
| `global.amazon.ergo-1.0` | ✅ Yes    | Any commercial AWS Region except `ap-east-1`, `me-central-1/2`, `me-south-1` | Global cross-Region profile; cheapest   |
| `us.amazon.ergo-1.0`     | ✅ Yes    | US Regions only (`us-east-1/2`, `us-west-1/2`)                               | US Geo cross-Region profile; ~10% more  |

> **In-Region inference is not supported.** Every request must use one of the two cross-Region inference profiles above. Calling `amazon.ergo-1.0` directly returns `400 Invocation of model ID amazon.ergo-1.0 with in-region isn't supported`.

## Quick Start

1. **AWS account.** Sign in to the AWS console. The old **Model access** page is retired; serverless foundation models — including Ergo — auto-enable on first invoke. Confirm **Ergo 1.0** is listed in the **Model catalog** for your Region.
2. **Create a long-term Bedrock API key.** [Bedrock console](https://console.aws.amazon.com/bedrock/home#/api-keys/long-term/create) → **API keys** → **Generate long-term API keys**. Use the same Region as the endpoint URL (`ap-southeast-1` in this guide). See [Console walkthrough](#console-walkthrough) for the exact form.
3. **IAM permissions — usually nothing to do.** The console attaches **`AmazonBedrockLimitedAccess`**, which already includes `bedrock:InvokeModel*` on all resources. Skip the optional least-privilege policy below unless you need it.
4. **Edit `chatLanguageModels.json`** with the block below.
5. **Set the key** through Command Palette → **Chat: Manage Language Models** → **Amazon Ergo** → **Update API Key**. A literal key in the JSON file is not sent on VS Code 1.146.
6. **Configure the utility models** if you use BYOK without a Copilot sign-in — see [README.md § Setup #4](../../README.md#4-configure-the-utility-small-model).
7. **Restart VS Code** and pick **Amazon Ergo 1.0** in the model picker.

### Console walkthrough

What the December 3, 2026 console actually shows:

| Screen / field              | What you see                                           | What to do                                                                            |
| --------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| **API keys**                | Short-term and Long-term tabs                          | Choose **Long-term API keys**                                                         |
| **API key name**            | Auto-generated (`BedrockAPIKey-…`) and read-only       | Leave it; it is only an identifier                                                    |
| **API key expiration**      | 1 / 5 / 30 / 90 / 365 days, Never, Custom              | Pick **90 days** for a dev key                                                        |
| **Permissions**             | `AmazonBedrockLimitedAccess` is attached automatically | Nothing — it covers model invocation                                                  |
| **Advanced permissions**    | Only offers `AmazonBedrockMarketplaceAccess`           | Leave unchecked; Ergo is not a Marketplace model                                      |
| **Generate**                | The secret is shown once                               | Click **Copy API Key** or **Download API Key**; **Close** stays disabled until you do |
| **Long-term API keys list** | Status, expiration, creation date                      | The secret cannot be retrieved again                                                  |

> **Long-term keys are for exploratory use.** AWS recommends short-term keys or SigV4 for production. A long-term key is fine for a personal VS Code setup, but give it an expiry and delete it when you stop using Ergo.

### Optional: least-privilege IAM policy

The console's managed policy is broad (`bedrock:InvokeModel*` on all resources). If you want to replace it, attach this policy to the IAM user behind the key:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:*:*:inference-profile/us.amazon.ergo-1.0",
        "arn:aws:bedrock:*:*:inference-profile/global.amazon.ergo-1.0",
        "arn:aws:bedrock:*::foundation-model/amazon.ergo-1.0"
      ]
    }
  ]
}
```

This policy has **not** been live-tested in this setup; the 2026-12-03 validation used the managed policy. If you replace the managed policy, confirm the key still invokes both the inference profile and the foundation model.

## Setup

### 1. VS Code configuration

| OS      | Path                                                              |
| ------- | ----------------------------------------------------------------- |
| Windows | `%APPDATA%\Code\User\chatLanguageModels.json`                     |
| macOS   | `~/Library/Application Support/Code/User/chatLanguageModels.json` |
| Linux   | `~/.config/Code/User/chatLanguageModels.json`                     |

```json
{
  "name": "Amazon Ergo",
  "vendor": "customendpoint",
  "apiKey": "${input:ergoApiKey}",
  "apiType": "chat-completions",
  "models": [
    {
      "id": "global.amazon.ergo-1.0",
      "name": "Amazon Ergo 1.0",
      "url": "https://bedrock-runtime.ap-southeast-1.amazonaws.com/openai/v1/chat/completions",
      "toolCalling": true,
      "vision": false,
      "streaming": true,
      "maxInputTokens": 983040,
      "maxOutputTokens": 65536,
      "modelOptions": { "temperature": 1, "top_p": 0.99 },
      "supportsReasoningEffort": ["low", "medium", "high", "xhigh", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true
    }
  ]
}
```

> **Context budget:** `983040 + 65536 = 1048576`, the documented Ergo window. AWS's OpenCode sample lists `1048568`; the 8-token difference is not material. Only raise `maxOutputTokens` by lowering `maxInputTokens`.
>
> **Why 65,536 output tokens instead of 131,072?** Bedrock counts the **requested** `max_tokens`/`max_completion_tokens` against your per-model TPM quota when it admits a request. 65,536 keeps that reservation lower while still leaving plenty of room for Ergo's always-on reasoning. Raise it to `131072` (and lower `maxInputTokens` to `917504`) if your quota allows and you need the full output ceiling.
>
> **Provider name:** use `Amazon Ergo` rather than `Amazon Bedrock` or `AWS` so the models do not hide behind an installed AWS/Amazon Q extension's picker group.
>
> **`apiKey` must be non-empty** — the schema enforces `minLength: 1`. Use the `${input:...}` placeholder and populate it through **Chat: Manage Language Models**; that UI stores the key in the OS keychain and rewrites the value to `${input:chat.lm.secret.<id>}`.
>
> **Picker visibility:** on VS Code 1.146 a newly added provider stays invisible until **Chat: Manage Language Models** has been opened once in that window. Step 5 does that; if the model still does not appear, reopen the editor or reload the window.

### 2. Region and URL

| URL Region       | `global.amazon.ergo-1.0` | `us.amazon.ergo-1.0` |
| ---------------- | :----------------------: | :------------------: |
| `us-east-1`      |            ✅            |          ✅          |
| `us-east-2`      |            ✅            |          ✅          |
| `us-west-1`      |            ✅            |          ✅          |
| `us-west-2`      |            ✅            |          ✅          |
| `ap-southeast-1` |            ✅            |          ❌          |
| `eu-west-1`      |            ✅            |          ❌          |
| Other commercial |   ✅ (except China/ME)   |          ❌          |

Use the Region that matches your Bedrock API key. This guide uses `ap-southeast-1` (the Region validated on 2026-12-03). AWS's own examples use `us-west-2`; any supported commercial Region works with `global.amazon.ergo-1.0`, but the key must be from the same Region as the URL.

### 3. API key

1. Command Palette → **Chat: Manage Language Models**.
2. Find **Amazon Ergo** → **Update API Key**.
3. Paste the long-term Bedrock API key.

If the key is rejected, test the exact URL and key outside VS Code first:

```bash
curl -X POST "https://bedrock-runtime.ap-southeast-1.amazonaws.com/openai/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AWS_BEARER_TOKEN_BEDROCK" \
  -d '{
    "model": "global.amazon.ergo-1.0",
    "messages": [{ "role": "user", "content": "Say hello." }],
    "reasoning_effort": "medium",
    "max_completion_tokens": 8192
  }'
```

A `403 AccessDeniedException` means the IAM policy is missing; `403 UnrecognizedClientException` means the key is invalid, expired, or from another Region.

**Validated 2026-12-03 (`ap-southeast-1`):** the request above returned `Ergo endpoint OK` with `finish_reason: stop` and `usage: 73 prompt / 36 completion (32 reasoning) tokens`. A streaming request returned HTTP 200 with SSE `data:` chunks and `[DONE]`.

## Notes

- **VS Code cannot SigV4-sign requests.** Use a **Bedrock API key** (long-term, or a short-term token from `aws-bedrock-token-generator`), not an IAM access-key/secret pair — the key travels as a plain `Authorization: Bearer` token. Short-term keys expire and must be regenerated.
- **Reasoning cannot be disabled.** Ergo always reasons. `reasoning_effort: "none"` returns 400; lower the effort (`low`/`medium`) instead. AWS's own examples use `medium`.
- **Keep the output limit at or above 8,192 tokens.** Ergo spends part of the output budget on reasoning. A lower limit can return an empty answer with `finish_reason: "length"`.
- **Sampling:** the Hugging Face model card recommends `temperature: 1.0` and `top_p: 0.99`. Those are the values in the config above.
- **Tools:** the Bedrock model card lists **client-side tool use** as supported and the AWS sample shows a full tool-call round trip. OpenRouter's listing for the same model claims tools are unsupported — that is an OpenRouter passthrough limitation, not a Bedrock one. Prefer Bedrock for agent mode.
- **Structured outputs, prompt caching, and summarized reasoning** are supported on Bedrock. Implicit and explicit prompt caching both work; cached input is $0.03/M. In our 2026-12-03 streaming test, deltas carried only `content`/`role`/`refusal`; reasoning tokens appeared only in `usage.completion_tokens_details.reasoning_tokens`, so VS Code will not show a separate thinking block.
- **No vision.** Text in, text out. Screenshots and diagrams are not accepted in this release.
- **No `/models` endpoint.** `bedrock-runtime` does not implement OpenAI's `GET /models`. This does not affect a static `chatLanguageModels.json` entry, but tooling that lists models against the base URL will get `404 UnknownOperationException`.
- **Quota admission:** Bedrock reserves the requested output limit against the per-model TPM quota. If you see `429 ThrottlingException`, lower `maxOutputTokens`, retry later, or request a quota increase.
- **Zero data retention / zero operator access** on Bedrock. Prompts and outputs are not stored and are not used for training.
- **Open weights:** the weights are on [Hugging Face](https://huggingface.co/Amazon-FMR/Ergo) under the Amazon Ergo Open-Weights License (MXFP4 626 GB, MXFP8 1.17 TB, BF16 2.22 TB). Self-hosting is possible with vLLM or SGLang but is not practical for a VS Code endpoint.
- **OpenRouter alternative:** `amazon/ergo-1.0` on OpenRouter is a standard Bearer-token endpoint, but its listing says tools and `response_format` are unsupported, and its effective price can differ from Bedrock's list price. Use it only for plain chat, not Copilot agent mode.
- **Not Copilot-native.** No Copilot changelog entry for Ergo was found as of December 3, 2026; the custom endpoint is the route.

## Benchmarks

### Amazon-reported (launch, December 1, 2026)

| Benchmark                       | Ergo     | Kimi K3.1 Pro | GLM 5.3 |
| ------------------------------- | -------- | ------------- | ------- |
| FMR AI SWE (internal, pass@1)   | **65.4** | 58.6          | 44.3    |
| FMR Ultra Long Horizon (pass@1) | **20.5** | 13.1          | 9.7     |
| FMR Code Quality (rubric)       | **32.1** | 28.1          | 19.7    |
| DeepSWE (pass@1)                | 74.2     | **77.9**      | 69.5    |
| FrontierSWE v2 (score)          | **31.5** | 29.3          | 30.2†   |
| Terminal-Bench 4.0 (pass@1)     | 46.2     | **63.3**      | 36.9    |
| ProgramBench (almost resolved)  | 23.5     | **24.1**      | 14.8    |
| Terminal-Bench Science 0.1      | 21.3     | **35.7**      | 5.7†    |
| FrontierML (score)              | 24.5     | **29.6**†     | 19.6†   |
| AutomationBench-AA (AA score)   | 70.0†    | **73.3**†     | 62.2†   |
| GDPval-AA 1.0 (weighted score)  | 86.2     | **89.0**      | 87.4    |
| Briefcase-AA 1.1 (Elo)          | 1615†    | **1672**†     | 1498†   |

† Independently run public leaderboard result. Unmarked cells are Amazon's own runs.

**Read it carefully.** Ergo leads Amazon's three internal tests and FrontierSWE v2, and it edges Claude Opus 5.5 and GPT-6 Astra on two of twelve benchmarks (DeepSWE and AutomationBench-AA). It trails the closed frontier models badly on long-horizon work — Ultra Long Horizon 20.5 vs 44.9–72.6, FrontierSWE v2 31.5 vs 62.3–69.9, ProgramBench 23.5 vs 54.8–68.8. Amazon's own model card says first-attempt accuracy trails the strongest closed models and recommends letting the agent test and verify its own changes.

### Artificial Analysis (independent)

| Metric                           | Value                                     |
| -------------------------------- | ----------------------------------------- |
| AA Intelligence Index            | **38** (v5.0.2)                           |
| AA-Briefcase v1.1                | 1633 Elo                                  |
| AA-Omniscience v1.1              | 34.0% accuracy / 77.37% non-hallucination |
| AutomationBench-AA               | 69.0%                                     |
| CritPt v2 (Hard)                 | 38.0%                                     |
| FrontierCode-AA 2.0              | 28.8%                                     |
| GDP.pdf                          | 16.2%                                     |
| HLE-Diamond                      | 20.5%                                     |
| MLCR-AA                          | 30.6%                                     |
| Terminal-Bench 4.1               | 49.0%                                     |
| Terminal-Bench Science 0.1       | 19.5%                                     |
| Output speed                     | 291 tok/s (AA, Bedrock endpoint)          |
| Time to first answer token       | 17.14 s                                   |
| Cost per Intelligence Index task | $1.67                                     |
| Output tokens on the Index       | 171M (very verbose; median 107M)          |

Speed measurements vary widely by provider and harness: Amazon claims **400+ tok/s** on Bedrock (2,200 in the Turbo preview), AA measured **291 tok/s**, OpenRouter shows **144–216 tok/s**, and DataCamp reported a **~111 tok/s** median at launch. Measure it on your own workload.

## Pricing

On-demand Bedrock rates, USD per 1M tokens:

| Inference profile   | Input | Output | Cache read | Cache write (30-min TTL) |
| ------------------- | ----- | ------ | ---------- | ------------------------ |
| Global cross-Region | $1.00 | $3.00  | $0.03      | $1.25                    |
| US cross-Region     | $1.10 | $3.30  | $0.033     | $1.375                   |

- Flex and Batch tiers use the same per-token rates as Standard.
- Turbo mode (Trainium3SR, up to 2,200 tok/s) is in limited preview; pricing has not been announced.
- **Reasoning tokens are output tokens.** Ergo always thinks, so simple prompts cost more than the token counts suggest.
- Amazon's own task-level comparison: **$1.41 per AI SWE task** vs **$1.58 for Kimi K3.1 Pro**, at 14.3 minutes vs 21.7 minutes.
- Repo session model (500K input + 100K output): `0.5 × $1.00 + 0.1 × $3.00 = $0.80` per session; cost per intelligence point `$0.80 ÷ 38 ≈ $0.0211`.

## Validation log (2026-12-03)

Region `ap-southeast-1`, long-term Bedrock API key, model `global.amazon.ergo-1.0`.

| Check              | Result                                                                                             |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| Non-streaming chat | `200`; content `Ergo endpoint OK`; `finish_reason: stop`; 73 prompt / 36 completion (32 reasoning) |
| Streaming chat     | `200`; SSE `data:` chunks; `[DONE]` present                                                        |
| Reasoning field    | Deltas carried only `content` / `role` / `refusal`; reasoning tokens only in `usage`               |
| Auth               | `Authorization: Bearer <Bedrock API key>`                                                          |
| Quota              | No throttling with 8,192 requested output tokens                                                   |

Not yet validated: VS Code model picker, a full tool loop, long-context requests, and prompt caching.

## Troubleshooting

| Error                                                                       | Fix                                                                                                    |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `400 Invocation of model ID amazon.ergo-1.0 with in-region isn't supported` | Use `global.amazon.ergo-1.0` or `us.amazon.ergo-1.0` instead of the base model ID.                     |
| `400 The provided model identifier is invalid`                              | Call from a supported Region and confirm the account has Ergo access.                                  |
| `403 AccessDeniedException`                                                 | Check that the IAM user behind the key has `AmazonBedrockLimitedAccess` or the least-privilege policy. |
| `403 UnrecognizedClientException`                                           | Check the key value, expiry, and Region.                                                               |
| `429 ThrottlingException`                                                   | Lower `maxOutputTokens`, retry later, or request a quota increase.                                     |
| Empty answer, `finish_reason: "length"`                                     | Raise the output limit to at least 8,192 tokens.                                                       |
| Model missing from the picker                                               | Open **Chat: Manage Language Models** once in that window; check the provider `name`.                  |

## Sources

- [Amazon Ergo product page](https://aws.amazon.com/products/ergo/)
- [Amazon Ergo-1.0 model card (Bedrock)](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Use Amazon Ergo-1.0 with coding tools](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html)
- [Bedrock Chat Completions API](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-chat-completions.html)
- [Amazon Ergo launch announcement](https://www.aboutamazon.com/amazon-ergo)
- [Amazon-FMR/Ergo on Hugging Face](https://huggingface.co/Amazon-FMR/Ergo)
- [Artificial Analysis — Amazon Ergo](https://artificialanalysis.ai/models/amazon-ergo)
- [OpenRouter — Ergo 1.0](https://openrouter.ai/amazon/ergo-1.0)
- [AWS Builder Center: Ergo vs Claude, GPT, Gemini and Kimi](https://builder.aws.com/content/3MwARZ18VYTO0Gr7YCdkxMjBG1U/amazon-ergo-vs-claude-gpt-gemini-and-kimi-what-the-numbers-really-say)
