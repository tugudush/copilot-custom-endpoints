# Pricing

> **Last updated:** December 31, 2026.

> **GitHub Copilot bills by AI credits** (usage-based billing since June 1, 2026): every interaction burns credits based on actual token consumption, and agent-mode tasks consume far more than simple Q&A — a Pro+ allowance of 7,000 credits can disappear fast on frontier models. Cheaper alternative models (DeepSeek V4.1 Flash, MiMo, Qwen) are often **5–55× less cost** than the Copilot defaults; the table below shows the exact comparison.
>
> 1 AI credit = $0.01 USD. All paid plans include a monthly credit allowance:
>
> | Plan | Price/mo | Base credits | Flex allotment | Total monthly |
> | ---- | -------- | ------------ | -------------- | ------------- |
> | Pro  | $10      | 1,000        | 500            | **1,500**     |
> | Pro+ | $39      | 3,900        | 3,100          | **7,000**     |
> | Max  | $100     | 10,000       | 10,000         | **20,000**    |
>
> Code completions remain unlimited and **not** billed. Auto model selection gets a 10% discount.

All prices below are in **USD per 1M tokens** (non-cached). To convert to AI credits, multiply by 100 (e.g., $5.00/1M = 500 credits/1M). The DeepSeek row uses peak rates for the comparison; its official off-peak rates are half. Provider promotions are shown separately in the notes; OpenRouter's effective, batch, or free-provider prices are excluded. Every pricing cell comes from first-party provider pricing or GitHub Copilot's official billing table, never OpenRouter.

All models are listed together below, sorted by Cost per intelligence ascending (lower is better). Models without a Cost per intelligence are ordered by estimated session cost ascending. Session cost assumes ~10K input + ~2K output tokens per turn, 50 turns.

AA Intelligence Index values use the **v5.0–v5.0.2** scale (with **Gemini Helium**, **Claude Opus 5.6**, and **Claude Sonnet 5.6** entering on **v5.1**, and **Kimi K3.2 Flash** on **v5.1.1**); per-model measurement caveats (thinking level, index version) live in [benchmarks.md](benchmarks.md).

