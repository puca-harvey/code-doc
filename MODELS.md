# ClinePass

Flat **$9.99/month**, giving **2–5× the usage** of standard API rates on a curated set of open coding models. It exists because standard rate limits throttle exactly the workloads Cline performs — many turns of file reads, command runs and edits.

It is a **separate provider** from Cline (usage-billing); you can hold both. It is the flat-payment option for **heavy** usage — for light use, free + pay-per-use is usually cheaper (see _Model selection_ below).

| Model ID                                | Input / Output per 1M                         | Best for                                           |
| --------------------------------------- | --------------------------------------------- | -------------------------------------------------- |
| `cline-pass/glm-5.3`                    | $1.40 / $4.40                                 | Strong all-rounder; good default for refactors     |
| `cline-pass/glm-5.3-flash`              | $0.15 / $0.50                                 | Cheap, fast — planning, chat, small edits          |
| `cline-pass/kimi-k3`                    | $3.00 / $15.00                                | Most expensive here; reserve for hard tasks        |
| `cline-pass/deepseek-v4-pro`            | $1.32 / $3.96 peak, $0.66 / $1.98 off-peak    | Peak/off-peak pricing — schedule big runs off-peak |
| `cline-pass/deepseek-v4.1-flash`        | $0.30 / $1.20                                 | Cheap workhorse                                    |
| `cline-pass/mimo-v2.5`                  | $0.14 / $0.28                                 | Cheapest general-purpose tier                      |
| `cline-pass/mimo-v2.5-pro`              | $1.74 / $3.48                                 |                                                    |
| `cline-pass/minimax-m3`                 | $0.30 / $1.20                                 |                                                    |
| `cline-pass/muse-spark-1.3-contributor` | $0.10 / $0.20                                 | Cheapest overall                                   |
| `cline-pass/qwen3.7-max`                | $2.50 / $7.50                                 |                                                    |
| `cline-pass/qwen3.7-plus`               | $0.40 / $1.60 up to 256 K, then $1.20 / $4.80 | **Large context** — the pick for big refactors     |
Those are _reference_ prices showing how usage is measured against your quota; you are not billed per token.

