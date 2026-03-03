---
title: Fourmeme Portfolio & Positions
description: Aggregate and structure a user’s positions in meme tokens across the Fourmeme ecosystem, for clear portfolio visibility and risk awareness.
metadata:
  version: 1.0.0
  author: fourmeme
license: MIT
---

# Fourmeme Portfolio & Positions

Fourmeme Portfolio & Positions is a portfolio-view skill that helps AI agents build a clear picture of a user’s meme-token holdings within the Fourmeme ecosystem.

It is designed to answer questions like:

- “What Fourmeme-related meme tokens do I currently hold and how are they distributed?”
- “Which positions take the largest share of my portfolio?”
- “How exposed am I to a specific token or category?”

This skill focuses on **visibility and structure**. It does **not**:

- hold, custody, or move assets,
- sign transactions,
- or give investment advice.

---

## Capabilities

- **Position aggregation**
  - Aggregate meme-token balances from one or more wallet addresses on supported chains.
  - Tag which tokens belong to or are recognized by the Fourmeme ecosystem.

- **Valuation and breakdown**
  - Provide per-token estimated USD value (where price feeds are available).
  - Summarize portfolio allocation by token and by category (if categories exist).
  - Highlight top-N positions by value and by percentage weight.

- **Exposure & concentration view**
  - Show how concentrated the portfolio is in a few tokens.
  - Optional: basic cross-token risk hints (e.g. “top 3 tokens account for 75% of total meme exposure”).

---

## When to use this skill

Use Fourmeme Portfolio & Positions when:

- a user asks “What does my Fourmeme meme-coin portfolio look like?”,
- an agent needs to understand the user’s current exposure before discussing risk,
- you want to pair portfolio data with other skills such as:
  - `Fourmeme Meme Research` (per-token deep dives),
  - `Fourmeme Risk & Health` (risk view),
  - `Fourmeme Monitor & Alerts` (ongoing tracking).

If the user does **not** provide any address or identity information, this skill should not guess or infer holdings.

---

## Recommended input schema

```json
{
  "action": "portfolio",
  "chain": "BSC",
  "wallets": [
    "0xabc...",
    "0xdef..."
  ],
  "options": {
    "include_non_fourmeme_tokens": false,
    "min_position_value_usd": 1
  }
}
```

Key ideas:

- `wallets` is the explicit list of addresses to inspect. The skill should not discover addresses on its own unless upper layers explicitly provide them.
- `include_non_fourmeme_tokens` can be used to either:
  - focus strictly on Fourmeme ecosystem meme tokens, or
  - show non-Fourmeme holdings for context (if supported).
- `min_position_value_usd` can filter out dust balances.

---

## Example output schema

```json
{
  "chain": "BSC",
  "wallets": [
    "0xabc...",
    "0xdef..."
  ],
  "timestamp": "2026-03-03T00:00:00Z",
  "total_value_usd": 12345.67,
  "positions": [
    {
      "symbol": "MEME1",
      "name": "Meme One",
      "address": "0x1111...",
      "is_fourmeme_ecosystem": true,
      "balance": 1000000,
      "price_usd": 0.00001,
      "value_usd": 10000,
      "weight": 0.81
    },
    {
      "symbol": "MEME2",
      "name": "Meme Two",
      "address": "0x2222...",
      "is_fourmeme_ecosystem": true,
      "balance": 500000,
      "price_usd": 0.003,
      "value_usd": 1500,
      "weight": 0.12
    }
  ],
  "summary": {
    "top_position_weight": 0.81,
    "top_3_weight": 0.95,
    "comment": "The portfolio is heavily concentrated in MEME1; top 3 meme positions represent ~95% of meme exposure."
  }
}
```

Upper-layer agents can convert this structure into:

- charts or tables,
- narrative explanations,
- or inputs for other risk and monitoring skills.

---

## Usage examples

### Example 1: Basic portfolio overview

**User**  
“What does my Fourmeme meme-coin portfolio look like, and which tokens are the biggest?”

**Agent behavior**

1. Ask for wallet addresses if they are not already known to the system (or use the ones provided by the user).  
2. Call Fourmeme Portfolio & Positions with those `wallets`.  
3. Present:
   - total meme exposure,
   - top-N positions and their percentage weights,
   - brief comments on concentration.

---

### Example 2: Preparing for risk discussion

**User**  
“Can you help me understand the risks of my current Fourmeme meme-coin holdings?”

**Agent behavior**

1. First, call Fourmeme Portfolio & Positions to understand the user’s current holdings and concentration.  
2. Then, for the largest positions, call:
   - `Fourmeme Meme Research` for detailed token views, and
   - `Fourmeme Risk & Health` for risk classifications.  
3. Combine these results into a high-level, risk-focused narrative, while reiterating that this is not investment advice.

---

## Limitations & disclaimer

- Fourmeme Portfolio & Positions does not hold, custody, or move assets.  
- It relies on on-chain data and pricing feeds that can be delayed, incomplete, or incorrect.  
- Portfolio views are informational only and do not constitute financial, investment, trading, or legal advice.  
- Users and downstream systems are fully responsible for any decisions made based on this information.

