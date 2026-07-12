# 旧スターターキットのプロンプト運用ノウハウ(背景)

> 統合注記(2026-07-12): 旧 context-ai-development-kit の `works/development/weak/` から原文のまま移植。
> 本文中の `docs/conversion/migration_map.md` は `works/development/weak/2026-07-04_migration-map.md`(凍結記録・コミット4で配置予定)を指す。
> 本文中の `decisions/2026-07-04_starter-kit-migration.md`(旧リポジトリのトップレベル decisions/)は `works/development/weak/decisions/2026-07-04_starter-kit-migration.md`(凍結記録)を指す。

- 日付: 2026-07-04(旧 AI駆動開発スターターキットからの移行時に作成)
- 出典: `docs/how_to_use_prompts.md`(原文: `examples/ai-driven-dev-starter-kit/docs/how_to_use_prompts.md`)
- 位置づけ: weak(運用ノウハウ)。従う対象ではない。

## 要点

旧キットで確立していた、固定プロンプトとチャット指示の運用方法。

- 共通の作業ルール(変更してよい範囲、段階分離、記録先など)は固定の文書(`prompts/*.md`)に置き、利用時に直接編集しない。
- チャットでは、参照するプロンプトのパスと、今回固有の情報(対象名、対象フォルダ、作りたいもの、今回やらないこと、補足条件)だけを渡す。毎回すべてのルールを書き直さない。
- 仕様判断に関わること(入力・出力・エラーの扱い、対象外、skip したテストの成否判定など)は、固定プロンプトに任せず人間がチャットで明示する。

## 本リポジトリとの関係

「共通ルールは文書に固定し、毎回変わる情報だけを渡す」という分担は、本リポジトリの strong / weak 構造(ルールは strong、作業固有の指示は依頼時に渡す)と同じ発想。プロンプト一式は `examples/ai-driven-dev-starter-kit/prompts/` に原文保存されている。

移行判断: `docs/conversion/migration_map.md`、決定記録: `decisions/2026-07-04_starter-kit-migration.md`
