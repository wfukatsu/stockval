# Stockval for macOS

日本株（約 4,450 社）の有価証券報告書（EDINET）・日次株価（J-Quants）・企業間取引関係（Knowledge Graph）をローカル SQLite に蓄積し、定量スクリーニング・理論株価（DCF）試算・ファンダメンタル AI 分析・対話までを **Mac 単体で完結** できるネイティブアプリケーションです。

> 本リポジトリでは **ドキュメント** および **macOS 版バイナリ（[Releases](https://github.com/wfukatsu/stockval/releases)）** のみを公開しています。

![Stockval for macOS 全銘柄一覧（架空の見本データ）](docs/guide/images/01-stocks-overview.png)

*※ 掲載しているすべての画面ショットは、アプリ内蔵の架空の見本データで撮影しています。実在企業の数値・開示とは一切関係ありません。*

---

## ダウンロード（macOS 版）

- **最新リリース**: [Releases ページ](https://github.com/wfukatsu/stockval/releases/latest)
- **直接ダウンロード**: [`Stockval-1.0.0-macOS-arm64.zip`](https://github.com/wfukatsu/stockval/releases/download/v1.0.0/Stockval-1.0.0-macOS-arm64.zip)（SHA-256 は [SHA256SUMS.txt](https://github.com/wfukatsu/stockval/releases/download/v1.0.0/SHA256SUMS.txt)）
- **動作環境**: macOS 14.0 (Sonoma) 以降 / Apple Silicon (`arm64`)

### インストール・初回起動の手順

1. `Stockval-1.0.0-macOS-arm64.zip` をダウンロードして展開し、`Stockval.app` を `/Applications`（アプリケーション）フォルダへ移動します。
2. 本バイナリは Apple Developer ID による公証を行っていないため、初回起動時に macOS Gatekeeper の警告が出る場合があります。その場合はターミナルで以下を実行してから開いてください。
   ```sh
   xattr -cr /Applications/Stockval.app
   open /Applications/Stockval.app
   ```
   （または「システム設定」→「プライバシーとセキュリティ」下部の「このまま開く」から許可します）
3. 初回起動時は **「見本データですぐ試す」**（API キー不要）で全画面・AI 画面レイアウト・DCF スライダーを体験できます。実データを使う場合は、ご自身の API キーを設定画面（`⌘9`）から macOS Keychain へ登録してください。

---

## 主な機能

- **全銘柄スクリーニング & 5 期間株価チャート（`⌘1`）**: 1 日〜1 年のスパークライン列を自由に追加・削除（プロ表示では全 5 期間一括表示）。右ペインの 4 タブ（`すべて` / `概要・指標` / `財務・業績` / `動き・AI`）で詳細画面を開かずに会社概要・5 期業績・5 観点・過去 AI 履歴まで確認可能。
- **業種別マップ（`⌘2`）**: 東証 33 業種の割安度と 1 年／1 週間／1 日騰落率をヒートマップで俯瞰。
- **銘柄詳細（統合「概要」タブ + 刷新 DCF + 右側 AI チャット）**: 会社概要（ローカル→Wikipedia→AI 生成キャッシュ）と主要指標を 1 タブに統合。理論株価（DCF）タブは解説バナー・0.5% 刻みスライダー・クイックプリセット・4 パラメータ解説・カラー感応度ヒートマップを搭載。
- **マルチプロバイダ AI 分析 & iCloud 移送（`⌘3`）**: 市場推奨・長期保有分析・トレンド因果グラフ（KG 2 ホップ裏方発掘）・見守り分析をすべて自動保存。日付グループ別のカード型履歴サイドバーと、ローカル容量を節約する **iCloud Drive 移送（透過読み込み・別 Mac 同期・ローカル復元対応）** を内蔵。Claude（API / Claude Code CLI）・OpenAI・Gemini・ローカル LLM（Ollama 等）に対応。
- **規約配慮の個別 ON / OFF 設定（`⌘9`）**: 東証日報 PDF 補完・Google ニュース RSS 自動取得・Google ニュース見出しの外部 AI 送信（既定 OFF）・Wikipedia 自動取得を個別に切り替え可能（「すべて OFF（厳格運用）」ボタン付き）。

---

## ドキュメント

| 文書 | 内容 |
|---|---|
| **[ビジュアル操作ガイド（実画面ショット 13 枚付き）](docs/guide/stockval-guide.md)** | 初回起動、全画面の見方・操作手順、ショートカット、AI 分析・iCloud 移送・規約配慮トグル |
| **[データの利用条件と注意](docs/data-usage.md)** | J-Quants / EDINET / 東証日報 / 財務省 / Google ニュース / Wikipedia / 各 LLM の利用条件と解約時の削除対象 |

---

## BYOK 方式・利用上の注意（必ずお読みください）

- **BYOK（Bring Your Own Key）完全ローカル設計**: 本アプリは、利用者ご自身が J-Quants・EDINET・各 AI サービスと個別に契約し、ご自身の API キーを Mac 内の Keychain に登録して使用する **BYOK 方式** です。開発者のサーバーへデータ・API キー・分析結果を送信・保存・中継することは一切ありません。
- **個人利用限定**: J-Quants API を含む取得データおよび本アプリの画面・書き出し・AI 出力は、**利用者本人の個人利用のみ** とし、第三者への共有・公開・法人業務での利用は行わないでください。
- **解約時の削除**: J-Quants を解約・ダウングレードした場合（Free プランの 1 年自動解約を含む）は、ローカル DB（`~/Library/Application Support/Stockval/`）および iCloud Drive へ移送した AI 分析アーカイブ（`AIAnalyses/`）を速やかに削除してください。
- **投資助言ではありません**: 画面上の「割安」「割高」「理論株価」「会計上の注意点」および AI の出力は公表数値からの機械的な計算・参考整理であり、投資の助言ではありません。投資判断はご自身の責任で行ってください。

詳細は **[データの利用条件と注意](docs/data-usage.md)** および各データ提供元の公式利用規約をご確認ください。
