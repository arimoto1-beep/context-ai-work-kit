# 補足: スターターキットの重要な目的は AI 作業の見える化・追える化

> 統合注記(2026-07-12): 旧 context-ai-development-kit の `works/development/weak/` から原文のまま移植。
> 本文中の `docs/conversion/migration_map.md` は `works/development/weak/2026-07-04_migration-map.md`(凍結記録・コミット4で配置予定)を指す。

- 日付: 2026-07-04
- 種別: 背景メモ(依頼者による目的の補足)
- 関連: `2026-07-04_starter-kit-ai-driven-dev-concept.md`、決定記録 `decisions/2026-07-04_traceability-purpose.md`

## 補足内容(依頼者)

既存 AI駆動開発スターターキットの重要な目的は、AI の思考・判断・作業過程を「見える化」「追える化」することである。

仕様・設計・実装・テスト・レビューを分けているのは、作業を手作業で細かく縛るためではない。AI が何を根拠に、どこをどう作ったのかを、人間が後から確認・レビュー・引き継ぎできるようにするためである。

したがって、十分に追跡可能であれば、将来的には全自動化も否定しない。ただし、自動化されていても、判断理由・成果物の対応関係・未決事項・承認記録・検証結果が残る必要がある。

## 解釈上の注意(依頼者指定)

- 「段階分離 = 必ず人間が毎回止める」という意味にしない。
- 「全自動 = ブラックボックスでよい」という意味にもしない。
- 目的は、AI 作業の追跡可能性を確保すること。

## 反映先(2026-07-04 実施)

- `works/development/strong/development_policy.md` — 「このファイルの目的 — AI 作業の見える化・追える化」節を追加
- `works/development/strong/development_workflow.md` — 「段階分離の目的」節を追加
- `docs/conversion/migration_map.md` — `docs/concept/ai_driven_development.md` の行と strong 統合サマリに観点を追記
- `core/` は変更していない
