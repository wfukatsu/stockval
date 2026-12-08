# Stockval for macOS

日本株（東証上場 約 4,450 社）および外国株（米国上場 NYSE / Nasdaq・ADR）の一次情報（EDINET / SEC EDGAR・J-Quants / Massive Free・財務省 / 米国財務省金利・Frankfurter 為替・企業間取引関係 Knowledge Graph）をローカル SQLite に蓄積し、定量スクリーニング・理論株価（DCF）試算・日米横断のファンダメンタル AI 分析・対話までを **Mac 単体で完結** できるネイティブアプリケーションです。

> 本リポジトリでは **ドキュメント** および **macOS 版バイナリ（[Releases](https://github.com/wfukatsu/stockval/releases)）** のみを公開しています。

![Stockval for macOS 全銘柄一覧（架空の見本データ）](docs/guide/images/01-stocks-overview.png)

![Stockval for macOS 外国株一覧・USD＋円換算（架空の見本データ）](docs/guide/images/14-foreign-stocks.png)

*※ 掲載しているすべての画面ショットは、アプリ内蔵の架空の見本データで撮影しています。実在企業の数値・開示とは一切関係ありません。*

---

## ダウンロード（macOS 版）

- **最新リリース**: [Releases ページ](https://github.com/wfukatsu/stockval/releases/latest)
- **直接ダウンロード**: [`Stockval-1.2.1-macOS-arm64.zip`](https://github.com/wfukatsu/stockval/releases/download/v1.2.1/Stockval-1.2.1-macOS-arm64.zip)（SHA-256 は [SHA256SUMS.txt](https://github.com/wfukatsu/stockval/releases/download/v1.2.1/SHA256SUMS.txt)）
- **動作環境**: macOS 14.0 (Sonoma) 以降 / Apple Silicon (`arm64`)

### インストール・初回起動の手順

1. `Stockval-1.2.1-macOS-arm64.zip` をダウンロードして展開し、`Stockval.app` を `/Applications`（アプリケーション）フォルダへ移動します。
2. 本バイナリは Apple Developer ID による公証を行っていないため、初回起動時に macOS Gatekeeper の警告が出る場合があります。その場合はターミナルで以下を実行してから開いてください。
   ```sh
   xattr -cr /Applications/Stockval.app
   open /Applications/Stockval.app
   ```
   （または「システム設定」→「プライバシーとセキュリティ」下部の「このまま開く」から許可します）
3. 初回起動時は **「見本データですぐ試す」**（API キー不要）で、架空の日本株 20 社＋米国株・ADR 13 社による全画面・AI 画面レイアウト・DCF スライダーを体験できます。実データを使う場合は、ご自身の API キーを設定画面（`⌘9`）から macOS Keychain へ登録してください（全 API キーを単一の Keychain 項目へ統合保管しているため、起動時のキーチェーン確認は最大 1 回のみです）。

---

## 主な機能

- **日本株一覧（`⌘1`）＆外国株一覧（米国上場・ADR `⌘⇧1`）**: 1 日〜1 年のスパークライン列を自由に追加・削除（プロ表示では全 5 期間一括表示）。割安判定に財務警告・会計リスクがある場合は明確な「`⚠ 要注意`」バッジと詳細ツールチップで区別可能。外国株は **SEC EDGAR（無料・キー不要）・Massive Free（旧 Polygon.io）・米国財務省 10 年国債・Frankfurter 為替** でローカル構築し、**USD 主表示＋基準日為替による円換算併記** に対応。
- **現在株価の強調表示**: 銘柄詳細ヘッダー直下の **32pt ヒーロー株価バー**（USD＋円換算・前日/1週/1年騰落率・時価総額）、右ペインの **28pt クオートカード**、一覧テーブルの太字株価列、AI レポートの強調表示で一目で現在値を把握可能。
- **業種別マップ（`⌘2`）**: `日本株`（東証 33 業種）／`外国株`（米国セクター）を切り替え、割安度と 1 年／1 週間／1 日騰落率をヒートマップで俯瞰。
- **銘柄詳細（統合「概要」タブ + 刷新 DCF + 右側 AI チャット）**: 日本株・米国株ともに会社概要（ローカル→Wikipedia→AI 生成キャッシュ）と主要指標を 1 タブに統合。理論株価（DCF）タブは 0.5% 刻みスライダー・クイックプリセット・感応度ヒートマップを搭載（米国株は米国 10 年国債利回り・USD＋円換算対応）。
- **日米対応マルチプロバイダ AI 分析 & 業界地図（`⌘3`）**: 市場推奨（`日本株` / `米国株` / `日米すべて`）・長期保有分析（米国ティッカー検索・USD 3 シナリオシミュレータ対応）・トレンド因果グラフ（日米横断サプライチェーン・KG 2 ホップ裏方発掘）・**業界地図（日米横断・非上場主要企業対応・陣営マップ／バリューチェーン切替・増収増益矢印・5年業績推移＆収益性散布図・市場シェア／用語集／再編年表／人員処遇の軽量／詳細オプション選択・A3 横見開き 2〜3 ページベクター PDF 出力）**・日米統合見守り分析・銘柄詳細チャットをすべて自動保存。
- **日米非上場企業の一次データ調査 ＆ 個人 iCloud 原本転送（個人利用）**: 国内の**官報（決算公告 PDF・破産等プライバシー記事除外ガード付き）・EDINET 非上場有報提出会社・gBizINFO API（無料・任意）**、および米国の**SEC EDGAR Form D・USAspending.gov（連邦契約）・GLEIF LEI（最終親会社）**から非上場企業の一次データを取得し、業界地図や非上場詳細シートへ自動統合。官報 PDF・有価証券報告書 ZIP・SEC 提出書類などの大容量原本は個人契約の **iCloud Drive（`Stockval/documents/`）へ自動転送＆ローカル実体自動解放**（閲覧時オンデマンド復元）に対応。
- **日米統合 見守りリスト（`⌘4`・ユーザー管理分類タグ対応）＆ポートフォリオ（`⌘5`）**: 利用者自身が作成・色設定・名前変更・並び替え・削除できる**分類タグ**（iCloud Drive 双方向同期対応）で見守り銘柄を自由に分類・絞り込み。SEC 開示（10-K / 10-Q / 20-F / 6-K）を含む差分ハイライト、および日本株・米国株を最新 `USD/JPY` で円換算合算した統合ポートフォリオ管理。
- **サービス別並列データ取得（`⌘8`）＆単一 Keychain 保護（`⌘9`）**: 異なる外部サービスを DAG 依存関係に沿って並列取得し、同期時間を大幅に短縮。全 API キーは単一の Keychain 項目へ統合＋キャッシュにより起動時の許可確認を最小化。
- **規約配慮の個別 ON / OFF 設定（`⌘9`）**: 東証日報 PDF 補完・Google ニュース RSS 自動取得・Google ニュース見出しの外部 AI 送信（既定 OFF）・Wikipedia 自動取得を個別に切り替え可能（「すべて OFF（厳格運用）」ボタン付き）。

---

## ドキュメント

| 文書 | 内容 |
|---|---|
| **[ビジュアル操作ガイド（実画面ショット 19 枚付き）](docs/guide/stockval-guide.md)** | 初回起動、日本株・外国株・米国株 AI・統合ポートフォリオ・並列同期・iCloud 移送・規約配慮トグルの全画面ガイド |
| **[外国株式（米国上場株・ADR）セットアップ・要件定義](docs/foreign-stocks-requirements.md)** | 個人向け無料 API 構成、Massive Free 無料登録手順、USD＋円換算・統合ポートフォリオ・米国株 AI 分析仕様 |
| **[データの利用条件と注意](docs/data-usage.md)** | J-Quants / EDINET / SEC EDGAR / Massive Free / 米国財務省 / Frankfurter / 官報 / gBizINFO / USAspending / GLEIF / 東証日報 / Google ニュース / Wikipedia / 各 LLM の利用条件と解約時の削除対象 |

---

## BYOK 方式・利用上の注意（必ずお読みください）

- **BYOK（Bring Your Own Key）完全ローカル設計**: 本アプリは、利用者ご自身が J-Quants・EDINET・Massive・各 AI サービスと個別に契約し、ご自身の API キーを Mac 内の Keychain に登録して使用する **BYOK 方式** です（SEC EDGAR・米国財務省金利・Frankfurter 為替は API キー不要）。開発者のサーバーへデータ・API キー・分析結果を送信・保存・中継することは一切ありません。
- **個人利用限定**: J-Quants API・Massive Free を含む取得データおよび本アプリの画面・書き出し・AI 出力は、**利用者本人の個人利用のみ** とし、第三者への共有・公開・法人業務での利用は行わないでください。
- **解約時の削除**: J-Quants 等を解約・ダウングレードした場合（Free プランの 1 年自動解約を含む）は、ローカル DB（`~/Library/Application Support/Stockval/`）および iCloud Drive へ移送した AI 分析アーカイブ（`AIAnalyses/`）を速やかに削除してください。
- **投資助言ではありません**: 画面上の「割安」「割高」「理論株価」「会計上の注意点」および AI の出力は公表数値からの機械的な計算・参考整理であり、投資の助言ではありません。投資判断はご自身の責任で行ってください。

詳細は **[データの利用条件と注意](docs/data-usage.md)** および各データ提供元の公式利用規約をご確認ください。
