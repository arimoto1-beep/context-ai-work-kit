# 決定記録: context-ai-development-kit の統合を実施

- 日付: 2026-07-12
- 決定者: 人間(依頼者)
- 対象: context-ai-development-kit(移行元、読み取り専用)の成果を、context-ai-work-kit の works/development/ へ統合する作業全体

## 決定内容

context-ai-work-kit を共通基盤の唯一の正本とし、context-ai-development-kit で整理した開発固有の仕組みを works/development/ へ統合する。2つの実装を並存させて同期運用する目的ではない。

2026-07-12 に第1段階(調査・差分分類・衝突確認・移行計画)を実施し、人間が計画を承認した。第2段階として、下記の人間判断1〜8に基づき、7回のコミットに分けて統合作業を実施した。

## 確定した人間判断(要約)

1. **inbox 処理済み運用**: work-kit `core/03_update_protocol.md` の運用(処理済みステータスを付けて残す)に従う。dev-kit の「処理済み候補を削除する」運用は移植しない
2. **境界ファイルの命名**: `works/development/strong/approval_boundaries.md` を `boundaries.md` にリネーム(core・note_article は変更しない)
3. **Drafting vs. Delivery**: development の `boundaries.md` にインライン化。汎用 core への追加可否は独立の inbox 候補とする
4. **core_feedback.md の扱い**: 原本は `works/development/weak/` に凍結。生きている候補(C-1、C-3〜C-8)は個別の inbox 候補へ変換する(C-2 は現行 core に同旨があるため重複として候補化しない)
5. **AGENTS.md / CLAUDE.md**: 業務中立な薄いポインタとして新規追加。dev-kit 版の本文はコピーしない。採用判断はトップレベル `decisions/` に記録
6. **quality-evidence-tooling**: work-kit の機能としての採否は保留。tools 2件は `examples/ai-driven-dev-starter-kit/tools/` に参考資産として保存。inbox 候補は未決のまま移す
7. **context 整合性レビュー**: `works/development` に限定した運用として再設計。他業務(`works/note_article/` 等)の内容そのものは対象外。リポジトリ全体版は独立の inbox 候補とする(C-8)
8. **凍結記録**: `migration_map.md`・`core_feedback.md`・`language_policy.md` と旧リポジトリ固有の決定記録を `works/development/weak/`(および `weak/decisions/`)に凍結。冒頭に凍結注記を付け、本文は書き換えない

各判断の詳細な経緯・理由は、本決定記録では要約にとどめる。全文は次を参照する。

- `works/development/weak/2026-07-12_integration-progress.md`(統合作業の進行記録。凍結済み)
- 旧リポジトリの凍結決定記録3件(`works/development/weak/decisions/2026-07-04_starter-kit-migration.md`、`2026-07-04_agents-entry-point.md`、`2026-07-04_language-policy.md`)
- 統合作業中に作成した現行の人間判断記録(`works/development/weak/decisions/2026-07-12_core-principle-name-alignment.md` — development 業務固有の判断として weak/decisions に記録したもの。上記の凍結記録3件とは異なり、これは現行判断であり凍結記録ではない)
- 現行の `decisions/`(本ファイルおよび `2026-07-12_agents-entry-point-adoption.md`)
- 未処理の `inbox/` 候補

## 実施結果(コミット一覧)

| コミット | 内容 | ハッシュ |
|---|---|---|
| 1 | works/development/ の骨格作成(README 4件+進行記録) | `46091c9` |
| 2 | strong 5ファイルの移植(boundaries.md リネーム、Drafting vs. Delivery インライン化、整合性レビュー再設計) | `fb98bfd` |
| 3 | weak 背景ノート6件・decisions 7件の移植、旧リポジトリ固有決定3件の凍結、未決 inbox 候補1件の移植 | `b22ab53` |
| 4 | examples 一式105ファイル(うち zip 原本から復元した tools 2件を含む)+ docs/conversion 3件の凍結記録配置 | `8795fc8` |
| 5 | ルート AGENTS.md / CLAUDE.md 新規作成、README.md 最小追記、入口決定記録の作成 | `6fae603` |
| 6 | 参照整合の grep 全数確認、development 限定整合性レビューの初回実施、inbox 候補3件の返却、strong の原則名修正3箇所と対応する人間判断記録の作成 | `f447c59` |
| 7 | core・共通運用への更新候補7件の inbox 化、本決定記録・進行記録の凍結 | 本コミット |

## 移行元の扱い

`D:\work\context-ai-development-kit` は統合作業を通じて読み取り専用のまま維持し、ファイルの編集・削除・移動を一切行っていない。

## 残課題

統合作業自体はコミット7で完了するが、次の候補の採否は未処理のまま人間判断待ちとして残る(いずれもコミット7には採否処理を含めない)。

- development 固有の更新候補: `inbox/2026-07-04_quality-evidence-tooling.md`(テスト実行証跡ツールの採否)
- development 限定整合性レビュー由来の候補3件: `inbox/2026-07-12_agents-readme-path-gap.md`、`inbox/2026-07-12_boundaries-category-naming.md`、`inbox/2026-07-12_readme-works-listing.md`
- core・共通運用への更新候補7件: `inbox/2026-07-12_core-drafting-vs-delivery.md`、`2026-07-12_core-prohibitions-addendum.md`、`2026-07-12_core-scoping-responsibility.md`、`2026-07-12_core-completion-evidence.md`、`2026-07-12_core-record-location.md`、`2026-07-12_core-weak-context-handling.md`、`2026-07-12_repo-wide-integrity-review.md`

`feature/integrate-development-work` ブランチから `main` へのマージは、本決定記録・コミット7に含めない。ブランチ全体の最終確認と、マージ可否の判断は人間が行う、統合作業とは別の作業として行う。

## 備考

編集作業は AI 作業者(Claude、複数モデル: Sonnet 5 / Fable 5)が代行した。各コミットの前に変更対象を提示し、人間が承認した範囲のみを編集した。採用・却下・保留の判断は常に人間が行った。
