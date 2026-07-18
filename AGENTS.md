# AI 作業者へ

このリポジトリで作業するときは、次の順に読んでください。

1. `core/` 配下をすべて読む(業務によらない作業プロトコル)。
2. 作業対象となる業務を1つ以上特定する。業務ごとの context は `works/<業務名>/` にあります
   (例: `works/development/` はソフトウェア開発、`works/note_article/` は note 記事作成)。
3. 各 `works/<業務名>/README.md` を読む。
4. 各 `works/<業務名>/strong/README.md` を読み、指示された順序で `strong/` 一式を読む。
   ここが、その業務で AI が原則として従う正本です。
5. `works/<業務名>/weak/` は必要になったときだけ検索・参照します。
   毎回全部読む必要はありません。業務をまたぐ会話原文(source)とその hook は
   `shared/weak/` にあり、同じく必要になったときだけ参照します
   (→ `shared/weak/README.md`)。
6. `core/` または `works/*/strong/` の変更が必要だと考えた場合、直接変更せず
   `inbox/` へ更新候補を返します(`core/03_update_protocol.md` 参照)。

## このファイルの役割

このファイルは AI 作業者向けの主入口です。業務固有のルール(仕様作成・設計・レビュー・GO/条件付きGO/STOP 判定など)は
ここに書きません。対象業務の `works/<業務名>/strong/` を参照してください。

## examples/ について

`examples/ai-driven-dev-starter-kit/AGENTS.md` は、旧「AI駆動開発スターターキット」を
原文のまま保存した参考資産であり、現行 `context-ai-work-kit` のルールの正本ではありません。
`examples/ai-driven-dev-starter-kit/` 配下を調査・変更する作業でも、その内容は旧キットの構成や
意図を理解するための参考 context として扱います。内容がこのファイル(ルート `AGENTS.md`)・`core/`・
現在の `works/development/strong/` と矛盾する場合は、現行のルート・core・works 側を優先します。
