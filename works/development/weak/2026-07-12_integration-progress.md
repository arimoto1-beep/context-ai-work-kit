# 統合作業の進行記録: context-ai-development-kit → context-ai-work-kit

- 日付: 2026-07-12(開始)
- 種別: 統合作業の進行記録。各コミット後に更新し、完了後は凍結記録として残す
- 移行元: D:\work\context-ai-development-kit(読み取り専用。編集・削除しない)
- 移行先: D:\work\context-ai-work-kit(ブランチ: feature/integrate-development-work)
- 根拠: 2026-07-12 第1段階調査の移行計画を人間が承認。判断1〜8を確定済み

> 凍結(2026-07-12): 統合作業はコミット7で完了した。本ファイルは統合作業の履歴として凍結し、以後更新しない。
> 現行ルールは `core/`・`works/`・`decisions/` を参照する。未処理の課題は `inbox/` を参照する。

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
- コミット2(strong 5ファイル、ハッシュ: fb98bfd): `development_policy.md`、`development_workflow.md`、`review_policy.md`、`testing_policy.md`、`boundaries.md` を移植。approval_boundaries.md は boundaries.md にリネーム(判断2)、Drafting vs. Delivery をインライン化(判断3)、整合性レビューを works/development 限定に再設計(判断7)。`strong/README.md` の見出しを「ファイル一覧と読む順序」へ変更
- コミット3(ハッシュ: b22ab53): weak 背景ノート6件、weak/decisions 7件を原文のまま移植(参照先の一部を統合注記として追記)。旧リポジトリ固有の決定記録3件(starter-kit-migration、agents-entry-point、language-policy)を `works/development/weak/decisions/` へ凍結記録として保存(判断8)。未決の inbox 候補1件(quality-evidence-tooling)を work-kit `inbox/` へ移植し、現行パス・用語へ意味調整(判断6)
- コミット4(ハッシュ: 8795fc8): `examples/ai-driven-dev-starter-kit/` 103ファイルをファイルシステム上で機械的にコピー(SHA-256で103/103一致確認済み)。`_MIGRATION_NOTE.md` のみ内容編集(統合注記追加、AGENTS.md サブツリー限定の説明節を追加、除外表の陳腐化修正、末尾の差分説明を「旧キット原本」と「2026-07-04時点スナップショット」を区別する表現へ)。zip 原本から `tools/quality_run.py`・`quality_report.py` を一時領域へ抽出し、SHA-256一致を確認したうえで `examples/ai-driven-dev-starter-kit/tools/` へ配置(examples 配下は最終105ファイル)。`docs/conversion/` 3件を `works/development/weak/` へ凍結記録として保存(migration_map・core_feedback・language_policy、本文一致確認済み)。コミット3で「コミット4で配置予定」としていた統合注記10ファイル+進行記録+inbox候補を現行表現へ更新
- コミット5(ハッシュ: 6fae603): `AGENTS.md`・`CLAUDE.md` を新規作成(業務中立の6ステップナビゲーション、AI 作業者向け主入口とその最小ポインタ)。`README.md` に最小追記(works/development・examples・入口ファイルの役割分担)。`decisions/2026-07-12_agents-entry-point-adoption.md` を新規作成(採用理由・不採用案2件・development固有ルールを書かない理由・承認境界を記載)。`_MIGRATION_NOTE.md` の AGENTS.md 節を現在形へ更新し、ルート AGENTS.md と矛盾時の優先順位を明記(両ファイルで表現を一致)。`works/development/weak/decisions/2026-07-04_agents-entry-point.md` の凍結注記を更新(現行判断の参照先を明記。本文は無変更)

