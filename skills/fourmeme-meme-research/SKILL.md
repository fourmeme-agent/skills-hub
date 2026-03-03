---
title: Fourmeme Meme Research
description: Provide structured research views for meme tokens in the Fourmeme ecosystem, including price, liquidity, holders, on-chain activity, and basic contract properties.
metadata:
  version: 1.0.0
  author: fourmeme
license: MIT
---

# Fourmeme Meme Research

Fourmeme Meme Research is a research-focused skill that turns raw market and on-chain data into a structured “research sheet” for a single meme token on the Fourmeme ecosystem.

It is designed to answer questions such as:

- “What does this meme coin look like in terms of liquidity and holders?”
- “Are there big buyers or sellers recently?”
- “Is the contract configuration obviously dangerous at first glance?”

This skill is **descriptive** and **risk-oriented**. It does not make price predictions and does not execute trades.

---

## Capabilities

- **Market overview**
  - Current price and recent performance (24h / 7d, etc.).
  - Trading volume and basic size metrics (FDV / market cap if available).

- **Liquidity profile**
  - Total DEX liquidity (USD terms).
  - Main trading pools and pairs.
  - Qualitative comments on potential slippage for typical order sizes.

- **Holder & concentration view**
  - Holder count.
  - Top-N holder concentration ratios (e.g. top 10 / top 20).
  - Descriptive comments like “highly concentrated” or “relatively distributed”.

- **On-chain activity**
  - Counts of large buys and sells within a configurable time range.
  - Notable events such as net accumulation or distribution by key addresses.

- **Basic contract flags (lightweight)**
  - Simple properties like `mintable` or not.
  - Presence of obvious blacklist / whitelist logic if detectable.
  - Clearly marked as **non-audit**, “informational only”.

---

## When to use this skill

Use Fourmeme Meme Research whenever an agent needs a **deep dive on one specific token**, for example:

- “Please analyze this Fourmeme meme coin for me: how risky does it look?”
- “Compare these two Fourmeme memes from a liquidity and holder concentration perspective.”

If the user needs to **discover** tokens first, consider calling:

- `Fourmeme Meme Radar` to build a candidate list,  
then apply `Fourmeme Meme Research` to individual tokens.

---

## Recommended input schema

```json
{
  "action": "research",
  "symbol": "MEME1",
  "address": "0x1234...",
  "chain": "BSC",
  "time_range": {
    "from": "2026-02-25T00:00:00Z",
    "to": "2026-03-03T00:00:00Z"
  },
  "include": {
    "market_overview": true,
    "liquidity": true,
    "holders": true,
    "onchain_activity": true,
    "contract_flags": true
  }
}
```

Key ideas:

- `symbol` and/or `address` identify the token within the Fourmeme ecosystem.
- `time_range` controls which historical window to use for on-chain and volume statistics.
- `include` flags allow upper-layer agents to customize the depth to trade off cost vs detail.

---

## Example output schema

```json
{
  "symbol": "MEME1",
  "address": "0x1234...",
  "chain": "BSC",
  "timestamp": "2026-03-03T00:00:00Z",
  "market_overview": {
    "price": 0.0001234,
    "price_change_24h": -0.12,
    "price_change_7d": 0.35,
    "volume_24h_usd": 234567.89,
    "fdv_usd": 1234567.89
  },
  "liquidity": {
    "total_usd": 456789.01,
    "main_pools": [
      {
        "dex": "XXXSwap",
        "pair": "MEME1/BNB",
        "liquidity_usd": 300000
      }
    ],
    "slippage_comment": "Orders around 10,000 USD may experience moderate slippage."
  },
  "holders": {
    "holder_count": 12345,
    "top_10_ratio": 0.38,
    "top_20_ratio": 0.52,
    "comment": "Holdings are moderately concentrated. Pay attention to top addresses."
  },
  "onchain_activity": {
    "lookback_days": 7,
    "whale_buys": 3,
    "whale_sells": 1,
    "notable_events": [
      "One large holder net-bought ~80,000 USD over the past 24h.",
      "No significant unlock-related movements observed in this window."
    ]
  },
  "contract_flags": {
    "mintable": false,
    "blacklist_logic": "unknown",
    "trading_limit": "none_detected",
    "comment": "This is a basic property check only and does not replace a professional audit."
  }
}
```

Upper-layer agents can transform this structure into human-readable narratives (“The token looks moderately concentrated, with top 10 holders owning about 38%...”) tailored to user preferences.

---

## Usage examples

### Example 1: Single-token research

**User**  
“I found this Fourmeme meme coin. Can you analyze its liquidity, holders and recent on-chain activity for me?”

**Agent behavior**

1. Call Fourmeme Meme Research with:
   - `symbol` or `address` of the token,
   - a reasonable `time_range` (e.g. last 7 days),
   - `include` fields set according to the question.
2. Summarize:
   - liquidity depth and potential slippage,
   - holder concentration and notable whale behavior,
   - any simple but relevant contract flags.

---

### Example 2: Comparing two meme tokens

**User**  
“Between these two Fourmeme meme tokens, which one looks healthier from a liquidity and holder distribution perspective?”

**Agent behavior**

1. Call Fourmeme Meme Research twice (once per token).  
2. Compare:
   - liquidity totals and pool structure,
   - holder concentration ratios,
   - recent whale activity patterns.  
3. Present a balanced comparison without making investment recommendations, and highlight key trade-offs.

---

## Limitations & disclaimer

- Fourmeme Meme Research is an **informational research tool only**.  
- It does not provide investment, financial, trading, or legal advice.  
- Data can be delayed, incomplete, or contain errors.  
- Any decisions made based on this information are the sole responsibility of the user and downstream systems.  
- This skill does **not** perform or replace professional security audits of token contracts.

