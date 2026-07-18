# shared/weak — 複数の業務から参照する弱いコンテキスト

このディレクトリは、特定の業務(`works/<業務名>/`)に属さない弱いコンテキストの
置き場です。中心になるのは、AIとの会話原文(source)と、そこへ戻るための
context hook です。

AIとの会話は、note 記事のためだけに生まれるわけではありません。同じ会話が、
note 記事の材料、X 投稿の材料、システム改善案、開発作業の参考情報、別の業務の
判断材料、新しい企画の出発点など、複数の用途で後から使われる可能性があります。
そのため、まだ用途が一つに決まっていない会話原文は、特定の業務の weak へ
閉じ込めず、ここで扱います。

## 構成

```
shared/weak/
  sources/   # 会話原文(source)。公開可能と人間が確認したものだけを置く
  hooks/     # source へ戻るための context hook。同上
```

個人的な実データ(公開確認前の会話原文・hook)は、ここではなく
`_local/shared/weak/` に置きます(→ 下の「非公開データの置き場」)。
公開可能なサンプルは `examples/shared_weak/` にあり、テンプレートを
コピーして自分でも試せます。

## source の扱い

source は原文を保持するものです。

- 原文を短い要約へ置き換えない。元の文脈を失わせない
- 将来の用途を一つに確定しない。note 用・開発用・X 用などの用途別フォルダへ分けない
- source そのものを決定事項として扱わない(弱いコンテキストとして読む)
- 出所や取得日時など、事実としての来歴(provenance)は保持する
- source を `shared/weak/sources/` や `examples/` に置く(=公開する)場合は、
  必ず人間が公開可能性を確認する

source から最低限分かるようにする項目: id / source_type / captured(取得日) /
provenance(出所) / original content(原文)。項目は増やしすぎず、手作業で
1件作れる簡単さを優先します。形式は
[examples/shared_weak/templates/source-template.md](../../examples/shared_weak/templates/source-template.md)
を参照してください。

## hook の扱い

hook は、原文を探し、思い出し、必要なときに戻るための弱い手掛かりです。
扱い方のルールは `core/04_context_hooks.md`(強いコンテキスト)に従います。
特に:

- 必ず source への参照を持つ。source の代替・完全な要約にしない
- 決定事項として扱わない。hook だけを根拠に結論を出さない。必要なら source へ戻る
- 同じ source に、異なる観点の複数の hook を付けてよい
- topic や labels は確定分類ではなく、検索の手掛かりとして扱う
- hook を読んだ AI が、原文にない内容を補完しない

形式は
[examples/shared_weak/templates/hook-template.md](../../examples/shared_weak/templates/hook-template.md)
を参照してください。

## 「要約しない」の考え方

「要約しない」とは、文章を短くしないことだけではありません。保存時点で
「これは note 記事用」「これは開発用」と将来の用途を一つに決めすぎないことも
含みます。用途は、後から hook を通じて業務側が発見します。

ただし、取得元・日時・source_type などの来歴情報まで消す必要はありません。
**用途を確定する分類**(しない)と、**出所を記録するメタデータ**(残す)を
区別してください。

## works/<業務名>/weak/ との役割分担

各業務の weak(例: `works/note_article/weak/`)は今までどおり使います。
そこには、その業務に属する情報を置きます: 人間が採用・却下・保留した判断、
業務固有の背景、採用済みの材料、方針の検討、分析結果、業務固有ルールの
更新候補、作業中メモなど。

一方、まだ用途が決まっていない会話原文は共通 source として扱います。
概念的な流れ:

```
AIとの会話原文
    ↓ 共通 source として保存(_local/ または、公開確認後に shared/weak/)
    ↓ 複数の hook を作成
    ↓ 業務(works/<業務名>)が必要に応じて hook から発見
    ↓ hook から原文へ戻る
    ↓ 人間がその業務で採用するか判断
    ↓ 採用後の判断・企画は works/<業務名>/weak/ へ記録
```

## 非公開データの置き場(_local/)

実際の個人的な会話原文・hook は、リポジトリ直下の `_local/shared/weak/` に
置きます。`_local/` 全体が `.gitignore` で追跡対象外になっており、
`git status` にも現れません(注意運用ではなく機構で防ぐ)。

`_local/` は追跡されないため、clone 直後には存在しません。使い始めるときに
自分で作成します:

```
mkdir -p _local/shared/weak/sources _local/shared/weak/hooks
```

`.gitignore` に `!_local/...` のような否定パターンを追加して一部を追跡対象に
戻すことはしないでください(非公開データが追跡される構造を作らないため)。
`_local/` 内のファイルを公開したくなった場合は、人間が公開可能性を確認した
うえで `shared/weak/` または `examples/shared_weak/` へコピーします。

## 公開サンプル

[examples/shared_weak/](../../examples/shared_weak/README.md) に、架空の会話を
使った公開サンプルがあります。1つの source に複数の hook が付いており、
hook から source へ戻る動きと、テンプレートをコピーして自分で1件試す手順を
確認できます。
