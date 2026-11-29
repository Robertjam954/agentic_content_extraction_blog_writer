---
source_url: https://openai.com/index/introducing-gpt-6-sol-and-luna/
title: "Introducing GPT-6 Sol and Luna"
published: "2026-09-22"
scraped: 2026-11-29
type: article
source: openai-research
full_text: true
---

# Introducing GPT-6 Sol and Luna

> Meet GPT-6 Sol and Luna, two models that bring frontier intelligence to everyday work with different balances of capability and cost.
# Introducing GPT‑6 Sol and Luna

More ways to bring frontier intelligence into the work you do every day.

***Update on November 17, 2026****: Learn about OpenAI's newest models for professional work:*[GPT‑6.2 Astra and Sol⁠](https://openai.com/index/introducing-gpt-6-2-astra-sol/)***.Update on September 29, 2026:****Learn about OpenAI's latest model:*[GPT‑6 .1 Sol⁠⁠](/index/introducing-gpt-6-1-sol/)*.*

Earlier this month, we introduced [GPT‑6 Astra](/index/gpt-6-astra/) , the most intelligent and aligned model in the world. While the most demanding and important projects still call for Astra’s full depth, work happens at different scales, rhythms, and budgets.

That’s why we’re expanding the GPT‑6 universe with **GPT‑6 Sol** and **GPT‑6 Luna.** GPT‑6 Astra introduced a new generation of intelligence—these models help distribute the benefits of that intelligence by advancing the frontier on cost efficiency. We trained GPT‑6 Sol and Luna with similar methods as GPT‑6 Astra, bringing the advances behind Astra’s state-of-the-art performance in professional work, factuality, coding, computer use, and alignment to faster, more affordable models.

The GPT‑6 models lead across the cost–intelligence curve, combining exceptional capabilities at every tier with infrastructure that delivers them efficiently at scale. Improvements in caching and inference let us serve these models at lower cost, and we’re passing those savings directly on to users and customers by **reducing API prices for Sol and Luna by 50%** compared with their GPT‑5.6 promotional pricing. Together, these improvements make advanced AI practical for more everyday tasks and applications at scale.

### GPT‑6 API pricing

**Model**

**Input**

**Output**

**Price reduction**

GPT‑5.6 Sol → **GPT‑6 Sol**

$4 → **$2**

$20 → **$10**

50% cheaper

GPT‑5.6 Luna → **GPT‑6 Luna**

$0.20 → **$0.10**

$1.20 → **$0.50**

50% cheaper

*Prices are per 1 million tokens.*

**GPT‑6 Astra** continues to be our best model across the board. Choose it when you want the best results and an uncompromising experience.

## A step up across the model family

GPT‑6 Sol and Luna bring intelligence upgrades and cost efficiency to the models you already know and use across capabilities most useful for getting complex work done.

### Professional work

GPT‑6 Sol can take on difficult work tasks while giving you more room to iterate with higher usage limits and lower cost, offering more intelligence and better results versus similarly priced competitor models.

On **AutomationBench,** a test of business workflows across apps, GPT‑6 Sol at xhigh effort outperforms Claude Opus 5 at max effort at just 9% of Opus 5’s cost per task. At high effort, GPT‑6 Luna improves on its predecessor by 5.4 percentage points at 58% lower cost per task.

GPT‑6 Sol also exceeds Claude Fable 5.1 at far lower cost, and even bests low-effort GPT‑6 Astra.

**Model (and effort)**

**Score**

**Cost per task**

GPT‑6 Sol (xhigh)

33.2%

$0.27

GPT‑6 Astra (low)

30.3%

**3.9x** GPT‑6 Sol

Claude Opus 5 (max)

26.9%

**11.1x** GPT‑6 Sol

Claude Fable 5.1 w/ Opus 5 Fallback (max)

31.4%

**>8.9x** GPT‑6 Sol

*(fallback cost not reported)*

On **Agents’ Last Exam** , which evaluates agents on complex professional workflows, GPT‑6 Sol at max effort scores 56.4%, above Claude Opus 5’s highest score in the evaluation at 60% lower cost per task.

### Factuality

The usefulness of an answer depends on getting the facts right, and we’re continuing to make progress on factual reliability. On our internal factuality evaluation, which is based on de-identified real-world conversations where users flagged mistakes by our models, GPT‑6 Sol makes about half as many mistakes as its predecessor, approaching Astra-level reliability at much lower cost. GPT‑6 Luna also improves substantially; at higher effort levels it matches GPT‑5.6 Sol at about a hundredth its cost.

### Coding

