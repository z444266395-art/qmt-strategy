# 项目指令 — 野人哥(A股短线研究)

本项目是 A 股短线交易研究、QMT 策略回测与知识库。已安装大量交易技能与插件,统一规则如下:

## 核心规则:自动调用技能

**收到任务时,先对照下面的路由表判断是否命中技能;命中则立即用 `Skill` 工具调用,再开始干活。** 多个技能可叠加使用。不要用 Read 读 SKILL.md,直接调用 Skill。

### A股交易场景 → 技能映射

| 用户需求 | 调用技能 | 说明 |
|---------|---------|------|
| 查询个股实时行情/分时量能/主力动向/持仓盈亏 | `a-stock-analysis` | 实时价、分时放量、抢筹/出货信号 |
| 今日大盘/涨停/连板/龙虎榜/赚钱效应/题材 | `hhxg-market` | 日报快照、连板天梯、游资席位 |
| 选短线强势股(涨停/强势/均线/资金筛选) | `short-term-stock-picker` + `hhxg-market` | 短线选股 + 盘面验证 |
| 个股深度分析(22维×66评委/杀猪盘/估值) | `stock-deep-analyzer:analyze-stock` 等 | UZI 插件,快速扫描用 quick-scan |
| 用游资心法分析(情绪周期/龙头战法) | `youzi-trading` | 23位游资方法论,风控优先 |
| 技术面分析(形态/均线/超买超卖/支撑压力) | `astock:stock-technical-analysis` | K线形态+买卖信号 |
| 条件筛选股票(PE/PB/ROE/信号组合) | `astock:screener` | 12信号+自定义条件+策略模板 |
| 自选股盯盘/异动告警 | `astock:watchlist-monitor` + `astock:alerter` | 实时监控+推送 |
| 生成复盘/个股/持仓报告 | `astock:report` | daily/stock/portfolio 三种 |
| 复盘交割单/诊断操作问题 | `astock:trade-review` | 5维诊断,让交割单变教科书 |
| AI推荐 vs 实盘胜率跟踪 | `astock:trade-journal` | 记录+30天验证 |
| 取任何 A股数据(K线/财务/新闻/资金流) | `astock:astock-data-source` | 多源fallback,其他技能的数据底座 |
| 股票代码转换/交易日历/指标计算 | `astock:astock-utils` | 基础工具库 |

### 开发/研究工作流 → 技能映射

| 场景 | 调用技能 |
|------|---------|
| 量化/回测/策略开发(写代码) | `test-driven-development` + `writing-plans` |
| 改现有策略逻辑(高风险) | `systematic-debugging`(先诊断再改) |
| 多任务可并行(2个以上独立任务) | `dispatching-parallel-agents` |
| 多步骤实现计划 | `writing-plans` → `executing-plans`/`subagent-driven-development` |
| 完成重要代码后验证 | `verification-before-completion` + `code-review` |
| 遇到 bug/测试失败/异常 | `systematic-debugging`(提修复前必用) |
| 新功能/组件设计 | `brainstorming` |

### 记忆与上下文

- `claude-mem` 插件:跨会话记忆已启用,自动注入相关上下文。
- 本目录 `知识库/` 是核心资料(逐字稿/逐集笔记/术语表),分析股票时若用户提及学习内容,先查 `知识库/`。
- `docs/superpowers/` 有 superpowers 框架说明。

## 数据源优先级(选股/行情验证)

1. `hhxg-market`(连板/龙虎榜/赚钱效应)
2. `a-stock-analysis`(实时分时)
3. MCP 股票数据源(东财/新浪/雪球/akshare)
4. `short-term-stock-picker` 脚本(pick_stocks.py,拉全市场慢,谨慎用)

## 风控红线(游资心法+交易纪律)

- 信息不足时先澄清,不直接给结论。
- 弱市/无赚钱效应时明确提示"不宜激进"。
- 分析仅基于公开数据,不构成投资建议;不下单指令。
- 数据源为第三方接口,有延迟;交易时段外为收盘数据。
