---
title: Fourmeme Monitor & Alerts
description: Provide structured monitoring and alerting hooks for meme tokens in the Fourmeme ecosystem, defining what to watch and when to trigger notifications.
metadata:
  version: 1.0.0
  author: fourmeme
license: MIT
---

# Fourmeme Monitor & Alerts

Fourmeme Monitor & Alerts is a monitoring-oriented skill that helps AI agents and backend systems define **what to watch** for a given meme token on the Fourmeme ecosystem.

This skill focuses on **metrics and conditions** (e.g. “alert if price drops more than 20% in 24h” or “notify me on large whale sells”), rather than actually delivering push notifications.  
Delivery (e.g. bots, mobile notifications, dashboards) is expected to be implemented by upper-layer systems.

---

## Capabilities

- **Monitoring profile generation**
  - Suggest key metrics to track for a specific meme token, such as:
    - price change over selected windows,
    - volume spikes,
    - large transactions,
    - net flows from top holders.

- **Threshold and condition suggestions**
  - Propose sensible default thresholds for:
    - “large move” price changes,
    - “unusual” volume levels,
    - “whale-sized” transactions.
  - These are **guidelines**, not hard rules; actual thresholds should be tuned by the integrator.

- **Human-readable alert templates**
  - Provide example natural-language descriptions for alerts (e.g. “Token X dropped more than 25% in the last 24 hours.”).
  - Help agents explain to users **why** an alert fired.

---

## When to use this skill

Use Fourmeme Monitor & Alerts when users or agents want **ongoing tracking** rather than a one-time snapshot, for example:

- “I already bought this Fourmeme meme coin. Can you help define what I should be alerted about?”
- “Set up something so I get notified if there are big whale sells or extreme volatility.”
- “What metrics are most important to monitor for this specific meme token?”

The actual storage of subscriptions and alert delivery is outside this skill and should be implemented by your infrastructure.

---

## Recommended input schema

```json
{
  "action": "monitor",
  "symbol": "MEME1",
  "address": "0x1234...",
  "chain": "BSC",
  "preferences": {
    "focus": ["price", "volume", "whales"],
    "sensitivity": "normal | conservative | aggressive"
  }
}
```

Key ideas:

- `preferences.focus` tells the skill which areas to prioritize (price, volume, whales, etc.).
- `preferences.sensitivity` can be used to suggest tighter or looser thresholds (e.g. aggressive users may want smaller moves to trigger alerts).

---

## Example output schema

```json
{
  "symbol": "MEME1",
  "address": "0x1234...",
  "chain": "BSC",
  "timestamp": "2026-03-03T00:00:00Z",
  "suggested_metrics": [
    {
      "name": "price_change_24h",
      "description": "24h percentage price change.",
      "default_thresholds": {
        "alert_down": -0.20,
        "alert_up": 0.20
      },
      "example_alerts": [
        "Price of MEME1 dropped more than 20% in the last 24 hours.",
        "Price of MEME1 increased more than 20% in the last 24 hours."
      ]
    },
    {
      "name": "volume_spike_24h",
      "description": "24h trading volume compared to recent average.",
      "default_thresholds": {
        "spike_multiple": 3.0
      },
      "example_alerts": [
        "24h trading volume for MEME1 is more than 3x the recent average."
      ]
    },
    {
      "name": "whale_trades",
      "description": "Number and size of large individual trades.",
      "default_thresholds": {
        "min_trade_usd": 100000
      },
      "example_alerts": [
        "A single trade over 100,000 USD was detected for MEME1.",
        "Multiple large whale sells were detected for MEME1 in the last 24 hours."
      ]
    }
  ],
  "integration_notes": [
    "Use these suggested metrics and thresholds as a starting point; tune them based on your users and infrastructure.",
    "This skill does not store subscriptions or send alerts itself; it only defines what to monitor and potential conditions."
  ]
}
```

Upper-layer systems can map `suggested_metrics` and `default_thresholds` into their own subscription, rules, or alert engines.

---

## Usage examples

### Example 1: Defining basic alerts for a held token

**User**  
“I already hold some MEME1 on Fourmeme. Can you help me set up alerts so I don't miss big moves or whale activity?”

**Agent behavior**

1. Call Fourmeme Monitor & Alerts with:
   - `symbol` / `address` of the token,
   - `preferences.focus` including `"price"` and `"whales"`.  
2. Present the suggested metrics and thresholds to the user in natural language.  
3. Forward the structured definition to your backend alert engine to actually set up notifications.

---

### Example 2: Suggesting monitoring metrics before buying

**User**  
“If I decide to buy this Fourmeme meme coin, what should I keep monitoring afterwards?”

**Agent behavior**

1. Call Fourmeme Monitor & Alerts with default `preferences`.  
2. Explain:
   - which metrics the skill suggests (price changes, volume spikes, whale trades, etc.),
   - what kinds of events would typically trigger alerts, and
   - that monitoring does not remove risk but helps the user stay informed.

---

## Limitations & disclaimer

- Fourmeme Monitor & Alerts does **not** send notifications by itself and does not manage user subscriptions.  
- It only proposes metrics, thresholds, and example alert messages.  
- Monitoring and alerts do not eliminate risk; they simply surface events that might require attention.  
- All information is provided on a best-effort basis and may be delayed or incomplete.  
- Nothing in this skill constitutes investment, financial, trading, or legal advice.

