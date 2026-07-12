# 04 context hook の扱い方

context hook は、原文・会話ログ・議事録・過去判断・却下案・未決事項・懸念・弱い兆しへ
戻るための**入口**である。答えそのものではない。AIは hook を決定事項や仕様として
直接採用しない。

## 位置づけ

- **hook 自体**は弱いコンテキスト。業務固有の hook は `works/<業務名>/weak/hooks/` に
  置く想定(現時点ではルールのみ導入し、実ファイルは置いていない)
- **hook の扱い方(このファイル)**は強いコンテキスト。AIはこれに従う

## 基本項目

| 項目 | 意味 |
|---|---|
| id | hook を一意に識別するID |
| topic | hook が扱う話題 |
| labels | 話題の性質(例: decision, not_decision, pending, concern, out_of_scope, future_revisit, customer_confirmation, risk) |
| confidence | 確からしさの目安(high / medium / low) |
| source | 原文・過去ログへの参照 |
| hook_note | 原文へ戻るための最小注釈。長い要約ではない |
| ai_usage | AIがその hook をどう扱うべきかの指示 |
| cautions | 誤用しやすい点 |

## 読み方ルール

- hook を答えとして扱わず、原文・過去文脈への入口として扱う
- hook_note だけで判断を完結させない
- labels を見て、決定・未決・懸念・対象外・将来要望を区別する。特に
  not_decision / pending / concern / out_of_scope / future_revisit の hook を
  決定事項として扱わない
- **decision ラベルが付いた hook であっても、hook_note だけを決定事項として扱わない。**
  decision ラベルは過去判断への参照入口を示すものであり、必要に応じて source の
  判断記録または原文を確認する
- confidence が low の内容は断定しない。必要に応じて原文確認を促す
- ai_usage に従い、cautions を必ず守る
  (例: 「対象外」を「不要」と解釈しない。「懸念」を「方針」として扱わない。
  「将来要望の可能性」を「対応予定」と扱わない)
- source がある場合、必要に応じて原文確認を促す。source が壊れている、または
  確認できない hook は強い根拠として扱わない

## 優先順位

ai_usage / cautions は hook の扱い方を補助する情報である。ただし、既存の
core / strong / boundaries / update protocol を上書きしてはいけない。
矛盾したときは次の順で扱う:

1. core / strong / boundaries / update protocol
2. context hook の ai_usage / cautions
3. labels / confidence / source
4. hook_note

hook が強いコンテキストと食い違う場合、hook 側を根拠に動かず、必要なら
更新候補として返す(→ `03_update_protocol.md`)。

## 鮮度と confidence が食い違うとき

hook 同士、または hook と他の弱いコンテキストの間で、鮮度と confidence の示す向きが
食い違う場合(例: 新しいが low の hook と、古いが high の hook)、AIは優先順位を
自己判断しない。source の原文確認を促すか、人間判断に返す。

## 強いコンテキスト更新候補

- hook だけを根拠に core / strong を更新しない
- 強いコンテキストに反映すべき内容を hook から見つけたら、`inbox/` に更新候補として
  返す(形式は `03_update_protocol.md`。hook 用の新しい機構は作らない)
- 候補の採用・却下・保留は常に人間が決める

## 拡張の前提

このファイルは最小の core 導入である。validator・index・source range 検証・
RAG・OKF 変換は前提にしない。将来 ai-context-hooks と合流する場合は、
項目の追加で拡張する(既存項目の意味を変えない)。
