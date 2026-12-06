---
name: pr
description: "PR本文を作成するときに使用する。"
---

PR本文を書くときは、次のテンプレートを使用する：

```markdown
## 概要

<図、diffスケッチ、またはツリー>

## エビデンス

- **Before:** <スクリーンショット／出力／失敗するテスト結果>
  **After:** <スクリーンショット／出力／成功するテスト結果>

## マージのリスク

**ドア:** <一方通行ドア または 双方向ドア>

<任意：補足説明>

**影響範囲:** <一言で表す範囲>

<任意：マージによって起こりうる波及影響>
```

## 各セクションの書き方

前置きはすべて省き、文章は簡潔に保つ。`GLOSSARY.md` に定義されたユーザーのドメイン言語を使う。

### 概要

要点を最も明確に伝えられる最小限の表現を選ぶ。

- ロジックやアルゴリズムは擬似コードで示す：

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- 実行時の制御フローはコールツリーで示す：

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- UI構造はコンポーネントツリーで示し、重要な状態やモジュール境界を含める：

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- ファイルの責務や広範なリファクタリングは浅いファイルツリーで示す：

```text
src/
├── commands/       # ユーザーアクションを解析
├── sessions/       # セッション状態を所有
└── transport/      # APIリクエストを送信
```

- コンポーネント間の連携、制御フロー、データフローは Mermaid で示す：

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: コマンドを選択
    UI->>Daemon: 展開済みプロンプトを送信
    Daemon-->>UI: 結果をストリーミング返却
```

- 周囲の構造がすでに存在し、「何が変わるか」が要点である場合は `diff` を使う。題材に合った diff の形を選ぶこと。

コンポーネント変更の例：

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

ファイル構成変更の例：

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # スラッシュコマンドを展開
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

コールツリー／コールスタック変更の例：

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

状態・制御フロー変更の例：

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- 大部分が新規である場合、省略すると所有権や順序が見えなくなる場合、あるいはユーザーがコピーできる完成形を必要としている場合は、ブロック全体を示す：

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### ガイダンス

各ビジュアルは、それを補足する短い文章のすぐ隣に配置する。現在の疑問に答えるため、あるいは議論のポイントを解決する選択肢を示すために必要な呼び出し・ファイル・props・状態・境界だけを残す。

これらの中から1つだけ使っても複数使ってもよいが、すべて使うことはまずない。状況に応じて判断し、ユーザーを情報過多にしないこと。

### エビデンス

変更が動作することの具体的な証拠。変更前と変更後を示す。

環境が整っており視覚的な変更である場合、スクリーンショットが最優先（Sティア）。

実行ベースの証拠が次点（Aティア）。テスト結果やコンソール出力など。以前は失敗し今は通る具体的なテストを、擬似コードを用いて示す。

### マージのリスク

一方通行ドアか双方向ドアかを記述する。双方向ドアは引き返せるが、一方通行ドアは引き返せない。ロールバックのコストが低いPRほどリスクは低い。破壊的な操作や後戻りが難しい決定を含む変更は一方通行ドアである。

影響範囲は、このPRがもたらす潜在的な影響や波及スコープを指す。あらゆる可能性を検討する（例：レイアウトシフト、利用側での破壊的変更、モバイルのレスポンシブ崩れなど）。
