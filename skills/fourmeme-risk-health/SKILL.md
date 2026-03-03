---
title: Fourmeme Risk & Health
description: Provide risk- and health-focused views for meme tokens in the Fourmeme ecosystem, summarizing volatility, liquidity, concentration, and other key risk factors.
metadata:
  version: 1.0.0
  author: fourmeme
license: MIT
---

# Fourmeme Risk & Health

Fourmeme Risk & Health is a risk-centric skill that turns quantitative data into an easy-to-digest risk and “health” overview for a meme token on the Fourmeme ecosystem.

It is designed to answer questions like:

- “How risky does this meme coin look overall?”
- “Is the liquidity or holder structure fragile?”
- “What are the main things I should watch out for with this token?”

This skill **exposes risks** and **highlights points of attention**, but it does **not**:

- tell users to buy, sell, or hold,
- guarantee any future performance,
- or replace personal judgment and due diligence.

---

## Capabilities

- **Volatility risk**
  - Assess recent price volatility over a configurable window.
  - Classify volatility into coarse buckets such as `"low" | "medium" | "high"`.

- **Liquidity risk**
  - Evaluate liquidity pool depth and trading activity.
  - Describe how easily larger orders might move the market or incur slippage.

- **Concentration risk**
  - Summarize how much supply is held by top holders.
  - Flag situations where supply is highly concentrated in a few addresses.

- **Other qualitative risk notes**
  - Highlight meme- and narrative-related risks (e.g. “narrative-driven, sentiment-sensitive”).
  - Reference any obviously concerning contract properties if known (in cooperation with research skills).

---

## When to use this skill

Use Fourmeme Risk & Health whenever a user question is **explicitly about risk**, for example:

- “From a risk perspective, what should I pay attention to for this Fourmeme meme coin?”
- “Does this token look extremely volatile or relatively stable?”
- “Is the supply heavily controlled by a few big holders?”

When a user asks more general questions like “Is this a good investment?”, the agent should:

- use this skill to surface objective risk information,  
- but clearly state that it cannot provide investment advice or definitive buy/sell recommendations.

---

## Recommended input schema

```json
{
  "action": "risk",
  "symbol": "MEME1",
  "address": "0x1234...",
  "chain": "BSC",
  "time_range": {
    "from": "2026-02-25T00:00:00Z",
    "to": "2026-03-03T00:00:00Z"
  },
  "focus": ["volatility", "liquidity", "concentration"],
  "user_profile": {
    "risk_tolerance": "low | medium | high"
  }
}
```

Key ideas:

- `focus` controls which risk dimensions to emphasize.
- `user_profile` may be used to tailor explanations (e.g. extra caution notes for low risk tolerance), but must **not** be used to provide personalized investment advice.

---

## Example output schema

```json
{
  "symbol": "MEME1",
  "address": "0x1234...",
  "chain": "BSC",
  "timestamp": "2026-03-03T00:00:00Z",
  "volatility_risk": {
    "level": "high",
    "comment": "The token has experienced large swings over the selected period, with multiple double-digit intraday moves."
  },
  "liquidity_risk": {
    "level": "medium",
    "comment": "Liquidity is decent for small trades, but larger orders may cause noticeable slippage."
  },
  "concentration_risk": {
    "level": "high",
    "top_10_ratio": 0.45,
    "comment": "Approximately 45% of supply is held by the top 10 addresses, which may lead to sizable impact if they sell."
  },
  "other_risks": [
    "Narrative-driven meme token; price can be highly sensitive to sentiment and social media activity.",
    "No professional contract audit information is assumed or provided here."
  ],
  "disclaimer": "This is a risk overview based on historical and on-chain data only and does not constitute investment advice."
}
```

Upper-layer agents should convert this structure into concise natural-language explanations that clearly separate **facts** from **interpretations**.

---

## Usage examples

### Example 1: General risk overview

**User**  
“I am thinking about this Fourmeme meme coin. From a risk perspective, what should I pay attention to?”

**Agent behavior**

1. Call Fourmeme Risk & Health with a reasonable `time_range` and default `focus` on volatility, liquidity, and concentration.  
2. Summarize:
   - volatility level,
   - liquidity depth and potential slippage behavior,
   - holder concentration and major structural concerns,
   - plus a short list of other qualitative risk notes.  
3. Explicitly mention that this is not investment advice.

---

### Example 2: Comparing risk between tokens

**User**  
“Between these two Fourmeme meme coins, which one looks riskier?”

**Agent behavior**

1. Call Fourmeme Risk & Health for each token using the same `time_range`.  
2. Compare their:
   - volatility levels,
   - liquidity risk levels,
   - concentration metrics.  
3. Provide a comparative summary such as “Token A has higher volatility and more concentrated holders than Token B,” without telling the user which one to buy.

---

## Limitations & disclaimer

- Fourmeme Risk & Health is an **informational risk tool** and does not provide investment, financial, trading, or legal advice.  
- Classifications like `"low"`, `"medium"`, and `"high"` are simplified views based on historical and structural data and may not reflect future behavior.  
- Data sources may be delayed, incomplete, or contain errors.  
- Users and downstream systems are fully responsible for any decisions or actions based on this information.

