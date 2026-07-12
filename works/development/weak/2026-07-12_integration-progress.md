# 統合作業の進行記録: context-ai-development-kit → context-ai-work-kit

- 日付: 2026-07-12(開始)
- 種別: 統合作業の進行記録。各コミット後に更新し、完了後は凍結記録として残す
- 移行元: D:\work\context-ai-development-kit(読み取り専用。編集・削除しない)
- 移行先: D:\work\context-ai-work-kit(ブランチ: feature/integrate-development-work)
- 根拠: 2026-07-12 第1段階調査の移行計画を人間が承認。判断1〜8を確定済み

## 確定済みの人間判断(要約)

1. inbox 処理済み運用は work-kit `core/03_update_protocol.md` に従う(削除運用は移植しない)
2. approval_boundaries.md → boundaries.md にリネーム(core・note_article は変更しない)
3. Drafting vs. Delivery は development の boundaries.md にインライン化。core 追加可否は独立 inbox 候補
4. core_feedback.md は weak に凍結。C-1・C-3〜C-8 を個別 inbox 候補化(C-2 は重複のため候補化しない)
5. AGENTS.md / CLAUDE.md を業務中立の薄いポインタとして新規追加。決定はトップレベル decisions/ に記録
6. quality tools 2件は examples/ai-driven-dev-starter-kit/tools/ に参考資産として保存。候補は inbox へ未決のまま移す。導入は保留
7. 整合性レビューは works/development 限定に再設計。全体版は独立 inbox 候補
8. migration_map / core_feedback / language_policy と旧リポジトリ固有の決定記録は weak(/decisions)に凍結。冒頭に凍結注記、本文は書き換えずパス注記のみ

## 完了した移植

- コミット1(骨格5ファイル、ハッシュ: 46091c9): `works/development/README.md`、`strong/README.md`、`weak/README.md`、`weak/hooks/README.md`、本ファイル。既存ファイルへの変更なし
- コミット2(本コミット): strong 5ファイル(`development_policy.md`、`development_workflow.md`、`review_policy.md`、`testing_policy.md`、`boundaries.md`)を移植。approval_boundaries.md は boundaries.md にリネーム(判断2)、Drafting vs. Delivery をインライン化(判断3)、整合性レビューを works/development 限定に再設計(判断7)。`strong/README.md` の見出しを「ファイル一覧と読む順序」へ変更

## 未移植のファイル

- weak 背景ノート6件、weak/decisions 7件+旧リポジトリ固有決定3件の凍結、inbox 候補1件(コミット3)
- examples/ai-driven-dev-starter-kit/ 一式+tools 2件、docs/conversion 3件の凍結(コミット4)
- README.md 最小更新、AGENTS.md / CLAUDE.md 新規、採用の決定記録(コミット5)
- 参照整合の grep 全数確認と development 限定の整合性レビュー実施(コミット6)
- inbox 候補化(C-1、C-3〜C-8、全体版整合性レビュー)、統合の決定記録、残課題整理(コミット7)

## 判断待ちの点

- なし(判断1〜8確定済み。各コミット前の変更対象の承認は都度行う)

## 発見した矛盾

- (第1段階で報告済みのもの以外、現時点でなし)

## 既知の過渡状態

- (解消済み・コミット2)`strong/README.md` の見出し「追加予定のファイルと読む順序」は、strong 5ファイルの
  実体追加とあわせて「ファイル一覧と読む順序」へ変更した
- コミット2で追加した strong ファイルは、次の後続コミットで作成予定のファイル・ディレクトリを先行参照している。
  統合途中で停止した場合、これらの参照先は未作成である:
  - `works/development/weak/decisions/` の決定記録(コミット3で作成。参照元: development_workflow.md の
    製造前チェック、review_policy.md の整合性レビュー、boundaries.md の承認記録)
  - `works/development/weak/2026-07-04_*.md` の背景ノート(コミット3で作成。参照元: development_policy.md の出典)
  - `examples/ai-driven-dev-starter-kit/`(コミット4で作成。参照元: review_policy.md の参考資料)
  - `AGENTS.md`・`CLAUDE.md`(コミット5で作成予定。review_policy.md では「存在する場合」と表記しており
    参照切れにはならない)

## 次に再開する場所

- コミット3「weak 資料・開発固有 decisions の移植」の変更対象提示から

## 確認・テストが必要な項目

- コミット6: 旧リポジトリ名・docs/conversion/・英語節名・approval_boundaries の残存 grep
- コミット6: works/development 限定の整合性レビューの初回実施
