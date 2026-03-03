---
title: Fourmeme Skill
description: 为 AI 智能体提供 fourmeme 生态下的 Meme 资产发现、研究、监控和风险提示能力，可与交易/钱包类 Skill 组合使用。
metadata:
  version: 1.0.0
  author: fourmeme
license: MIT
---

# Fourmeme Skill

Fourmeme Skill 让 AI 智能体可以在 fourmeme 生态中完成「发现 – 研究 – 决策 – 监控」的完整闭环。

它聚焦 Meme 资产（尤其是 fourmeme 生态相关 Token），通过统一的接口为上层代理提供：

- **Meme 发现与榜单**：新币发现、热门热度榜、拉新速度与活跃度趋势  
- **深度研究视图**：价格、流动性、持仓集中度、链上行为、合约基础信息  
- **风险与健康度**：波动风险、流动性风险、集中度风险、合约与交易层面的基础安全检查  
- **持仓与监控支持**：可与钱包/交易类 Skill 组合，用于持仓视图与价格/事件提醒（本 Skill 不直接托管或管理资产）

> 本 Skill 默认 **不直接下单或托管资产**，而是专注于发现、分析与风险提示。  
> 若与其他交易类 Skill 组合，请在上层编排中加入额外的确认与风控。

---

## 能力模块

Fourmeme Skill 按功能划分为若干模块，供上层代理灵活组合调用。

### 1. Meme Radar（发现与热度）

- **热门榜单**：按 24h / 7d 等维度，给出 fourmeme 生态内的热门 Meme 列表  
- **新币发现**：发现近期新上线的 Meme Token，提供基础信息和初步风险提示  
- **热度信号**：综合成交量变化、社交/链上活跃度的变化，给出热度变化描述（如「热度升高」「热度回落」）

适用场景：

- 用户想快速了解「最近 fourmeme 上都在玩什么」  
- 需要给上层智能体一个 Meme 池作为进一步筛选的候选集

### 2. Meme Research（研究与分析）

- **基础行情**：当前价格、24h/7d 涨跌幅、成交量、FDV/市值等概览  
- **流动性与滑点**：DEX 流动性、主要池子规模、可能产生的滑点区间说明  
- **持仓与集中度**：头部持仓地址占比、是否存在极端集中持仓  
- **链上行为**：大额买卖、关键地址加仓/减仓、锁仓/解锁等事件统计  
- **合约与基础安全检查（轻量）**：合约是否可铸造、是否存在明显的黑名单/白名单逻辑等基础属性说明（仅做信息披露，不等价于审计）

适用场景：

- 用户点名某个 fourmeme 生态 Token，希望进行「是否值得进一步研究」层面的信息收集  
- 上层代理需要基于统一结构的数据来做多 Token 的横向对比

### 3. Risk & Health（风险与健康度）

- **波动性评估**：基于历史价格波动给出「低 / 中 / 高」级别的波动风险描述  
- **流动性风险**：根据池子体量、持仓分布和成交情况，描述大额交易可能带来的滑点与成交风险  
- **集中度风险**：头部地址占比过高时给出提示（如「高度集中的持仓结构」）  
- **其他风险提示**：例如 Meme 叙事驱动、社区不稳定、合约权限集中等

此模块侧重 **风险暴露**，不会给出「可以买/应该卖出」之类结论。

### 4. Monitor & Alert（监控与关注）

> 该模块更多是能力接口定义，具体的「推送/提醒」逻辑通常由上层系统实现。

- 为某个 Token 生成 **可用于监控的结构化信息**：  
  - 关键价格区间  
  - 关注的大额地址  
  - 需要关注的合约/解锁事件  
- 返回可供上层系统订阅的指标字段（例如价格阈值、交易笔数阈值、单笔金额阈值等）

适用场景：

- 用户希望对已持有或重点关注的 fourmeme 资产进行「动态跟踪」  
- 由上层代理将这些指标映射到实际的推送系统（如机器人、提醒中心等）

---

## 何时使用 Fourmeme Skill

在以下情况时，应优先考虑调用 Fourmeme Skill：

- **Meme 发现与筛选**  
  - “fourmeme 上最近有什么热门 Meme？”  
  - “帮我找几个近期活跃的新 Meme，看下大概情况。”

- **单一 Token 研究**  
  - “帮我详细看看 fourmeme 上这个代币：风险如何？持仓集中吗？”  
  - “这个币是不是经常有人大单砸盘？”

- **风险与健康度判断（非投资建议）**  
  - “我想买一点这个 Meme，风险大不大？”  
  - “帮我从风险角度看看这个代币值不值得继续持有？”

- **监控与后续关注**  
  - “以后这个币如果波动很大/有大额转账，提醒我一下。”  
  - “帮我列出监控这个 fourmeme 资产时最重要的几个指标。”

如果问题仅是泛化的「如何投资」「如何快速赚钱」，且与 fourmeme / 具体 Meme 资产没有直接关联，则不应调用本 Skill，而应使用通用知识或其它更合适的 Skill。

---

## 调用输入建议

> 下述为推荐的抽象结构，实际字段名可按你的实现进行微调。

