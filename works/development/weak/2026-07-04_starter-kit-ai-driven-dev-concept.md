# 旧スターターキットの AI 駆動開発コンセプト(背景)

> 統合注記(2026-07-12): 旧 context-ai-development-kit の `works/development/weak/` から原文のまま移植。
> 本文中の `docs/conversion/migration_map.md` は `works/development/weak/2026-07-04_migration-map.md`(凍結記録・コミット4で配置予定)を指す。
> 本文中の `decisions/2026-07-04_starter-kit-migration.md`(旧リポジトリのトップレベル decisions/)は `works/development/weak/decisions/2026-07-04_starter-kit-migration.md`(凍結記録)を指す。

- 日付: 2026-07-04(旧 AI駆動開発スターターキットからの移行時に作成)
- 出典: `docs/concept/ai_driven_development.md`(原文: `examples/ai-driven-dev-starter-kit/docs/concept/ai_driven_development.md`)
- 位置づけ: weak(背景情報)。従う対象ではない。現行ルールは `works/development/strong/` が正。

## 要点

旧スターターキットが重視した AI 駆動開発の考え方。本リポジトリの開発 strong context(development_policy.md、development_workflow.md)の why の源泉にあたる。

- AI にすべてを丸投げせず、人間が「理解できる・レビューできる・引き継げる・最終的に責任を持てる」形を保つ。
- 実装前に、仕様・関数設計・呼び出し関係・テスト観点・レビュー観点を整理する。目的は AI に任せる範囲を広げることではなく、AI が迷わない状態と人間が確認できる状態を作ること。
- 開発工程を大きく変えず、既存の工程(仕様 → 設計 → テスト観点 → 実装 → レビュー)に AI を組み込む。何を根拠に実装したか、どこまで確認済みか、誰が責任を持つかを説明できる状態を残す。
- 大きな範囲を一気に実装させず、人間がレビューできる小さな機能単位に分割する。
- docs / src / tests を機能単位で対応させ、「この仕様に対してこの実装があり、このテストで確認している」を追えるようにする。

## strong への反映状況

2026-07-04 の移行で、上記の規範部分は `development_policy.md`(いきなり実装しない、レビュー可能な単位、仕様にない機能を追加しない)と `development_workflow.md`(段階、成果物の対応関係)に統合済み。この文書自体は思想の説明であり、ルールとしては扱わない。

移行判断: `docs/conversion/migration_map.md`、決定記録: `decisions/2026-07-04_starter-kit-migration.md`
