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
- **No vision — confirmed live.** Text in, text out. A request with an `image_url` content part (a 411-byte PNG) returns `400 {"error":{"message":"Model does not support Image modality","type":"invalid_request_error","code":"validation_error"}}`. Screenshots and diagrams are not accepted in this release.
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

> **DeepSeek and Qwen are not in this table.** Amazon's launch comparison covers only Kimi K3.1 Pro, GLM 5.3, Mistral Large 4, Muse Spark Open, Beam, Inkling 2 Small, and Nemotron 3 Ultra. Neither DeepSeek nor Qwen has published FMR-Bench, FrontierSWE v2, DeepSWE, ProgramBench, or FrontierML results, so there are no vendor-comparable cells to add — see the independent comparison below instead.

### Ergo vs DeepSeek and Qwen (independent)

Artificial Analysis runs all three on the same harness, so these cells are comparable — but at different effort tiers: Ergo at its fixed default, DeepSeek V4.1 Flash **1017** at **Max**, Qwen 4 Max at **xhigh**.

| Benchmark (AA v5.0.2)      | Ergo 1.0  | DeepSeek V4.1 Flash 1017 | Qwen 4 Max |
| -------------------------- | --------- | ------------------------ | ---------- |
| AA Intelligence Index      | 38        | 32                       | **43**     |
| AA-Briefcase v1.1 (Elo)    | 1633      | 1570                     | **1685**   |
| AA-Omniscience v1.1        | 34.0%     | 39.6%                    | **43.7%**  |
| AutomationBench-AA         | 69.0%     | 66.6%                    | **72.6%**  |
| HLE-Diamond                | 20.5%     | 25.3%                    | **44.9%**  |
| GDP.pdf                    | 16.2%     | 17.2%                    | **26.2%**  |
| Terminal-Bench 4.1         | **49.0%** | 32.3%                    | 47.5%      |
| Terminal-Bench-Science 0.1 | 19.5%     | 12.9%                    | **23.3%**  |
| FrontierCode-AA 2.0        | **28.8%** | 28.2%                    | 26.5%      |
| CritPt v2 (Hard Subset)    | 38.0%     | 25.0%                    | **43.0%**  |

