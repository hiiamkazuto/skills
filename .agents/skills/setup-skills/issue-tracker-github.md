# Issueトラッカー：GitHub

このリポジトリのIssueおよび仕様書はGitHub Issuesとして管理する。すべての操作に `gh` CLIを使用する。

## 規約

- **Issueを作成する**：`gh issue create --title "..." --body "..."`。複数行の本文にはヒアドキュメントを使う。
- **Issueを読む**：`gh issue view <number> --json number,title,body,labels,comments`。
- **Issue一覧を取得する**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`（適切な `--label` や `--state` フィルタを併用）。
- **Issueを親のサブIssueにする**：`gh issue create --parent <parent> ...`、または作成後に `gh issue edit <parent> --add-sub-issue <child>`（`gh` 2.94+）。古い `gh` の場合は `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`（下記の **ブロッキング** と同様のデータベースIDを使用）。サブIssueが使えない場合は、子Issue本文の先頭に `Part of #<parent>` と書く。
- **ブロッキング**：GitHubの**ネイティブなIssue依存関係**を、UI上でも視認できる正規の表現として使う。エッジの追加は `gh issue create --blocked-by <n>,<n> ...` または `gh issue edit <child> --add-blocked-by <blocker>`（`gh` 2.94+）。古い `gh` の場合は `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`。ここで `<blocker-db-id>` はブロッカーの数値**データベースID**（`gh api repos/<owner>/<repo>/issues/<n> --jq .id`。`#number` や `node_id` ではない）。依存関係機能が使えない場合は、子Issue本文の先頭に `Blocked by: #<n>, #<n>` 行を書く方式へフォールバックする。すべてのブロッカーがクローズされたとき、チケットはアンブロックとなる。
- **オープンなブロッカー数を数える**：`gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`（オープンなブロッカーのみ。0なら着手可能）。`gh issue view <n> --json blockedBy` はクローズ済みブロッカーも含むため、`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'` でフィルタする。
- **Issueにコメントする**：`gh issue comment <number> --body "..."`
- **ラベルの付与・削除**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **クローズする**：まず `gh issue comment <number> --body "..."` で説明を投稿し、次に `gh issue close <number>` を実行する。すでにクローズ済みのIssueでは `gh issue close --comment` はコメントを捨てたうえで終了コード0を返してしまうため。

リポジトリは `git remote -v` から推測する。クローン内で実行すれば `gh` が自動判別する。

## スキルが「Issueトラッカーに公開する」と指示したとき

GitHub Issueを作成する。

## スキルが「該当チケットを取得する」と指示したとき

上記の **Issueを読む** の手順で読み込む。

## Yatagarasu operations

`/yatagarasu` が使用する。**マップ**は単一のIssueであり、**子Issue**が各チケットになる。

- **マップ**：`yatagarasu:map` ラベルが付いた単一のIssueで、メモ／これまでの決定／未確定事項の本文を保持する。`gh issue create --label yatagarasu:map`。
- **子チケット**：GitHubのサブIssueとしてマップに紐づけたIssue（**Issueを親のサブIssueにする**を参照）。サブIssueが無効な場合は、マップ本文のタスクリストに子Issueを追加し、子Issue本文の先頭に `Part of #<map>` と書く。ラベル：`yatagarasu:<type>`（`research`/`prototype`/`grilling`/`task`）。着手宣言されたら主導する開発者へアサインする。
- **ブロッキング**：規約の **ブロッキング** を参照。
- **フロンティアクエリ**：マップのオープンなサブIssueのうち、未アサインかつオープンなブロッカーがないものをマップ順で列挙し、先頭を採用する。`gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`。サブIssueがない場合は、代わりにマップのタスクリストから子Issueを読み取り、アサイニーが付いているものや `Blocked by` 行にオープンなIssueがあるものを除外する。
- **着手宣言**：`gh issue edit <n> --add-assignee @me`（セッション最初の書き込み操作）。
- **解決**：`gh issue comment <n> --body "<answer>"` の後に `gh issue close <n>` を実行し、マップの「これまでの決定」にコンテキストポインタ（要旨＋リンク）を追記する。
