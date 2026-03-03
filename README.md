## Fourmeme Skills Suite

This repository contains a set of AI skills designed around the **Fourmeme** meme-token ecosystem, following the format and conventions of the [Binance Skills Hub](https://github.com/binance/binance-skills-hub).

Each skill lives in its own folder under `skills/` and exposes a `SKILL.md` file with:

- YAML frontmatter (title, description, metadata, license)
- A human-readable description of what the skill does
- When to use it (and when not to)
- Recommended input and output schemas
- Concrete usage examples
- Clear limitations and disclaimers

The goal is to give AI agents a **modular toolkit** for discovering, researching, monitoring and contextualizing Fourmeme-related meme assets, while keeping execution and custody explicitly out of scope.

---

### Skills in this repo

Current Fourmeme-related skills:

- `skills/fourmeme/SKILL.md`  
  - High-level, Chinese-language overview of Fourmeme’s discovery / research / risk / monitoring capabilities (monolithic version).

- `skills/fourmeme-meme-radar/SKILL.md`  
  - **Fourmeme Meme Radar** – discovery of trending and newly launched meme tokens in the Fourmeme ecosystem.

- `skills/fourmeme-meme-research/SKILL.md`  
  - **Fourmeme Meme Research** – structured research views for a single meme token (price, liquidity, holders, on-chain activity, basic contract flags).

- `skills/fourmeme-risk-health/SKILL.md`  
  - **Fourmeme Risk & Health** – risk-centric summaries (volatility, liquidity, concentration and other qualitative risk notes).

- `skills/fourmeme-monitor-alerts/SKILL.md`  
  - **Fourmeme Monitor & Alerts** – defines what to monitor and when to alert (metrics, thresholds, and example alert messages).

- `skills/fourmeme-portfolio-positions/SKILL.md`  
  - **Fourmeme Portfolio & Positions** – aggregates a user’s meme-token holdings and shows portfolio breakdown and concentration.

- `skills/fourmeme-trade-planner/SKILL.md`  
  - **Fourmeme Trade Planner** – structures user goals into trade intents and plans (without executing or signing transactions).

- `skills/fourmeme-ecosystem-overview/SKILL.md`  
  - **Fourmeme Ecosystem Overview** – macro-level summaries of activity and trends across the Fourmeme meme-token ecosystem.

---

### Design principles

- **Informational only**  
  All skills are designed for **information, analysis and structuring**, not for custody, execution, or guaranteed outcomes.

- **Separation of concerns**  
  Discovery, research, risk, monitoring, portfolio and planning are split into dedicated skills so that agents can compose them as needed.

- **Agent-friendly schemas**  
  Each `SKILL.md` recommends input and output JSON schemas that are easy for agents to work with and for backends to implement.

---

### Adding a new skill

To add another Fourmeme-related skill that is compatible with the [Binance Skills Hub](https://github.com/binance/binance-skills-hub) style:

1. Create a new folder under `skills/` (for example, `skills/fourmeme-social-sentiment/`).  
2. Add a `SKILL.md` file with:
   - YAML frontmatter:
     - `title`, `description`
     - `metadata.version`, `metadata.author`
     - `license`
   - A clear description of:
     - what the skill does,
     - when to use it,
     - recommended input/output schemas,
     - limitations and disclaimers.
3. Keep the scope focused and composable so agents can combine it with existing skills.

---

### Disclaimer

All skills in this repository are **informational tools only**.  
They do **not** provide investment, financial, trading, or legal advice; do **not** guarantee the accuracy, timeliness or completeness of any data; and do **not** execute or custody any assets.

Users and downstream systems are solely responsible for evaluating any information provided and for all decisions and actions taken based on it. Always follow applicable laws, regulations and platform policies when integrating or using these skills.

