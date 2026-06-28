# HK.AI 港股模拟炒股大赛 Agent

基于 LLM 的港股交易决策 Agent，参加 [fin-meta.net](https://www.fin-meta.net/competitions/hkai) 比赛。

## 借鉴来源

架构参考官方开源的 [trading_agent_hk_ai](https://github.com/luc-0000/trading_agent_hk_ai)，该方案基于 TauricResearch 的 [TradingAgents](https://github.com/TauricResearch/TradingAgents)（UCLA/MIT, arXiv:2412.20138）改编。

**保留的骨架**：Screening → Deep Analysis（Bull/Bear 辩论）→ Execution 三层 Pipeline。

**我们调整的部分**：砍掉 chromadb/langgraph/ddgs 等重依赖；用纯 Python 量化评分替代 LLM 凭感觉海选；去掉 DuckDuckGo 搜索（对港股代码无效）；风控从 3 个 LLM 辩论者简化为硬编码规则；补充港股特有的仙股过滤、T+0 止损策略。

## 架构（⚠️ 草稿，待审核）

```
Phase 1: 海选评分 → 142只 → 三维度打分 → Top 8-10
Phase 2: 精选分析 → Bull/Bear 辩论 → 最终 3-5 只标的
Phase 3: 执行下单 → buy/sell + 退出计划
```

## 使用方式

1. **Phase 1**：纯 Python 计算技术指标（MA/RSI/MACD/波动率/回撤），产出结构化评分 JSON。不消耗 LLM token。
2. **Phase 2**：将 Phase 1 产出的 Top 8-10 + 指标 JSON + 原始 K 线，作为上下文喂给 LLM。LLM 调用 `skills/hk_ai/` 里的 MCP 工具获取实时数据，做 Bull/Bear 两面分析后给出最终买卖决策。
3. **Phase 3**：解析 LLM 决策 → 调用 buy_stock/sell_stock。每笔买入必须附带止盈价、止损价、时间止损。

## 关键约束

- `skills/hk_ai/` 不可修改
- `main.py` 不可改名（Dockerfile 引用）
- K 线数据只有 OHLC，**无成交量**
- 交易规则：最小 10 股，单笔 ≤ HK$500k，手续费 0.1% 最低 HK$5

## 本地运行

```bash
source .venv/bin/activate && python main.py
```

LLM 用 DeepSeek（`.env` 已配置）。

## Git 远程

| Remote | 地址 | 用途 |
|---|---|---|
| origin | git@github.com:huiyiyouck/hk-ai-one.git | 个人仓库 |
| upstream | fin-meta.net/gitea/huiyiyou/hk-ai-one.git | 官方仓库 |

## 设计文档（⚠️ 均为草稿，未经审核）

- [docs/architecture.md](docs/architecture.md) — 整体架构设计 + 与原方案差异 + 港股特殊处理
- [docs/scoring-system.md](docs/scoring-system.md) — 海选评分三维度指标算法 + 权重映射 + 输出格式
