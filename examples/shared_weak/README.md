# examples/shared_weak — 共通 source と hook の公開サンプル

`shared/weak/` の仕組み(会話原文を特定の業務へ閉じ込めず、hook から原文へ
戻る)を、Markdown ファイルだけで試せる公開サンプルです。会話は公開用に
作成した架空のもので、実在の会話ではありません。

このディレクトリは参考資産であり、従う context ではありません。
ルールの正本は `shared/weak/README.md` と `core/04_context_hooks.md` です。

## 構成

```
examples/shared_weak/
  sources/
    conversation-example.md   # 架空の会話原文(source)1件
  hooks/
    hook-example-01.md        # 同じ source を参照する hook(観点1)
    hook-example-02.md        # 同上(観点2)
    hook-example-03.md        # 同上(観点3)
  templates/
    source-template.md        # 自分の source を作るためのテンプレート
    hook-template.md          # 自分の hook を作るためのテンプレート
```

## このサンプルで確認できること

- 1つの会話原文が source として保存されている(短い要約に置き換えていない)
- 同じ source を参照する hook が3つあり、それぞれ観点が違う
  (Skills で十分かという疑問 / 原文の置き場への違和感 / 要約と用途固定の関係)
- 各 hook の `source:` 欄から原文へ戻れる
- hook は labels(not_decision, concern など)と cautions を持ち、
  hook だけでは最終判断できないことが分かる
- 同じ source が、記事・開発・設計など複数の仕事の入口になりうることが分かる

## 読む手順

1. [sources/conversation-example.md](sources/conversation-example.md) を開き、
   原文がそのまま保存されていることを確認する
2. [hooks/hook-example-01.md](hooks/hook-example-01.md) を開き、`source:` の
   リンクから原文へ戻れることを確認する
3. [hooks/hook-example-02.md](hooks/hook-example-02.md) と
   [hooks/hook-example-03.md](hooks/hook-example-03.md) も開き、3つの hook が
   同じ `src-example-01` を参照しながら、topic と hook_note が異なることを確認する
4. 各 hook の labels と cautions を読み、「hook だけを根拠に結論を出さない」
   構造になっていることを確認する

## 自分で1件試す(最小実験)

自動化ツール・外部サービス・API は不要です。テンプレートをコピーして
編集するだけで試せます。

**個人的な内容は `_local/shared/weak/` に置いてください。** `_local/` は
`.gitignore` により Git の追跡対象外です(初回は自分で作成します)。
`examples/` や `shared/weak/` など追跡される場所へ置くのは、人間が公開可能性を
確認したものだけにしてください。

```
mkdir -p _local/shared/weak/sources _local/shared/weak/hooks
```

手順:

1. 自分の AI との会話を1件選ぶ
2. `templates/source-template.md` を `_local/shared/weak/sources/` へコピーし、
   原文をそのまま貼って source として保存する(要約しない。来歴の項目は埋める)
3. `templates/hook-template.md` を `_local/shared/weak/hooks/` へコピーし、
   原文を思い出すための hook を1件作る(`source:` に source への相対パスと id を書く)
4. hook の `source:` を頼りに原文ファイルを開き、戻れることを確認する
5. 同じ原文を読み直し、別の使い道(別の観点)を1つ見つける
6. その観点で、同じ source を参照する2件目の hook を追加する

2件目の hook が1件目と違う topic を持ち、どちらからも同じ原文へ戻れれば、
最小実験は完了です。

## 注意

- hook だけを読んで判断しない。必要なときは必ず source の原文へ戻る
- source・hook は弱いコンテキスト。決定事項として扱わない
- 実在する個人的な会話を、公開される場所へ確認なしに置かない