- コミット6(ハッシュ: f447c59): 参照切れ・整合性レビューを実施(Fable)。grep 検出は8語で計117件+完了済み作業の未来形表現2件、うち意図的な残存119件(凍結記録の原文・統合注記・進行記録・決定記録内の言及)、現行文書に残った未修正の旧参照は0件。参照先実在確認では、実在しない参照はすべて凍結注記・原文・文脈依存の言及に分類され、修正を要するものは0件。機械的修正は2ファイル・3箇所(development_policy.md 1項・2項、testing_policy.md 冒頭 — 旧英語版 core 由来の原則名「context を使い、根拠を示す」「重要な判断を説明する」を正本 core/01 の「文脈を参照し、参照元を明示する」「理由を出す」へ。コミット2で承認済みの調整類型の移植漏れ)。works/development 限定の整合性レビュー(観点1〜7)を初回実施し、判断が必要な不整合3件を inbox 候補として新規作成(agents-readme-path-gap、boundaries-category-naming、readme-works-listing)。strong 間の重大な矛盾なし。strong の原則名修正に対応する人間判断を `works/development/weak/decisions/2026-07-12_core-principle-name-alignment.md` に記録
- コミット7(本コミット): 第1段階調査で分類した core・共通運用への更新候補7件(C-1、C-3〜C-8)を `core/03_update_protocol.md` の書式で `inbox/` へ返却(core 本体は無変更。採否は人間判断)。統合全体の決定記録 `decisions/2026-07-12_development-kit-integration.md` を新規作成(判断1〜8の要約、コミット1〜6の実ハッシュ+コミット7は自己参照のため「本コミット」表記、残課題一覧)。本ファイルを凍結記録として更新(冒頭に凍結注記、以下の各節を完了状態へ更新)

## 未移植のファイル

- なし(コミット1〜7ですべて完了)

## 判断待ちの点

- 未処理の inbox 候補11件(採否は人間判断。統合作業には採否処理を含めない):
  - development 固有: `2026-07-04_quality-evidence-tooling.md`
  - development 限定レビュー由来: `2026-07-12_agents-readme-path-gap.md`、`2026-07-12_boundaries-category-naming.md`、`2026-07-12_readme-works-listing.md`
  - core・共通運用への更新候補7件: `2026-07-12_core-drafting-vs-delivery.md`、`2026-07-12_core-prohibitions-addendum.md`、`2026-07-12_core-scoping-responsibility.md`、`2026-07-12_core-completion-evidence.md`、`2026-07-12_core-record-location.md`、`2026-07-12_core-weak-context-handling.md`、`2026-07-12_repo-wide-integrity-review.md`
- `feature/integrate-development-work` → `main` のマージは、最終レビューと人間承認を経た別作業として行う(統合作業には含めない)

## 発見した矛盾

- (第1段階で報告済みのもの以外、現時点でなし)

## 既知の過渡状態

- (解消済み・コミット2)`strong/README.md` の見出し「追加予定のファイルと読む順序」は、strong 5ファイルの
  実体追加とあわせて「ファイル一覧と読む順序」へ変更した
- (解消済み・コミット3)`works/development/weak/decisions/` の決定記録と `weak/2026-07-04_*.md` の背景ノートは
  コミット3で作成済み。development_workflow.md・review_policy.md・boundaries.md からの参照は解消した
- (解消済み・コミット4)`works/development/weak/2026-07-04_migration-map.md`・`2026-07-04_core-feedback.md`・
  `2026-07-04_language-policy.md`、`examples/ai-driven-dev-starter-kit/` はコミット4で配置済み。
  背景ノート・決定記録・inbox候補からの先行参照はすべて解消した
- (解消済み・コミット5)`AGENTS.md`・`CLAUDE.md` を作成した。review_policy.md の「存在する場合」表記は
  実体作成により該当し、凍結記録1件〔agents-entry-point〕の予告どおり新規決定記録を参照する形に更新した

## 次に再開する場所

- 統合作業としての再開地点はなし(コミット1〜7で完了)。今後の作業は次の3点:
  ① 人間による inbox 候補11件の採用・却下・保留、
  ② `feature/integrate-development-work` ブランチ全体の最終確認、
  ③ 人間による `main` へのマージ可否判断

## 実施した確認・テスト

- (完了・コミット6)旧リポジトリ名・docs/conversion/・英語節名・approval_boundaries の残存 grep、
  works/development 限定の整合性レビューの初回実施。結果は「完了した移植」のコミット6の項を参照
