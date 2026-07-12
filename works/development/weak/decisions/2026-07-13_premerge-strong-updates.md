# 決定記録: mainマージ前の development strong 更新(境界カテゴリ名・移行判定・成果物置き場)

- 日付: 2026-07-13
- 決定者: 人間(依頼者。編集は AI 作業者が承認済み内容の反映として代行)
- 対象: `works/development/strong/boundaries.md`、`works/development/strong/development_workflow.md`、
  `works/development/strong/README.md`(ファイル一覧の内容説明)
- 経緯: 統合作業完了後の初見利用者向け監査で確定した mainマージ前の必須対応のうち、
  development 業務固有の3件を記録する

## 決定内容

### 1. 境界カテゴリ名を core の正本表記へ統一

`boundaries.md` の境界一覧1列目(「core のカテゴリ」列)3行を、`core/02_boundaries.md` の
正本名に揃える(`inbox/2026-07-12_boundaries-category-naming.md` を採用)。

| 修正前 | 修正後 |
|---|---|
| 不可逆な行為 | 不可逆操作 |
| 対人コミュニケーションの送信 | 対人コミュニケーション |
| strong context の変更 | 強いコンテキストの変更 |

- 「の送信」のニュアンス(作成ではなく送信・公開・提出が境界)は、同表の行為列と
  「境界に達しない行為」節のインライン記述で維持される。core への Drafting vs. Delivery 追補候補
  (`inbox/2026-07-12_core-drafting-vs-delivery.md`)は独立の未決のままとし、本修正と切り離す
- 修正は正本名の引用箇所(表の1列目)に限定する。works/development 全体の用語
  「strong context」の統一には踏み込まない(必要になれば別の更新候補として扱う)

### 2. GO / 条件付きGO / STOP の3値判定を継承

`development_workflow.md` に「次工程移行判定」節を新設し、旧 AI駆動開発スターターキットの
次工程移行判定(GO / 条件付きGO / STOP)を現行用語で継承する。

- 判定は依頼者(人間)が行い、AI 作業者は判定材料を揃える(製造前チェックと同じ役割分担)
- 条件付きGOの明記事項(未解決項目・仮置き内容と理由・後続段階への影響・見直し条件・
  人間判断要否)と、「軽微」の判断を AI が単独で確定しない安全側規定も継承する
- STOP の止まりかたは `core/02_boundaries.md` の停止プロトコルに接続する
- あわせて製造前チェック節の「GO/STOP」表記を3値判定への参照に更新した

### 3. 開発対象コードと成果物の置き場

`development_workflow.md` に「開発対象コードと成果物の置き場」節を新設する。

- このキットは、対象プロジェクトのリポジトリ内へ導入して使うことを標準とする
- 開発対象コードと開発成果物(仕様・設計・テスト計画・レビュー結果など)は、
  対象プロジェクトのリポジトリ内に置く
- ディレクトリ構成は対象プロジェクトの既存規約を優先し、このキットは構成を固定しない
- 規約がない場合のデフォルト案として、旧スターターキット由来の番号付き構成の最小形を
  現行 strong に記載する(examples/ だけを参照しないと構造が分からない状態にしない)。
  デフォルト案は強制ではない
- 必要なファイルだけを作る。`tasks.md` は現在地メモであり、確定仕様・設計の正本にしない
- `examples/ai-driven-dev-starter-kit/` は詳細例・移植元の参考資料であり、正本ではない。
  正本は常に現行の `works/development/strong/`

## 反映先

- `works/development/strong/boundaries.md`(境界一覧1列目・3行)
- `works/development/strong/development_workflow.md`(「次工程移行判定」節・「開発対象コードと成果物の置き場」節の新設、製造前チェック節の表記更新)
- `works/development/strong/README.md`(development_workflow.md の内容説明に移行判定・成果物置き場を追記)

## 備考

- AI 作業者は承認済み内容の編集だけを代行した(`core/03_update_protocol.md` の「編集の代行」の条件による)
- 処理した inbox 候補: `inbox/2026-07-12_boundaries-category-naming.md`(採用・処理済み)
- strong の変更のため、works/development 限定整合性レビュー(`review_policy.md`)のトリガーに該当する。レビューは本記録の編集とは別に、mainマージ前の最終確認として実施する(本記録時点では未実施)
- キット全体側の対応は `decisions/2026-07-13_onboarding-entry-fixes.md` を参照
