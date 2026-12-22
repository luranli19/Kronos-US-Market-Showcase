# Kronos US Market Showcase

[English](#english) · [中文版](#chinese) · [Architecture / 项目架构](#architecture) · [Backtest / 回测](#backtest)

<a id="english"></a>

## English

**Can a pretrained model forecast US equity returns more accurately than a flat price forecast?** This independent project uses [Kronos](https://github.com/shiyu-coder/Kronos) to study SPY and individual US equities. It produces daily forecast paths and measures how errors change across horizons.

The answer varied by period. Two profiles modestly improved on the flat benchmark in a historical SPY evaluation. In a later exploratory replay, every candidate trailed that benchmark. The evidence does not establish a persistent forecasting advantage.

<a id="architecture"></a>

### How it works

![System architecture from data checks to evaluation](assets/architecture.png)

| Stage | What the system does |
|---|---|
| Data | Aligns daily open, high, low, close and volume with the US exchange calendar. Checks for missing observations and excludes unfinished sessions. |
| Forecast | Uses one instrument at a time. The user chooses a ticker and date, then receives a chart for the following 15 trading sessions. |
| Model selection | Compares candidates across historical windows. Locks the selected configuration before evaluating it on a later period. |
| Evaluation | Compares cumulative return errors with a zero-return forecast. Counts disjoint intervals to show how much the forecast dates overlap. |

### Forecast examples

![SPY and NVDA forecast paths for December 17, 2026 through January 8, 2027](assets/forecasts.png)

Both examples use December 16, 2026 as the last observation. The lines show projected total-return-equivalent prices in USD. Each panel has its own scale. These paths illustrate the application output and have no realized outcomes overlaid.

<a id="backtest"></a>

### Historical SPY evaluation

The study evaluated 110 forecast dates from October 1, 2025 through March 10, 2026. Outcomes extend through March 31. Each horizon's score divides the model's squared return error by the error of predicting zero return. **Lower is better.** A score of 0.975 means about 2.5% less squared error than the benchmark. It says nothing about trading profit.

![Relative forecast loss across five horizons](assets/backtest.png)

| Method | All forecast dates | Disjoint intervals |
|---|---:|---:|
| Zero return | 1.000 | 1.000 |
| Historical mean | 1.066 | 1.070 |
| Momentum | 2.282 | 2.395 |
| Original model baseline | 1.111 | 0.945 |
| SPY profile | 0.975 | 0.910 |
| US general profile | 0.966 | 0.886 |

Each column averages the five horizon scores equally. Both profiles trailed zero return over one, three and five sessions. The strongest improvement came at 15 sessions, with only eight disjoint intervals. Treat that result cautiously.

### A second evaluation

A separate comparison tested three model sizes on 24 matched SPY forecast dates in April–November 2026, with outcomes through December 11. The period had already been inspected, so this replay is exploratory.

| Candidate | Relative loss |
|---|---:|
| Zero return | 1.000 |
| Kronos Mini | 1.282 |
| Kronos Small | 1.667 |
| Kronos Base | 1.523 |

The candidates and dates differ between the two studies. Historical data may be revised, and the original pretraining cutoff is unverified. The results do not establish prospective performance. No trading strategy or execution costs were evaluated.

**Scope and credits.** This public showcase contains documentation and rendered figures only. Implementation, tuned settings, trial records and raw data remain private. The research uses the [Kronos project](https://github.com/shiyu-coder/Kronos), NeoQuasar pretrained models and historical market data accessed through Yahoo Finance. For research and educational use only.

---

<a id="chinese"></a>

## 中文版

**预训练模型预测美股收益，能比假设价格保持不变更准确吗？** 本项目基于开源 [Kronos](https://github.com/shiyu-coder/Kronos)，研究 SPY 与美股个股在不同预测期限上的误差。

两次研究给出了不同的结果。在第一段历史评估中，两组配置的平均误差略低于零收益基准。在后续探索性回放中，三个候选模型的误差均高于基准。现有证据还不足以证明模型具有持续的预测优势。

### 项目架构

![日线数据、质量检查、模型预测和独立评估](assets/architecture.png)

| 环节 | 功能 |
|---|---|
| 行情处理 | 按美股交易日历对齐开盘价、最高价、最低价、收盘价及成交量，检查缺失值，排除尚未收盘的日线。 |
| 生成预测 | 用户选择股票代码和日期，系统逐只股票生成此后 15 个交易日的预测曲线。 |
| 选择模型 | 在多个历史窗口中比较候选配置，先锁定结果，再用时间上更晚的数据评估。 |
| 评估误差 | 比较模型与零收益基准的累计收益预测误差，同时统计互不重叠的区间数量。 |

### 预测走势图

![SPY 与 NVDA 的 15 个交易日预测示例](assets/forecasts.png)

两张图均使用截至 2026 年 12 月 16 日的行情，展示 2026 年 12 月 17 日至 2027 年 1 月 8 日的模型预测。纵轴为按总回报折算的美元等价价格，两图刻度不同。曲线仅展示预测输出，未叠加实际行情。

### SPY 历史回测

回测覆盖 2025 年 10 月 1 日至 2026 年 3 月 10 日的 110 个预测起点，实际结果截至 3 月 31 日。每个期限的得分为模型收益预测平方误差与零收益基准平方误差之比。**得分越低越好。** 例如 0.975 表示平方误差比基准低约 2.5%，不能解读为投资收益率。

![五个预测期限的相对误差](assets/backtest.png)

| 方法 | 全部预测起点 | 不重叠区间 |
|---|---:|---:|
| 零收益基准 | 1.000 | 1.000 |
| 历史平均收益 | 1.066 | 1.070 |
| 历史动量 | 2.282 | 2.395 |
| 原始模型基线 | 1.111 | 0.945 |
| SPY 专用配置 | 0.975 | 0.910 |
| 美股通用配置 | 0.966 | 0.886 |

表格对图中的五个期限等权取平均。两组配置在第 1、3、5 个交易日的表现均弱于零收益基准。改善主要集中在第 15 个交易日，但该期限只有 8 个互不重叠的区间，结论仍有较大不确定性。

### 后续模型比较

另一项研究在 2026 年 4 月至 11 月选取 24 个相同的 SPY 预测起点，实际结果截至 12 月 11 日。由于该时段此前已被查看，此次回放仅作探索性分析。

| 候选模型 | 相对误差 |
|---|---:|
| 零收益基准 | 1.000 |
| Kronos Mini | 1.282 |
| Kronos Small | 1.667 |
| Kronos Base | 1.523 |

两次研究使用的候选配置和评估日期不同。历史行情可能被修订，预训练数据的截止日期也尚未确认。历史回测无法证明未来表现。本项目未评估交易策略收益或执行成本。

**公开范围与致谢**　本仓库仅展示文档和图表。核心实现、优化参数、逐次试验记录和原始行情均未公开。研究使用开源 [Kronos](https://github.com/shiyu-coder/Kronos)、NeoQuasar 预训练模型和通过 Yahoo Finance 获取的历史行情。内容仅供研究与学习。
