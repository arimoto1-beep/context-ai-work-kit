# 更新候補: boundaries.md の境界カテゴリ名が core/02 の正本名と不一致

- **処理済み: 採用(2026-07-13)。境界一覧1列目の3行を core/02 の正本名へ修正(表の1列目に限定。「strong context」の全体用語統一と core への Drafting vs. Delivery 追補は本件と切り離し、後者は `inbox/2026-07-12_core-drafting-vs-delivery.md` として未決のまま)。判断記録: `works/development/weak/decisions/2026-07-13_premerge-strong-updates.md`。削除は人間が行う**
- 種類: 陳腐化
- 対象: works/development/strong/boundaries.md(境界一覧の1列目)
- きっかけ: 統合コミット6の works/development 限定整合性レビュー(観点5: 命名・用語の一致)。boundaries.md の境界一覧は1列目を「core のカテゴリ」としているが、6行のうち3行が core/02_boundaries.md の正本のカテゴリ名と一致しない。旧英語版 core(experimental copy)のカテゴリ名の訳語が残っているため。

| boundaries.md の表記 | core/02 の正本名 |
|---|---|
| 不可逆な行為 | 不可逆操作 |
| 対人コミュニケーションの送信 | 対人コミュニケーション |
| strong context の変更 | 強いコンテキストの変更 |

## 提案

boundaries.md の3行を core/02 の正本名に揃える。ただし次の2点を含むため、機械的修正とせず人間の判断に返す。

- 「対人コミュニケーションの送信」の「の送信」は、旧英語版 core の「delivery」(作成ではなく送信・公開が境界)というニュアンスに由来し、boundaries.md にインライン化済みの「作成自体は承認境界ではなく、外部への送信・公開・提出の時点で境界に達する」という記述と対応している。Drafting vs. Delivery を core/02 へ追補する更新候補(統合コミット7で提出予定)の採否と合わせて判断するのがよい
- 「strong context の変更」→「強いコンテキストの変更」は、works/development の文書全体が「strong context」という用語を使っているため、この行だけ直すか、用語統一の問題として扱うかを決める必要がある

## 放置した場合

AI 作業者が core/02 と boundaries.md を突き合わせるたびに、表記の異なるカテゴリ名が同じものを指すかを自前で判断することになる。整合性レビューを実施するたびに同じ不一致が検出され続ける。
