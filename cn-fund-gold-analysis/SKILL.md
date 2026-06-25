---
name: cn-fund-gold-analysis
description: 中国基金与黄金投资数据分析，使用AKShare调用东方财富公开API。覆盖基金净值查询、历史走势、持仓分析、排名筛选、黄金ETF行情、板块动向、北向资金、风险指标计算、定投回测、宏观指标。当用户查询基金净值、分析基金、查黄金价格、做投资回测、看板块涨跌、查资金流向时使用。
---

# 中国基金与黄金投资数据分析

## 环境准备

```bash
pip install akshare pandas numpy
```

所有接口通过 `import akshare as ak` 调用，函数名后缀 `_em` 表示东方财富数据源。免费接口每秒 1-2 次请求不会触发封禁。

## 核心场景速查

### 1. 查询基金当天价格走向

```python
# 盘中净值估算（场外基金）
ak.fund_value_estimation_em(symbol="018316")

# 场内ETF分钟K线（1/5/15/30/60分钟）
ak.fund_etf_hist_min_em(symbol="518880", period="60", adjust="")
```

注意：ETF联接基金（场外）只有日频净值，要获取盘中涨跌需查对应场内ETF母基金代码。

### 2. 查询几天到几年的动向

```python
# 基金历史净值（日频）
nav = ak.fund_open_fund_info_em(symbol="018316", indicator="单位净值走势")

# ETF/黄金ETF日K线
kline = ak.fund_etf_hist_em(symbol="518880", period="daily", adjust="")
```

### 3. 查询近期影响事件

```python
# 全球财经快讯
news = ak.stock_info_global_em()

# 个股/基金新闻（最近100条）
news = ak.stock_news_em(symbol="018316")
```

事件分析建议配合LLM做信息提取（提取"谁、什么事、涉及什么行业"），而非让LLM直接判断涨跌。

### 4. 基金筛选与排名

```python
# 开放基金排行
ak.fund_open_fund_rank_em(symbol="全部")  # 股票型/混合型/债券型/指数型/QDII

# 基金经理排行
ak.fund_manager_em()

# 基金公司排名
ak.fund_aum_em()
```

### 5. 基金持仓透视

```python
# 股票持仓（十大重仓股）
ak.fund_portfolio_hold_em(symbol="018316", date="2025")

# 行业配置
ak.fund_portfolio_industry_allocation_em(symbol="018316", date="2025")

# 债券持仓
ak.fund_portfolio_bond_hold_em(symbol="018316", date="2025")
```

### 6. 黄金行情

```python
# 黄金ETF实时行情（全市场，搜索"黄金"筛选）
spot = ak.fund_etf_spot_em()
gold_etfs = spot[spot["名称"].str.contains("黄金", na=False)]

# COMEX黄金期货实时行情
ak.futures_global_spot_em()

# 美元兑人民币汇率（影响国际金价换算）
ak.forex_spot_em()
```

### 7. 板块与资金动向

```python
# 行业板块实时涨跌
ak.stock_board_industry_spot_em()

# 概念板块实时涨跌
ak.stock_board_concept_spot_em()

# 北向资金流向（聪明钱指标）
ak.stock_hsgt_hist_em(symbol="沪股通")  # 或"深股通"
```

### 8. 风险指标计算

最大回撤、波动率、夏普比率没有直接API，用历史净值计算：

```python
import numpy as np

nav = ak.fund_open_fund_info_em(symbol="018316", indicator="单位净值走势")
nav["净值日期"] = pd.to_datetime(nav["净值日期"])
nav = nav.sort_values("净值日期").set_index("净值日期")
returns = nav["单位净值"].pct_change().dropna()

# 年化波动率
volatility = returns.std() * np.sqrt(252)

# 最大回撤
cummax = nav["单位净值"].cummax()
drawdown = (nav["单位净值"] - cummax) / cummax
max_drawdown = drawdown.min()

# 夏普比率（假设无风险利率2%）
sharpe = (returns.mean() * 252 - 0.02) / volatility
```

### 9. 定投回测

```python
nav = ak.fund_open_fund_info_em(symbol="018316", indicator="单位净值走势")
nav["净值日期"] = pd.to_datetime(nav["净值日期"])
nav = nav.sort_values("净值日期")

invest_per_week = 1000
total_invested = 0
total_shares = 0

for _, row in nav.iterrows():
    total_invested += invest_per_week
    total_shares += invest_per_week / row["单位净值"]

final_value = total_shares * nav.iloc[-1]["单位净值"]
total_return = (final_value - total_invested) / total_invested
print(f"总投入: {total_invested}, 最终市值: {final_value:.2f}, 收益率: {total_return:.2%}")
```

### 10. 宏观经济指标

```python
# 中国CPI
ak.macro_china_cpi()

# 美国CPI（影响美联储利率决策，直接影响金价）
ak.macro_usa_cpi()

# 美国非农就业
ak.macro_usa_nonfarm()
```

## 数据查询规范

1. **频率控制**：每秒不超过2次请求，批量拉取加 `time.sleep(0.5)` 间隔
2. **编码处理**：Windows终端用 `sys.stdout.reconfigure(encoding='utf-8')` 解决中文乱码
3. **ETF联接 vs 场内ETF**：联接基金只有日频净值，盘中数据需查对应场内ETF
4. **数据时效**：基金净值收盘后晚间更新，ETF行情盘中实时

## 详细参考

- 完整API列表见 [api-reference.md](api-reference.md)
- 更多使用示例见 [examples.md](examples.md)