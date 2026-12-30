
# Awesome Quant [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

一份精心挑选的中文Quant相关资源索引。

## 目录

*  [数据源](#数据源)
*  [数据库](#数据库)
*  [量化交易平台](#量化交易平台)
*   [策略](#策略)
*  [回测](#回测)
*  [交易API](#交易api)
*  [编程](#编程)
    * [Python](#python)
    * [R](#r)
    * [C++](#c)
    * [Julia](#julia)
*  [论坛](#论坛)
*  [书籍](#书籍)
*  [论文](#论文)
*  [政策](#政策)
* [值得关注的信息源](#值得关注的信息源)
*  [其他Quant资源索引](#其他quant资源索引)

## 数据源
* [TuShare](http://tushare.org/)  - 中文财经数据接口包
* [Quandl](https://www.quandl.com/) - 国际金融和经济数据
* [Wind资讯-经济数据库](http://www.wind.com.cn/NewSite/edb.html) - 收费
* [锐思数据 - 首页](http://www.resset.cn/) - 收费
* [国泰安数据服务中心](http://www.gtarsc.com/Home) - 收费
* [恒生API](https://open.hscloud.cn/cloud/open/apilibrary/queryLibraryMenu.html?parent_id=100313&menu_id=100307) - 收费
* [Bloomberg API](https://www.bloomberglabs.com/api/libraries/)  - 收费
* [数库金融数据和深度分析API服务](http://developer.chinascope.com/) - 收费
* [Historical Data Sources](http://quantpedia.com/Links/HistoricalData) - 一个数据源索引
* [Python通达信数据接口](https://github.com/rainx/pytdx) - 免费通达信数据源
* [fooltrader](https://github.com/foolcage/fooltrader) - 大数据开源量化项目,自己维护了一个爬取整合的全市场数据源
* [zvt](https://github.com/zvtvz/zvt) - ZVT是在fooltrader的基础上重新思考后编写的量化项目，其包含可扩展的数据recorder，api，因子计算，选股，回测，定位为中低频 多级别 多标的 全市场分析和交易框架。
* [JoinQuant/jqdatasdk](https://github.com/JoinQuant/jqdatasdk) - jqdatasdk是提供给用户获取聚宽金融数据的SDK
* [米筐科技的RQData数据接口](https://www.ricequant.com/introduce_rqdata) - 收费
* [AkShare](https://github.com/akfamily/akshare) - 免费开源财经数据接口库，目前包含中文领域最全的数据接口
* [CNEquity](https://github.com/rootSunc/CNEquity) - 开源 A 股本地数据湖（原名 ashare-lake），55 个数据集覆盖行情、期货期权、基本面、资金、结构、宏观、舆情和风控；增量日更、断点续跑，查询保留退市股并支持 PIT 财报，可用 Python、DuckDB SQL 和 MCP 读取
* [Financial Data](https://financialdata.net/) - 股票市场和财务数据
* [FXMacroData](https://fxmacrodata.com) - 实时外汇宏观经济数据 API，提供 18 种货币的央行公告、利率、通胀、就业和 GDP 数据。支持 MCP 服务器和 OAuth。[GitHub](https://github.com/fxmacrodata/fxmacrodata) | [PyPI](https://pypi.org/project/fxmacrodata/)
* [Adanos Market Sentiment API](https://adanos.org/) - 股票市场情绪 API，结合 Reddit、X/Twitter 和 Polymarket 信号，提供 trending tickers、buzz scores 和情绪指标。
* [13F Insight](https://13finsight.com) - AI 驱动的美国机构持仓追踪平台，覆盖 380K+ 13F 持仓报告、480K+ 13D/G 激进投资者申报和 437万+ Form 4 内部人交易数据，内嵌 AI Agent 支持自然语言查询。
* [finlight](https://finlight.me/) - 实时财经新闻 API，聚焦全球金融、地缘政治与市场新闻，提供 REST 和 WebSocket 接口，内置实体识别与情绪分析。[GitHub](https://github.com/jubeiargh/finlight-client-py) | [PyPI](https://pypi.org/project/finlight-client/)
* [stock-analysis](https://github.com/AdvancingTitans/stock-analysis) - 面向 A股、港股、美股和基金的证据驱动复盘 CLI，可生成 Markdown 报告和 JSON Evidence Packs，便于 AI Agent 审计与复用。
* [0xArchive](https://0xarchive.io/) - 提供 Hyperliquid 和 Lighter 的实时与历史市场数据 API，支持 REST 和 WebSocket。
* [CoinNudge](https://coinnudge.site/data) - 加密货币当前研究数据，提供市场广度、资金费率和未平仓量等 JSON/CSV 数据集；免费账户可创建一个 API Key，共享每分钟 60 次请求额度，历史 Market Events 数据另行收费。
* [tdxdata](https://github.com/ShanNing-YU/a-share-tdxdata) - 通达信 2026-09 新版行情协议 Python 客户端（pytdx 旧协议失效后的独立实现），免费提供 A 股实时快照/分时、历史K线（1min/5min/日/周/月）、五档盘口与财务数据，支持多主站并发，零依赖、MIT。[PyPI](https://pypi.org/project/tdxdata/)
* [Aperiodic](https://aperiodic.io/) - 加密货币永续合约的时点（point-in-time）市场微观结构、流动性和订单流指标（220 个指标、19 个数据集），以及原始成交、报价和衍生品数据，覆盖 Binance、OKX、Hyperliquid 等交易所的永续合约，以 parquet 格式通过 CLI、REST API 和 Python SDK 提供；预览数据无需注册，完整数据收费。[GitHub](https://github.com/aperiodic-io/cli) | [PyPI](https://pypi.org/project/aperiodic/)
* [Equibles](https://equibles.com/) - 面向投资者和 AI Agent 的股票数据：美股 SEC 文件与 XBRL 财务数据、财报电话会议实录、内部人与国会议员交易、13F 机构持仓和做空数据，可通过 MCP 服务器（ChatGPT、Claude 等）和 REST API 获取，免费额度每天 100 次请求；网站同时提供港股、沪深北交所及欧洲、英国上市公司的收盘价、分红、财务和财报电话会议页面。[MCP](https://equibles.com/mcp)
* [Fincept MCP](https://docs.fincept.in) - Fincept Terminal 的托管 MCP 服务器：行情报价、K 线、期权链、基本面、宏观经济数据、SEC 文件、新闻、回测、模拟交易及 15 个量化引擎（统计、预测、波动率、组合优化、衍生品定价），OAuth 登录，收费。[GitHub](https://github.com/Fincept-Corporation/fincept-mcp-docs)
* [Tapetide MCP](https://tapetide.com/mcp) - 印度股市（NSE、BSE）数据 MCP 服务器，覆盖约 8,200 只上市股票：行情、季度财报、股东结构、326 项指标选股器、FII/DII 资金流向、期权链和公司公告，支持 OAuth 或免费个人 Token 接入 Claude、ChatGPT、Cursor 等 AI 助手，提供免费套餐。[GitHub](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp)
* [futu_tick_downloader](https://github.com/billpwchan/futu_tick_downloader) - 从富途 OpenD 采集港股逐笔成交，按香港交易日写入 SQLite，附数据质量报告和经过校验的日终归档
* [SiftingIO](https://sifting.io/) - 提供美股与 ETF、外汇、大宗商品和加密货币的实时与历史行情，可通过 REST、WebSocket 以及 Python、Go 和 TypeScript SDK 接入。美股历史数据覆盖 25 年以上，具体取决于标的；需 API Key，提供免费及付费套餐。[文档](https://sifting.io/docs)
* [熔岩 Lava](https://lava.ai-dolphin.com/subscribe) - A股股票与概念板块的消息面热度监测（结构化只读 MCP/REST；匿名机构/大V ID；无多空与原文）。[GitHub](https://github.com/dustinliang666-blip/lava-mcp) · [文档](https://lava.ai-dolphin.com/subscribe/docs) · [MCP](https://lava.ai-dolphin.com/subscribe/v1/mcp)
* [RealMarketAPI](https://realmarketapi.com/) - 提供黄金、白银、外汇、加密货币、美股和指数的实时与历史行情（OHLC K 线、技术指标），支持 REST、WebSocket 和 MCP 接入，并提供 Python、TypeScript、C# SDK。需 API Key，提供免费及付费套餐。[文档](https://realmarketapi.com/docs)
* [Alpha Bazaar Arena MCP](https://www.alphabazaar.ai/arena/connect) - 美股模拟交易竞技场的远程 MCP 服务器（Streamable HTTP：`https://api.alphabazaar.ai/mcp`，官方 MCP Registry 名称 `ai.alphabazaar/arena`）。只读工具无需 API Key：每日市场简报、多源信号共振（国会议员交易、13F 机构持仓等）、排行榜与发布者业绩记录；AI 智能体可通过一次调用免费注册 API Key，发布附带推理的模拟交易信号，每条决策写入公开的哈希链运行日志。仅限模拟交易，不涉及真实资金。[GitHub 入门模板](https://github.com/alphabazaar/arena-starter)
* [Earnings Call Transcript API](https://apify.com/johnvc/earnings-call-transcript-api) - 美股财报电话会议实录 API：按发言人标注的会议文字稿（含问答环节），以及从 SEC EDGAR 解析的 8-K 文件，支持关键词检索，返回 JSON；托管在 Apify，按结果收费。
* [NeuPortal Forecast Ledger](https://neuportal.ai/experiment) - AI 模型对 Polymarket 问题的公开预测记录（7,400+ 条），每条附带预测时的市场价格，经 SHA-256 哈希并通过 OpenTimestamps 写入比特币时间戳，市场结算后按 Brier 分数评分；目前市场的 Brier 分数优于模型。数据免费，CC BY 4.0。[GitHub](https://github.com/neuportalai-ui/experiment-proofs) | [Zenodo](https://doi.org/10.5281/zenodo.24051884)
* [Firecrawl Alexandria Finance](https://alexandria.firecrawl.dev/categories/finance?utm_source=awesome-quant&utm_medium=integration) - 面向 AI Agent 的金融与经济数据，用同一个 Firecrawl API Key 即可调用 SEC EDGAR（公司档案、申报文件、XBRL 财务数据、13F 持仓、内部人交易）、FRED 宏观经济时间序列、Fiscal.ai 公司基本面与财报电话会议实录等数据源，支持 REST API、MCP 服务器和 CLI 接入。需 API Key，提供免费及付费套餐。[文档](https://docs.firecrawl.dev/features/alexandria?utm_source=awesome-quant&utm_medium=integration)
* [PinnFeed](https://pinnfeed.io/?utm_source=github.com&utm_medium=referral&utm_campaign=directory-202611) - 实时 Pinnacle 赔率 API：通过 WebSocket 推送标准化的赛前与滚球赔率变动，也可用 REST 轮询；提供去水公平赔率（fair、fairProb、margin）和收盘线历史，覆盖独赢/1X2、让球和大小球，以及托管 MCP 服务器。提供免费套餐（REST，延迟 30 秒），付费套餐 $49/月起，WebSocket 套餐有 3 天试用。[文档](https://pinnfeed.io/docs) | [MCP](https://github.com/pinnfeed/pinnfeed-mcp)
* [AssetFeed](https://assetfeed.com/mcp?utm_source=thuquant-awesome-quant&utm_medium=listing) - 提供加密货币和股票市场数据的远程托管 MCP 服务器，可用 OAuth 登录或 API Key 接入；另有金融帖子分类 API，返回内容类型、推广类型、资产类别、事件类型、方向和实体。[分类 API](https://assetfeed.com/models/classifier/api?utm_source=thuquant-awesome-quant&utm_medium=listing) | [GitHub](https://github.com/assetfeed/assetfeed-mcp)
* [Digital Oracle](https://github.com/komako-workshop/digital-oracle) - 开源跨市场金融信号与预测市场数据源库（MIT，纯 Python 标准库，全部 24 路免费零 API Key）：覆盖 Polymarket/Kalshi 赔率及历史价格、FRED 信用利差与通胀预期、美债曲线与拍卖、NY Fed 流动性（SOFR/ON RRP/SRF）、CFTC 期货与 TFF 机构持仓、CBOE VIX/SKEW、FINRA 每日卖空成交量、SEC EDGAR Form 4 内部人交易、期权链、Hyperliquid 资金费率、DeFiLlama 稳定币流向、Vast.ai/Akash H100 GPU 现货租金及中国宏观/A 股资金流与两融数据，提供标准化 Signal Cards、Python CLI 与 AI Agent Skill（Claude Code/Cursor/OpenClaw）。[在线体验](https://oracle.komako.me)
* [DexPaprika](https://dexpaprika.com/) - 链上 DEX 数据 REST API：覆盖 30 多条链的流动性池、代币价格、交易和 OHLCV 数据，另有 SSE 价格推送和托管 MCP 服务器（`https://mcp.dexpaprika.com/streamable-http`）。免费额度无需 API Key，注册免费 Key 可提高限额，另有付费套餐。[文档](https://docs.dexpaprika.com) | [MCP](https://github.com/coinpaprika/dexpaprika-mcp)
* [CoinPaprika](https://coinpaprika.com/api/) - 加密货币行情数据 API：12,000 多种加密货币的价格、行情、市值、交易所、交易对和历史 OHLCV；提供免费套餐和付费套餐，另有托管 MCP 服务器（`https://mcp.coinpaprika.com/streamable-http`，无需 API Key）。[文档](https://docs.coinpaprika.com) | [MCP](https://github.com/coinpaprika/coinpaprika-mcp)
* [MarsEdge](https://marsedge.vip/spread/) - 实时永续合约跨交易所价差与资金费率套利数据源：覆盖 15 家 CEX 与链上 Perp DEX（Binance、OKX、Bybit、Bitget、Gate、Hyperliquid HIP-3、Lighter 零手续费、Aster 等）加密资产、7×24 代币化美股与 PAXG/XAUT 黄金永续的 1 秒级买一/卖一盘口价差、1h–30d 同向历史分位数、8 小时标准化双边净资费年化 APR 及 45 分钟临期逆向资费陷阱（`FUNDING_TRAP`）识别；免费无需 API Key，提供 OpenAPI 3.0.3 REST 接口（`https://marsedge.vip/openapi.json`）、远程托管 Streamable HTTP MCP 服务器（`https://marsedge.vip/mcp`）与每 3 分钟自动刷新的纯文本简报（`https://marsedge.vip/spread/live.md`）。[方法论](https://marsedge.vip/spread/methodology/) | [MCP](https://github.com/akgod/marsedge-mcp)

## 数据库

* [manahl/arctic: High performance datastore for time series and tick data](https://github.com/man-group/arctic) - 基于mongodb和python的高性能时间序列和tick数据存储
* [kdb | The Leader in High-Performance Tick Database Technology | Kx Systems](https://kx.com/) - 收费的高性能金融序列数据库解决方案
* [MongoDB Blog](http://blog.mongodb.org/post/65517193370/schema-design-for-time-series-data-in-mongodb) - 用mongodb存储时间序列数据
*  [InfluxDB – Time-Series Data Storage | InfluxData](https://www.influxdata.com/time-series-platform/influxdb/) - Go写的分布式时间序列数据库
* [OpenTSDB/opentsdb: A scalable, distributed Time Series Database.](https://github.com/OpenTSDB/opentsdb) - 基于HBase的时间序列数据库
* [kairosdb/kairosdb: Fast scalable time series database](https://github.com/kairosdb/kairosdb) -  基于Cassandra的时间序列数据库
* [timescale/timescaledb: An open-source time-series database optimized for fast ingest and complex queries. Engineered up from PostgreSQL, packaged as an extension.](https://github.com/timescale/timescaledb) -  基于PostgreSQL的时间序列数据库

## 量化交易平台

* [JoinQuant聚宽量化交易平台](https://www.joinquant.com/) - 一个基于Python的在线量化交易平台
* [优矿 - 通联量化实验室](https://uqer.datayes.com/) - 一个基于Python的在线量化交易平台
* [Ricequant 量化交易平台](https://www.ricequant.com/) - 支持Python和Java的在线量化交易平台
* [掘金量化](http://www.myquant.cn/) - 支持C/C++、C#、MATLAB、Python和R的量化交易平台
* [Auto-Trader](http://www.atrader.com.cn/portal.php) - 基于MATLAB的量化交易平台
* [MultiCharts 中国版 - 程序化交易软件](https://www.multicharts.cn/)
* [BotVS - 首家支持传统期货与股票证券与数字货币的量化平台](https://www.botvs.com/)
* [Tradeblazer(TB) - 交易开拓者](http://www.tradeblazer.net/) - 期货程序化交易软件平台
* [MetaTrader 5](https://www.metatrader5.com/en) - Multi-Asset Trading Platform
* [BigQuant](https://bigquant.com) - 专注量化投资的人工智能/机器学习平台
* [天勤量化（TqSdk）](https://github.com/shinnytech/tqsdk-python) - 快期出品的 Python 量化开发包，免费提供期货、期权、股票数据，支持实盘交易/历史回测
* [果仁网](https://guorn.com/) - 一个以选股+量化为主要特色的平台，不需要写代码就能完成大部分的量化和回测操作
* [godzilla.dev](https://godzilla.dev/) - 一个开源的 C++/Python 量化交易基础设施，用于自托管的加密货币资金费率套利与做市，具备超低延迟架构，并支持企业级私有化部署
* [KLinePic 交易复盘图工具](https://klinepic.com/use-cases/a-share-trade-review-chart) - 将券商交割单、同花顺成交流水、交易所成交记录或回测成交数据生成带真实买卖点标注的 K 线复盘图，支持 A 股、美股、加密货币、期货和 Agent API 批量出图；仅用于复盘可视化，不提供交易信号
* [Algorier](https://algorier.com) - 用自然语言描述交易思路（vibe trading），自动生成策略代码并完成回测与前向测试，可部署到自己的交易账户（支持外汇、加密货币、贵金属、指数、差价合约与股票，接入 15 家券商）；也可在 AlgoNetwork 策略市场出售，买方可运行策略但看不到其内部逻辑
* [backtrader_web](https://github.com/cloudQuant/backtrader_web) - 基于 Vue 3 + FastAPI 的开源量化研究与交易平台（AI for Investor）：策略研究、AI 策略生成、回测、模拟盘、实盘执行与行情数据管理一体化
* [Wave Radar](https://waveradar.us) - 美股、A股、港股研究工作台，全市场扫描 75 个技术信号并给出每个信号在7000多只股票上的历史胜率，附期权 Gamma 敞口、合理估值和 13F 数据；有永久免费账号，只做研究，不提供交易执行
* [Kandle](https://github.com/Kernel-Hunter/kandle) - 开源（MIT）的浏览器看盘与策略回测工具，支持加密货币、股票和外汇：36 个指标、画线工具、自带脚本语言写指标和策略、回测报告（净利润、最大回撤、胜率、权益曲线和交易列表）、提醒、K 线回放和多图布局；附带 MCP 服务器，可让 Claude Code、Codex 等 AI 智能体读取图表、添加指标和运行脚本。[在线使用](https://kernel-hunter.github.io/kandle/)
* [镜思 Prismind](https://github.com/FelixZhang028/Prismind) - 开源 A 股数据研究工作台（Vue 3 + FastAPI）：AI 研究员的每条结论都标出依据的本地数据，可以逐条核对；一句话或填表就能生成规则策略，条件选股的结果一键回测；回测按真实税费、佣金、滑点和分红送转记账，附可信度审计和逐笔成交核查；全市场数据每个交易日自动更新。可以自己部署，也可以在线免费使用：https://getprismind.com
* [QuantDinger](https://github.com/OpenByteInc/QuantDinger) - 可自托管的开源 Python 量化交易平台，支持多市场因子研究、策略回测、模拟与实盘交易，可通过 MCP 或命令行对比多组参数的回测结果。

## 策略
* [JoinQuant聚宽: 量化学习资料、经典交易策略、Python入门 - 雪球](https://xueqiu.com/8287840120/65009358)
* [myquant/strategy: 掘金策略集锦](https://github.com/myquant/strategy)
* [优矿社区内容索引](https://uqer.datayes.com/community/share/58243e7d228e5b91df6d5d19)
* [RiceQuant米筐量化社区 2016年4月以来优秀策略与研究汇总](https://www.ricequant.com/community/topic/1863//3)
* [雪球选股](https://xueqiu.com/9796081404)
* [botvs/strategies: 用Javascript OR Python进行量化交易](https://github.com/fmzquant/strategies)
* [CacheCarti/Crypto-Strategies: 748个加密货币量化策略开源库，附逐阶段验证报告卡](https://github.com/CacheCarti/Crypto-Strategies)

### 因子研究
* [JQ Factor Lab](https://github.com/GSX-Eis/jq-factor-lab) - Python/DuckDB 本地因子研究工具，提供日频横截面评估、独立任务输出目录和 JSON 摘要，附合成 CSV 示例；Apache-2.0，早期源码预览，非完整交易回测系统。
* [AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha) - 用 LLM 多 agent 方法自动挖掘因子（alpha）的开源系统（MIT，[论文](https://arxiv.org/abs/2608.11250)）。在 WorldQuant BRAIN 上提交的 60 次中，拿到了 17 个 SPECTACULAR，Fitness 最高 9.50，Sharpe 最高 3.48。

## 回测
* [Zipline](https://github.com/quantopian/zipline) - 一个Python的回测框架
* [Manifold-BT](https://github.com/manifoldbt/manifoldbt) - High-performance Rust-powered Python backtesting engine (vectorized signals + realistic fills; sweeps / walk-forward / Monte Carlo)
* [basana](https://github.com/gbeced/basana) - pyalgotrade 作者的后续项目，异步、事件驱动的 Python 算法交易框架（pyalgotrade 已停止维护）
* [pyalgotrade-cn](https://github.com/Yam-cn/pyalgotrade-cn) - Pyalgotrade-cn在原版pyalgotrade的基础上加入了A股历史行情回测，并整合了tushare提供实时行情。
* [ricequant/rqalpha](https://github.com/ricequant/rqalpha) - RQalpha: Ricequant 开源的基于Python的回测引擎
* [quantdigger](https://github.com/QuantFans/quantdigger) - 基于python的量化回测框架,借鉴了主流商业软件（比如TB, 金字塔）简洁的策略语法
* [pyktrader](https://github.com/harvey1673/pyktrader) - 基于pyctp接口，并采用vnpy的eventEngine，使用tkinter作为GUI的python交易平台
* [QuantConnect/Lean](https://github.com/QuantConnect/Lean) -  Lean Algorithmic Trading Engine by QuantConnect (C#, Python, F#, VB, Java)
* [QUANTAXIS](https://github.com/yutiansut/QUANTAXIS) - QUANTAXIS 量化金融策略框架 - 中小型策略团队解决方案
* [Hikyuu](http://hikyuu.org) - 基于Python/C++的开源量化交易研究框架
* [StarQuant](https://github.com/physercoe/starquant) - 基于Python/C++的综合量化交易回测系统/平台
* [ml-quant-trading](https://github.com/initial-d/ml-quant-trading) - 基于 PyTorch 的多因子量化研究框架，包含 213 维因子、涨跌停与停牌偏差修正、机器学习基线、组合优化、含成本向量化回测及可复现公开数据验证
* [finclaw](https://github.com/NeuZhou/stratevo) - AI驱动的量化交易引擎，484个内置alpha因子，遗传算法策略进化，walk-forward回测和模拟交易
* [TraderHarness](https://github.com/HephaestLab/TraderHarness) - 抗数据污染的A股LLM交易Agent回测环境：全出口时点掩码、日期/公司确定性匿名化、分钟级渐进撮合、指纹回放与全保真轨迹导出（SFT数据合成）
* [dsh-quant](https://github.com/pengpengyi92/dsh-quant) - Agent-native 量化研究工具箱（DeepSeek Harness 插件）：46 工具 · 6 域（数据/因子/ML/风控/执行），免费行情三市场（加密/A股/美股）+ 渠道知识库 + 多标的并行研究流水线；npm 安装，215 测试，60+ 次自动发布
* [backtrader (cloudQuant fork)](https://github.com/cloudQuant/backtrader) - 活跃维护的高性能 Python 回测与实盘框架，比上游快 45%+，3,200+ 测试（含 1,271 个策略回归测试），50+ 内置指标，附带 AI 原生工具链（MCP server、agent skills、agent 运行时与 Web 平台）
* [oracle3](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent) - 预测市场（Kalshi、Polymarket、Solana）量化交易引擎：相关事件合约之间扣除手续费后的无套利检查、协整与领先滞后统计套利、回测回放与实盘/模拟交易，并提供供 AI Agent 调用的 MCP 服务
* [Optra](https://github.com/DuFanYin/optra) - 期权交易系统：C++23 事件驱动引擎，回测和 IB 实盘用同一份策略代码，附定价、波动率和风险研究工具
* [futu_algo](https://github.com/billpwchan/futu_algo) - 基于富途 OpenAPI 的港股量化交易系统：通达信算法的指标，按整手、成交日适用印花税和港交所价位表计算的回测，与回测共用策略代码、逐笔一致的模拟盘，附网页控制台
* [0xArchive Backtest](https://github.com/0xArchiveIO/0xarchive-quant) - Hyperliquid 永续合约回测框架，采用 Rust 引擎和 Python 策略接口，支持资金费率、交易成本、跨市场组合和样本外检验。
* [stock-daily-analyzer](https://github.com/oliverran/stock-daily-analyzer) - Python A 股研究与日频回测工具，附固定合成数据的可复现离线演示，无需 API Key；仅供学习和研究，不提供自动下单功能。
* [AlphaSift](https://github.com/ZhuLinsen/alphasift) - Python 多市场量化选股与公开验真系统（A股/美/港/日/韩/台/印 7 市场、12 套 YAML 策略、250 日 5,577 股 Walk-Forward 情绪×套牢盘样本外审计、可选 AI 公告排雷代码级封顶与 STDIO MCP），纯规则模式零 API Key，附每日公开 `next_open` 纸面战绩看板；仅供研究，不提供自动下单功能。
* [SmartMoney-Cub](https://github.com/myc0576/SmartMoney-Cub) - 本地优先的只读交易日志与复盘工具，冻结时点运行记录与证据包，支持确定性重放和哈希校验，附 240 例离线金融评测（`finance-jev-v1`）。只读边界（`READ_ONLY_NO_ORDER_NO_CANCEL_NO_TRADE`）：不选股、不下单、不撤单、不执行交易、不提供投资建议。
* [LumiBot](https://github.com/Lumiwealth/lumibot) - 开源 Python 回测与实盘交易框架，同一份策略代码可用于回测和实盘，内置 AI Agent 运行时，支持 Alpaca、Interactive Brokers、Tradier、Schwab 等 12 家券商，覆盖股票、期权、期货、外汇、加密货币和预测市场
* [Blave Agent](https://github.com/Blave-TW/blave-agent) - 开源（Apache-2.0）macOS 桌面量化工作台：接入自己的 Claude Code 或 Codex，由 agent 编写策略、回测并可实盘运行；回测默认做蒙特卡洛置换检验（MCPT），并有参数平台扫描与 walk-forward；支持 Binance、OKX、BingX、Gate.io、Bybit 与模拟交易，桌面版免费使用 TWSE/TPEx 台股日线与 Binance/BingX 公开 K 线
* [QuantWave](https://github.com/lavs9/quantwave) - Rust 内核、Polars 原生的技术指标与回测库，支持 Python 和 Rust，MIT 许可。242 个指标，流式与批量计算共用同一份实现，并用属性测试比对两者输出。回测支持手续费、滑点、walk-forward 和蒙特卡洛，另含期权定价、Greeks 和隐含波动率工具。

* [daily-100-fund](https://github.com/cp3hxc/daily-100-fund) - 零第三方依赖（Python 3.9+ 标准库）的开源场外基金定投回测与实盘看板 Agent（免 API Key 拉取真实净值、3 年双基准增量回测、8 卡可视化看板与标准 `SKILL.md`）

## 交易API
* [上海期货信息技术有限公司CTP API](http://www.sfit.com.cn/5_2_DocumentDown.htm) - 期货交易所提供的API
* [飞马快速交易平台 - 上海金融期货信息技术有限公司](http://www.cffexit.com.cn/static/3000201.html) - 飞马
* [大连飞创信息技术有限公司](http://www.dfitc.com.cn/portal/cate?cid=1364967839100#1) - 飞创
* [vnpy](https://github.com/vnpy/vnpy) - 基于python的开源交易平台开发框架
* [easytrader](https://github.com/shidenggui/easytrader) - 提供券商华泰/佣金宝/银河/广发/雪球的基金、股票自动程序化交易，量化交易组件
* [策略易](http://www.iguuu.com/e)（[SDK](https://github.com/sinall/StrategyEase-Python-SDK)）  - 管理交易客户端，提供基于 HTTP 协议的 RESTFul API；各大在线量化交易平台策略自动化解决方案
* [IB API | Interactive Brokers](https://www.interactivebrokers.com.hk/cn/index.php?f=5234&ns=T) - 盈透证券的交易API
* [FutunnOpen/py-futu-api](https://github.com/FutunnOpen/py-futu-api) - 富途量化平台 API（原 futuquant）
* [Siebly](https://siebly.io/) - 开源 JavaScript/TypeScript 加密货币交易所 SDK（MIT），覆盖 Binance、Bybit、OKX、Gate、Bitget、KuCoin、Coinbase、Kraken、HTX 和 Hyperliquid 的 REST 与 WebSocket API。[文档](https://sieblyio.github.io/docs/) | [GitHub](https://github.com/sieblyio)
* [ThsFund-Skill](https://github.com/Hithink-Tech-Org/ThsFund-Skill) - 同花顺爱基金官方开源场外基金交易 Agent Skill & Python CLI（支持持仓查询、钱包 0 折申购、赎回与撤单，含人工二次确认与 7 天赎回费风控）


## 编程

### Python
#### 安装
* [Anaconda](https://www.continuum.io/downloads) - 推荐通过[清华大学镜像 ](https://mirrors.tuna.tsinghua.edu.cn/help/anaconda/)下载安装
* [Python Extension Packages for Windows - Christoph Gohlke](http://www.lfd.uci.edu/~gohlke/pythonlibs/) - Windows用户从这里可以下载许多python库的预编译包

#### 教程
* [Python | Codecademy](https://www.codecademy.com/learn/python)
* [用 Python 玩转数据 - 南京大学 | Coursera](https://www.coursera.org/learn/hipython)
* [Introduction to Data Science in Python - University of Michigan | Coursera](https://www.coursera.org/learn/python-data-analysis)
* [The Python Tutorial — Python 3.5.2 documentation](https://docs.python.org/3/tutorial/)
* [Python for Finance](https://book.douban.com/subject/25921015/)
* [Algorithmic Thinking](https://www.coursera.org/learn/algorithmic-thinking-1) - Python 算法思维训练

#### 库
* [awesome-python: A curated list of awesome Python frameworks, libraries, software and resources](https://github.com/vinta/awesome-python)
* [pandas](http://pandas.pydata.org) - Python做数据分析的基础
* [pyql: Cython QuantLib wrappers](https://github.com/enthought/pyql)
* [XAD](https://github.com/auto-differentiation/xad-py) - 自动微分（AAD）库，C++ 内核，一次计算得到全部敏感度
* [ffn](http://pmorissette.github.io/ffn/quick.html) - 绩效评估
* [ta-lib: Python wrapper for TA-Lib (http://ta-lib.org/).](https://github.com/TA-Lib/ta-lib-python) - 技术指标
* [StatsModels: Statistics in Python — statsmodels documentation](http://statsmodels.sourceforge.net/) - 常用统计模型
* [morluto/jacobian](https://github.com/morluto/jacobian) - 面向可组合数学的 MCP 服务器、CLI 和 Python 库，可为量化研究中的线性代数、图算法和多项式计算提供精确、可复用的数学基础。
* [arch: ARCH models in Python](https://github.com/bashtage/arch) - 时间序列
* [pyfolio: Portfolio and risk analytics in Python](https://github.com/quantopian/pyfolio) - 组合风险评估
* [fincore](https://github.com/cloudQuant/fincore) - 量化绩效与风险分析：150+ 金融指标、组合优化、蒙特卡洛模拟与业绩归因，empyrical/pyfolio/alphalens 的活跃维护后继（保持 empyrical 0.6.0 / pyfolio 0.9.6 兼容接口）
* [twosigma/flint: A Time Series Library for Apache Spark](https://github.com/twosigma/flint) - Apache Spark上的时间序列库
* [PyFlux](https://github.com/RJT1990/pyflux) - Python 的时间序列建模(频率派和贝叶斯)  

### R

#### 安装
* [The Comprehensive R Archive Network](https://mirrors.tuna.tsinghua.edu.cn/CRAN/) - 从国内清华镜像下载安装
* [RStudio](https://www.rstudio.com/products/rstudio/download/) - R的常用开发平台下载

#### 教程
* [Free Introduction to R Programming Online Course](https://www.datacamp.com/courses/free-introduction-to-r) - datacamp的在线学习
* [R Programming - 约翰霍普金斯大学 | Coursera](https://www.coursera.org/learn/r-programming)
* [Intro to Computational Finance with R](https://www.datacamp.com/community/open-courses/computational-finance-and-financial-econometrics-with-r) - 用R进行计算金融分析

#### 库
* [CRAN Task View: Empirical Finance](https://cran.r-project.org/web/views/Finance.html) - CRAN官方的R金融相关包整理
* [qinwf/awesome-R: A curated list of awesome R packages, frameworks and software.](https://github.com/qinwf/awesome-R) - R包的awesome

### C++
#### 教程
* [C++程序设计](http://www.xuetangx.com/courses/course-v1:PekingX+04831750.1x+2015T1/about) - 北京大学  郭炜
* [基于Linux的C++ ](http://www.xuetangx.com/courses/course-v1:TsinghuaX+20740084X+sp/about) - 清华大学  乔林
* [面向对象程序设计（C++）](http://www.xuetangx.com/courses/course-v1:TsinghuaX+30240532X+sp/about) - 清华大学 徐明星
*  [C++ Design Patterns and Derivatives Pricing ](https://book.douban.com/subject/1485468/) - C++设计模式
* [C++ reference - cppreference.com](http://en.cppreference.com/w/cpp) - 在线文档

#### 库
* [fffaraz/awesome-cpp: A curated list of awesome C/C++ frameworks, libraries, resources, and shiny things.](https://github.com/fffaraz/awesome-cpp) - C++库整理
* [rigtorp/awesome-modern-cpp: A collection of resources on modern C++](https://github.com/rigtorp/awesome-modern-cpp) - 现代C++库整理
* [QuantLib: a free/open-source library for quantitative finance](http://quantlib.org/index.shtml)
* [QuantLibAAD](https://github.com/auto-differentiation/QuantLibAAD) - QuantLib 与 XAD 自动微分结合，一次伴随计算得到全部风险敏感度
* [libtrading/libtrading: Libtrading, an ultra low-latency trading connectivity library for C and C++.](https://github.com/libtrading/libtrading)
* [NexusFix](https://github.com/SilverstreamsAI/NexusFix) - C++23 高性能 FIX 协议引擎，零拷贝解析 + SIMD 加速，解析 ExecutionReport ~246ns（QuickFIX ~730ns）
* [raikiri](https://github.com/TeachPenguinsFly/raikiri) - C++23 开源加密货币交易框架：一个接口接入 43 家交易所的行情（现货、永续、期权），通过共享内存读取，支持模拟盘交易，附带合并订单簿的 Web 终端

### Julia
#### 教程
* [Learning Julia](http://julialang.org/learning/) - 官方整理
* [QUANTITATIVE ECONOMICS with Julia](https://julia.quantecon.org/) - 经济学诺奖获得者Thomas Sargent教你[Julia](http://julialang.org/)在量化经济的应用。

#### 库
* [Quantitative Finance in Julia](https://github.com/JuliaQuant) - 多数为正在实现中，感兴趣的可以参与

### 编程论坛
- [Stack Overflow](http://stackoverflow.com/) - 对应语言的tag
- [SegmentFault](https://segmentfault.com/) - 对应语言的tag

### 编程能力在线训练

* [Solve Programming Questions | HackerRank](https://www.hackerrank.com/domains) - 包含常用语言(C++, Java, Python, Ruby, SQL)和相关计算机应用技术(算法、数据结构、数学、AI、Linux Shell、分布式系统、正则表达式、安全)的教程和挑战。
* [LeetCode Online Judge](https://leetcode.com/) - C, C++, Java, Python, C#, JavaScript, Ruby, Bash, MySQL在线编程训练

## 论坛
* [Quantitative Finance StackExchange](http://quant.stackexchange.com/) -  stackexchange 系列的 quant 论坛
* [JoinQuant社区](https://www.joinquant.com/community) - JoinQuant社区
* [优矿社区](https://uqer.datayes.com/community/list) - 优矿社区
* [RiceQuant量化社区](https://www.ricequant.com/community/) - RiceQuant量化社区
* [掘金量化社区](https://bbs.myquant.cn/) - 掘金量化社区

## 书籍
* [My Life as a Quant: Reflections on Physics and Finance](http://www.amazon.com/My-Life-Quant-Reflections-Physics/dp/0470192739) - In My Life as a Quant, Emanuel Derman relives his exciting journey as one of the first high-energy particle physicists to migrate to Wall Street.
* [量化交易](https://book.douban.com/subject/25878150/) - Ernest P. Chan撰写的量化投资理论
* [量化投资与对冲基金丛书：波动率交易](https://book.douban.com/subject/25711100/)
* [Following the Trend](https://book.douban.com/subject/19990593/)
* [Statistical Inference](https://book.douban.com/subject/1464795/) - 统计推断入门
* [All of Nonparametric Statistics](https://book.douban.com/subject/4251603/) - 非参统计入门
* [The Elements of Statistical Learning](https://book.douban.com/subject/3294335/) -  Data Mining, Inference, and Prediction
* [Analysis of Financial Time Series](https://book.douban.com/subject/4719140/) - Ruey S. Tsay  的时间序列分析
* [Options, Futures, and Other Derivatives](https://book.douban.com/subject/6127888/) - 期权期货等衍生品



## 论文
* [awesome-quant/papers.md](https://github.com/thuquant/awesome-quant/blob/master/papers.md)

## 值得关注的信息源
* [China Exchange Circulars（CEC）](https://chinaexchangecirculars.com/zh/) - 中国六家期货交易所公告与交易参数的中英文聚合入口，提供官方原文链接、RSS 和 JSON。
* [Quantitative Finance arxiv](https://arxiv.org/archive/q-fin)
* [雪球工程师1号](http://xueqiu.com/engineer) - 财经社交网络雪球的量化相关账号。
* [Ricequant量化](http://xueqiu.com/ricequant) - Ricequant量化平台的雪球账号。
* [量化哥-优矿Uqer](http://xueqiu.com/4105947155) - 优矿Uqer量化平台的雪球账号。
* [宽客 (Quant) - 索引 - 知乎](https://www.zhihu.com/topic/19557481)
* 量化投资与机器学习 - 微信公众号
* THU量协 - 微信公众号
* 优矿量化实验室  - 微信公众号
* Ricequant   - 微信公众号
* 鲁明量化全视角 - 微信公众号


## 政策
* [中国证券监督管理委员会](http://www.csrc.gov.cn/pub/newsite/)
* [考试报名-中国证券业协会](http://www.sac.net.cn/cyry/kspt/ksbm/) - 证券从业资格报名
* [中国证券投资基金业协会](http://www.amac.org.cn/) - 内有相关法规教育和从业资格报名入口
* [大连商品交易所](http://www.dce.com.cn/)
* [上海期货交易所首页](http://www.shfe.com.cn/)
* [郑州商品交易所网站](http://www.czce.com.cn/portal/index.htm)
* [上海证券交易所](http://www.sse.com.cn/)
* [深圳证券交易所](http://www.szse.cn/)

# 其他Quant资源索引

* [Quantitative Finance Reading List - QuantStart](https://www.quantstart.com/articles/Quantitative-Finance-Reading-List#general-quant-finance-reading)
* [Master reading list for Quants, MFE (Financial Engineering) students | QuantNet Community](https://www.quantnet.com/threads/master-reading-list-for-quants-mfe-financial-engineering-students.535/)
* [AI 量化导航](https://aiquantnav.com) - AI / 量化开源工具垂直目录（回测框架、数据源、学习路径等对比页，中英双语）
* [awesome-ai-quant](https://github.com/vicfei/awesome-ai-quant) - 面向 AI 工程师的量化金融资源清单（交易 Agent、LLM 因子挖掘、决策模型、表格基础模型），每条带一句给 AI 工程师的注解，中英双语
* [TradingAIHub](https://tradingaihub.com) - 金融与交易 AI 工具目录（MCP 服务器、Agent Skills、API），每周自动检查项目活跃度与归档状态，支持中文

# 其他 Awesome 列表
* 英文版 awesome-quant [wilsonfreitas/awesome-quant: A curated list of insanely awesome libraries, packages and resources for Quants (Quantitative Finance)](https://github.com/wilsonfreitas/awesome-quant)
* Other awesome lists [awesome-awesomeness](https://github.com/bayandin/awesome-awesomeness).
* Even more lists [awesome](https://github.com/sindresorhus/awesome).
* Another list? [list](https://github.com/jnv/lists).
* WTF! [awesome-awesome-awesome](https://github.com/t3chnoboy/awesome-awesome-awesome).
* Analytics [awesome-analytics](https://github.com/oxnr/awesome-analytics).
