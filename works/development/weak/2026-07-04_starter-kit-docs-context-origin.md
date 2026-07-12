# 旧スターターキットの docs/context/ — weak context の先祖(背景)

> 統合注記(2026-07-12): 旧 context-ai-development-kit の `works/development/weak/` から原文のまま移植。
> 本文中の `docs/conversion/migration_map.md` は `works/development/weak/2026-07-04_migration-map.md`(凍結記録・コミット4で配置予定)を指す。
> 本文中の `docs/conversion/core_feedback.md`(FB-005)は `works/development/weak/2026-07-04_core-feedback.md`(凍結記録・コミット4で配置予定)を指す。
> 本文中の `decisions/2026-07-04_starter-kit-migration.md`(旧リポジトリのトップレベル decisions/)は `works/development/weak/decisions/2026-07-04_starter-kit-migration.md`(凍結記録)を指す。

- 日付: 2026-07-04(旧 AI駆動開発スターターキットからの移行時に作成)
- 出典: `docs/context/README.md`(原文: `examples/ai-driven-dev-starter-kit/docs/context/README.md`)
- 位置づけ: weak(背景情報)。従う対象ではない。現行の weak context の扱いは `core/00_overview.md` と `works/development/weak/README.md` が正。

## 位置づけ

旧キットの `docs/context/`(会議メモ・チャット補足・過去判断・未決事項・却下案の置き場)は、本リポジトリの `works/<業務名>/weak/` と同じ思想の先祖にあたる。その運用説明には、weak context 運用の重要思想が含まれていた。

## 旧キットが定めていた weak 運用の思想

- **確定仕様として採用しない**: 内容をそのまま仕様・設計・実装方針として採用しない。正式資料(strong に相当)が常に基準。
- **全読み対象にしない・必要時に検索**: 毎回のタスクで全部読む場所ではなく、必要に応じて検索・参照する背景文脈。
- **確認トリガーとしての運用**: 内容を採用するためではなく、正式資料とのズレ・矛盾・反映漏れ・未決事項や却下案の混入に「気づく」ために参照する。
- **横断探索の責務分離**: 横断的な深掘りを通常レビューやバグ調査の主責務にしない。context 量が増えても通常作業を完遂できるよう、横断探索は専任の作業(旧 `prompts/review_context.md`)に委譲する。専任作業は候補出し専用で、ファイルを一切変更せず、採用・却下・保留は人間が判断する。
- **矛盾は人間確認事項**: 正式資料と矛盾する場合、AI はどちらかを勝手に採用せず報告する。

## core への扱い

このうち汎用的な「weak context の扱い方」(確認トリガー運用、横断探索の責務分離、候補出しと採否判断の分離)は、`docs/conversion/core_feedback.md` の FB-005 に core 候補として記録した。weak の中身や索引方式は core に入れない。

移行判断: `docs/conversion/migration_map.md`、決定記録: `decisions/2026-07-04_starter-kit-migration.md`
