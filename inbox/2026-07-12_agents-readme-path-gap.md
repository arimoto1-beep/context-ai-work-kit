# 更新候補: AGENTS.md の読み順が前提とする README が works/note_article に存在しない

- **処理済み: 採用・案A(2026-07-13)。works/note_article/README.md と strong/README.md を新規作成。判断記録: `works/note_article/weak/decisions/2026-07-13_readme_addition.md`。削除は人間が行う**
- 種類: 矛盾
- 対象: works/note_article/(README.md・strong/README.md の新規)または AGENTS.md
- きっかけ: 統合コミット6の works/development 限定整合性レビュー(観点3: ポインタの導線)。AGENTS.md の読み順ステップ3「各 works/<業務名>/README.md を読む」・ステップ4「各 works/<業務名>/strong/README.md を読み」を works/note_article に適用すると、両ファイルとも存在せず到達できない(note_article は works/_template 導入前に作られた構成のため)。works/development 側は両方存在し、手順どおり到達できる。

## 提案

どちらかを人間が選ぶ。

- 案A: works/note_article/ に README.md と strong/README.md を追加する(works/_template・works/development の最小 README を参考に)。note_article への変更であり、統合作業の「note_article は変更しない」方針の範囲外のため、統合とは別の作業として判断する
- 案B: AGENTS.md のステップ3・4を「README.md がある場合は読む。ない場合は strong/ 配下を直接すべて読む」のように緩める(入口ファイルの変更なので人間の承認を経る)

## 放置した場合

note_article の作業を AGENTS.md の手順どおりに始めた AI 作業者が、存在しない README を探して止まるか、手順を自己解釈して進める。入口の手順と実体の不一致が、development 以外の最初の業務適用で露呈する。
