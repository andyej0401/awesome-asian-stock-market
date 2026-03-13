# Awesome Asian Stock Market [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> アジア株式市場（台湾・日本・中国）向けのツール、API、データソース、リソースを厳選したリストです。AI・クオンツ分析にフォーカスしています。

アルゴリズムトレーディングシステムの構築、AIを活用した金融分析の研究、またはアジア市場の信頼できるデータソースをお探しの方に。

**[English version](README.md)**

## Contents

- [Featured](#featured)
- [マーケットデータ & API](#マーケットデータ--api)
  - [台湾 (TWSE/TPEx)](#台湾-twsetpex)
  - [日本 (TSE/JPX)](#日本-tsejpx)
  - [中国 (SSE/SZSE)](#中国-sseszse)
  - [マルチマーケット](#マルチマーケット)
- [AI & 自然言語処理](#ai--自然言語処理)
  - [モデル & フレームワーク](#モデル--フレームワーク)
  - [論文](#論文)
- [テクニカル分析](#テクニカル分析)
- [バックテスト & 戦略](#バックテスト--戦略)
- [ファンダメンタル分析](#ファンダメンタル分析)
- [ニュース & センチメント](#ニュース--センチメント)
- [学習リソース](#学習リソース)
  - [ライブラリ & 講座](#ライブラリ--講座)
  - [書籍](#書籍)
  - [コミュニティ & リスト](#コミュニティ--リスト)

---

## Featured

- [TalkStock](https://talkstock.ai) - AIを活用した自然言語の株スクリーナー。台湾・日本・中国・米国市場を横断して、自然な文章で銘柄検索が可能。130以上のテクニカル指標に対応。（一言でアジア全体の株を絞り込み）

---

## マーケットデータ & API

### 台湾 (TWSE/TPEx)

- [FinMind](https://github.com/FinMind/FinMind) - 50以上の台湾金融データセットを提供するオープンソースプラットフォーム。毎日自動更新。（台股金融資料）
- [twstock](https://github.com/mlouielu/twstock) - TWSE/TPExのリアルタイム・過去データを取得するPythonライブラリ。売買シグナル分析機能付き。
- [Fugle MarketData](https://github.com/fugle-dev/fugle-marketdata-python) - Fugle公式SDK。イントラデイスナップショットとWebSocketリアルタイムストリーミング対応。
- [TEJAPI](https://github.com/tejtw/EN-TEJAPI) - 台湾経済新報（TEJ）のAPIラッパー。台湾最大の金融データプロバイダー。
- [node-twstock](https://github.com/chunkai1312/node-twstock) - 台湾株式市場データをスクレイピングするNode.jsクライアント。レートリミット機能付き。
- [TWSE OpenAPI](https://openapi.twse.com.tw/) - 台湾証券取引所の公式OpenAPI。

### 日本 (TSE/JPX)

- [J-Quants API](https://jpx-jquants.com/en) - JPX公式データサービス。株価・財務諸表をAPI経由で取得可能（無料枠あり）。（日本取引所グループ）
- [jquants-api-client-python](https://github.com/J-Quants/jquants-api-client-python) - J-Quants API公式Pythonクライアント。Pandas DataFrameで取得。
- [edinet-tools](https://github.com/matthelmer/edinet-tools) - EDINET用Python SDK。11,000社以上の検索とXBRL書類の解析が可能。（金融庁電子開示）
- [xbrr](https://github.com/chakki-works/xbrr) - EDINET有価証券報告書とXBRLデータを解析するツール。
- [awesome-japan-finance-data](https://github.com/ajtgjmdjp/awesome-japan-finance-data) - 日本の金融データソース・API・Pythonライブラリをまとめたリスト。
- [pystooq](https://github.com/wegar-2/pystooq) - Stooq.comから日次データをダウンロードするPythonライブラリ。東証銘柄対応。

### 中国 (SSE/SZSE)

- [AKShare](https://github.com/akfamily/akshare) - A株・先物・ファンド・マクロデータを幅広くカバーするPython金融データインターフェース。（开源财经数据接口库）
- [TuShare](https://github.com/waditu/tushare) - 中国株のリアルタイム・過去データを取得するPythonユーティリティ。Pro版: tushare.pro。
- [BaoStock](http://baostock.com) - 登録不要で無料。A株の過去株価・財務諸表・指数構成銘柄を取得可能。
- [efinance](https://github.com/Micro-sheep/efinance) - 中国株・ファンド・債券・先物データを素早く取得する軽量Pythonライブラリ。

### マルチマーケット

- [yfinance](https://github.com/ranaroussi/yfinance) - Yahoo Finance APIからマーケットデータをダウンロード。グローバル対応、APIキー不要。
- [Alpha Vantage](https://www.alphavantage.co/) - リアルタイム・過去の株価データと50以上のテクニカル指標を提供する無料JSON API。
- [EODHD](https://github.com/EodHistoricalData/EODHD-APIs-Python-Financial-Library) - 世界150,000以上の銘柄をカバーするEOD Historical Data APIのPythonライブラリ。
- [pandas-datareader](https://github.com/pydata/pandas-datareader) - 各種インターネットソース（Stooq, FREDなど）からPandas DataFrameにデータを取得。
- [Polygon.io](https://polygon.io/) - WebSocketストリーミングと分足データを提供する金融データインフラ。

---

## AI & 自然言語処理

### モデル & フレームワーク

- [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) - パラメータ効率的ファインチューニング（LoRA）を採用したオープンソース金融LLM。BloombergGPTの代替。
- [FinRL](https://github.com/AI4Finance-Foundation/FinRL) - 金融強化学習の初のオープンソースフレームワーク。市場環境とエージェントを提供。
- [FinBERT](https://github.com/ProsusAI/finBERT) - 金融センチメント分析に特化した事前学習済みBERTモデル。
- [FinNLP](https://github.com/AI4Finance-Foundation/FinNLP) - インターネット規模の金融データを民主化。LLMトレーニング用パイプラインを提供。

### 論文

- [BloombergGPT](https://arxiv.org/abs/2303.17564) - Bloombergの3630億トークンで学習した500億パラメータのLLM。
- [FinLLMs Survey](https://github.com/adlnlp/FinLLMs) - 金融分野のLLMに関する関連研究・ベンチマーク・データセットのサーベイ。

---

## テクニカル分析

- [TA-Lib (Python)](https://github.com/TA-Lib/ta-lib-python) - TA-LibのPythonラッパー。150以上の指標（MACD, RSI, ボリンジャーなど）。
- [pandas-ta](https://github.com/twopirllc/pandas-ta) - 150以上のテクニカル指標と60以上のローソク足パターンを提供するPandas拡張。
- [ta](https://github.com/bukosabino/ta) - PandasとNumPyを使用したテクニカル分析ライブラリ。シンプルなAPI、初心者向け。
- [Tulip Indicators](https://github.com/TulipCharts/tulipindicators) - 104の指標を持つANSI Cライブラリ。Python, Node.js, Go, Rubyバインディング対応。

---

## バックテスト & 戦略

- [Backtrader](https://github.com/mementum/backtrader) - 機能豊富なPythonバックテスト＆ライブトレードフレームワーク。
- [VectorBT](https://github.com/polakowo/vectorbt) - NumPy/Numbaによる超高速ベクトル化バックテストエンジン。数百万取引を秒単位でシミュレーション。
- [VN.py](https://github.com/vnpy/vnpy) - Pythonベースのオープンソースクオンツトレーディングプラットフォーム。中国最大のアルゴトレードコミュニティ。
- [Zipline Reloaded](https://github.com/stefan-jansen/zipline-reloaded) - QuantopianのZiplineのメンテナンスフォーク。PythonicなアルゴトレーディングOSSライブラリ。
- [QuantConnect Lean](https://github.com/QuantConnect/Lean) - PythonとC#のオープンソースアルゴトレードエンジン。クラウド連携対応。
- [Backtesting.py](https://github.com/kernc/backtesting.py) - 軽量・高速なPythonバックテストフレームワーク。Bokehインタラクティブチャート付き。
- [bt](https://github.com/pmorissette/bt) - ffn金融関数ライブラリ上に構築された柔軟なバックテストフレームワーク。
- [PyBroker](https://github.com/edtechre/pybroker) - ML統合とウォークフォワード分析を内蔵したPythonアルゴトレードフレームワーク。
- [QuantLib](https://github.com/lballabio/QuantLib) - クオンツファイナンスの包括的C++ライブラリ（プライシング、リスク、モデリング）。

---

## ファンダメンタル分析

- [OpenBB](https://github.com/OpenBB-finance/OpenBB) - アナリスト・クオンツ・AIエージェント向けのオープンソース金融データプラットフォーム。
- [edgartools](https://github.com/dgunning/edgartools) - SEC EDGAR提出書類のPythonライブラリ。財務諸表・インサイダー取引・ファンド保有を解析。
- [edinet_xbrl](https://github.com/BuffettCode/edinet_xbrl) - EDINETのXBRLをダウンロード・解析するPythonライブラリ。
- [MOPS](https://mops.twse.com.tw/) - 台湾の公開情報観測站。財務諸表と企業情報開示の公式ソース。
- [sec-api](https://github.com/janlukasschroeder/sec-api-python) - 1,800万以上のSEC EDGAR提出書類を全文検索・XBRL-to-JSON変換するPython API。

---

## ニュース & センチメント

- [finviz](https://github.com/mariostoev/finviz) - Finviz.comの非公式Python API。スクリーナー、ニュース、インサイダー取引、アナリスト目標株価。
- [finvizfinance](https://github.com/lit26/finvizfinance) - FinVizからチャート・ファンダメンタル・ニュースを収集するPythonパッケージ。
- [newsapi-python](https://github.com/mattlisiv/newsapi-python) - NewsAPI.org公式Pythonクライアント。トップニュースと全文検索。
- [GDELT Doc API](https://github.com/alex9smith/gdelt-doc-api) - GDELT 2.0のPythonクライアント。100以上の言語でグローバルニュースモニタリング。
- [GDELT Project](https://www.gdeltproject.org/) - 100以上の言語で世界のニュースメディアをモニタリング。イベント・センチメントデータの無料API。

---

## 学習リソース

### ライブラリ & 講座

- [QuantEcon.py](https://github.com/QuantEcon/QuantEcon.py) - Thomas SargentとJohn Stachurskiによる計量経済学のコミュニティベースPythonライブラリ。
- [QuantEcon Lectures](https://quantecon.org/) - PythonとJuliaによる計量経済学の無料オンライン講座。
- [Machine Learning for Trading](https://github.com/stefan-jansen/machine-learning-for-trading) - Stefan Jansen著「Machine Learning for Algorithmic Trading」のコードリポジトリ。

### 書籍

- [Advances in Financial Machine Learning](https://www.amazon.com/dp/1119482089) - Marcos Lopez de Pradoによる金融ML応用の基礎的書籍。
- [Machine Learning for Algorithmic Trading](https://www.amazon.com/dp/1839217715) - Stefan Jansenによるデータ駆動型トレーディング戦略のPython実践ガイド。

### コミュニティ & リスト

- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - クオンツファイナンスのライブラリ・パッケージ・リソースを厳選したリスト。
- [awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) - システマティック・アルゴリズムトレーディングのライブラリを厳選したリスト。
- [pytrade.org](https://github.com/PFund-Software-Ltd/pytrade.org) - アルゴリズムトレーディング向けPythonライブラリ・リソースのリスト。

## Contributing

コントリビューション歓迎！まずは [contributing guidelines](CONTRIBUTING.md) をお読みください。
