---
title: Fourmeme Meme Radar
description: Help AI agents discover and rank meme tokens in the Fourmeme ecosystem using on-chain and market activity signals.
metadata:
  version: 1.0.0
  author: fourmeme
license: MIT
---

# Fourmeme Meme Radar

Fourmeme Meme Radar is a discovery-focused skill that helps AI agents answer questions like “What are the hottest meme coins on Fourmeme right now?”  
It surfaces trending and newly launched meme tokens in the Fourmeme ecosystem, and returns structured lists that upper-layer agents can further filter, analyze, or hand over to trading / portfolio skills.

This skill focuses on **discovery and ranking**, not on giving investment advice or executing trades.

---

## Capabilities

- **Trending lists**
  - Return top meme tokens in the Fourmeme ecosystem over configurable windows (e.g. last 24h / 7d).
  - Support different sort keys such as volume, price change, liquidity or combined “heat” score.

- **New token discovery**
  - Surface recently listed meme tokens with basic metadata.
  - Provide simple, early-stage risk hints (e.g. “very low liquidity”, “high volatility”).

- **Heat / momentum signals**
  - Combine price, volume and on-chain activity into qualitative labels like:
    - “heat_up”, “cooling_down”, “sudden_spike”, “sideways”.
  - These labels are **descriptive**, not predictive.

---

## When to use this skill

Use Fourmeme Meme Radar whenever the user or higher-level agent needs to **find candidates** rather than analyze a single known token, for example:

- “What are the most active meme coins on Fourmeme today?”
- “Show me new memes that just launched and started to trade.”
- “I want a watchlist of trending Fourmeme memes to research further.”

If the user already specified a concrete token and wants deeper analysis, prefer calling:

- `Fourmeme Meme Research` (for fundamentals, liquidity, holders, on-chain activity), and/or  
- `Fourmeme Risk & Health` (for risk-oriented views).

---

## Recommended input schema

> This is a conceptual schema. Field names can be adapted in your implementation.

```json
{
  "action": "radar",
  "chain": "BSC",
  "time_window": "24h",
  "sort_by": "volume_24h | price_change_24h | heat_score | new_listing",
  "limit": 20,
  "filters": {
    "min_liquidity_usd": 10000,
    "min_volume_24h_usd": 5000,
    "exclude_flagged": true
  }
}
```

Key ideas:

- `time_window` controls the lookback horizon (e.g. `"24h"`, `"7d"`).
- `sort_by` defines the main ordering logic.
- `filters` allow upper-layer agents to constrain results (e.g. ignore ultra-illiquid tokens).

---

## Example output schema

```json
{
  "timestamp": "2026-03-03T00:00:00Z",
  "chain": "BSC",
  "time_window": "24h",
  "sort_by": "volume_24h",
  "tokens": [
    {
      "symbol": "MEME1",
      "name": "Meme One",
      "address": "0x1234...",
      "price": 0.0000123,
      "price_change_24h": 0.56,
      "volume_24h_usd": 123456.78,
      "liquidity_usd": 34567.89,
      "holders_count": 1234,
      "heat_label": "heat_up",
      "basic_risk_flags": [
        "high_volatility"
      ]
    }
  ]
}
```

Upper-layer agents should summarize the result in natural language (e.g. “Top 3 trending memes by 24h volume...”), not just dump raw JSON to end users.

---

## Usage examples

### Example 1: Daily trending list

**User**  
“What are the hottest meme coins on Fourmeme today?”

**Agent behavior**

1. Call Fourmeme Meme Radar with:
   - `time_window = "24h"`, `sort_by = "volume_24h"`, reasonable `limit` (e.g. 10).
2. Present the top few tokens with short comments on:
   - price performance, trading activity, and basic risk flags.

---

### Example 2: New listings with basic screening

**User**  
“Show me new memes on Fourmeme that just launched recently.”

**Agent behavior**

1. Call Fourmeme Meme Radar with:
   - `sort_by = "new_listing"` and an appropriate recent `time_window`.
2. For each returned token, show:
   - basic info (name, symbol, address),
   - initial liquidity and volume,
   - any obvious risk hints (“very low liquidity”, “extreme volatility”, etc.).

---

## Limitations & disclaimer

- Fourmeme Meme Radar is an **informational discovery tool only**.  
- It does **not** provide financial, investment, trading, or legal advice.  
- All data and labels may be delayed, incomplete, or inaccurate.  
- Users and downstream systems are solely responsible for any decisions made based on this information.  
- When deploying, ensure that any applicable regulations, platform policies, and risk disclosures are properly implemented.

