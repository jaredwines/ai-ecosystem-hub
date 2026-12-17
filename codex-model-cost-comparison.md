# Model Cost and Coding Benchmark Comparison

**Sources checked December 17, 2026.** GPT-6 Luna is the **1×** baseline for relative cost, relative coding benchmark score, and cost divided by relative score. All nine rows have published evidence for the scope shown. Unsupported values are recorded as TBD when evidence is unavailable. A cost-to-score ratio requires both inputs. No manual model tests were run.

Relative coding benchmark score is the published **FrontierCode-AA 2.0** coding benchmark score at **max** reasoning effort divided by GPT-6 Luna’s **25.2%**. Cost-to-score ratios use unrounded inputs. Benchmark confidence refers to the reported coding scores. [Artificial Analysis benchmark methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking)

## ChatGPT/Codex Included Allowance

These estimates apply to **Business Standard** local messages per five hours. For each model, divide Luna’s low message-count estimate by the model’s low estimate and repeat for the high endpoints. Display the two results in ascending order. They are paired-endpoint estimates. Actual allowance consumption depends on the task and the applicable account limits. [OpenAI Business Standard allowance estimates](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits#local-message-estimates-by-seat-type)

| Model | Estimated messages per five hours | Relative cost | Coding benchmark score | Relative coding benchmark score | Cost ÷ relative score | Confidence |
|---|---:|---:|---:|---:|---:|---|
| GPT-5.6 Luna | 250–2,000 | 1.4–1.5× | [17.6%](https://artificialanalysis.ai/models/gpt-5-6-luna) | 0.7× | 2–2.15× | Relative cost: Medium (published allowance estimate)<br>Coding benchmark: High (published score) |
| GPT-6 Luna | 350–3,000 | 1× | [25.2%](https://artificialanalysis.ai/models/gpt-6-luna) | 1× | 1× | Relative cost: High (baseline)<br>Coding benchmark: High (published score) |
| GPT-6 Sol | 15–150 | 20–23.33× | [35.6%](https://artificialanalysis.ai/models/gpt-6-sol) | 1.41× | 14.16–16.52× | Relative cost: Medium (published allowance estimate)<br>Coding benchmark: High (published score) |
| GPT-6 Astra | 5–45 | 66.67–70× | [42.4%](https://artificialanalysis.ai/models/gpt-6-astra) | 1.68× | 39.62–41.6× | Relative cost: Medium (published allowance estimate)<br>Coding benchmark: High (published score) |
| GPT-6.1 Sol | 15–160 | 18.75–23.33× | [40.6%](https://artificialanalysis.ai/models/gpt-6-1-sol) | 1.61× | 11.64–14.48× | Relative cost: Medium (published allowance estimate)<br>Coding benchmark: High (published score) |
| GPT-6.1 Terra | 35–285 | 10–10.53× | [42.1%](https://artificialanalysis.ai/models/gpt-6-1-terra) | 1.67× | 5.99–6.3× | Relative cost: Medium (published allowance estimate)<br>Coding benchmark: High (published score) |
| GPT-6.2 Sol | 17–180 | 16.67–20.59× | [44.4%](https://artificialanalysis.ai/models/gpt-6-2-sol) | 1.76× | 9.46–11.69× | Relative cost: Medium (published allowance estimate)<br>Coding benchmark: High (published score) |
| GPT-6.2 Astra | 6–50 | 58.33–60× | [45.4%](https://artificialanalysis.ai/models/gpt-6-2-astra) | 1.8× | 32.38–33.3× | Relative cost: Medium (published allowance estimate)<br>Coding benchmark: High (published score) |
| GPT-6.3 Astra | 18–150 | 19.44–20× | [48.4%](https://artificialanalysis.ai/models/comparisons/gpt-6-3-astra-vs-gpt-6-luna) | 1.92× | 10.12–10.41× | Relative cost: Medium (published allowance estimate)<br>Coding benchmark: High (published score) |

## Paid Credits at Standard Speed

Apply a fixed mix of **10,000 uncached input tokens and 1,000 output tokens**, with zero cached input tokens, to each model’s published rates. Divide the result by GPT-6 Luna’s **0.0375 credits** for the same mix. [OpenAI Standard-speed credit rate card](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business#standard-credit-rates)

| Model | Credit rates per 1M tokens¹ | Credits for fixed mix | Relative cost | Coding benchmark score | Relative coding benchmark score | Cost ÷ relative score | Confidence |
|---|---:|---:|---:|---:|---:|---:|---|
| GPT-5.6 Luna | 5 / 0.5 / 30 | 0.08 | 2.13× | [17.6%](https://artificialanalysis.ai/models/gpt-5-6-luna) | 0.7× | 3.05× | Relative cost: High (published rates, fixed mix)<br>Coding benchmark: High (published score) |
| GPT-6 Luna | 2.5 / 0.25 / 12.5 | 0.0375 | 1× | [25.2%](https://artificialanalysis.ai/models/gpt-6-luna) | 1× | 1× | Relative cost: High (baseline)<br>Coding benchmark: High (published score) |
| GPT-6 Sol | 50 / 5 / 250 | 0.75 | 20× | [35.6%](https://artificialanalysis.ai/models/gpt-6-sol) | 1.41× | 14.16× | Relative cost: High (published rates, fixed mix)<br>Coding benchmark: High (published score) |
| GPT-6 Astra | 250 / 25 / 1,250 | 3.75 | 100× | [42.4%](https://artificialanalysis.ai/models/gpt-6-astra) | 1.68× | 59.43× | Relative cost: High (published rates, fixed mix)<br>Coding benchmark: High (published score) |
| GPT-6.1 Sol | 50 / 2.5 / 250 | 0.75 | 20× | [40.6%](https://artificialanalysis.ai/models/gpt-6-1-sol) | 1.61× | 12.41× | Relative cost: High (published rates, fixed mix)<br>Coding benchmark: High (published score) |
| GPT-6.1 Terra | 25 / 1.25 / 125 | 0.375 | 10× | [42.1%](https://artificialanalysis.ai/models/gpt-6-1-terra) | 1.67× | 5.99× | Relative cost: High (published rates, fixed mix)<br>Coding benchmark: High (published score) |
| GPT-6.2 Sol | 50 / 2.5 / 250 | 0.75 | 20× | [44.4%](https://artificialanalysis.ai/models/gpt-6-2-sol) | 1.76× | 11.35× | Relative cost: High (published rates, fixed mix)<br>Coding benchmark: High (published score) |
| GPT-6.2 Astra | 200 / 10 / 1,000 | 3 | 80× | [45.4%](https://artificialanalysis.ai/models/gpt-6-2-astra) | 1.8× | 44.41× | Relative cost: High (published rates, fixed mix)<br>Coding benchmark: High (published score) |
| GPT-6.3 Astra | 200 / 10 / 1,000 | 3 | 80× | [48.4%](https://artificialanalysis.ai/models/comparisons/gpt-6-3-astra-vs-gpt-6-luna) | 1.92× | 41.65× | Relative cost: High (published rates, fixed mix)<br>Coding benchmark: High (published score) |

¹ Rates are shown in uncached input / cached input / output order.

## Published Codex cost per successful trial

**Sources checked December 17, 2026.** Uses the Terminal-Bench 4.1 leaderboard snapshot for **Codex at max reasoning effort**, with 330 trials per configuration across 66 tasks. Each row uses the leaderboard’s USD run cost and passed-trial count from the same configuration and grading snapshot. Codex versions vary by submission, so these compare published configurations. [Official Terminal-Bench 4.1 leaderboard](https://www.tbench.ai/?efforts=all&version=4.1), [December 17 snapshot with exact costs and pass counts](https://whichmodel.net/terminal-tasks.html)

**API cost per successful trial** equals the total reported run cost, including failed attempts, divided by the number of passed trials. Each pass counts as one successful trial, including repeat trials on the same task. Costs are in USD at benchmark-reported API pricing. Comparable cost per successful trial for **included allowance** and **purchased ChatGPT credits** is **TBD for all rows**. Use the fixed-mix and allowance tables above for the 10× preference on those billing modes.

**ChatGPT billing evidence checked December 17, 2026.** I found no comparable published runs that report both verified task outcomes and actual allowance depletion or purchased-credit charges for those same attempts, including failures. OpenAI publishes plan usage estimates, token rates, and Analytics usage metrics. A published Codex benchmark run on a ChatGPT subscription reports measured outcomes with API-equivalent cost estimates. A published paid-credit observation reports credit balance changes for one workload without a benchmark pass count. Neither supplies the matched billing and outcome data needed to fill these cells. [OpenAI Codex usage and billing](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan), [OpenAI Personal Analytics](https://help.openai.com/en/articles/20001478-reviewing-work-and-codex-usage-and-using-personal-analytics-in-chatgpt-desktop), [VulcanBench subscription-run methodology](https://vulcanbench.com/benchmarks/swe-v4-gpt6-luna-v316.html), [Published paid-credit observation](https://www.reddit.com/r/OpenaiCodex/comments/1yhce3a/i_measured_718k_total_tokens_per_codex_credit_on/)

| Model | Passed trials | Reported API run cost | API cost per successful trial | Relative API cost per successful trial (GPT-6 Luna = 1×) |
|---|---:|---:|---:|---:|
| GPT-5.6 Luna | 58/330 (17.58%) | $346.67 | $5.98 | 4.14× |
| GPT-6 Luna | 50/330 (15.15%) | $72.14 | $1.44 | 1× |
| GPT-6 Sol | 166/330 (50.30%) | $1,451.32 | $8.74 | 6.06× |
| GPT-6 Astra | 199/330 (60.30%) | $3,267.18 | $16.42 | 11.38× |
| GPT-6.1 Sol | 201/330 (60.91%) | $634.24 | $3.16 | 2.19× |
| GPT-6.1 Terra | 176/330 (53.33%) | $874.44 | $4.97 | 3.44× |
| GPT-6.2 Sol | 203/330 (61.52%) | $349.16 | $1.72 | 1.19× |
| GPT-6.2 Astra | 205/330 (62.12%) | $1,409.14 | $6.87 | 4.76× |
| GPT-6.3 Astra | 225/330 (68.18%) | $1,653.02 | $7.35 | 5.09× |

On this benchmark, **GPT-6 Luna** had the lowest API cost per pass. **GPT-6.2 Sol** passed **203/330** trials at **$1.72 per pass**, compared with **50/330** at **$1.44 per pass** for Luna. This gives a second data point when deciding whether a difficult Codex task is worth a step up. [December 17 Terminal-Bench snapshot](https://whichmodel.net/terminal-tasks.html)

## Codex model recommendation

Use **GPT-6 Luna** by default and **GPT-6.1 Terra** as the first step up when Luna stalls. Avoid models below Luna’s **25.2% FrontierCode-AA 2.0 score** at max reasoning effort. Apply the **10× ceiling** to the relevant billing table and reserve higher-cost choices for rare, important work. Terminal-Bench API cost per pass helps choose a model when an exception is already justified.

- **Included allowance.** Use **Luna (1×)** for routine work and initial debugging. **Terra (10–10.53× estimated)** is the first step up when Luna stalls. When the estimate exceeds 10×, reserve Terra for important work.
- **Paid credits.** Use **Luna (1×)** for routine work and **Terra (10× at the chart’s token mix)** for harder debugging or multi-file changes where Luna struggles.
- **Rare exceptions for important work.** Use **GPT-6.2 Sol only when Terra stalls and the work is important enough to justify a rare exception to the ceiling** (**16.67–20.59× included, 20× paid**). In the published Codex runs, Sol passed **203/330** trials at **$1.72 in API cost per pass**, versus Terra’s **176/330 at $4.97** and Luna’s **50/330 at $1.44**. Reserve **GPT-6.3 Astra** for critical work where Sol falls short (**19.44–20× included, 80× paid**, with **225/330** published passes at **$7.35 per pass**). Use the exception for the part of the task that needs it. [Terminal-Bench results and cost snapshot](https://whichmodel.net/terminal-tasks.html)
