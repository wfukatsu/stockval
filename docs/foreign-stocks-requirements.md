# 外国株式（米国上場株・ADR）対応 要件定義書

作成日: 2026-12-07 ／ 状態: **実装・テスト完了（Schema v13・全 68 テスト合格）** ／ 対象クライアント: **macOS ネイティブアプリ版（`macos/`）**（Web 版は凍結）

## 1. 目的とスコープ

- 現行の日本株向け `stockval` と同じ思想（本人専用の私的利用・無料データソース中心・一次情報ベース・出典追跡・売買推奨をしない客観評価）で、**外国株式の専用ページおよび統合分析機能**を macOS ネイティブアプリ版に追加する。
- **Web 版（`frontend/`・`src/stockval/`・`cloudflare/`）はいったん凍結**し、当面の新規機能追加は `macos/`（Swift 6 + SwiftUI + SQLite 3）に一本化する。

### 確定した方針

| 項目 | 決定 |
|---|---|
| 利用者・規約 | 本人のみ（私的利用）。取得データ・画面・CSV・DB の外部公開・再配布は行わない |
| 対象市場 | **米国上場株式（NYSE / Nasdaq 等）**。SEC 登録の米国企業（Form 10-K / 10-Q）を主軸とし、同取引所に上場する外国企業 **ADR（Form 20-F / 6-K）** も通貨換算チェック付きで段階的に対象に含める |
| 評価対象外 | 金融業（SIC `6000`〜`6799`：銀行・保険・証券・REIT 等）および ETF 等は、日本株と同様に判定対象外として明示する |
| 現地市場株 | 欧州・アジア等の現地取引所直接上場株は、無料の統一 XBRL 財務 API が存在しないため初期スコープ外（Yahoo Finance 等の非公式スクレイピングは既定で採用しない）。取得元は差し替え可能な構造とする |
| 見守り・保有・比較 | **日本株と統合**する。見守りリスト・保有ポートフォリオ・銘柄比較・クイックジャンプ（`⌘K`）で日本株と外国株を横断的に扱える |
| 通貨表示 | 外国株（米国株）は **USD を基本表示**とし、**その基準日時点の為替レート（USD/JPY）に合わせた円換算額を併記**する（例: `$225.40（約34,374円）`、`$3.42T（約522兆円）`）。統合ポートフォリオの合計評価額・構成比は円換算で合算する |
| 対象クライアント | **macOS ネイティブアプリ版（`Stockval.app`）** のみ（Web 版・Cloudflare は凍結） |

---

## 2. 無料データソース構成（個人利用・2026年12月時点）

外部ランタイム（Python / Docker 等）に依存せず、`Stockval.app` から直接 HTTPS で取得しローカル SQLite に保存する。

| データ | 提供元・取得方法 | 費用・鍵 | レート制限・データ範囲 | 主な利用条件 |
|---|---|---|---|---|
| 財務諸表・発行体一覧・業種・開示履歴 | **SEC EDGAR API**（米国証券取引委員会）<br>・`company_tickers_exchange.json`<br>・`submissions/CIK….json`<br>・`api/xbrl/companyfacts/CIK….json` | 完全無料・**API キー不要**（連絡先入り `User-Agent` ヘッダ必須） | 最大 10 req/sec（アプリ側で安全マージンを取り 5 req/sec 以下に制御）。US-GAAP / IFRS の XBRL 財務数値 10年以上分 | パブリックドメイン。連絡先メールを含む `User-Agent` の明示と Fair Access 準拠が必須 |
| 日次株価（四本値・分割調整済）・市場ベンチマーク | **Massive（旧 Polygon.io）Free**（Stocks Basic）<br>`/v2/aggs/grouped/locale/us/market/stocks/{date}` | 無料・**API キー要**（Keychain 保存） | 5 req/min、過去 2 年分、**前営業日 EOD（遅延なし）**。1リクエストで全米国株・ETF（約 12,000 銘柄、`SPY` 含む）の 1 日分を取得 | 個人・非商用利用限定。第三者への公開・再配布不可（J-Quants と同じ運用制約） |
| リスクフリーレート（米国 DCF 用） | **米国財務省 Daily Treasury Par Yield Curve Rates**（10 年米国債利回り CSV） | 完全無料・**API キー不要** | 日次 10 年米国債利回り | パブリックドメイン。※ FRED API は利用規約に AI/LLM 関連禁止条項があるため不採用 |
| 為替レート（円換算・20-F 外貨換算用） | **Frankfurter API**（欧州中央銀行 ECB 公表レート）<br>`https://api.frankfurter.dev/v1/...` | 完全無料・**API キー不要** | 1999年〜日次（USD/JPY、EUR、GBP、CHF、CAD、AUD、HKD、SGD、KRW、CNY、DKK、SEK、NOK） | オープン API（ECB 参照レート）。過度な負荷をかけずローカル DB に日次キャッシュ |
| 一般ニュース（任意・第2層） | **Google ニュース検索フィード（RSS 英語版）** | 無料・API キー不要 | 銘柄詳細を開いた時のみ（1時間キャッシュ） | 個人の非商用利用限定。既存設定「Google ニュース RSS 自動取得」の ON/OFF に連動 |

