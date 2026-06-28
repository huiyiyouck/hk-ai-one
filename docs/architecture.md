# 整体架构设计

> ⚠️ **草稿状态，未经审核。** 方案细节可能调整。

## 借鉴来源

架构骨架借鉴自官方开源的 [trading_agent_hk_ai](https://github.com/luc-0000/trading_agent_hk_ai)（基于 [TradingAgents](https://github.com/TauricResearch/TradingAgents), arXiv:2412.20138）。

**保留**：Screening → Deep Analysis（Bull/Bear 辩论）→ Execution 三层 Pipeline。

**改动及原因**：
- 砍掉 chromadb/langgraph/ddgs —— 依赖过重，容器装不下
- 去掉 Social/News/Fundamentals 分析师 —— DuckDuckGo 搜索港股代码返回无效数据，3/4 产出是废料
- 风控从 3 个 LLM 辩论者合并为硬编码规则 —— 节省 token，结果更稳定
- Phase 1 海选从 LLM prompt 改为纯 Python 量化评分 —— LLM 心算技术指标常出错
- 补充港股特殊性处理 —— 原方案为美股设计，未适配港股

## 架构

```
┌─────────────────────────────────────────────┐
│ Phase 1: 海选评分                            │
│ 142只 → 过滤 → 三维度打分 → 排序 → Top 8-10  │
│ 纯 Python 计算，不消耗 LLM token              │
├─────────────────────────────────────────────┤
│ Phase 2: 精选分析（LLM）                      │
│ 对每只候选：                                  │
│   Market Analyst（预计算指标 + K线）           │
│        ↓                                     │
│   Bull Researcher ←→ Bear Researcher（辩论）  │
│        ↓                                     │
│   Research Manager（裁判 → 投资计划）          │
│        ↓                                     │
│   Trader（最终决策：买/卖/持 + 目标价 + 退出计划）│
├─────────────────────────────────────────────┤
│ Phase 3: 执行                                │
│ 解析 Trader 决策 → buy_stock / sell_stock     │
│ 每笔买入强制绑定：止盈价 / 止损价 / 时间止损    │
└─────────────────────────────────────────────┘
```

## 与 trading_agent_hk_ai 的差异

| 组件 | 原方案 | 我们的方案 |
|---|---|---|
| Phase 1 海选 | LLM prompt 凭感觉选 | 纯 Python 量化评分 |
| 分析师 | 4 个（Market/Social/News/Fund） | 1 个（Market Analyst 扩展版） |
| 外部数据 | DuckDuckGo 搜索 | 无，只用 HK.AI MCP |
| Memory | ChromaDB 向量记忆 | 无（冷启动期无效） |
| 风控 | 3 个 LLM 辩论者 | 硬编码规则 + Trader prompt 嵌入 |
| 退出计划 | 无 | 每笔买入强制绑定三要素 |
| 依赖 | openai + langchain + langgraph + chromadb + ddgs + dashscope | openai + requests + python-dotenv |

## 港股特殊性处理

- **A-H 溢价感知**：同一公司在 A 股和港股的价格差，溢价异常扩大时作为买入因子
- **T+0 止损**：港股当日可买卖，止损线设得更紧（-5%~-8% vs A 股的 -8%~-12%）
- **仙股过滤**：价格 < HK$0.50 直接排除
- **板块分散检查**：Phase 1 输出的 Top 8-10 需要覆盖至少 3 个行业板块
- **无涨跌停**：单日异常波动（>15%振幅）标记风险，需 LLM 人工复核

## 待定/待验证

- 比赛容器是否有外网访问权限（决定 DDG 搜索能否用）
- 比赛平台是否提供历史 K 线数据（决定回测能力）
- LLM API 的 max_tokens 限制（影响 Phase 2 辩论轮数）
