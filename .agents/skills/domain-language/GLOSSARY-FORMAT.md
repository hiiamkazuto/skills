# GLOSSARY.md フォーマット

## 構造

```md
# {コンテキスト名}

{このコンテキストが何であり、なぜ存在するかを1〜2文で説明する。}

## 用語

**Order**:
{用語の定義を1〜2文で書く}
_避ける表現_: Purchase, transaction

**Invoice**:
配達後に **Order** に対する支払いを **Customer** へ請求するもの。
_避ける表現_: Bill, payment request

**Customer**:
**Order** を行う個人または組織。
_避ける表現_: Client, buyer, account
```

## ルール

- **標準用語を1つに絞る**：同義語が複数ある場合は最適な1つを選び、残りは `_避ける表現_` に列挙する。
- **定義は1〜2文に保つ**：「何をするか」ではなく「何であるか」を定義する。
- **他の用語集の言葉は太字にする**：定義内で別用語に言及するときは `**Order**` のように書き、周囲の文で関係を示す。
- **コンテキスト固有の用語だけを載せる**：一般的なプログラミング概念（タイムアウト、エラー型、ユーティリティパターン等）は多用していても含めない。
- **自然なまとまりができたら小見出しでグループ化する**：1領域に収まるならフラットなリストでよい。

## 複数コンテキスト時の `GLOSSARY-MAP.md`

ルートに `GLOSSARY-MAP.md` がある場合はそれを読んで該当コンテキストを特定する（どのコンテキストに属するか不明確ならユーザーに質問する）。

```md
# 用語集マップ

## コンテキスト

- [Ordering](./src/ordering/GLOSSARY.md): 顧客からの注文を受け付け、追跡する
- [Billing](./src/billing/GLOSSARY.md): 請求書を発行し、決済を処理する
- [Fulfillment](./src/fulfillment/GLOSSARY.md): 倉庫でのピッキングと出荷を管理する

## 関係性

- **Ordering → Fulfillment**: Ordering が `OrderPlaced` イベントを発行し、Fulfillment がそれを購読してピッキングを開始する
- **Fulfillment → Billing**: Fulfillment が `ShipmentDispatched` イベントを発行し、Billing がそれを購読して請求書を生成する
- **Ordering ↔ Billing**: `CustomerId` と `Money` の型を共有する
```
