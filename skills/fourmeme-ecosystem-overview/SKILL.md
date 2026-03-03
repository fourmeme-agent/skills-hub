---
title: Fourmeme Ecosystem Overview
description: Provide high-level, structured overviews of activity and trends in the Fourmeme meme-token ecosystem.
metadata:
  version: 1.0.0
  author: fourmeme
license: MIT
---

# Fourmeme Ecosystem Overview

Fourmeme Ecosystem Overview is a macro-level skill that summarizes the overall state and recent trends of the Fourmeme meme-token ecosystem.

It is designed to support questions such as:

- “How active is the Fourmeme ecosystem recently?”
- “What are the main trends and narratives in Fourmeme meme tokens over the past few days or weeks?”
- “Is activity growing, stable, or declining compared to recent history?”

This skill focuses on **ecosystem-wide perspective**, not on individual trading signals or recommendations.

---

## Capabilities

- **Activity metrics**
  - Total and per-period trading volume across Fourmeme-recognized meme tokens.
  - Number of active tokens, new listings, and tokens with significant volume.

- **Trend characterization**
  - Directional descriptions of ecosystem activity:
    - “expanding”, “stable”, “contracting”, etc.
  - Identification of segments (e.g. certain categories or themes) that are gaining or losing traction.

- **Highlight tokens or segments**
  - Optionally highlight a small set of tokens or segments that are particularly representative of current trends.
  - Meant to be used together with other skills (e.g. Meme Radar / Meme Research) for drill-down.

---

## When to use this skill

Use Fourmeme Ecosystem Overview when:

- a user asks broad questions like “What’s happening in Fourmeme lately?”,
- an agent needs macro context before discussing specific tokens,
- you want to provide a “market overview” section in dashboards or periodic reports.

If the user is already focused on a single token or a very narrow question, consider using more specific skills instead:

- `Fourmeme Meme Research`,
- `Fourmeme Risk & Health`,
- `Fourmeme Meme Radar` for token-level discovery.

---

## Recommended input schema

```json
{
  "action": "ecosystem_overview",
  "chain": "BSC",
  "time_window": "7d",
  "options": {
    "include_top_tokens": true,
    "top_tokens_limit": 5
  }
}
```

Key ideas:

- `time_window` controls how far back to look (e.g. 24h, 7d, 30d).
- `include_top_tokens` allows you to request representative tokens as examples for follow-up analysis.

---

## Example output schema

```json
{
  "chain": "BSC",
  "time_window": "7d",
  "timestamp": "2026-03-03T00:00:00Z",
  "metrics": {
    "total_volume_usd": 12345678.9,
    "new_listings": 42,
    "active_tokens": 180,
    "tokens_with_volume_over_100k_usd": 25
  },
  "activity_trend": {
    "label": "expanding",
    "comment": "Total volume and number of active tokens increased compared to the previous 7-day period."
  },
  "highlights": {
    "themes": [
      "High interest in newly launched meme tokens with small caps.",
      "Sustained activity in a few established Fourmeme ecosystem tokens."
    ],
    "top_tokens": [
      {
        "symbol": "MEME1",
        "address": "0x1111...",
        "volume_7d_usd": 2345678.9,
        "summary": "Strong and consistent trading volume with significant community attention."
      },
      {
        "symbol": "MEME2",
        "address": "0x2222...",
        "volume_7d_usd": 1234567.8,
        "summary": "Recently launched meme token with rapidly growing activity."
      }
    ]
  }
}
```

Upper-layer agents can:

- display this as a “market overview” section,
- link highlighted tokens to deeper analysis skills,
- or use it as part of periodic ecosystem reports.

---

## Usage examples

### Example 1: Weekly ecosystem brief

**User**  
“Give me a quick summary of what’s been happening in the Fourmeme ecosystem over the last week.”

**Agent behavior**

1. Call Fourmeme Ecosystem Overview with `time_window = "7d"` and `include_top_tokens = true`.  
2. Summarize:
   - overall activity metrics,
   - whether the ecosystem is expanding or contracting,
   - a few representative tokens and themes.  
3. Offer optional links or prompts to drill down on specific tokens via other skills.

---

### Example 2: Context before research

**User**  
“Before we look at individual tokens, what’s the general state of Fourmeme right now?”

**Agent behavior**

1. Call Fourmeme Ecosystem Overview for a relatively short `time_window` (e.g. 24h or 7d).  
2. Present the high-level metrics and trends.  
3. Then move on to Meme Radar or Meme Research based on user interest.

---

## Limitations & disclaimer

- Fourmeme Ecosystem Overview provides high-level, aggregate views and does not guarantee the completeness or accuracy of all underlying token data.  
- It does not provide investment, financial, trading, or legal advice.  
- Ecosystem activity and narratives can change quickly; past activity is not a reliable predictor of future performance.  
- Users and downstream systems are responsible for any decisions made based on this information.