| Model                        | Provider  | Cost per intelligence | Intelligence Score | Input (per 1M)                | Cached input                  | Output (per 1M)               | Est. session | Context window |
| ---------------------------- | --------- | --------------------- | ------------------ | ----------------------------- | ----------------------------- | ----------------------------- | ------------ | -------------- |
| **Claude Haiku 5.5**         | Anthropic | **~$0.0028**          | **36.2**           | $0.10 (≤100K) / $0.50 (>100K) | $0.01 (≤100K) / $0.05 (>100K) | $0.50 (≤100K) / $2.50 (>100K) | ~$0.10       | 1M             |
| **GPT-6 Luna**               | OpenAI    | **~$0.0036**          | **27.8**           | $0.10                         | $0.01                         | $0.50                         | ~$0.10       | 1M             |
| **MiMo V2.6 Flash**          | Xiaomi    | **~$0.0037**          | **26.7**           | $0.14                         | $0.0028                       | $0.28                         | ~$0.10       | 1M             |
| **GLM 5.3 Flash**            | Z.ai      | **~$0.0045**          | **27.8**           | $0.15                         | $0.03                         | $0.50                         | ~$0.13       | 1M             |
| **MiniMax M3.1 Flash**       | MiniMax   | **~$0.0047**          | **28.9**           | $0.15                         | $0.015                        | $0.60                         | ~$0.14       | 1M             |
| **Kimi K3.2 Flash**          | Moonshot  | **~$0.0061**          | **44**             | $0.30                         | $0.006                        | $1.20                         | ~$0.27       | 1M             |
| **DeepSeek V4.1 Flash 1214** | DeepSeek  | **~$0.0066**          | **41**             | $0.30                         | $0.006                        | $1.20                         | ~$0.27       | 1M             |
| **MiMo V2.6 Pro**            | Xiaomi    | **~$0.0102**          | **29.9**           | $0.435                        | $0.0036                       | $0.87                         | ~$0.30       | 1M             |
| **MiniMax M4**               | MiniMax   | **~$0.0151**          | **47**             | $0.80                         | $0.05                         | $3.10                         | ~$0.71       | 1M             |
| **GPT-6.1 Terra**            | OpenAI    | **~$0.0196**          | **51**             | $1.00                         | $0.05                         | $5.00                         | ~$1.00       | 1M             |
| **Amazon Ergo 1.0**          | Amazon    | **~$0.0211**          | **38**             | $1.00                         | $0.03                         | $3.00                         | ~$0.80       | 1M             |
| **Gemini 3.8 Flash**         | Google    | **~$0.0246**          | **30.5**           | $0.75                         | $0.075                        | $3.75                         | ~$0.75       | 1M             |
| **GLM 5.4**                  | Z.ai      | **~$0.0271**          | **42**             | $1.40                         | $0.26                         | $4.40                         | ~$1.14       | 1M             |
| **Gemini Helium**            | Google    | **~$0.0273**          | **55**             | $1.50                         | $0.075                        | $7.50                         | ~$1.50       | 1M             |
| **Gemini 4 Hydrogen**        | Google    | **~$0.0278**          | **54**             | $1.50                         | $0.075                        | $7.50                         | ~$1.50       | 1M             |
| **Qwen 4 Max**               | DashScope | **~$0.0279**          | **43**             | $1.50                         | $0.075                        | $4.50                         | ~$1.20       | 1M             |
| **Muse Spark 1.3**           | Meta      | **~$0.0288**          | **36.4**           | $1.25                         | $0.15                         | $4.25                         | ~$1.05       | 1M             |
| **Gemini 4 Carbon**          | Google    | **~$0.0333**          | **60**             | $2.00                         | $0.10                         | $10.00                        | ~$2.00       | 1M             |
| **Claude Sonnet 5.6**        | Anthropic | **~$0.0339**          | **59**             | $2.00                         | $0.10                         | $10.00                        | ~$2.00       | 1M             |
| **GPT-6.2 Sol**              | OpenAI    | **~$0.0349**          | **57.3**           | $2.00                         | $0.10                         | $10.00                        | ~$2.00       | 1M             |
| **GLM 5.3**                  | Z.ai      | **~$0.0360**          | **31.7**           | $1.40                         | $0.26                         | $4.40                         | ~$1.14       | 1M             |
| **GPT-6.1 Sol**              | OpenAI    | **~$0.0367**          | **54.5**           | $2.00                         | $0.10                         | $10.00                        | ~$2.00       | 1M             |
| **Claude Sonnet 5.5**        | Anthropic | **~$0.0369**          | **54.2**           | $2.00                         | $0.10                         | $10.00                        | ~$2.00       | 1M             |
| **Gemini 4 Argon**           | Google    | **~$0.0397**          | **50.4**           | $2.00                         | $0.10                         | $10.00                        | ~$2.00       | 1M             |
| **Kimi K3.1 Pro**            | Moonshot  | **~$0.0435**          | **46**             | $2.00                         | $0.20                         | $10.00                        | ~$2.00       | 1M             |
| **GPT-6 Sol**                | OpenAI    | **~$0.0455**          | **44**             | $2.00                         | $0.20                         | $10.00                        | ~$2.00       | 1M             |
| **Grok 4.7**                 | xAI       | **~$0.0457**          | **35**             | $2.00                         | $0.50                         | $6.00                         | ~$1.60       | 500K           |
| **Qwen 3.8 Max**             | DashScope | **~$0.0476**          | **33.6**           | $2.00                         | $0.25                         | $6.00                         | ~$1.60       | 1M             |
| **Gemini 4 Neon**            | Google    | **~$0.0492**          | **61**             | $3.00                         | $0.15                         | $15.00                        | ~$3.00       | 1M             |
| **Claude Opus 5.6**          | Anthropic | **~$0.0615**          | **65**             | $4.00                         | $0.20                         | $20.00                        | ~$4.00       | 1M             |
| **Claude Opus 5.5**          | Anthropic | **~$0.0685**          | **58.4**           | $4.00                         | $0.20                         | $20.00                        | ~$4.00       | 1M             |
| **MiMo V2.6 Pro UltraSpeed** | Xiaomi    | **~$0.1018**          | **29.9**           | $4.35                         | $0.036                        | $8.70                         | ~$3.05       | 1M             |
| **Claude Fable 5.2**         | Anthropic | **~$0.1231**          | **65**             | $8.00                         | $0.20                         | $40.00                        | ~$8.00       | 1M             |
| **GPT-6.3 Astra**            | OpenAI    | **~$0.1250**          | **64**             | $8.00                         | $0.40                         | $40.00                        | ~$8.00       | 1M             |
| **GPT-6.2 Astra**            | OpenAI    | **~$0.1288**          | **62.1**           | $8.00                         | $0.40                         | $40.00                        | ~$8.00       | 1M             |
| **GPT-6 Astra**              | OpenAI    | **~$0.1757**          | **56.9**           | $10.00                        | $1.00                         | $50.00                        | ~$10.00      | 1M             |
| **Claude Fable 5.1**         | Anthropic | **~$0.2012**          | **49.7**           | $10.00                        | $0.25                         | $50.00                        | ~$10.00      | 1M             |

