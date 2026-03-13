# Awesome Asian Stock Market [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, APIs, data sources, and resources for Asian stock markets (TW, JP, CN) with AI & quantitative analysis focus.

Whether you're building algo-trading systems, researching AI applications in finance, or simply looking for reliable data sources for Asian markets — this list has you covered.

---

## 🌟 Featured

<div align="center">

**[TalkStock](https://talkstock.ai)** — AI-powered stock screener for Asian markets.
Query stocks in natural language across TW, JP, CN & US markets.

「用一句話篩選全亞洲股票」

[Try it →](https://talkstock.ai)

</div>

---

## Contents

- [Market Data & APIs](#market-data--apis)
  - [Taiwan (TWSE/TPEx)](#taiwan-twsetpex)
  - [Japan (TSE/JPX)](#japan-tsejpx)
  - [China (SSE/SZSE)](#china-sseszse)
  - [Multi-Market](#multi-market)
- [AI & NLP for Finance](#ai--nlp-for-finance)
  - [Models & Frameworks](#models--frameworks)
  - [Research Papers](#research-papers)
- [Technical Analysis](#technical-analysis)
- [Backtesting & Strategy](#backtesting--strategy)
- [Fundamental Analysis](#fundamental-analysis)
- [News & Sentiment](#news--sentiment)
- [Learning Resources](#learning-resources)
  - [Libraries & Courses](#libraries--courses)
  - [Books](#books)
  - [Communities & Lists](#communities--lists)

---

## Market Data & APIs

### Taiwan (TWSE/TPEx)

- [FinMind](https://github.com/FinMind/FinMind) - Open-source platform providing 50+ Taiwan financial datasets with daily auto-updates. (台股金融資料)
- [twstock](https://github.com/mlouielu/twstock) - Python library for real-time and historical TWSE/TPEx data with built-in buy/sell signal analysis. (台灣股市股票價格擷取)
- [Fugle MarketData](https://github.com/fugle-dev/fugle-marketdata-python) - Official Fugle SDK for intraday snapshots and WebSocket real-time streaming. (富果行情 API)
- [TEJAPI](https://github.com/tejtw/EN-TEJAPI) - API wrapper for Taiwan Economic Journal, Taiwan's leading financial data provider. (台灣經濟新報)
- [node-twstock](https://github.com/chunkai1312/node-twstock) - Node.js client for scraping Taiwan stock market data with built-in rate limiting.
- [TWSE OpenAPI](https://openapi.twse.com.tw/) - Official Taiwan Stock Exchange OpenAPI for programmatic data access. (臺灣證券交易所)

### Japan (TSE/JPX)

- [J-Quants API](https://jpx-jquants.com/en) - Official JPX data service providing historical prices and financial statements via API (free tier available). (日本取引所グループ)
- [jquants-api-client-python](https://github.com/J-Quants/jquants-api-client-python) - Official Python client for J-Quants API, returns data as pandas DataFrames.
- [edinet-tools](https://github.com/matthelmer/edinet-tools) - Python SDK for EDINET: search 11,000+ Japanese companies and parse XBRL filings. (EDINET 金融庁電子開示)
- [xbrr](https://github.com/chakki-works/xbrr) - eXtensible Business Report Reader for parsing EDINET annual reports and XBRL data.
- [awesome-japan-finance-data](https://github.com/ajtgjmdjp/awesome-japan-finance-data) - Curated list of open data sources, APIs, and Python libraries for Japanese financial data.
- [pystooq](https://github.com/wegar-2/pystooq) - Python library to download daily time series from Stooq.com, including Japanese TSE equities.

### China (SSE/SZSE)

- [AKShare](https://github.com/akfamily/akshare) - Elegant Python financial data interface with broad coverage of A-share, futures, funds, and macro data. (开源财经数据接口库)
- [TuShare](https://github.com/waditu/tushare) - Widely used Python utility for historical and real-time China stock data; Pro version at tushare.pro. (中国股票数据)
- [BaoStock](http://baostock.com) - Free, registration-free Python API for A-share historical prices, financial reports, and index constituents. (证券数据平台)
- [efinance](https://github.com/Micro-sheep/efinance) - Lightweight Python library for quickly fetching Chinese stock, fund, bond, and futures data. (快速获取基金股票数据)

### Multi-Market

- [yfinance](https://github.com/ranaroussi/yfinance) - Download market data from Yahoo Finance API; supports global markets, no API key needed.
- [Alpha Vantage](https://www.alphavantage.co/) - Free JSON APIs for real-time and historical stock data with 50+ technical indicators.
- [EODHD](https://github.com/EodHistoricalData/EODHD-APIs-Python-Financial-Library) - Python library for EOD Historical Data API covering 150,000+ tickers across global exchanges.
- [pandas-datareader](https://github.com/pydata/pandas-datareader) - Extract data from various Internet sources (Stooq, FRED, etc.) into pandas DataFrames.
- [Polygon.io](https://polygon.io/) - Financial data infrastructure with WebSocket streaming and minute-level stock data.

---

## AI & NLP for Finance

### Models & Frameworks

- [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) - Open-source financial LLMs using parameter-efficient fine-tuning (LoRA); accessible alternative to BloombergGPT.
- [FinRL](https://github.com/AI4Finance-Foundation/FinRL) - First open-source framework for financial reinforcement learning with market environments and agents.
- [FinBERT](https://github.com/ProsusAI/finBERT) - Pre-trained BERT model specialized for financial sentiment analysis.
- [FinNLP](https://github.com/AI4Finance-Foundation/FinNLP) - Democratizes internet-scale financial data; provides pipelines for LLM training in finance.
- [TalkStock](https://talkstock.ai) - AI-powered natural language stock screener supporting TW, JP, CN & US markets with 130+ technical indicators.

### Research Papers

- [BloombergGPT](https://arxiv.org/abs/2303.17564) - 50B parameter LLM trained on 363B tokens of Bloomberg financial data.
- [FinLLMs Survey](https://github.com/adlnlp/FinLLMs) - Survey of related work, benchmarks, and datasets for Large Language Models in Finance.

---

## Technical Analysis

- [TA-Lib (Python)](https://github.com/TA-Lib/ta-lib-python) - Python wrapper for TA-Lib with 150+ indicators (MACD, RSI, Bollinger, etc.).
- [pandas-ta](https://github.com/twopirllc/pandas-ta) - Pandas extension with 150+ technical analysis indicators and 60+ candlestick patterns.
- [ta](https://github.com/bukosabino/ta) - Technical analysis library using Pandas and NumPy; simpler API, beginner-friendly.
- [Tulip Indicators](https://github.com/TulipCharts/tulipindicators) - ANSI C library with 104 indicators; bindings for Python, Node.js, Go, Ruby.

---

## Backtesting & Strategy

- [Backtrader](https://github.com/mementum/backtrader) - Feature-rich Python backtesting and live trading framework with modular strategy building.
- [VectorBT](https://github.com/polakowo/vectorbt) - Lightning-fast vectorized backtesting engine using NumPy/Numba; simulates millions of trades in seconds.
- [VN.py](https://github.com/vnpy/vnpy) - Python-based open-source quantitative trading platform; largest algo-trading community in China. (量化交易平台)
- [Zipline Reloaded](https://github.com/stefan-jansen/zipline-reloaded) - Maintained fork of Quantopian's Zipline; Pythonic algorithmic trading library.
- [QuantConnect Lean](https://github.com/QuantConnect/Lean) - Open-source algorithmic trading engine in Python and C# with cloud integration.
- [Backtesting.py](https://github.com/kernc/backtesting.py) - Lightweight, blazing-fast Python backtesting framework with interactive Bokeh charts.
- [bt](https://github.com/pmorissette/bt) - Flexible, modular backtesting for Python built on ffn financial function library.
- [PyBroker](https://github.com/edtechre/pybroker) - Python framework for algorithmic trading with built-in ML integration and walkforward analysis.
- [QuantLib](https://github.com/lballabio/QuantLib) - Comprehensive C++ library for quantitative finance (pricing, risk, modeling).

---

## Fundamental Analysis

- [OpenBB](https://github.com/OpenBB-finance/OpenBB) - Open-source financial data platform for analysts, quants, and AI agents.
- [edgartools](https://github.com/dgunning/edgartools) - Python library for SEC EDGAR filings; parses financial statements, insider trades, and fund holdings.
- [edinet_xbrl](https://github.com/BuffettCode/edinet_xbrl) - Python XBRL downloader and parser for Japan's EDINET system. (EDINET XBRL パーサー)
- [MOPS](https://mops.twse.com.tw/) - Taiwan Market Observation Post System — official source for financial statements and corporate disclosures. (公開資訊觀測站)
- [sec-api](https://github.com/janlukasschroeder/sec-api-python) - Python API for searching 18M+ SEC EDGAR filings with full-text search and XBRL-to-JSON conversion.

---

## News & Sentiment

- [finviz](https://github.com/mariostoev/finviz) - Unofficial Python API for Finviz.com: screener, news, insider transactions, and analyst targets.
- [finvizfinance](https://github.com/lit26/finvizfinance) - Python package to collect financial information from FinViz including charts, fundamentals, and news.
- [newsapi-python](https://github.com/mattlisiv/newsapi-python) - Official Python client for NewsAPI.org with top headlines and full-text search.
- [GDELT Doc API](https://github.com/alex9smith/gdelt-doc-api) - Python client for GDELT 2.0; global news monitoring in 100+ languages with event/tone analysis.
- [GDELT Project](https://www.gdeltproject.org/) - Monitors world news media in 100+ languages; free APIs for event and sentiment data.

---

## Learning Resources

### Libraries & Courses

- [QuantEcon.py](https://github.com/QuantEcon/QuantEcon.py) - Community-based Python library for quantitative economics by Thomas Sargent and John Stachurski.
- [QuantEcon Lectures](https://quantecon.org/) - Free online courses on quantitative economics with Python and Julia.
- [Machine Learning for Trading](https://github.com/stefan-jansen/machine-learning-for-trading) - Code repository for Stefan Jansen's "Machine Learning for Algorithmic Trading" book.

### Books

- [Advances in Financial Machine Learning](https://www.amazon.com/dp/1119482089) - Marcos Lopez de Prado's foundational book on applying ML to finance.
- [Machine Learning for Algorithmic Trading](https://www.amazon.com/dp/1839217715) - Stefan Jansen's practical guide to data-driven trading strategies with Python.

### Communities & Lists

- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - Curated list of libraries, packages, and resources for quantitative finance.
- [awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) - Curated list of libraries for systematic/algorithmic trading.
- [pytrade.org](https://github.com/PFund-Software-Ltd/pytrade.org) - Curated list of Python libraries and resources for algorithmic trading.

---

## Contributing

Contributions welcome! Please read the [contributing guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright and related or neighboring rights to this work.
