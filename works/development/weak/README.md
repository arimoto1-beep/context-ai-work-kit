# works/development/weak — 開発業務の weak context

このディレクトリは、開発業務における参考情報の置き場所です。

weak context の扱いは `core/00_overview.md` の定義に従います。

- AI 作業者は判断材料として参照してよい。ただし鮮度と信頼性を確認する。
- weak context だけを根拠に不可逆な判断をしない。
- 古い weak context が現在の strong context と矛盾する場合は、strong context が優先される。
- 毎回のタスク開始時に全部読む必要はない。必要になったときに検索して参照する。

本文中の `core/`・`inbox/` などのパスは、リポジトリルートを基準とした表記です。

## ここに置くもの

- 過去の判断記録: `decisions/YYYY-MM-DD_短い名前.md`(`core/03_update_protocol.md` の判断記録ルールに従う)
- 却下された更新候補とその理由
- 未決事項の一覧(必要な場合は `open_questions.md` として作成)
- 実験ログ、検証メモ
- 背景説明、経緯メモ
- context hook: `hooks/`(扱い方は `core/04_context_hooks.md` に従う)
- 旧 context-ai-development-kit からの凍結記録(移行履歴。現行ルールではない)

## ここに置かないもの

- AI 作業者が従うべきルール — それは `../strong/` に置き、変更は更新候補として `inbox/` を経由する

## 書き方のルール

- ファイルには日付を残します。AI 作業者が鮮度を判断できるようにするためです(`core/00_overview.md` の「人間がやること」参照)。
- 相対的な日付表現(「先週」「来月」)ではなく絶対日付で書きます。
- 内容が strong context と矛盾するようになった古いファイルは、削除するのではなく、古くなった旨を冒頭に注記して残します。経緯自体が参考情報になるためです。
