# 決定記録: AI 作業の追跡可能性(見える化・追える化)を strong の目的として明記

> 統合注記(2026-07-12): 旧 context-ai-development-kit の `works/development/weak/decisions/` から原文のまま移植。
> 本文中の `approval_boundaries.md` は、2026-07-12 の統合コミット2で `boundaries.md` にリネームされた現行ファイルに相当する。
> 本文中の `docs/conversion/migration_map.md` は `works/development/weak/2026-07-04_migration-map.md`(凍結記録・コミット4で配置予定)を指す。
> 本文中の `docs/conversion/core_feedback.md` は `works/development/weak/2026-07-04_core-feedback.md`(凍結記録・コミット4で配置予定)を指す。

- 日付: 2026-07-04
- 決定者: 人間(依頼者)
- 対象: 依頼者によるスターターキットの目的の補足(inbox 候補を経由しない直接指示)。補足の全文は `works/development/weak/2026-07-04_traceability-purpose-note.md`。

## 決定内容

- 開発業務の strong context に、ルール群の共通目的として「AI の思考・判断・作業過程の見える化・追える化(追跡可能性の確保)」を明記する。
- 段階分離(仕様・設計・実装・テスト・レビュー)の目的は追跡可能性であり、作業を手作業で細かく縛ることではないことを明記する。
- 次の 2 点を誤読として排除する書き方にする。
  - 「段階分離 = 必ず人間が毎回止める」ではない(停止・承認が必要な箇所は `approval_boundaries.md` と各段階の移行条件が定める)。
  - 「全自動 = ブラックボックスでよい」ではない(自動化しても判断理由・成果物の対応関係・未決事項・承認記録・検証結果は残す)。
- `core/` は変更しない。

## 反映先

- `works/development/strong/development_policy.md`(「このファイルの目的 — AI 作業の見える化・追える化」節)
- `works/development/strong/development_workflow.md`(「段階分離の目的」節)
- `works/development/weak/2026-07-04_traceability-purpose-note.md`(補足の原文メモ)
- `docs/conversion/migration_map.md`(`docs/concept/ai_driven_development.md` の行、strong 統合サマリ)

## 備考

- この決定は開発業務(`works/development/`)に固有のため、`decisions/README.md` のルールに従い、トップレベル `decisions/` ではなくここに記録した。
- 「追跡可能であれば自動化を否定しない」という考え方が開発以外の業務にも通用するかは未確認。upstream core への反映は、他業務での必要性が確認されるまで行わない(`docs/conversion/core_feedback.md` の記入ルールに従い、現時点では core feedback にも追加しない)。
- 編集作業は AI 作業者が実施。決定は人間が行った。
