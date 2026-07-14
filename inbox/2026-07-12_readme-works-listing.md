# 更新候補: ルート README のディレクトリ構成に works/note_article が載っていない

- **処理済み: 採用・案A(2026-07-13)。README.md の works/ 配下に note_article/ の1行を追加。判断記録: `decisions/2026-07-13_onboarding-entry-fixes.md`。削除は人間が行う**
- 種類: 陳腐化
- 対象: README.md(ディレクトリ構成のコードブロック)
- きっかけ: 統合コミット6の works/development 限定整合性レビュー(観点4: README の整合)。コミット5で works/ 配下に development/ の行を追加した結果、実在する業務のうち development だけが記載され、note_article が記載されていない状態になった(統合前は _template のみ記載で、実業務はどれも個別記載されていなかったため不一致ではなかった)。

## 提案

どちらかを人間が選ぶ。

- 案A: works/ 配下に `note_article/` の1行を追加する(例: 「業務例: note記事作成」)
- 案B: 業務ディレクトリを個別列挙しない方針とし、development/ の行を「(業務ごとに1ディレクトリ。例: development、note_article)」のような包括表現に変える

README は入口ファイルであり、変更は人間の承認を経る(decisions/2026-07-12_agents-entry-point-adoption.md の「今後入口を変更するときの承認境界」)。

## 放置した場合

README のディレクトリ構成と実体の不一致が残り、統合後の確認項目「README の構成と実体が一致している」を満たさない。業務が増えるたびに同じ問題が再発する(案Bはこの再発も防ぐ)。
