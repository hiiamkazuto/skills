# Issueトラッカー：ローカルMarkdown

このリポジトリのIssueおよび仕様書は `.scratch/` 配下のMarkdownファイルとして管理する。

## 規約

- 1機能につき1ディレクトリ：`.scratch/<feature-slug>/`
- 仕様書は `.scratch/<feature-slug>/spec.md`
- 実装Issueは1チケット1ファイルとし、`.scratch/<feature-slug>/issues/<NN>-<slug>.md` に `01` から連番で置く。1つのファイルに複数チケットをまとめないこと
- コメントや会話履歴はファイル末尾の `## Comments` 見出しの下に追記する

## スキルが「Issueトラッカーに公開する」と指示したとき

`.scratch/<feature-slug>/` 配下に新しいファイルを作成する（必要に応じてディレクトリも作成する）。

## スキルが「該当チケットを取得する」と指示したとき

指定されたパスのファイルを読み込む。通常はユーザーがパスまたはIssue番号を直接渡す。

## Yatagarasu operations

`/yatagarasu` が使用する。**マップ**は1つのファイルであり、各チケットは1つずつの**子ファイル**になる。

- **マップ**：`.scratch/<effort>/map.md`（メモ／これまでの決定／未確定事項の本文を保持）。
- **子チケット**：`.scratch/<effort>/issues/NN-<slug>.md`。`01` から連番を振り、本文に問いを書く。`Type:` 行にチケット種別（`research`/`prototype`/`grilling`/`task`）を記録し、`Status:` 行に `claimed`/`resolved` を記録する。
- **ブロッキング**：上部付近に `Blocked by: NN, NN` 行を書く。列挙されたすべてのファイルが `resolved` になったとき、チケットはアンブロックとなる。
- **フロンティア**：`.scratch/<effort>/issues/` を走査し、オープン・アンブロック・未着手のファイルを探す。番号が最も小さいものを採用する。
- **着手宣言**：作業を始める前に `Status: claimed` を設定して保存する。
- **解決**：`## Answer` 見出しの下に答えを追記し、`Status: resolved` を設定したうえで、`map.md` の「これまでの決定」にコンテキストポインタ（要旨＋リンク）を追記する。