Three limits apply: a **5-hour rolling window**, **weekly**, and **monthly**. Check the dashboard at [app.cline.bot](https://app.cline.bot/dashboard/subscription?personal=true).

**Recommended split across the whole setup:**

| Situation | Best layer | Why |
| --- | --- | --- |
| Inline autocomplete (Tab) | Local deepseek-coder-v2:16b (free) | The local FIM model; the only role that needs a native FIM template |
| Everyday chat, planning, edits, explanations | Local ornith-1.5:35b (free) | Local, free, unlimited, private — but heavy |
| Everyday chat when local is slow or cold | nemotron-3-super:cloud via Ollama | Same quality band as the local 35 B, much faster to respond; paid per use — Ollama Cloud has no free tier |
| Long input (whole codebases, big specs) | glm-5.3-flash:cloud via Ollama | 1M context at near-chat cost |
| Hard reasoning, deep debugging | DeepSeek V4 Pro | Best price/performance for pure reasoning; reach for it when local 35B shows its size |
| Visual/theme/UX work (screenshot in) | Ollama multimodal cloud (glm-5.3-flash:cloud, gemma4:cloud) | Natively multimodal; the local 35 B sees no images |
| Private code that must not leave the machine | Local Ollama only | Nothing leaves the box |
| Heavy, quota-burning usage | ClinePass | See below — the flat tier for sustained, high-turn workloads |

## Model selection
There is nothing to spend on local models, so use them as long as they are good enough. Cloud usage is paid, so graduate to it only when a job genuinely outgrows the local model:

1. **Local, free first.** ornith-1.5:35b (chat / edit / apply) and deepseek-coder-v2:16b (autocomplete) cover the bulk of any work — including most documentation, maker and web tasks — at zero cost. Switching mid-task is free on this side, so there is no reason to burn credits on what the local model handles.

2. **Ollama cloud — for big input, or just to be faster.** Big input: when the input is too large for the 65 K local context, glm-5.3-flash:cloud (1 M context) is the cheapest high-capacity option. But big input is not the only reason to leave the local models — for speed, and at least the local quality without burning pay-per-use, nemotron-3-super:cloud is the faster drop-in (see the note below). Spend your ollama.com credits here and on that fallback.

> **No free tier.** Ollama Cloud no longer has a free plan or free starter credits: every cloud request draws on purchased usage credits (pay-as-you-go), and there are no "free-eligible" models. Treat the cloud models below as a paid layer, priced per token, and keep the free work local.

> **Speed vs. quality, the real question.** Local is not truly free — you still pay for the electricity it draws, and a demanding local model ties up the whole machine until it finishes, which blocks every other task running at the same time. `ornith-1.5:35b` is the local model of record, but it is heavy and cold-start-sensitive — if it is not already loaded, Cline can time out and fall back to the last model used, and even `ollama run ornith-1.5:35b` to prewarm it takes a while. So the question is which paid cloud model is worth the money at a fraction of the wait. For me, **`nemotron-3-super:cloud` (12B active / 120B MoE, ~256K context)** is the answer: strong on SWE-Bench and LiveCodeBench, and it delivers at least the quality of the local 35 B while being noticeably faster.

> Cloud usage is metered: every request draws on purchased credits, so the one reason to reach for the heavy models is when you genuinely need their capability, not to be economical. Spend the cheap general-purpose options (`gpt-oss:20b-cloud`, `gemma4:cloud`) and `nemotron-3-nano:30b-cloud` first, and reserve `nemotron-3-ultra:cloud` (output $3.00/1M) for the tasks that actually need that much. (`glm-5.3-flash:cloud` costs more than the general-purpose options, so reach for it for its 1 M context, not to save money.)

3. **DeepSeek for hard reasoning.** When a problem needs stronger reasoning than the local model offers and you want the best price/performance — DeepSeek V4 Pro (and its cheaper Flash version). Note: off-peak hours vary between BYOK providers like DeepSeek/Mistral and Ollama cloud models; check each provider's documentation for exact timing.

4. **ClinePass only for heavy usage.** It is a flat 9.99 US$/month, gives 2–5× the usage of standard rates, and its limits (5-hour rolling window, weekly, monthly) only bite under sustained high volume. For light use, free + pay-per-use is almost always cheaper; hold it as the tier you activate when you are doing long, quota-heavy runs and the quota window, not the pay-per-token, is what you care about.

**Per-task guidance (the three you work with).**

| Task | Default | When to graduate |
| --- | --- | --- |
| **1. Technical documentation** (specs, datasheets, this kind of work) | Local ornith-1.5:35b — free, good style match for prose; slow or cold-start → nemotron-3-super:cloud, same quality band but much faster | A datasheet or spec too large for 65 K -> glm-5.3-flash:cloud (1 M); exact citations that must be verifiable -> DeepSeek V4 Pro |
| **2. Maker — Arduino / ESP32 + peripherals** | Local ornith-1.5:35b + deepseek-coder-v2:16b (firmware FIM); when the local model is slow to warm → nemotron-3-super:cloud for the same quality at a fraction of the wait | A register- or timing-level bug that needs deeper reasoning -> DeepSeek V4 Pro, or glm-5.3-flash:cloud reading a datasheet. The local 35 B can lose coherence across very large diffs even at 65 K — that is the one case that warrants offloading |
| **3. WordPress site** (theme/plugin, e.g. a sports club) | Local ornith-1.5:35b — free, multi-file PHP/CSS/HTML; local slow or cold → nemotron-3-super:cloud for same-quality output at faster speed | A larger feature -> glm-5.3-flash:cloud (1 M to hold the site + its structure); the visual/theme side -> a multimodal cloud model (screenshot in); heavy WooCommerce logic -> DeepSeek V4 Pro, or cline-pass/kimi-k3 if you want max quality and have quota |

Note on BYOK models — when to use Mistral vs. DeepSeek-V4-Pro. DeepSeek-V4-Pro is the stronger choice for agentic coding: editing files, running commands, debugging and long sessions — agentic work is code- and reasoning-heavy, which is DeepSeek-V4-Pro's strength. Mistral Large 4's genuine edge is multilingual capability: reach for it specifically when you need docs or collaboration in another language (1 M context). Off-peak DeepSeek-V4-Pro and Mistral Large 4 are priced ~the same (off-peak DeepSeek ~$0.66/$1.98, mistral ~$0.68/$2.09), so pick on the task, not the price.

ClinePass models are also usable outside Cline via the [Cline API](https://docs.cline.bot/api/overview) (OpenAI-compatible Chat Completions, same `cline-pass/...` slug in the `model` field).
