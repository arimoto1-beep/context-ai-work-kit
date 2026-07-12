# 旧スターターキットのプロンプト設計背景メモ(凍結記録)

> 統合注記(2026-07-12): 旧 context-ai-development-kit の `works/development/weak/` から原文のまま移植。
> 本文中の `docs/conversion/migration_map.md` は `works/development/weak/2026-07-04_migration-map.md`(凍結記録・コミット4で配置予定)を指す。
> 本文中の `decisions/2026-07-04_starter-kit-migration.md`(旧リポジトリのトップレベル decisions/)は `works/development/weak/decisions/2026-07-04_starter-kit-migration.md`(凍結記録)を指す。

- 日付: 2026-07-04(旧 AI駆動開発スターターキットからの移行時に作成)
- 出典: `docs/prompt_design_notes.md`(原文: `examples/ai-driven-dev-starter-kit/docs/prompt_design_notes.md`)
- 位置づけ: weak(過去の検討過程の凍結記録)。従う対象ではない。原文中の「スターターキット13」等の番号は、旧キット内部の作業単位を指す当時の表現であり、書き換えずにそのまま扱う。

## 要点

旧キットの `cli_text_counter` 作成時にチャット側で長く補足していた内容を振り返り、「標準プロンプトに入れる共通ルール」と「毎回チャットで渡す作業固有情報」を切り分けた分析メモ。

- 標準プロンプトに入れるもの: 作業対象が変わっても毎回同じ判断になるルール。参照順序、作業範囲の限定、禁止事項、段階分離、責務分担、テスト範囲、レビュー結果の記録先、再レビュー時の読み直し、共通化を提案にとどめること、命名規則、出力先の固定、import 不一致時に停止して報告すること。
- チャットで渡すもの: 対象によって変わる情報。対象名、対象フォルダ、実装・テストファイル、作りたいもの、実行イメージ、今回やらないこと、作業モード。
- 特に「入力」「出力」「エラー扱い」「対象外」は仕様の芯なので、プロンプトに固定せず、チャットまたは対象ドキュメントから明確に渡す。

このうち「毎回同じ判断になるルール」の多く(段階分離、再レビューの読み直し、共通化の承認、テストの役割分担)は、2026-07-04 の移行で本リポジトリの strong に統合された。

移行判断: `docs/conversion/migration_map.md`、決定記録: `decisions/2026-07-04_starter-kit-migration.md`
