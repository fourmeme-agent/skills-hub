---
title: Fourmeme Trade Planner
description: Help AI agents structure meme-token trade plans and intents around the Fourmeme ecosystem, without executing or signing any transactions.
metadata:
  version: 1.0.0
  author: fourmeme
license: MIT
---

# Fourmeme Trade Planner

Fourmeme Trade Planner is an intent- and planning-focused skill that helps AI agents turn user goals into **structured trade plans** for meme tokens in the Fourmeme ecosystem.

![ClawMeme Logo](C:/Users/yangx/.cursor/projects/d-code-js-fourskill/assets/c__Users_yangx_AppData_Roaming_Cursor_User_workspaceStorage_1fb735d1b8fd519b383f7e8c3fecc6e1_images_image-01e014c9-33ad-4e33-9f1f-ead57e7bbe98.png)

It is designed to answer questions like:

- “If I want to build or reduce a position in this Fourmeme meme coin, what are possible ways to structure the trade?”
- “How might I split entries or exits over time or size?”

This skill focuses on:

- structuring trade ideas,
- expressing them in a machine-readable **intent format**,
- and providing educational, risk-aware commentary.

It does **not**:

- sign transactions,
- route orders to any DEX or CEX,
- or guarantee any outcome.

---

## Capabilities

- **Trade intent construction**
  - Express user goals like “buy around X USD worth” or “reduce position by Y%” as structured intents.
  - Support different high-level strategies (e.g. single trade, multiple tranches, time-based execution hints).

- **Sizing and scenario hints**
  - Propose alternative sizing options (e.g. smaller vs larger initial position sizes).
  - Optionally pair with other skills (risk / research / portfolio) to highlight trade-offs, without making recommendations.

- **Risk-aware commentary**
  - Remind users of volatility, liquidity and concentration risks around the tokens involved.
  - Encourage users to think about maximum acceptable loss, time horizon, and overall exposure.

---

## When to use this skill

Use Fourmeme Trade Planner when:

- a user is already leaning toward trading a token (e.g. “I think I want to buy MEME1, how could I structure it?”),
- an agent needs to transform free-form language into structured, machine-readable trade plans that another skill or system could attempt to execute (with proper confirmation).

The actual execution of trades should be handled by separate exchange / wallet / execution skills and must include explicit user confirmations.

---

## Recommended input schema

```json
{
  "action": "plan_trade",
  "intent_type": "open | close | adjust",
  "symbol": "CLAWMEME",
  "address": "<ClawMeme token contract address>",
  "chain": "BSC",
  "user_goal": {
    "side": "buy | sell",
    "notional_usd": 1000,
    "time_horizon": "short_term | mid_term | long_term"
  },
  "preferences": {
    "split_tranches": true,
    "max_tranches": 3
  }
}
```

Key ideas:

- `intent_type` clarifies whether the user is opening, closing, or adjusting an existing position.
- `user_goal` encodes the high-level direction and size (notional or percentage).
- `preferences` influence how granular the suggested plan should be (e.g. 1 vs 3 tranches).

---

## Example output schema

```json
{
  "symbol": "CLAWMEME",
  "address": "<ClawMeme token contract address>",
  "chain": "BSC",
  "generated_at": "2026-03-03T00:00:00Z",
  "intent": {
    "type": "open",
    "side": "buy",
    "total_notional_usd": 1000,
    "tranches": [
      {
        "fraction": 0.4,
        "approx_notional_usd": 400,
        "notes": "Initial entry."
      },
      {
        "fraction": 0.3,
        "approx_notional_usd": 300,
        "notes": "Add only if price stays within an acceptable range and liquidity remains stable."
      },
      {
        "fraction": 0.3,
        "approx_notional_usd": 300,
        "notes": "Optional final add, depending on user comfort and updated conditions."
      }
    ]
  },
  "risk_notes": [
    "MEME1 is a meme token and can experience sharp, sudden moves in both directions.",
    "Ensure that the planned notional size fits within your overall risk tolerance and portfolio context.",
    "This plan does not guarantee any outcome and is not investment advice."
  ]
}
```

Upper-layer systems can:

- show this plan to the user in a friendly format,
- request explicit confirmation before handing the intent to an execution skill,
- and log the plan for future reference.

---

## Usage examples

### Example 1: Planning an initial entry

**User**  
“I’m thinking about putting around 1,000 USD into ClawMeme. How could I structure that?”

**Agent behavior**

1. Call Fourmeme Trade Planner with:
   - `intent_type = "open"`, `user_goal.notional_usd = 1000`, `preferences.split_tranches = true`.  
2. Present 1–3 possible ways of splitting the trade, plus clear risk notes.  
3. Make it clear that this is **not** a recommendation and the user must decide whether to proceed.

---

### Example 2: Planning a partial exit

**User**  
“I already hold some ClawMeme. I want to reduce risk but maybe not sell everything at once. What could that look like?”

**Agent behavior**

1. Optionally call Fourmeme Portfolio & Positions and Fourmeme Risk & Health to understand context.  
2. Call Fourmeme Trade Planner with:
   - `intent_type = "adjust"`, `user_goal.side = "sell"`, and either:
     - a target notional, or
     - a target percentage of current holdings (if available).  
3. Generate a structured plan with one or more tranches and risk-aware commentary.

---

## Limitations & disclaimer

- Fourmeme Trade Planner does **not** execute trades or sign transactions.  
- It only structures potential trade plans and expresses them as intents.  
- All outputs are informational and educational in nature and do not constitute investment, financial, trading, or legal advice.  
- Users and downstream systems are fully responsible for any actions taken based on these plans.