**1017 is a historical DeepSeek build.** The `deepseek-flash` API name now serves 1214, released December 14, 2026; these 1017 results do not measure it. AA also scores 1017 at `high` effort (Index 29) and non-reasoning (19); the cells above are `max`. See [DeepSeek's setup guide](deepseek.md#current-build).

**Read it this way.** Qwen 4 Max leads Ergo on eight of ten rows, and by wide margins on HLE-Diamond (44.9% vs 20.5%) and GDP.pdf (26.2% vs 16.2%), so it is the stronger general-reasoning model. Ergo leads only on **Terminal-Bench 4.1** (49.0% vs 47.5%) and **FrontierCode-AA 2.0** (28.8% vs 26.5%). DeepSeek 1017 edges Ergo on three knowledge-heavy rows (HLE-Diamond, GDP.pdf, Omniscience) but trails it on every agentic-coding row except the near-tie on FrontierCode. Ergo's case remains speed and cost per task, not raw benchmark position.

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
- See [Monitor cost and usage](#monitor-cost-and-usage) for where to read actual spend, and [Alert on spend](#4-alert-on-spend) for the $10 budget and billing alarm.

## Monitor cost and usage

Ergo bills through Bedrock, so there is no per-model cost page in the Bedrock console. Use these three surfaces, cheapest first.

### 1. Per-request `usage` in the response

Every Ergo response returns token counts. Reasoning tokens are **inside** `completion_tokens`:

```json
{
  "prompt_tokens": 73,
  "completion_tokens": 36,
  "completion_tokens_details": { "reasoning_tokens": 32 },
  "total_tokens": 109,
  "prompt_tokens_details": { "cached_tokens": 0, "cache_write_tokens": 0 }
}
```

Multiply by the rates above. This request cost `73 × $1.00/1M + 36 × $3.00/1M ≈ $0.00018`. Fast, but it is **not** a running bill — VS Code discards it after the turn.

### 2. CloudWatch — near-real-time token totals

**CloudWatch → Metrics → All metrics → AWS/Bedrock**, filter `ModelId = global.amazon.ergo-1.0`. Ergo publishes:

| Metric                      | Maps to Bedrock price       |
| --------------------------- | --------------------------- |
| `InputTokenCount`           | Input                       |
| `OutputTokenCount`          | Output (includes reasoning) |
| `CacheReadInputTokenCount`  | Cache read                  |
| `CacheWriteInputTokenCount` | Cache write                 |
| `Invocations`               | Request count               |

To read totals instead of a line chart, open the **Source** tab (or use this URL shape) with `view: "singleValue"`, `stat: "Sum"`, and `period: 86400`:

```text
https://<region>.console.aws.amazon.com/cloudwatch/home?region=<region>#metricsV2:graph=~(view~'singleValue~stacked~false~metrics~(~(~'AWS*2fBedrock~'InputTokenCount~'ModelId~'global.amazon.ergo-1.0~(id~'m1~stat~'Sum~period~86400)))~region~'<region>~start~'-PT24H~end~'P0D)
```

Then compute cost:

```text
cost ≈ Input/1M × $1.00 + Output/1M × $3.00
     + CacheRead/1M × $0.03 + CacheWrite/1M × $1.25
```

CloudWatch values are rounded in the `singleValue` view, so treat the result as an estimate. Metrics appear within a few minutes; billing appears the next day.

### 3. Cost Explorer — actual billed dollars

**Billing and Cost Management → Cost Explorer**, then:

1. Set the date range to **Month to date** (or last 7 days).
2. **Group by → Service**, and confirm **Amazon Bedrock** appears.
3. Switch **Group by → Usage type** to split input, output, cache-read, and cache-write line items.

> **Cost Explorer lags about 24 hours.** A brand-new account can show `No services` when you filter for Bedrock on the same day you first used it — the service list only contains services with posted cost. Wait a day and re-check.

For per-request attribution (which call, which IAM principal, which token type), enable **Bedrock model invocation logging** to S3 or CloudWatch Logs; CloudWatch metrics and Cost Explorer are aggregates only. The detailed route is **AWS Data Exports (CUR 2.0)**, whose Bedrock usage types look like `USE1-<model>-input-tokens`, `-output-tokens`, `-cache-read-input-token-count`, and `-cache-write-input-token-count`.

### Measured example (2026-12-03)

Eleven Ergo calls in one day, `ap-southeast-1`, global cross-Region profile:

| Metric                      | Value (24h) | Rate     | Cost        |
| --------------------------- | ----------- | -------- | ----------- |
| `InputTokenCount`           | 259         | $1.00/1M | $0.0003     |
| `OutputTokenCount`          | 2.68 K      | $3.00/1M | $0.0080     |
| `CacheReadInputTokenCount`  | 1.67 M      | $0.03/1M | $0.0501     |
| `CacheWriteInputTokenCount` | 239 K       | $1.25/1M | $0.2988     |
| `Invocations`               | 11          | —        | —           |
| **Total**                   |             |          | **≈ $0.36** |

**Cache writes dominated (62% of cost), not output tokens.** VS Code sends a large system prompt plus up to 128 tool definitions, and Bedrock re-writes that prefix to the prompt cache whenever the context shifts. Cache read is cheap ($0.03/M), so caching is still net positive — but reducing context churn per turn saves more than shortening answers.

### 4. Alert on spend

Two mechanisms, and they differ in what they can scope:

|         | AWS Budgets                  | CloudWatch billing alarm |
| ------- | ---------------------------- | ------------------------ |
| Scope   | Per service, tag, or account | **Account-wide only**    |
| Trigger | Actual _and_ forecasted      | Actual only              |
| Region  | Any                          | **`us-east-1` only**     |
| Refresh | ~6–24 h                      | ~6 h                     |
| Cost    | First 2 free, then billed    | Free                     |

Both are **notifications only** — see [What these do not do](#what-these-do-not-do).

#### 4.1 Prerequisite: enable billing alerts

The `AWS/Billing` namespace stays empty until this is on, so do it first — the budget does not need it, the CloudWatch alarm does.

1. **Billing and Cost Management** → **Billing preferences**.
2. Under **Alert preferences**, choose **Edit**.
3. Enable **CloudWatch billing alerts** (and optionally **AWS Free Tier alerts**), then **Update**.
4. Leave **PDF invoices by email** as-is.

> Already enabled on this account as of 2026-12-03. The page reports **CloudWatch billing alerts → Delivered** when it is on.

#### 4.2 AWS Budget — step by step

1. **Billing and Cost Management** → **Budgets** → **Create budget**.
2. **Budget setup** → **Customize (advanced)**.
   - The **Use a template (simplified)** path offers an **AI cost budget** covering Bedrock, Kiro, and Quick with a fixed 100% alert — but after creation you can change **only the amount**. Use advanced to control thresholds and recipients.
3. **Budget types** → **Cost budget** → **Next**.
4. **Set your budget**:

   | Field                 | Value                        |
   | --------------------- | ---------------------------- |
   | Budget name           | `Amazon Bedrock monthly $10` |
   | Period                | `Monthly`                    |
   | Budget renewal type   | `Recurring budget`           |
   | Start month           | current month                |
   | Budgeting method      | `Fixed`                      |
   | Enter budgeted amount | `10`                         |

5. **Budget scope** → optionally **Filter specific AWS cost dimensions** → **Dimension: Service** → **Values: Amazon Bedrock**. Leave **All AWS services** if Bedrock is not yet listed (see the warning below).
6. **Next** → **Configure alerts** → **Add an alert threshold** (up to 5):

   | Field            | Alert #1     | Alert #2     |
   | ---------------- | ------------ | ------------ |
   | Threshold        | `100` %      | `100` %      |
   | Trigger          | `Actual`     | `Forecasted` |
   | Email recipients | your address | your address |

   `Forecasted` warns while the month is still running; `Actual` confirms it happened. Add both.

7. **Next** → **Attach actions** → skip (this is where enforcement lives — see below).
8. **Next** → **Review** → **Create budget**.

> **Bedrock may not be selectable as a service filter yet.** On a new account the Service dimension lists only services that already have posted cost, so filtering for `Bedrock` returns `No services found` until the first Bedrock charge posts — typically the next day. Until then scope the budget to **All AWS services**, then narrow it later via budget → **Edit** → **Scope**.

> **Bedrock-only is not otherwise possible.** There is no Ergo-level cost dimension. `Product attribute - new` appears in the filter ("Only available with Amazon Bedrock") but its value list is empty until Bedrock cost posts. For per-model attribution use **model invocation logging** or **CUR 2.0**, not budgets.

#### 4.3 CloudWatch billing alarm — step by step

Region must be **US East (N. Virginia) `us-east-1`** — the billing metric does not exist in any other Region, even though your Bedrock traffic is in `ap-southeast-1`.

1. Switch the console Region to **us-east-1**.
2. **CloudWatch** → **Alarms** → **Create alarm**.
3. **Data source: Metrics**, **Type: Classic** → **Select metric**.
4. **Billing** → **Total Estimated Charge** → tick the single `USD / EstimatedCharges` row → **Select metric**.
5. Confirm the metric panel:

   | Field     | Value              |
   | --------- | ------------------ |
   | Namespace | `AWS/Billing`      |
   | Metric    | `EstimatedCharges` |
   | Currency  | `USD`              |
   | Statistic | `Maximum`          |
   | Period    | `6 hours`          |

6. **Conditions** → **Threshold type: Static** → **Greater** → threshold `10` → **Next**.
7. **Configure actions** → **Alarm state trigger: In alarm** → **Create new topic**:
   - Topic name: `bedrock-billing-alerts`
   - Email endpoints: your address
   - **Create topic**
8. **Next** → **Add alarm details** → name `Bedrock-EstimatedCharges-USD-10`, optional description → **Next**.
9. **Preview and create** → **Create alarm**.

A new alarm reports **Insufficient data** until the first billing datapoint arrives (~6 hours). That is expected, not a fault.

> **Confirm the SNS subscription.** SNS does not deliver to an email endpoint until the recipient clicks the link AWS emails them. Until then the alarm fires but no message arrives. Check **SNS → Subscriptions** for `PendingConfirmation`.

#### 4.4 Verify the setup

| Check                        | Where                                | Expected                                           |
| ---------------------------- | ------------------------------------ | -------------------------------------------------- |
| Budget exists and is healthy | Budgets list                         | `OK` / `Healthy`, amount used `$0.00 of $10.00`    |
| Alerts attached              | Budget → Alerts                      | 2 alerts, 100% actual + 100% forecasted            |
| Budget email verified        | Budget → Email verification          | status not `Pending`                               |
| SNS subscription confirmed   | SNS → Subscriptions                  | `Confirmed`, not `PendingConfirmation`             |
| Alarm created                | CloudWatch → Alarms (us-east-1)      | `Bedrock-EstimatedCharges-USD-10`, actions enabled |
| Billing metric exists        | CloudWatch → Metrics → `AWS/Billing` | `EstimatedCharges` with `Currency=USD`             |

> **Budget recipients must verify.** Addresses added on or after **September 30, 2026** receive a verification email and get no alerts until they confirm. Resend from the budget's **Email verification** panel via **Send verifications**.

#### What these do not do

Neither mechanism **stops or throttles** spend. When $10 is crossed the endpoint keeps serving and billing continues — AWS has no hard spend cap for Bedrock. Billing data is also 6–24 hours behind, so any response is retrospective.

If you want actual enforcement, **Budgets Actions** (step 7 above) can apply an **IAM deny policy** or **SCP** automatically or after manual approval:

```json
{ "Effect": "Deny", "Action": "bedrock:InvokeModel*", "Resource": "*" }
```

Target the IAM user behind the Bedrock API key. It genuinely cuts Ergo off — and everything else on Bedrock — until you remove the policy, so a false positive breaks the chat session mid-task. For a $10 exploratory budget, prefer alerts and use a deny policy at a much higher threshold with manual approval.

Faster manual kill switches: delete the Bedrock API key (**Bedrock → API keys**), or remove `AmazonBedrockLimitedAccess` from the IAM user.

#### Configured 2026-12-03

| Resource | Name                              | Configuration                                                                                                                              |
| -------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Budget   | `Amazon Bedrock monthly $10`      | $10/month, recurring, alerts at 100% **actual** and 100% **forecasted**, email `jerome2kph@gmail.com`                                      |
| Alarm    | `Bedrock-EstimatedCharges-USD-10` | `EstimatedCharges` > 10 USD, Maximum, 6 h, SNS `bedrock-billing-alerts`                                                                    |
| Scope    | —                                 | **Account-wide.** Bedrock had no posted cost on 2026-12-03, so the service filter was unavailable. Narrow the budget once Bedrock appears. |

## Validation log (2026-12-03)

Region `ap-southeast-1`, long-term Bedrock API key, model `global.amazon.ergo-1.0`.

| Check              | Result                                                                                             |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| Non-streaming chat | `200`; content `Ergo endpoint OK`; `finish_reason: stop`; 73 prompt / 36 completion (32 reasoning) |
| Streaming chat     | `200`; SSE `data:` chunks; `[DONE]` present                                                        |
| Reasoning field    | Deltas carried only `content` / `role` / `refusal`; reasoning tokens only in `usage`               |
| Auth               | `Authorization: Bearer <Bedrock API key>`                                                          |
| Quota              | No throttling with 8,192 requested output tokens                                                   |
| Vision             | `400 validation_error: Model does not support Image modality` on an `image_url` content part       |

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