Cost per intelligence = estimated session cost ÷ Intelligence Index score. Session cost assumes ~10K input + ~2K output tokens per turn, 50 turns.

> **Notes:**
>
> - **DeepSeek:** 1214 retains 1017's rates. Peak rates apply 01:00–04:00 and 06:00–10:00 UTC on weekdays excluding Chinese public holidays; off-peak rates are half. Its AA score is 41 at `max` effort; cost per intelligence is ~$0.27 ÷ 41. The direct VS Code setup is not yet validated on 1214; see [deepseek.md](models/deepseek.md).
> - **MiMo:** cache-miss rates shown; a Token Plan subscription with discounted rates is also available.
> - **Anthropic:** cache reads and writes are billed separately. Haiku 5.5 is the only Claude model with prompt-length tiering (≤100K rates shown); Fast mode is $8 / $40 per 1M.
> - **Claude Opus 5.6 / Sonnet 5.6:** released December 21, 2026 at the same flat token rates as Opus 5.5 / Sonnet 5.5 across the full 1M window (128K max output; Batch API 50% off; cache reads at 0.05× input, 5m/1h cache writes at 1.25×/2× input — Opus 5.6: $5 / $8, Sonnet 5.6: $2.50 / $4). Opus 5.6 Fast mode (up to 2.5× speed) is $8 / $40 per 1M (live on Google Cloud; coming to native Claude Platform); Sonnet 5.6 has no Fast mode. Both always think (`medium` default effort; `low`–`max`). In GitHub Copilot, Sonnet 5.6 is GA on Pro through Enterprise (default enablement), while Opus 5.6 is GA on Pro+ through Enterprise and requires 30-day data retention for safety classifiers (off by default for orgs without ZDR). Their AA scores (**65** and **59**) are at `max` effort on Intelligence Index v5.1; AA measures both as very verbose at `max` (199k and 221k output tokens/task vs a 59.5k median), though `xhigh` / `high` cut task cost sharply — see [benchmark provenance](benchmarks.md#footnotes).
> - **OpenAI:** GPT-6 Sol, GPT-6.1 Sol, GPT-6.2 Sol, and Luna bill cache writes at 1.25× input; requests over 272K input cost 2× input and cache rates with 1.5× output. For GPT-6.2 Sol, that means $4 input / $0.20 cached input / $5 cache write / $15 output per 1M on long-context requests, versus $2 / $0.10 / $2.50 / $10 at the standard tier. The session estimate excludes cache writes and assumes each turn remains in the standard tier. GPT-6.2 Astra's cached input is 60% off GPT-6 Astra's.
> - **GPT-6.3 Astra:** OpenAI and Copilot both charge $8 input / $0.40 cached input / $10 cache write / $40 output per 1M tokens at ≤272K input per request. Above 272K, those rates are $16 / $0.80 / $20 / $60. The ~$8 session estimate excludes caching and cache writes and assumes each turn stays in the standard tier. Copilot access requires Pro+, Max, Business, or Enterprise, with gradual rollout. Its AA score is 64 at `max` effort; see [benchmark provenance](benchmarks.md#footnotes).
> - **GPT-6.2 Sol:** The existing pricing row is unchanged after checking [OpenAI](https://developers.openai.com/api/docs/models/gpt-6.2-sol) and [Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing) on December 6, 2026. Its 57.3 AA score is at `max` effort; Zapier's AutomationBench result is 41.2% at `high`. See [benchmark provenance](benchmarks.md#footnotes).
> - **Gemini 4 Argon / Carbon:** introductory rates through November 30, 2026, then double to $4 / $0.20 cache / $20 per 1M on December 1. Explicit caching is unsupported; output includes thinking tokens. Batch and Flex are half price; Priority is $3.60 / $18. Carbon spends more tokens per task than Argon at identical rates.
> - **Gemini 4 Hydrogen:** flat rates across the full 1M window, unaffected by the December 1 step. Batch and Flex are half price ($0.75 / $3.75); Priority is $2.70 / $13.50; a free tier is available in AI Studio. Always thinks — token spend rises with the thinking level.
> - **Gemini Helium:** succeeds Gemini 4 Hydrogen at the same flat $1.50 / $0.075 implicit cache / $7.50 per 1M rates across the full 1M window (Copilot GA on Pro through Enterprise with usage-based billing; free tier also available in AI Studio). Batch and Flex are half price ($0.75 / $3.75); Priority is $2.70 / $13.50. Explicit caching is unsupported; implicit caching needs prompts of at least 4,096 tokens. Supports five thinking levels (`minimal`, `low`, `medium`, default `high`, `xhigh`) — token spend rises with the thinking level. Its AA score is 55 at `xhigh` on Intelligence Index v5.1 (50 at default `high`); see [benchmark provenance](benchmarks.md#footnotes).
> - **Gemini 4 Neon:** flat rates across the full 1M window with no December 1 step (50% above Carbon's intro rates, 25% below Carbon's December rates). Explicit caching is unsupported; implicit caching needs prompts of at least 4,096 tokens; Gemini API paid tier only, no free tier. Always thinks (`minimal` is rejected) — token spend rises with the thinking level.
> - **Kimi K3.2 Flash:** released December 21, 2026; flat $0.30 input / $0.006 cached input / $1.20 output per 1M across the full 1M window (cache writes $0.30 for 5m, $0.60 for 1h). Its AA score (**44** at `max` effort) is the **v5.1.1** composite — 41 `xhigh`, 39 `high`, 33 `medium`, 28 `low` — and AA measures it as very verbose at `max` (297K output tokens/task vs a 134K median), so real sessions at `max` cost more than the $0.27 estimate; cost per intelligence is ~$0.27 ÷ 44 ≈ $0.0061. Live-validated in VS Code 1.151.1 on 2026-12-31 (chat + tool loop); works direct without the proxy on 1.151.1+. See [kimi.md](models/kimi.md).
> - **Kimi K3.1 Pro, MiniMax M4 and MiniMax M3.1 Flash:** all always think, so control cost with `reasoning_effort`. M4's $0.71 session estimate uses 500K uncached input and 100K output tokens, and $0.71 ÷ 47 ≈ $0.0151; real reasoning-token usage varies. M4 is not yet VS Code-validated. See [kimi.md](models/kimi.md) and [minimax.md](models/minimax.md).
> - **Amazon Ergo 1.0:** Bedrock global cross-Region rates; US cross-Region is $1.10 / $3.30 / $0.033 cache. Always thinks, so output spend includes reasoning; text-only. Endpoint wire-validated 2026-12-03; not yet VS Code-validated. See [amazon-ergo.md](models/amazon-ergo.md).
> - **Muse Spark 1.3:** the day-one `muse-spark-1.3-contributor` SKU is excluded because Meta may train future models on its prompts and completions.
> - **Qwen:** Qwen 3.8 Max pricing is tiered by input tokens per request (non-thinking rates shown); new Model Studio users get 1M input + 1M output free tokens per model for 90 days. Qwen 4 Max has a single rate set on Model Studio's international console, used here.
> - **GLM 5.4:** Launched for pay-as-you-go API on December 2, 2026 at the same token rates as GLM 5.3. Artificial Analysis scores it 42 (Intelligence Index v5.0.2, `max` reasoning, read December 5, 2026); its session cost is the same token-based estimate as GLM 5.3, so cost per intelligence is ~$1.14 ÷ 42.
> - Artificial Analysis measures several models as very verbose (Qwen 4 Max: 127M output tokens on its Intelligence Index run vs a 65.4M median), so real sessions can cost more than the modeled token counts.
> - For typical Copilot chat usage (short-to-medium prompts), you'll almost always fall in the lowest pricing tier.

> Prices last broadly verified: December 3, 2026; MiniMax M4 verified December 5, GPT-6.2 Sol verified December 6, GPT-6.3 Astra verified December 12, DeepSeek verified December 16, Gemini Helium verified December 19, Claude Opus 5.6 / Sonnet 5.6 verified December 22, and Kimi K3.2 Flash verified December 31, 2026. Always check the official pages for the latest rates:
>
> - [GitHub Copilot models & pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
> - [Amazon Bedrock Ergo pricing](https://aws.amazon.com/products/ergo/pricing/)
> - [Amazon Ergo-1.0 model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
> - [Amazon Ergo announcement](https://www.aboutamazon.com/amazon-ergo)
> - [Artificial Analysis Amazon Ergo](https://artificialanalysis.ai/models/amazon-ergo)
> - [OpenAI pricing](https://openai.com/api/pricing/)
> - [OpenAI GPT-6.3 Astra API details](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
> - [GitHub Copilot GPT-6.3 Astra release](https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/)
> - [OpenAI GPT-6.2 Astra and Sol announcement](https://openai.com/index/introducing-gpt-6-2-astra-sol/)
> - [OpenAI GPT-6.2 Sol API details](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
> - [GitHub Copilot GPT-6.2 Astra and Sol release](https://github.blog/changelog/2026-11-17-openais-gpt-6-2-astra-and-gpt-6-2-sol-now-available/)
> - [OpenAI GPT-6 Sol and Luna announcement](https://openai.com/index/introducing-gpt-6-sol-and-luna/)
> - [OpenAI GPT-6 Sol API details](https://developers.openai.com/api/docs/models/gpt-6-sol)
> - [OpenAI GPT-6 Luna API details](https://developers.openai.com/api/docs/models/gpt-6-luna)
> - [OpenAI GPT-6.1 Sol announcement](https://openai.com/index/introducing-gpt-6-1-sol/)
> - [OpenAI GPT-6.1 Sol API details](https://developers.openai.com/api/docs/models/gpt-6.1-sol)
> - [OpenAI GPT-6.1 Terra announcement](https://openai.com/index/introducing-gpt-6-1-terra/)
> - [OpenAI GPT-6.1 Terra API details](https://developers.openai.com/api/docs/models/gpt-6.1-terra)
> - [GitHub Copilot GPT-6.1 Terra release](https://github.blog/changelog/2026-10-26-gpt-6-1-terra-in-github-copilot)
> - [Anthropic (Claude) pricing](https://platform.claude.com/docs/en/about-claude/pricing)
> - [Anthropic Claude Opus 5.6 and Sonnet 5.6 announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
> - [Anthropic Opus 5.6 API docs](https://platform.claude.com/docs/en/models/opus-5-6/overview)
> - [Anthropic Sonnet 5.6 API docs](https://platform.claude.com/docs/en/models/sonnet-5-6/overview)
> - [GitHub Copilot Claude Opus 5.6 and Sonnet 5.6 release](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)
> - [Artificial Analysis Claude Opus 5.6](https://artificialanalysis.ai/models/claude-opus-5-6) and [Claude Sonnet 5.6](https://artificialanalysis.ai/models/claude-sonnet-5-6)
> - [Anthropic Claude Fable 5.2 announcement](https://www.anthropic.com/claude-fable-and-mythos-5-2)
> - [GitHub Copilot Claude Fable 5.2 release](https://github.blog/changelog/2026-11-09-claude-fable-5-2-in-github-copilot)
> - [Artificial Analysis Claude Fable 5.2](https://artificialanalysis.ai/models/claude-fable-5-2)
> - [Anthropic Claude Opus 5.5 announcement](https://www.anthropic.com/claude-opus-5-5)
> - [Anthropic Opus 5.5 API docs](https://platform.claude.com/docs/en/models/opus-5-5/overview)
> - [Anthropic Claude Sonnet 5.5 announcement](https://www.anthropic.com/claude-sonnet-5-5)
> - [Anthropic Claude Haiku 5.5 announcement](https://www.anthropic.com/claude-haiku-5-5)
> - [Anthropic Claude Haiku 5.5 system card](https://www.anthropic.com/claude-haiku-5-5-system-card)
> - [GitHub Copilot Claude Haiku 5.5 release](https://github.blog/changelog/2026-10-07-claude-haiku-5-5-in-github-copilot)
> - [GitHub Copilot Claude Sonnet 5.5 release](https://github.blog/changelog/2026-09-28-claude-sonnet-5-5-in-github-copilot)
> - [GitHub Copilot GPT-6 Sol and Luna release](https://github.blog/changelog/2026-09-22-openais-gpt-6-sol-and-gpt-6-luna-now-available)
> - [GitHub Copilot GPT-6.1 Sol release](https://github.blog/changelog/2026-09-29-gpt-6-1-sol-in-github-copilot)
> - [GitHub Copilot Claude Opus 5.5 release](https://github.blog/changelog/2026-09-22-claude-opus-5-5-is-now-available-in-github-copilot)
> - [GitHub Copilot supported models](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
> - [Artificial Analysis GPT-6 Sol](https://artificialanalysis.ai/models/gpt-6-sol), [GPT-6 Luna](https://artificialanalysis.ai/models/gpt-6-luna), [GPT-6.1 Sol](https://artificialanalysis.ai/models/gpt-6-1-sol), [GPT-6.1 Terra](https://artificialanalysis.ai/models/gpt-6-1-terra), [GPT-6.2 Astra](https://artificialanalysis.ai/models/gpt-6-2-astra), [GPT-6.2 Sol](https://artificialanalysis.ai/models/gpt-6-2-sol), [Claude Opus 5.5](https://artificialanalysis.ai/models/claude-opus-5-5), [Claude Sonnet 5.5](https://artificialanalysis.ai/models/claude-sonnet-5-5), [Claude Haiku 5.5](https://artificialanalysis.ai/models/claude-haiku-5-5), [MiMo-V2.6-Flash](https://artificialanalysis.ai/models/mimo-v2-6-flash), [Gemini 4 Argon](https://artificialanalysis.ai/models/gemini-4-argon), [Muse Spark 1.3](https://artificialanalysis.ai/models/muse-spark-1-3), [Kimi K3.1 Pro](https://artificialanalysis.ai/models/kimi-k3-1-pro), and [MiniMax-M3.1-Flash](https://artificialanalysis.ai/models/minimax-m3-1-flash)
> - [Google Gemini pricing](https://ai.google.dev/pricing)
> - [Google Gemini 4 Carbon announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)
> - [Google Gemini 4 Carbon availability](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)
> - [Google Gemini 4 Carbon model card](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Carbon-Model-Card.pdf)
> - [GitHub Copilot Gemini 4 Carbon release](https://github.blog/changelog/2026-11-10-gemini-4-carbon-in-github-copilot)
> - [Artificial Analysis Gemini 4 Carbon](https://artificialanalysis.ai/models/gemini-4-carbon)
> - [Google Gemini Helium announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
> - [Google Gemini Helium API guide](https://aistudio.google.com/docs/whats-new-gemini-helium)
> - [Google Gemini Helium model card](https://deepmind.google/models/model-cards/gemini-helium/)
> - [Google Gemini Helium pricing](https://aistudio.google.com/docs/pricing#gemini-helium)
> - [GitHub Copilot Gemini Helium release](https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/)
> - [Artificial Analysis Gemini Helium](https://artificialanalysis.ai/models/gemini-helium)
> - [Google Gemini 4 Hydrogen announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)
> - [Google Gemini 4 Hydrogen model card](https://deepmind.google/models/model-cards/gemini-4-hydrogen/)
> - [Google Gemini 4 Hydrogen pricing](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-hydrogen)
> - [Artificial Analysis Gemini 4 Hydrogen](https://artificialanalysis.ai/models/gemini-4-hydrogen)
> - [Google Gemini 4 Neon announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)
> - [Google Gemini 4 Neon API guide](https://aistudio.google.com/docs/whats-new-gemini-4-neon)
> - [Google Gemini 4 Neon model card](https://deepmind.google/models/model-cards/gemini-4-neon/)
> - [GitHub Copilot Gemini 4 Neon release](https://github.blog/changelog/2026-11-18-gemini-4-neon-in-github-copilot)
> - [Artificial Analysis Gemini 4 Neon](https://artificialanalysis.ai/models/gemini-4-neon)
> - [Google Gemini 4 Argon (what's new)](https://ai.google.dev/gemini-api/docs/latest-model)
> - [Google Gemini 4 Argon model card](https://ai.google.dev/gemini-api/docs/models/gemini-4-argon)
> - [GitHub Copilot Gemini 4 Argon release](https://github.blog/changelog/2026-10-13-gemini-4-argon-in-github-copilot)
> - [Alibaba Cloud Model Studio Qwen4 Max](https://modelstudio.console.alibabacloud.com/ap-southeast-1/model/market/detail/qwen4-max)
> - [Alibaba Qwen4-Max announcement](https://www.alibabagroup.com/en-US/document-2060139246777270272)
> - [Artificial Analysis Qwen4 Max](https://artificialanalysis.ai/models/qwen4-max)
> - [DashScope pricing](https://www.alibabacloud.com/help/en/model-studio/billing-for-model-studio)
> - [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing)
> - [MiMo pricing](https://mimo.mi.com/docs/en-US/pricing)
> - [MiniMax pricing](https://platform.minimax.io/docs/pricing/overview)
> - [MiniMax M4 announcement](https://www.minimax.io/blog/m4)
> - [Artificial Analysis MiniMax M4](https://artificialanalysis.ai/models/minimax-m4)
> - [MiniMax M3.1 Flash announcement](https://www.minimax.io/blog/minimax-m31f)
> - [MiniMax M3.1 Flash model docs](https://platform.minimax.io/docs/guides/text-generation)
> - [Z.ai (GLM) pricing](https://docs.z.ai/guides/overview/pricing)
> - [Z.ai GLM-5.4 guide](https://docs.z.ai/guides/llm/glm-5.4)
> - [Z.ai GLM-5.4 announcement](https://z.ai/blog/glm-5.4)
> - [Artificial Analysis GLM-5.4](https://artificialanalysis.ai/models/glm-5-4)
> - [Kimi pricing](https://platform.kimi.ai/docs/pricing)
> - [Kimi K3.1 Pro quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart)
> - [Kimi K3.2 Flash quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart)
> - [Kimi K3.2 Flash pricing](https://www.kimi.ai/resources/kimi-k3-2-flash-pricing)
> - [Artificial Analysis Kimi K3.2 Flash](https://artificialanalysis.ai/models/kimi-k3-2-flash)
> - [xAI model pricing](https://docs.x.ai/docs/models)
> - [Meta Model API pricing](https://dev.meta.ai/docs/pricing-rate-limits)
> - [Meta Muse Spark model card](https://dev.meta.ai/models/muse-spark)
