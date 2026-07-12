# 判断記録: context hook core の導入

- 日付: 2026-07-09
- 決定者: 人間(編集はAIが指示内容の通りに代行)

## 決定内容

AIナビゲーター(このキット)に context hook core の考え方を導入する。

- hook 自体は弱いコンテキスト(原文・過去判断への参照入口)として扱い、
  hook の扱い方ルールは強いコンテキスト(core)に置く
- ファイル名は `core/04_context_hooks.md`(core の番号接頭辞規則に合わせる)
- hook 実体の将来置き場は `works/<業務名>/weak/hooks/` 想定。今回は hook 実ファイル・
  サンプル hook は作らず、最小限の core 導入に留める
- ai_usage / cautions は既存の core / strong / boundaries / update protocol を
  上書きしない。優先順位:
  1. core / strong / boundaries / update protocol
  2. ai_usage / cautions
  3. labels / confidence / source
  4. hook_note
- decision ラベルが付いた hook でも、hook_note だけを決定事項として扱わない
  (過去判断への参照入口として扱い、必要に応じて source を確認する)
- 鮮度と confidence が食い違う場合、AIは優先順位を自己判断せず、
  原文確認または人間判断に返す
- hook 由来の強いコンテキスト更新は、既存の `core/03_update_protocol.md` の
  inbox 形式で候補を返す(hook 用の新しい機構は作らない)

## 反映先

| ファイル | 変更 |
|---|---|
| core/04_context_hooks.md(新規) | context hook の定義・基本項目・読み方ルール・優先順位・更新候補ルール |
| core/00_overview.md | 「AIの作業の流れ」ステップ3に 04 への参照を追記 |
| README.md | ディレクトリ構成に 04 を追記。弱いコンテキストの例に context hook を追加 |

## 今回の対象外(将来合流の前提)

ai-context-hooks リポジトリ全体の移植、validate_hooks / validate_index /
validate_source / validate_all の移植、GitHub Actions 化、labels 許可リストの
厳密チェック、source.ranges の厳密検証、RAG / ベクトル検索、OKF 変換。

## 備考

作業中に見つかった README の `works/_template/` 記載と実体の不整合は、
この作業には含めず `inbox/2026-07-09_readme_template_mismatch.md` として返した。
