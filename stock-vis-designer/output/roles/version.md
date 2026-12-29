# 全局版本与常量（每次网页打开由引擎 fetch；升版本只改这一份）
# 格式：键：值　或　键：后跟 "- " 列表行；引擎按行解析，不用 JSON、不执行代码

版本：2.21
修改时间：2026-12-30 01:50 CST
横幅说明：默认同宽 · 场景只调图高 · 导出原装视图 · 常规 5 张（点名 1 + 角色体现 2 + 联动 2）· 用户命令优先

# 市场层面清单：用户明说"市场层面/整体市场"或点名下列类别时才强制启用
市场清单：industry_treemap,index_amount,breadth_pie,fund_flow_bar,index_line
个股专属：candlestick_volume,index_compare,return_hist,drawdown_line,ann_overlay,factor_panel,nav_drawdown,flow_timeseries,intraday_line
市场触发词：市场层面,整体市场,全市场,行业矩形树图,涨跌家数,板块轮动,指数与成交额,资金流向,市场格局

# 2.16：用户命令按需解析的词表与范围冲突清单（改这两行即可调，不动 HTML）
个股范围词：宁德时代,300750,这只票,这只股票,该股,个股,单只,自选股
个股禁入视图：industry_treemap,industry_bar,fund_flow_bar,breadth_pie,index_line,index_amount,anomaly_rank,corr_heatmap,factor_panel,nav_drawdown