---

## 3. アーキテクチャとデータモデル（SQLite Schema v13）

### 3.1 企業コードの名前空間統合
既存の日本株データと衝突させず、かつ見守り・保有・比較・DCF・AI 分析・iCloud 個人同期をそのまま統合するため、内部識別子 `code` を次のように統一する。

- **日本株**: 従来の 5 桁証券コード（例: `72030`）、`region = "jp"`、`currency = "JPY"`、表示コード `72030`
- **米国上場株・ADR**: `US:<TICKER>`（例: `US:AAPL`, `US:BRK.B`, `US:TSM`）、`region = "us"`、`currency = "USD"`、表示コード `AAPL`（`Valuation.displayCode`）

### 3.2 スキーマ拡張（v12 → v13 自動マイグレーション）
- `issues` テーブルへ `region`, `currency`, `ticker`, `cik`, `is_adr`, `reporting_currency` を追加（既定値 `jp` / `JPY` で既存データ 100% 互換）。
- `valuation_rows` キャッシュへ `region`, `currency`, `ticker`, `cik`, `is_adr`, `fx_rate_jpy`, `fx_date` を追加。
- 新規テーブル：
  - `fx_rates (date, base, quote, rate)` — 日次為替レート
  - `us_risk_free_rates (date, yield_10y)` — 米国 10 年国債利回り
  - `us_price_days (date, row_count)` — Massive から取得済みの米国営業日
  - `sec_filings (accession_no, cik, code, form, filing_date, report_date, primary_doc, description, parsed_at)` — SEC 提出書類台帳
  - `sec_synced_ciks (cik, code, synced_at, last_filing_date, accounting)` — 取り込み済み CIK 記録（中断再開・差分更新用）

### 3.3 業種分類・評価・DCF・会計注意点
- **業種分類**: SEC の 4 桁 SIC コードを日本語セクター（`US_IT`: IT・ソフトウェア、`US_SEMI`: 半導体・電子部品、`US_HC`: ヘルスケア・製薬、`US_CONS`: 一般消費財・小売、`US_STAP`: 生活必需品、`US_IND`: 資本財・産業、`US_ENE`: エネルギー、`US_MAT`: 素材・化学、`US_COMM`: 通信・メディア、`US_UTIL`: 公益事業、`US_FIN`: 金融・不動産〔対象外〕）にマッピング。業種内相対評価は日本株と米国株で独立に算出する。
- **財務標準化**: SEC EDGAR `companyfacts` の `us-gaap:*` / `ifrs-full:*` / `dei:*` を共通科目（`statements`・`financials`）へ変換。米国株では FCF に「営業 CF − 設備投資（CapEx）」を優先適用し、欠損時に「営業 CF ＋ 投資 CF」へフォールバック。外貨建て 20-F は `fx_rates` で USD 換算する。
- **DCF**: 米国株は `us_risk_free_rates`（米国 10 年債利回り、未取得時仮値 4.0%）と対 `US:SPY` ベータを使用。
- **会計上の注意点**: 共通 `statements` へ投入するため、既存の `StatementAnalyzer`（18 指標・5 観点・財務警告）と `RiskEngine`（Beneish M-Score・Montier C-Score）が米国株にもそのまま動作する。
- **出来事・超過リターン**: SEC 提出書類（10-K / 10-Q / 8-K / 20-F / 6-K）を `events`（`source = 'SEC'`）へ登録し、対 `US:SPY` 超過リターンを算出する。
- **初期スコープ外**: 米国企業の企業間関係グラフ（KG：13F / Exhibit 21 等からの自動抽出）は将来拡張とする。

---

## 4. 画面要件（macOS ネイティブアプリ）

1. **サイドバーに「外国株」ページを追加**
   - 既存の「全銘柄（日本株）」と同じ 120fps 仮想化テーブル・5 期間スパークライン・右インスペクタ・詳細絞り込み・並べ替え・CSV 書き出しを外国株にも提供。
   - 上部帯に最新の **USD/JPY 為替レート（基準日）** と米国株価基準日を表示。
   - 株価・時価総額・理論株価を **USD 表示＋そのときの為替レートによる円換算併記**。
