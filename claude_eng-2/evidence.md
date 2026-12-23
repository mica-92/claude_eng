# PriceScout — Evidence

Run with `python starter_client.py` from the project folder (SQLite and filesystem servers started by the client). Full terminal log: `run_log.txt`. The outputs below are copied from that log; INFO lines are trimmed.

---

## Test 1 — Scraping

**Query:**

```
scrape these sites: {'cloudrift': 'https://www.cloudrift.ai/inference', 'deepinfra': 'https://deepinfra.com/pricing', 'fireworks': 'https://fireworks.ai/pricing#serverless-pricing', 'groq': 'https://groq.com/pricing'}
```

**Output:**

```
Scraping cloudrift: https://www.cloudrift.ai/inference
Scraping deepinfra: https://deepinfra.com/pricing
Scraping fireworks: https://fireworks.ai/pricing#serverless-pricing
Scraping groq: https://groq.com/pricing
Scraped 4 of 4 websites successfully: ['cloudrift', 'deepinfra', 'fireworks', 'groq']
```

Bot reply: "I scraped all four sites successfully: cloudrift, deepinfra, fireworks, and groq."

---

## Test 2 — Asking a question (comparison)

**Query:**

```
Compare cloudrift ai and deepinfra's costs for deepseek v3
```

**Bot answer:**

```
I couldn't find a CloudRift price for DeepSeek V3, so I can't compare the two. DeepInfra's DeepSeek V3 pricing is listed.

CloudRift: The scraped pricing page lists only two models, both Qwen3.8-27B variants at $0.15 input / $1.00 output per 1M tokens. The page's marketing copy mentions DeepSeek-V3 and DeepSeek 3.1, but no DeepSeek model appears in the pricing table. You'd need to check console.cloudrift.ai/inference or ask CloudRift directly.

DeepInfra (DeepSeek-V3, 160k context):
- Input: $0.32 per 1M tokens (no cached-input rate listed)
- Output: $0.89 per 1M tokens

For example, 10M input and 2M output tokens would cost about $5.00 on DeepInfra.

DeepInfra also lists newer DeepSeek models that may be cheaper for the same workload. DeepSeek-V3.2 is $0.26 input / $0.38 output, and DeepSeek-V3.1 is $0.25 input / $0.95 output.

The CloudRift data was scraped on 2026-12-15, so the page may not reflect current offerings.
```

---

## Test 3 — Checking the database

**Query:**

```
show data
```

**Output:**

```
Recently Stored Data:
==================================================

Pricing Plans:
  • DeepInfra: DeepSeek-V3 - Input Token $0.32, Output Tokens $0.89
  • DeepInfra: DeepSeek-V3.2 - Input Token $0.26, Output Tokens $0.38
  • DeepInfra: DeepSeek-V3.1 - Input Token $0.25, Output Tokens $0.95
==================================================
```

---

## Notes

- The model is `claude-haiku-5-5`. The course's pinned `claude-sonnet-4-5-20250929` is not enabled for this API key.
- The bot's first comparison attempt (before this run) also scraped `https://www.cloudrift.ai/pricing`, a URL the bot chose on its own. The stored CloudRift data comes from `https://www.cloudrift.ai/inference`.
