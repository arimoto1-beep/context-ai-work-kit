# works/development — 開発業務の context

このディレクトリは、ソフトウェア開発という仕事に固有の context を置く場所です。

`core/` が定義するのは「AI 作業者が context をどう読み、境界をどう守り、どう安全に止まり、どう更新候補を返すか」という汎用プロトコルだけです。開発業務における正解、判断基準、作業手順はすべてここに置きます。

本文中の `core/`・`inbox/` などのパスは、リポジトリルートを基準とした表記です。

## 構成

```
works/development/
  strong/       # 開発業務で AI 作業者が原則として従うべき context。
                # 従えない場合は、無視するのではなく停止して報告する。
  weak/         # 参考情報。過去判断、実験ログ、却下案、未決事項、背景メモなど。
                # 鮮度と信頼性を確認したうえで参照する。
    decisions/  # 開発固有の判断記録
    hooks/      # context hook(原文への参照入口 → core/04_context_hooks.md)
```

strong と weak の扱いの違いは `core/00_overview.md` の定義に従います。

## AI 作業者の読み方

1. `core/` 配下をすべて読む。
2. `strong/` 配下をすべて読む。読む順序は `strong/README.md` に従う。
3. `weak/` は必要になったときに検索して参照する。毎回全部読む必要はない。
   weak 内の context hook は `core/04_context_hooks.md` のルールで扱う。

## このディレクトリに置かないもの

- 汎用的な作業原則 — それは `core/01_principles.md` の役割です。ここに別の汎用 principles を作らないでください。
- 開発以外の仕事にも通用しそうなルール — `core/` へ直接追加せず、`inbox/` に更新候補として返します(`core/03_update_protocol.md` 参照)。採否は人間が判断します。
- strong への変更提案 — `inbox/` に更新候補として置きます(同上)。

`strong/` の内容は「core の原則を開発業務にどう適用するか」の具体化であり、core の代替や再定義ではありません。
