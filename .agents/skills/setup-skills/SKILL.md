---
name: setup-skills
description: "このリポジトリにエンジニアリング用スキル群を設定する。Issueトラッカーとドメインドキュメント構成をセットアップする。他のエンジニアリング用スキルを初めて使う前に1回実行する。"
disable-model-invocation: true
---

# スキルセットアップ

エンジニアリング用スキル群が前提とするリポジトリ単位の設定をスキャフォールドする：

- **Issueトラッカー**：Issueの置き場所（デフォルトはGitHub。ローカルMarkdownも標準サポート）
- **ドメインドキュメント**：`GLOSSARY.md` とADRの配置場所、およびそれらを読む際の利用ルール

これは決定論的なスクリプトではなくプロンプト駆動のスキルである。探索し、見つけた内容を提示し、ユーザーと確認してから書き込むこと。

## プロセス

### 1. 探索する

現在のリポジトリを見て初期状態を把握する。存在するものはすべて読み、推測で決めつけない：

- `git remote -v` と `.git/config`：GitHubリポジトリか？どのリポジトリか？
- リポジトリルートの `AGENTS.md` と `CLAUDE.md`：どちらが存在するか？すでに `## Agent skills` セクションがあるか？
- リポジトリルートの `GLOSSARY.md` と `GLOSSARY-MAP.md`、および旧名称の `CONTEXT.md` / `CONTEXT-MAP.md`。旧ファイルが存在する場合は `git mv` で `GLOSSARY` 名へリネームし、`docs/agents/domain.md` 内の名称も書き換えることを提案する。
- `docs/adr/` および `src/*/docs/adr/` ディレクトリ
- `docs/agents/`：このスキルの以前の出力がすでに存在するか？
- `.scratch/`：ローカルMarkdownのIssueトラッカー規約がすでに使われている兆候
- DDDの意味での [境界づけられたコンテキスト](https://martinfowler.com/bliki/BoundedContext.html)。ほとんどすべてのリポジトリは1つだけ持つ。

### 2. 発見内容を提示して質問する

何が存在して何が不足しているかを要約する。その後、セクションを順番に進める。1セクションにつき1回答を得てから次へ進む。

ユーザーがひとことで承諾できるよう、各セクションの先頭に推奨回答を置く。選択肢が本当に分岐する場合にのみ1行の説明を添え、探索で結論が出ているセクションは丸ごとスキップする（境界づけられたコンテキストが1つだけならセクションB）。

**セクションA：Issueトラッカー**

> 説明：「Issueトラッカー」とはこのリポジトリでIssueを管理する場所です。`yatagarasu`、`to-spec`、`to-tickets` といったスキルがここを読み書きします。`gh issue create` を呼ぶのか、`.scratch/` 配下にMarkdownファイルを書くのか、あるいは別のワークフローに従うのかを伝える必要があります。このリポジトリで実際に作業を追跡している場所を選んでください。

デフォルトの姿勢：これらのスキルはGitHub向けに設計されている。`git remote` がGitHubを指していればGitHubを提案する。それ以外の場合（またはユーザーが希望する場合）は以下を提示する：

- **GitHub**：リポジトリのGitHub Issuesで管理する（`gh` CLIを使用）
- **ローカルMarkdown**：このリポジトリの `.scratch/<feature>/` 配下にファイルとして管理する（個人プロジェクトやリモートなしのリポジトリ向け）
- **その他**（Jira、Linearなど）：ワークフローを1段落で説明してもらい、自由記述の文章として記録する

選択内容は `docs/agents/issue-tracker.md` に記録する。

GitHubトラッカーには到達可能なリポジトリが必要である。ユーザーがGitHubを選んだのにGitHubを指す `git remote` がない場合は、リポジトリURLを尋ねて先に設定する（必要なら `git init`、そして `git remote add origin <url>`）。このディレクトリ内で `gh repo view` がプロジェクトを表示できれば完了。表示できなければ停止し、何が不足しているかユーザーに伝える。

**セクションB：ドメインドキュメント** デフォルトは**単一コンテキスト**（リポジトリルートに `GLOSSARY.md` 1つ + `docs/adr/`）。ほぼすべてのリポジトリに適合するため、質問せずに書き込む。

**複数コンテキスト**（各コンテキストの `GLOSSARY.md` を指すルートの `GLOSSARY-MAP.md`）は、探索で複数の境界づけられたコンテキストが見つかった場合にのみ提案し、どちらの構成にするか確認する。

### 3. 確認と編集

以下のドラフトをユーザーに見せる：

- 編集対象となる `CLAUDE.md` または `AGENTS.md` に追加する `## Agent skills` ブロック（ファイル選定ルールはステップ4を参照）
- `docs/agents/issue-tracker.md` および `docs/agents/domain.md` の内容

書き込む前にユーザーが修正できるようにする。

### 4. 書き込む

**編集するファイルの選び方：**

- `CLAUDE.md` が存在すればそれを編集する。
- そうでなく `AGENTS.md` が存在すればそれを編集する。
- どちらも存在しない場合は、どちらを作成するかユーザーに尋ねる。勝手に決めないこと。

`CLAUDE.md` がすでにあるのに `AGENTS.md` を作成したり（あるいはその逆）してはならない。常にすでに存在する方を編集する。

選んだファイルに `## Agent skills` ブロックがすでにある場合は、重複して追記するのではなくその場で中身を更新する。周囲のセクションに対するユーザーの編集を上書きしないこと。

追加するブロック：

```markdown
## Agent skills

### Issue tracker

[Issueの管理場所の1行サマリー]。`docs/agents/issue-tracker.md` を参照。

### Domain docs

[構成の1行サマリー：「単一コンテキスト」または「複数コンテキスト」]。`docs/agents/domain.md` を参照。
```

次に、このスキルフォルダ内のシードテンプレートを出発点としてドキュメントファイルを書き込む：

- [issue-tracker-github.md](./issue-tracker-github.md)：GitHub Issueトラッカー
- [issue-tracker-local.md](./issue-tracker-local.md)：ローカルMarkdown Issueトラッカー
- [domain.md](./domain.md)：ドメインドキュメントの利用ルール＋構成

「その他」のIssueトラッカーの場合は、ユーザーの説明をもとに `docs/agents/issue-tracker.md` をゼロから書く。

### 5. 完了

セットアップが完了したことをユーザーに伝える。後から `docs/agents/*.md` を直接編集できること、このスキルの再実行が必要なのはIssueトラッカーを切り替えたいときか最初からやり直したいときだけであることを添える。