This year, coding agents have begun tackling tasks with more complexity, scope, and duration than ever before. At OpenAI, our internal usage has grown exponentially. Valued at API prices, daily token usage has exceeded $600 for the median researcher and $7,000 for researchers at the 90th percentile ( [Research acceleration: The view inside OpenAI⁠](https://openai.com/index/research-acceleration-view-inside-openai/) ). As coding agents take on longer and more demanding tasks, the cost of sustained use matters more. GPT‑6 Sol and Luna combine strong coding performance with lower API prices, giving developers more room to iterate and teams the confidence to be more ambitious about what they ask Codex to take on.

On **FrontierCode** , which evaluates whether coding agents produce changes ready to merge into real codebases, GPT‑6 Sol improves substantially over GPT‑5.6 Sol, and is able to match Claude Fable 5.1 xhigh at much lower cost.

On **DeepSWE v1.1,** which tests performance on complex software-engineering tasks in real codebases, GPT‑6 Sol at max effort scores 68.8%, within 1.1 percentage points of Claude Fable 5’s highest score in the evaluation—69.9% at xhigh effort—at approximately 80% lower cost per task.

GPT‑6 Luna at max effort scores 66.6%, comparable to Claude Opus 5 and Fable 5 at medium effort. In these comparisons, Luna costs 93% less per task than Opus 5 and 96% less than Fable 5.

### Computer use

While GPT‑6 Astra remains the world’s best model for computer use, GPT‑6 Sol and Luna offer more cost-efficient performance than their predecessors. On **OSWorld 2.0 offline** , GPT‑6 Sol at xhigh effort achieves a similar score to Claude Opus 5 at medium effort—60.5% versus 60.3%—at approximately 80% lower cost per task. GPT‑6 Luna (max) is able to exceed GPT‑5.6 Sol (medium) at one tenth of its cost.

### Collaboration style

We’ve also brought GPT‑6 Astra’s improved communication style to Sol and Luna, which we think will be especially noticeable in technical and coding conversations. Expect to see more clarity, less jargon, fewer odd turns of phrase, fewer low-value details, and slightly shorter answers overall without losing substance.

## Improving caching for agents and long conversations

Alongside lower token prices, we’re helping developers building on GPT‑6 save more on the context their applications reuse. We’ve improved prompt caching for GPT‑6 to deliver higher cache hit rates by default, helping agents reuse more context, respond faster, and benefit from discounts of 90% on cached input-token reads.

Developers also have more ways to measure and optimize their caching performance:

-

**Monitor and diagnose.** The [Prompt Caching Dashboard⁠(opens in a new window)](https://platform.openai.com/usage?usage_section=prompt-caching) shows how much input is cached and how that changes over time. The [diagnostics tool⁠(opens in a new window)](https://developers.openai.com/api/docs/guides/prompt-caching/diagnostics) helps explain missed opportunities for caching and what to fix.

-

**Adjust reasoning effort and tool availability without breaking cache.** Increase [reasoning effort⁠(opens in a new window)](https://developers.openai.com/api/docs/guides/reasoning#change-reasoning-mid-conversation) for harder tasks or lower it for simpler follow-ups, and [enable or disable tools⁠(opens in a new window)](https://developers.openai.com/api/docs/guides/prompt-caching#how-to-optimize-prompt-caching) as your agent’s needs change. Both controls now preserve earlier context for cache reuse.

-

**Optimize which prefixes get cached.** Explicit breakpoints let developers choose where cached prompt prefixes end. This gives developers more control over cache reuse and can improve performance.

GitHub reports that, over the past several months, these improvements have reduced the share of prompt tokens requiring fresh processing by more than 50% across billions of requests to OpenAI models, helping Copilot respond faster.

## Continuing to improve alignment

GPT‑6 Sol and Luna build on the alignment work introduced with Astra, our most aligned model to date. In our alignment evaluations, both Sol and Luna show improvements over their GPT‑5.6 counterparts, including lower rates of misleading claims about their coding work.

The evaluations below deliberately test challenging situations and do not measure failure rates in typical use. See the [system card⁠(opens in a new window)](https://deploymentsafety.openai.com/gpt-6-astra) for the full results.

## Availability

GPT‑6 Sol and GPT‑6 Luna are available in ChatGPT Work and Codex starting today for all Plus, Pro, Business, Enterprise, and Edu users. Free and Go users can access GPT‑6 Luna in the desktop app. These models are not yet available in Chat. In the OpenAI API, they are available as `gpt-6-sol` and `gpt-6-luna` .

To keep service stable for everyone, we plan to roll out these models in ChatGPT gradually throughout the day. If you don’t see the new models in ChatGPT Work or Codex, please try again later.

*Evaluations of GPT were performed in our research environment or via our API, which may provide slightly different output from production ChatGPT due to differences in the system prompts, tools available, etc. Evaluations of competitor models were taken from publicly available reports. Scores for Claude Fable 5 were reported when scores for Claude Fable 5.1 were unavailable.*

## Author

OpenAI

## Keep reading

[View all](/news/)

[Perplexity and Intelligence

ResearchNov 22, 2026](/index/perplexity-and-intelligence/)

[MedChemBench: Benchmarking AI for medicinal chemistry

ResearchNov 20, 2026](/index/introducing-medchembench/)

[Research acceleration: The jagged frontier

ResearchNov 18, 2026](/index/research-acceleration-jagged-frontier/)

---
Source: https://openai.com/index/introducing-gpt-6-sol-and-luna/
