# 移行注記(このファイルはキット原文ではありません)

> 統合注記(2026-07-12): 本文中の `docs/conversion/migration_map.md` は
> `works/development/weak/2026-07-04_migration-map.md`(凍結記録)を、
> `decisions/2026-07-04_starter-kit-migration.md`(旧リポジトリのトップレベル decisions/)は
> `works/development/weak/decisions/2026-07-04_starter-kit-migration.md`(凍結記録)を指す。

このディレクトリは、旧「AI駆動開発スターターキット」を原文のまま保存したものです。参照して学ぶための example であり、本リポジトリの正規の context ではありません。AI 作業者が従うルールは `works/development/strong/` にあります。

- 取り込み元: 旧 context-ai-development-kit の `source_materials/ai-driven-dev-starter-kit.zip`(2026-07-04)。この zip 自体は `context-ai-work-kit` へ移植していない
- 移行判断: `docs/conversion/migration_map.md`
- 決定記録: `decisions/2026-07-04_starter-kit-migration.md`

## examples/ai-driven-dev-starter-kit/AGENTS.md について

このディレクトリの `AGENTS.md` は、旧スターターキットの構成をそのまま保存したものです。

- 旧「AI駆動開発スターターキット」を原文のまま保存した参考資産であり、現行 `context-ai-work-kit` のルールの
  正本ではありません。`context-ai-work-kit` の AI 作業者向け主入口はルート `AGENTS.md` です
  (`CLAUDE.md` はそこへの最小ポインタ、`README.md` はリポジトリの目的・思想・構成の説明。2026-07-12
  コミット5で追加。決定記録: `decisions/2026-07-12_agents-entry-point-adoption.md`)。
- `examples/ai-driven-dev-starter-kit/` 配下を調査・変更する作業でも、この `AGENTS.md` の内容は
  旧キットの構成や意図を理解するための参考 context として扱います。内容がルート `AGENTS.md`・`core/`・
  現在の `works/development/strong/` と矛盾する場合は、現行のルート・core・works 側を優先します。
- 本体は変更していません。

## 原文一式から除外したもの

| 除外ファイル | 理由 |
|---|---|
| `CLAUDE.md` | 破棄(本リポジトリのポインタ構造が同役割) |
| `.gitignore` | 破棄(リポジトリ管理の実装詳細) |

このため、キット内の文書からこれらへの参照はリンク切れになります。

## 2026-07-04 時点で除外されていたが、その後に一式へ加わったもの

| ファイル | 経緯 |
|---|---|
| `prompts/review_prompt_integrity.md` | 2026-07-04 の移行時点では未決だったが、同日中に条件付き採用(決定記録: `works/development/weak/decisions/2026-07-04_context-integrity-review-adoption.md`)。参考資料として本ディレクトリに原文保存済み。この表の「除外」記載は当時のまま更新されておらず陳腐化していたため、統合時に修正した |
| `tools/`(`quality_run.py`、`quality_report.py`) | 採否は引き続き未決(`inbox/2026-07-04_quality-evidence-tooling.md`)。2026-07-12 の統合コミット4で、参考資産として本ディレクトリに配置した |

## weak へ移行した文書について

次の 4 文書は原文をここに残したまま、要点を `works/development/weak/` の日付付きメモとしても整理しています。

- `docs/concept/ai_driven_development.md`
- `docs/how_to_use_prompts.md`
- `docs/prompt_design_notes.md`
- `docs/context/README.md`(本リポジトリの `works/<業務名>/weak/` の先祖にあたる思想)

このファイル自体は 2026-07-04 の移行時に追加した注記であり、旧スターターキットの原文には含まれません。2026-07-04 時点の examples スナップショット(このファイルを含む状態)と比較した場合の差分は、2026-07-12 の統合時に加えた冒頭の統合注記・AGENTS.md に関する節・上記2つの表の更新と、zip 原本から復元した `tools/` 2ファイルの追加のみです。`prompts/review_prompt_integrity.md` は 2026-07-04 時点で既に一式に含まれており、今回内容を変更していません。
