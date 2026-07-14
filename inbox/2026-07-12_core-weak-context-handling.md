# 更新候補: weak context の「確認トリガー運用」「横断探索が通常作業を妨げる場合の扱い」を core/00 へ追加するか

- 種類: 不足
- 対象: core/00_overview.md
- きっかけ: context-ai-development-kit 統合作業。旧リポジトリの凍結記録(FB-005)が、旧 AI駆動開発スターターキットの `docs/context/README.md` と `prompts/review_context.md` に由来する weak context の「扱い方」3点を core 候補として記録していた。うち2点は、現行 core/00_overview.md・core/03_update_protocol.md・core/04_context_hooks.md のいずれとも重複しない差分と判断した。

## 提案

core/00_overview.md の weak context の定義(「弱いコンテキストと強いコンテキストの扱いの差」節)に、次の2点を追加するか判断する。

1. **確認トリガーとしての運用**: weak context は内容を採用するために読むのではなく、strong や成果物とのズレ・矛盾・反映漏れ・未決事項や却下案の混入に「気づく」ために参照する
2. **横断探索が通常作業を妨げる場合の扱い**: weak context の横断的な深掘りによって通常作業の完遂が妨げられる場合、通常作業の中で無制限に探索を続けず、必要に応じて別タスクとして切り出す

FB-005 には3点目「候補出し専任作業ではファイルを一切変更しない」も含まれていたが、これは現行 core/03_update_protocol.md(更新候補の返し方)と core/04_context_hooks.md(hook を答えとして扱わない)に概ね対応済みであり、重複のため今回の提案には含めない。

## 放置した場合

weak context の「読み方」(内容を採用するためではなく確認のために読む、横断探索が通常作業を妨げる場合の切り出し方)が各業務の weak/README.md 等に個別に書かれる状態が続く。development 業務では該当の記述が明示されていない(works/note_article 側も同様)。
