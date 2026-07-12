# 言語方針

> 凍結記録(2026-07-12 統合): これは旧 context-ai-development-kit から移した凍結記録であり、現行 context-ai-work-kit のルールとして直接従う文書ではない。
> 原文の取得元: 旧 context-ai-development-kit の `docs/conversion/language_policy.md`。
> 本文は原文を維持している(2026-07-12 統合によるパス変更・書き換えは行っていない)。
> 本文が前提とする「core/ は英語(upstream 準拠)」は、統合先(正本の `core/` が日本語)では成立しない。

このリポジトリの文書の言語は次のとおりです。

| 対象 | 言語 | 理由 |
|---|---|---|
| `core/` | 英語 | upstream `context-ai-work-kit` の experimental copy であり、upstream に合わせて維持する |
| `core/` 以外すべて(`works/`、`docs/`、`inbox/`、`decisions/`、`AGENTS.md`、`CLAUDE.md` など) | 日本語 | このリポジトリの運用言語 |

## 補足

- `docs/conversion/core_feedback.md` の記録は日本語で書きます。upstream へ実際に提案する段階で、必要に応じて英語化します。
- `inbox/` の更新候補は日本語で書きます。書式の項目名(Type、Target、Trigger など)は `core/03_update_protocol.md` の形式に合わせて英語のまま使います。
- `core/` への変更はこのリポジトリでは行わないため、core の言語をこちらで変えることはありません。

## 経緯

- 2026-07-04: 他モデル運用可否レビューで、この方針が口頭指示のみで文書化されていないことが判明(inbox 候補 `2026-07-04_language-policy.md`)。人間が採用を決定し、本ファイルとして文書化した。候補は README への追記を提案していたが、人間の指示により `docs/conversion/` 配下の独立ファイルとした。決定記録: `decisions/2026-07-04_language-policy.md`
