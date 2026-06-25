# 东方财富 API 完整参考（AKShare 封装）

## 基金类（45个）

### 净值与行情
| 函数 | 说明 |
|------|------|
| fund_open_fund_daily_em | 开放式基金净值（全市场） |
| fund_open_fund_info_em | 单只基金历史净值（单位净值走势/累计净值走势/同类排名走势） |
| fund_etf_spot_em | ETF实时行情（全市场） |
| fund_etf_hist_em | ETF日K线 |
| fund_etf_hist_min_em | ETF分钟K线（1/5/15/30/60分钟） |
| fund_etf_fund_daily_em | 场内交易基金净值 |
| fund_etf_fund_info_em | 场内交易基金历史净值明细 |
| fund_lof_spot_em / fund_lof_hist_em / fund_lof_hist_min_em | LOF实时/日K/分钟K线 |
| fund_money_fund_daily_em / fund_money_fund_info_em | 货币基金收益 |
| fund_financial_fund_daily_em / fund_financial_fund_info_em | 理财型基金收益 |
| fund_graded_fund_daily_em / fund_graded_fund_info_em | 分级基金净值 |
| fund_value_estimation_em | 基金净值估算（盘中） |
| fund_hk_fund_hist_em / fund_hk_rank_em | 香港基金净值/排行 |

### 基金信息与档案
| 函数 | 说明 |
|------|------|
| fund_name_em | 所有基金名称和类型列表 |
| fund_overview_em | 基金基本概况 |
| fund_fee_em | 基金购买费率 |
| fund_purchase_em | 基金申购状态 |
| fund_info_index_em | 指数型基金信息 |
| fund_new_found_em | 新成立基金 |
| fund_manager_em | 基金经理大全 |

### 持仓与组合
| 函数 | 说明 |
|------|------|
| fund_portfolio_hold_em | 基金股票持仓 |
| fund_portfolio_bond_hold_em | 基金债券持仓 |
| fund_portfolio_change_em | 基金重大变动 |
| fund_portfolio_industry_allocation_em | 基金行业配置 |
| fund_hold_structure_em | 基金持有人结构 |

### 规模与排名
| 函数 | 说明 |
|------|------|
| fund_scale_change_em | 基金规模变动 |
| fund_open_fund_rank_em | 开放基金排行 |
| fund_money_rank_em / fund_exchange_rank_em / fund_lcx_rank_em / fund_fh_rank_em | 各类基金排行 |
| fund_aum_em / fund_aum_hist_em / fund_aum_trend_em | 基金公司排名/规模 |

### 分红与公告
| 函数 | 说明 |
|------|------|
| fund_fh_em / fund_cf_em | 基金分红/拆分 |
| fund_announcement_dividend_em / fund_announcement_personnel_em / fund_announcement_report_em | 基金公告 |

---

## 股票类（184个，高频使用的）

### 实时行情
| 函数 | 说明 |
|------|------|
| stock_zh_a_spot_em | 沪深京A股实时行情 |
| stock_sh_a_spot_em / stock_sz_a_spot_em / stock_bj_a_spot_em | 沪A/深A/京A |
| stock_cy_a_spot_em / stock_kc_a_spot_em / stock_new_a_spot_em | 创业板/科创板/新股 |
| stock_hk_spot_em / stock_us_spot_em | 港股/美股 |
| stock_zh_ah_spot_em / stock_zh_ab_comparison_em | AH/AB股比价 |

### 历史K线
| 函数 | 说明 |
|------|------|
| stock_zh_a_hist_min_em | A股分钟K线 |
| stock_zh_a_hist_pre_min_em | A股分钟K线（含盘前） |
| stock_intraday_em | 分时数据 |
| stock_hk_hist_min_em / stock_us_hist_min_em | 港股/美股分钟K线 |

### 板块与概念
| 函数 | 说明 |
|------|------|
| stock_board_industry_name_em / stock_board_industry_spot_em | 行业板块列表/实时行情 |
| stock_board_industry_hist_em / stock_board_industry_hist_min_em | 行业板块历史K线/分钟K线 |
| stock_board_industry_cons_em | 行业板块成份股 |
| stock_board_concept_name_em / stock_board_concept_spot_em | 概念板块列表/实时行情 |
| stock_board_concept_hist_em / stock_board_concept_hist_min_em | 概念板块历史K线/分钟K线 |
| stock_board_concept_cons_em | 概念板块成份股 |
| stock_board_change_em | 当日板块异动 |

### 资金流向
| 函数 | 说明 |
|------|------|
| stock_hsgt_fund_flow_summary_em | 沪深港通资金流向 |
| stock_hsgt_hist_em | 沪深港通历史数据 |
| stock_hsgt_fund_min_em | 沪深港通分时数据 |
| stock_hsgt_hold_stock_em | 沪深港通持股排行 |
| stock_hsgt_board_rank_em | 沪深港通行业板块排行 |

### 涨停板与龙虎榜
| 函数 | 说明 |
|------|------|
| stock_zt_pool_em / stock_zt_pool_dtgc_em / stock_zt_pool_strong_em | 涨停/跌停/强势股池 |
| stock_lhb_detail_em / stock_lhb_stock_statistic_em | 龙虎榜详情/统计 |

### 财务报表
| 函数 | 说明 |
|------|------|
| stock_balance_sheet_by_report_em / stock_balance_sheet_by_yearly_em | 资产负债表 |
| stock_profit_sheet_by_report_em / stock_profit_sheet_by_yearly_em | 利润表 |
| stock_cash_flow_sheet_by_report_em / stock_cash_flow_sheet_by_yearly_em | 现金流量表 |
| stock_financial_analysis_indicator_em | A股财务主要指标 |

### 人气与热度
| 函数 | 说明 |
|------|------|
| stock_hot_rank_em / stock_hot_rank_latest_em | 个股人气榜 |
| stock_hot_up_em / stock_hot_keyword_em | 飙升榜/热门关键词 |

---

## 其他市场

### 指数
| 函数 | 说明 |
|------|------|
| index_zh_a_hist_min_em | A股指数分钟K线 |
| index_global_spot_em / index_global_hist_em | 全球指数实时/历史 |

### 期货与期权
| 函数 | 说明 |
|------|------|
| futures_global_spot_em / futures_global_hist_em | 国际期货实时/历史 |
| futures_inventory_em | 期货库存数据 |
| option_current_em / option_minute_em | 期权实时/分时 |

### 债券与外汇
| 函数 | 说明 |
|------|------|
| forex_spot_em / forex_hist_em | 外汇实时/历史汇率 |
| bond_buy_back_hist_em | 质押式回购 |

### REITs
| 函数 | 说明 |
|------|------|
| reits_realtime_em / reits_hist_em / reits_hist_min_em | REITs实时/日K/分钟K线 |