```json
{
  "action": "radar | research | risk | monitor",
  "symbol": "FOURMEME",
  "chain": "BSC",
  "time_range": {
    "from": "2026-03-02T00:00:00Z",
    "to": "2026-03-03T00:00:00Z"
  },
  "radar": {
    "sort_by": "volume_24h | price_change_24h | new_listing",
    "limit": 20
  },
  "research": {
    "include_onchain": true,
    "include_liquidity": true,
    "include_contract_flags": true
  },
  "risk": {
    "focus": ["volatility", "liquidity", "concentration"]
  },
  "monitor": {
    "price_thresholds": {
      "up": 0.2,
      "down": -0.2
    },
    "whale_tx_usd": 100000
  },
  "user_profile": {
    "risk_tolerance": "low | medium | high",
    "horizon": "short_term | mid_term | long_term"
  }
}
```

要点：

- `action`：声明调用意图，便于在路由或多模块内部区分逻辑  
- `symbol` + `chain`：定位具体资产（如需多链支持，可以扩展）  
- `time_range`：统一时间窗口，默认为近 24h 或 7d  
- 其余子对象为各模块的细化配置，可按需裁剪

---

## 输出结构建议

```json
{
  "symbol": "FOURMEME",
  "chain": "BSC",
  "timestamp": "2026-03-03T00:00:00Z",
  "radar": {
    "top_tokens": [
      {
        "symbol": "MEME1",
        "name": "Meme One",
        "price": 0.0000123,
        "price_change_24h": 0.56,
        "volume_24h": 123456.78,
        "liquidity_usd": 34567.89,
        "basic_risk_flags": ["high_volatility"]
      }
    ]
  },
  "research": {
    "price": 0.0001234,
    "price_change_24h": -0.12,
    "price_change_7d": 0.35,
    "volume_24h": 234567.89,
    "fdv_usd": 1234567.89,
    "liquidity": {
      "total_usd": 456789.01,
      "main_pools": [
        {
          "dex": "XXXSwap",
          "pair": "FOURMEME/BNB",
          "liquidity_usd": 300000
        }
      ],
      "slippage_comment": "单笔 1 万美元级别订单可能产生中等滑点"
    },
    "holders": {
      "holder_count": 12345,
      "top_10_ratio": 0.38,
      "comment": "持仓相对集中，需关注大户行为"
    },
    "onchain_activity": {
      "whale_buys_24h": 3,
      "whale_sells_24h": 1,
      "notable_events": [
        "1 个大户地址在过去 24h 内净买入约 8 万美元",
        "锁仓合约暂无大额解锁事件"
      ]
    },
    "contract_flags": {
      "mintable": false,
      "blacklist_logic": "unknown",
      "trading_limit": "none_detected",
      "comment": "仅为基础属性检查，不等价于专业审计"
    }
  },
  "risk": {
    "volatility": "high",
    "liquidity": "medium",
    "concentration": "high",
    "summary": [
      "价格历史波动较大，短期回撤幅度可能显著",
      "流动性中等，大额订单需关注滑点",
      "持仓结构较集中，应特别留意头部地址行为"
    ],
    "disclaimer": "以上为基于历史与链上数据的风险概览，不构成投资建议。"
  },
  "monitor": {
    "suggested_metrics": [
      "24h 价格变化幅度",
      "24h 成交量变化",
      "单笔 >X 万美元的大额买卖次数",
      "头部地址净买入/净卖出金额"
    ],
    "notes": "具体提醒与告警逻辑由上层系统自定义。"
  }
}
```

上层智能体在向用户汇报时，可以基于上述结构进行自然语言总结，无需逐字段原样展示。

---

## 使用示例

### 示例一：发现热门 fourmeme Meme

**用户**：  
“帮我看看 fourmeme 生态最近最火的几个 Meme 币。”

**代理策略**：

1. 调用 Fourmeme Skill，`action = "radar"`，`radar.sort_by = "volume_24h"`，`limit = 10`。  
2. 根据返回的 `top_tokens`，挑选若干代表性 Meme，用自然语言概述其价格表现、成交活跃度和基础风险标记。

---

### 示例二：单一 Token 深度研究

**用户**：  
“这个 fourmeme 币最近是不是有人在疯狂买？风险怎么样？”

**代理策略**：

1. 调用 Fourmeme Skill，`action = "research"` 与 `action = "risk"`，时间范围设为近 7 天。  
2. 在回答时：
   - 先给出价格与成交量的整体走势  
   - 再说明大额地址买卖情况和持仓集中度  
   - 最后用风险模块的信息，以中立措辞列出主要风险点，并明确说明不构成投资建议。

---

### 示例三：构建监控视图

**用户**：  
“我已经买了一点 fourmeme，如果之后波动很大或者有大额地址砸盘，可以提醒我吗？”

**代理策略**：

1. 调用 Fourmeme Skill，`action = "monitor"`，让 Skill 返回建议的监控指标字段。  
2. 上层系统根据这些字段设置实际告警规则（如阈值、推送渠道等），并向用户解释会重点关注哪些事件（例如价格波动区间、大额交易、头部地址行为等）。

---

## 限制与免责声明

- Fourmeme Skill 仅提供 **信息与分析**，不保证数据绝对准确、实时或完整。  
- 所有输出仅供参考，不构成任何形式的投资、金融、交易或法律建议。  
- 用户应自行评估相关信息，并对自己的交易与决策负责。  
- 在实际部署与集成时，请根据适用的法律法规、监管要求和平台规则，补充必要的风险提示与使用条款。

