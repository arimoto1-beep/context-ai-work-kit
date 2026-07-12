# 決定記録: スターターキット移行の分類結果を採用

> 凍結記録(2026-07-12 統合): これは旧 context-ai-development-kit における決定記録であり、現行 context-ai-work-kit の決定ではない。移行履歴として保存する。
> 本文中の `docs/conversion/migration_map.md` は `works/development/weak/2026-07-04_migration-map.md`(凍結記録・コミット4で配置予定)を指す。
> 本文中の `docs/conversion/core_feedback.md`(FB-005)は `works/development/weak/2026-07-04_core-feedback.md`(凍結記録・コミット4で配置予定)を指す。

- 日付: 2026-07-04
- 決定者: 人間(依頼者)
- 対象候補: `docs/conversion/migration_map.md` の分類結果(ファイル単位の対応表)
- 決定内容:
  - examples の設置場所はトップレベル `examples/ai-driven-dev-starter-kit/` とする
  - strong 統合候補(migration_map「strong へ統合すべきもの」の 8 項目)を採用し、既存の strong 5 ファイルへ統合する。旧スターターキットをそのままコピーせず、AI 作業者の判断・行動を変える要点だけを統合する
  - weak 移行候補 4 件を採用する。`docs/context/README.md` は本リポジトリの `works/<業務名>/weak/` の先祖として weak に位置づける
  - examples への原文一式保存を採用する(破棄 2 件: CLAUDE.md・.gitignore、undecided 2 件: tools/・review_prompt_integrity.md を除く)
  - core candidate は `docs/conversion/core_feedback.md` への記録にとどめ、`core/` は直接変更しない。core に入れるとしても weak context の「扱い方」に限定し、weak の中身・索引方式・記憶システムは core に入れない
  - `tools/quality_run.py`・`quality_report.py` と `prompts/review_prompt_integrity.md` は undecided のまま `inbox/` に更新候補として残す
  - AGENTS.md / CLAUDE.md は薄いポインタのまま維持する(ルールを追記しない)
- 反映先:
  - `works/development/strong/` 5 ファイル(統合、2026-07-04)
  - `works/development/weak/` 日付付きメモ 4 件
  - `examples/ai-driven-dev-starter-kit/`(原文一式)
  - `docs/conversion/core_feedback.md`(FB-005)
  - `inbox/` 2 件(2026-07-04_quality-evidence-tooling.md、2026-07-04_context-integrity-review.md)
  - `docs/conversion/migration_map.md`(未決事項の更新)
- 備考: 編集作業は AI 作業者が実施。採用の決定は人間が行った。weak 4 件は「原文一式の保存」を優先して原文を examples 側に保存し、weak には日付付きの位置づけメモ(要点と原文への参照)を置く形とした。原文を二重に持たないための編集判断であり、weak 移行の趣旨(背景文脈として検索・参照可能にする)は満たしている。