2. **業種別マップの市場切替**
   - 「日本株 / 外国株」を切り替え、それぞれの業種別割安度・騰落率ヒートマップを確認可能。
3. **銘柄詳細（`StockDetailView`）の外国株対応**
   - パンくず・株価・時価総額・DCF（What-If・感応度表）・財務推移・簡易モード解説をすべて **USD＋円換算併記** で表示。
   - 出典シートから SEC EDGAR 原文ページへ直接リンク。
4. **統合された「見守りリスト」「保有と関係」「銘柄比較」「クイックジャンプ（`⌘K`）」**
   - 日本株・外国株を 1 つのリストで管理（見守りリストには すべて／日本株／外国株 フィルタを用意）。
   - 保有ポートフォリオでは、米国株の評価額を `$XX,XXX（約 ¥X,XXX,XXX）` と併記し、ポートフォリオ合計・判定別・業種別構成比は **基準日為替で円換算合算** する。
   - ティッカー（例: `AAPL`）でも検索・登録・クイックジャンプ可能。
5. **設定画面・並列データ取得センター（`SyncCenterView`）・単一 Keychain 保護**
   - 設定の「API キー」に **Massive（旧 Polygon.io）API キー** と **SEC EDGAR 連絡先（User-Agent）** を追加。全 API キーは macOS Keychain の単一項目（`api_keys_bundle_v1`）へ統合＋メモリキャッシュし、起動時の許可ダイアログを最大 1 回に抑制。
   - データの取得・更新では依存関係 DAG に基づき、異なる外部サービス（米国財務省金利・Frankfurter 為替・SEC 銘柄一覧 → Massive 株価と SEC 財務を同時並列、さらに国内サービスとも同時並列）を並列取得し、複数サービスの進捗を並べて表示する。
6. **米国株 AI 分析（全 5 機能対応）＆現在株価の強調表示**
   - 市場推奨（`日本株` / `米国株` / `日米すべて` 切替）・長期保有レポート（ティッカー検索・USD 財務/目標株価 3 シナリオシミュレータ・FRB/米ドル観点）・トレンド因果グラフ（米国株テーマプリセット＆名寄せ）・銘柄詳細常設チャット（米国ティッカー比較補完）・日米統合見守り分析のすべてを米国株に対応。
   - 銘柄詳細の 32pt ヒーローバー・右インスペクタの 28pt カード・テーブル太字株価列・AI レポートで現在株価（USD＋円換算）を目立つレイアウトで表示。
7. **見本データ（`DemoDataGenerator`）の外国株対応**
   - API キー未登録でも即体験できるよう、架空の米国上場株 12 社（IT・半導体・ADR・金融対象外）＋ `US:SPY` ＋ 米国 10 年債利回り ＋ USD/JPY 為替を見本データに同梱する。

---

## 5. セットアップ手順（Massive 無料アカウント登録〜試運転）

1. [massive.com](https://massive.com/) で無料アカウント（**Stocks Basic: $0/月・クレジットカード不要**）を作成し、Developer Dashboard → **API Keys** からキーをコピーする。
2. `open macos/build/Stockval.app` でアプリを起動し、**設定（`⌘,`）→「API キー」**に Massive API キーと SEC EDGAR 用連絡先メールアドレスを登録して「キーチェーンに保存」を押す。
3. **データの取得・更新（`⌘8`）**から **「外国株 試運転（主要 20 社＋為替・金利）」**を実行する（米国財務省・Frankfurter・SEC EDGAR・Massive が並列取得される）。

---

## 9. 実装画面プレビュー（架空の見本データ）

- **外国株一覧（`⌘⇧1`・USD＋円換算併記＋右インスペクタ）**:
  ![外国株一覧](./guide/images/14-foreign-stocks.png)
- **米国株詳細（32pt USD＋円換算ヒーロー表示・DCF・AI 対話）**:
  ![米国株詳細](./guide/images/15-us-stock-detail.png)
- **米国株 AI 長期保有分析（USD＋円換算・Reverse DCF・USD 3 シナリオ）**:
  ![米国株 AI 長期保有分析](./guide/images/16-ai-us-stock-hold.png)
- **日米統合ポートフォリオ（円換算合算・日本株／外国株内訳）**:
  ![日米統合ポートフォリオ](./guide/images/17-unified-portfolio.png)

全画面の詳しい操作方法は [Stockval（macOS 版）ビジュアル操作ガイド](./guide/stockval-guide.md) を参照してください。
