# 判断記録: 判断記録の置き場ルールの採用(inbox/2026-07-02_core_decisions_location.md)

- 日付: 2026-07-02
- 決定者: 人間(編集はAIが指示内容の通りに代行)

## 決定内容

候補の案A(core/decisions/)を修正して採用。ルート直下に `decisions/` を新設する。

- `decisions/`: キット全体・core・リポジトリ運用に関する判断記録の置き場
- `works/<業務名>/weak/decisions/`: その業務固有の判断記録の置き場
- `core/` は作業プロトコル本体に集中させ、判断記録は置かない

## 反映先

| ファイル | 変更 |
|---|---|
| decisions/(新設) | このファイルと、移動してきた scribe_rule_adoption を配置 |
| core/03_update_protocol.md | 「判断記録の置き場」節を追記。代行条件と却下の記載も置き場ルールに合わせて修正 |
| core/01_principles.md | 原則5の外形検証の承認記録の参照先に decisions/ を追加(整合のため。要否確認) |
| README.md | ディレクトリ構成に decisions/ を1行追記 |
| works/note_article/weak/decisions/2026-07-02_scribe_rule_adoption.md | core レベルの記録のため decisions/ へ移動 |

業務固有の判断記録3件(emoji_title、first_article_decisions、inbox_processing)は
works/note_article/weak/decisions/ に残した。
