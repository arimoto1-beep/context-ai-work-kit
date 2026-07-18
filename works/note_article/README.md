# works/note_article — note記事作成の context

このディレクトリは、note 記事作成という業務に固有の context を置く場所です。

`core/` が定義するのは「AI 作業者が context をどう読み、境界をどう守り、どう安全に止まり、
どう更新候補を返すか」という汎用プロトコルだけです。この業務における判断基準、禁止事項、
進め方、承認境界はすべてここに置きます。

## 構成

```
works/note_article/
  strong/               # この業務で AI が原則として従う context
    criteria.md         #   判断基準・合格条件
    prohibited.md       #   禁止事項
    workflow.md         #   進め方と成果物の置き場
    boundaries.md       #   承認境界(core/02 のカテゴリの具体値)
  weak/                 # 参考情報。鮮度と信頼性を確認したうえで参照する
    decisions/          #   業務固有の判断記録
    notes/              #   ネタ帳・調査メモ
    open_questions.md   #   未決事項
  drafts/               # 成果物(本文ドラフト・付属物)の置き場
                        #   (→ strong/workflow.md「成果物の置き場」)
```

この業務は `works/_template` 導入前に作られた構成のため、`weak/hooks/` はありません。
context hook が必要になったときに `core/04_context_hooks.md` に従って追加します。

## AI 作業者の読み方

1. `core/` 配下をすべて読む。
2. `strong/` 配下をすべて読む。読む順序は `strong/README.md` に従う。
3. `weak/` は必要になったときに検索して参照する。毎回全部読む必要はない。
4. 成果物は `drafts/` に置く(`strong/workflow.md` 参照)。

## 共通weak(shared/weak/)の参照

まだ用途が決まっていない AI との会話原文は、この業務の weak/ ではなく
共通 source(`shared/weak/` および非公開の `_local/shared/weak/`)にあります
(→ `shared/weak/README.md`)。

- 記事候補を探すとき、必要に応じて共通 hook を確認してよい
- 関係しそうな hook を見つけたら、hook が参照する元の source(原文)へ戻る
- hook だけを読んで記事内容を確定しない(→ `core/04_context_hooks.md`)
- source に存在しない内容を補って記事化しない
- すべての会話を自動的に記事候補として扱わない。記事候補として採用するかは
  人間が判断する
- 採用された後の企画・判断は、この業務の weak/(`decisions/`・`notes/`)へ記録する

## このディレクトリに置かないもの

- 汎用的な作業原則 — それは `core/` の役割です。
- strong への変更提案 — `inbox/` に更新候補として置きます(`core/03_update_protocol.md` 参照)。
  採否は人間が判断します。
