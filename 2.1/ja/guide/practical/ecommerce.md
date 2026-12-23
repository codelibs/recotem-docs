---
title: "実践ガイド：ネットショップ"
description: 実際の購買データから Recotem で商品レコメンドを作ります。データの掃除、時系列評価、API 利用までを説明します。
---

# ネットショップ：おすすめ商品を出す

ある雑貨のネットショップが、再訪した顧客への「あなたへのおすすめ」と、商品ページの「関連商品」を出したいと考えています。手元にあるのは注文履歴だけです。

先に[共通の準備](/2.1/ja/guide/practical/#setup)を済ませてください。

## データを入手する

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) は、英国のオンライン小売店の 2009年12月から 2011年12月までの取引データです。Chen, D. (2012), UCI Machine Learning Repository, [doi:10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D)、ライセンスは [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) です。以下のスクリプトで加工して使います。

```bash
curl -sSfL -o retail.zip https://archive.ics.uci.edu/static/public/502/online+retail+ii.zip
unzip retail.zip
```

展開される `online_retail_II.xlsx` は年ごとに1シートで、合計 1,067,371 行です。

| 列 | 内容 |
|---|---|
| `Invoice` | 注文番号。先頭が `C` ならキャンセル |
| `StockCode` | 商品コード |
| `Description` | 商品名 |
| `Quantity` | 数量。返品は負の値 |
| `InvoiceDate` | 注文日時 |
| `Price` | 単価（GBP） |
| `Customer ID` | 顧客番号。空欄も多い |
| `Country` | 顧客の国 |

## 学習の前に直すこと

受注システムの1行が、そのまま「この顧客がこの商品を欲しかった」ことを表すわけではありません。

| データの状態 | 困ること | 対処 |
|---|---|---|
| キャンセル（`C…`）や負の数量 | 返品した商品が「好きな商品」になる | 除外する |
| 単価が 0 | 廃棄や帳簿の修正が混ざる | 除外する |
| `POST`、`DOT`、`M`、`BANK CHARGES` などのコード | 「送料」がおすすめに出る | 5桁の数字で始まるコードだけ残す |
| `85123a` と `85123A` の混在 | 同じ商品が2つに分かれる | コードを大文字にそろえる |
| `Customer ID` が空欄 | 誰の購入か分からない | 空欄のままにする（Recotem が除外する） |
| `Customer ID` が小数として読まれる | API で `13085.0` と指定することになる | 整数に変換する |
| 行が日時順でない | `dedup: keep_last` は「最新」ではなく「最後の行」を残す | 日時順に並べる |

次の内容を `prepare.py` として保存します。

```python
"""Turn online_retail_II.xlsx into interactions.csv and items.csv."""

import pandas as pd

sheets = pd.read_excel(
    "online_retail_II.xlsx", sheet_name=None, dtype={"Invoice": str, "StockCode": str}
)
df = pd.concat(sheets.values(), ignore_index=True)
print(f"raw rows: {len(df):,}")

df["StockCode"] = df["StockCode"].str.strip().str.upper()
keep = (
    ~df["Invoice"].str.startswith("C")  # cancellations
    & (df["Quantity"] > 0)  # returns and stock adjustments
    & (df["Price"] > 0)  # free items and write-offs
    & df["StockCode"].str.match(r"^\d{5}")  # postage, fees, test rows
)
df = df[keep].sort_values("InvoiceDate", kind="stable")
print(f"after removing non-purchases: {len(df):,}")
print(f"rows without a customer id: {df['Customer ID'].isna().sum():,}")

df["user_id"] = df["Customer ID"].astype("Int64")  # 13085, not 13085.0
df = df.rename(columns={"StockCode": "item_id", "InvoiceDate": "ts"})
df[["user_id", "item_id", "ts"]].to_csv("interactions.csv", index=False)

items = (
    df.dropna(subset=["Description"])
    .groupby("item_id")["Description"]
    .last()  # newest name of each product
    .str.strip()
    .rename("name")
)
items.to_csv("items.csv")
print(f"products: {len(items):,}")
```

```bash
python prepare.py
```

```
raw rows: 1,067,371
after removing non-purchases: 1,036,877
rows without a customer id: 234,245
products: 4,707
```

`interactions.csv`（`user_id,item_id,ts`）と `items.csv`（`item_id,name`）ができます。

この掃除は意図的に簡単にしています。キャンセルされた注文の元の行は残ります。返品が重要な業務では、キャンセルと元の注文を突き合わせて両方を除外してください。

## recipe を書く

次の内容を `recipes/online_retail.yaml` として保存します。

```yaml
name: online_retail

source:
  type: csv
  path: ./interactions.csv
  dtype:
    user_id: str
    item_id: str

schema:
  user_column: user_id
  item_column: item_id
  time_column: ts

item_metadata:
  type: csv
  path: ./items.csv
  fields: [name]

cleansing:
  drop_null_ids: true
  dedup: keep_last
  min_rows: 10000
  min_users: 100
  min_items: 100

training:
  algorithms: [IALS, CosineKNN, RP3beta, TopPop]
  metric: ndcg
  cutoff: 10
  n_trials: 31
  per_algorithm_trials:
    TopPop: 1
  split:
    scheme: time_global
    heldout_ratio: 0.1
    seed: 42

output:
  path: ./artifacts/online_retail.recotem
```

ここで大事な指定は3つです。

- **`scheme: time_global`**：新しいほうから 10%（このデータでは 2011年11月中旬以降）を隠し、それより前のデータから予測させます。本番と同じ状況です。`random` で分割すると未来のデータから学べてしまうため、たいていは実力より良い数値が出ます。
- **`dedup: keep_last`**：同じ顧客が同じ商品を何度注文しても1件にまとめ、日時は最後の注文のものにします。
- **`TopPop`**：「全員に売れ筋を見せる」方法です。手間がかからないので、モデルはこれをはっきり上回って初めて運用する価値があります。調整する項目がないため、試行は1回で足ります。

## 学習する

```bash
recotem validate recipes/online_retail.yaml
recotem train recipes/online_retail.yaml
recotem inspect artifacts/online_retail.recotem
```

8コアのノート PC で2〜3分かかります。顧客 5,852 人、商品 4,619 点、インタラクション 480,971 件を使います。

## 結果を読む

`recotem train` は試行ごとに `trial_done` のログを出力します。今回の実行での、アルゴリズムごとの最高スコアは次のとおりです。

| アルゴリズム | NDCG@10 |
|---|---|
| `RP3beta` | **0.215** |
| `IALS` | 0.214 |
| `CosineKNN` | 0.165 |
| `TopPop` | 0.104 |

NDCG@10 は上位10件のおすすめを評価する指標で、顧客が後で実際に買った商品が含まれ、しかも上位にあるほど高くなります。正解率（%）ではありません。同じデータ、同じ分割で実行した結果どうしでのみ比較できます。

この表から分かること：

- 個人ごとのモデルは売れ筋表示の**約2倍**のスコアなので、運用する価値があります。
- `IALS` と `RP3beta` は僅差です。どちらが選ばれるかは実行のたびに変わることがあります。実際に選ばれたものは `recotem inspect` の `best_class` で確認できます。
- オフラインのスコアから売上は予測できません。本格的に使う前に、一部の訪問者にはおすすめを、残りには売れ筋を表示して比べてください。

## API を起動して使う

```bash
recotem serve --recipes recipes --port 8080
```

別のターミナルで `RECOTEM_API_PLAINTEXT` を設定して実行します。

### 再訪した顧客へのおすすめ

```bash
curl -sX POST http://localhost:8080/v1/recipes/online_retail:recommend \
  -H "X-API-Key: $RECOTEM_API_PLAINTEXT" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "13085", "limit": 5}'
```

```json
{
  "request_id": "85100e2e4768",
  "recipe": "online_retail",
  "model_version": "sha256:f9f77b8f85a9…",
  "items": [
    {"item_id": "22139", "score": 0.02578890689104411, "name": "RETROSPOT TEA SET CERAMIC 11 PC"},
    {"item_id": "84997C", "score": 0.023552496897414357, "name": "CHILDRENS CUTLERY POLKADOT BLUE"},
    {"item_id": "22551", "score": 0.022158133628961286, "name": "PLASTERS IN TIN SPACEBOY"},
    {"item_id": "48194", "score": 0.022059522405983707, "name": "DOORMAT HEARTS"},
    {"item_id": "22149", "score": 0.021446488499495278, "name": "FELTCRAFT 6 FLOWER FRIENDS"}
  ]
}
```

::: warning 購入済みの商品は出ません
`:recommend` は、その顧客が過去に買った商品をすべて除きます。新しい商品との出会いには向きますが、消耗品の買い足しの案内には向きません。そちらは注文履歴から直接作ってください。
:::

### 関連商品

```bash
curl -sX POST http://localhost:8080/v1/recipes/online_retail:recommend-related \
  -H "X-API-Key: $RECOTEM_API_PLAINTEXT" \
  -H "Content-Type: application/json" \
  -d '{"seed_items": ["22423"], "limit": 5}'
```

商品 `22423` は `REGENCY CAKESTAND 3 TIER`（3段のケーキスタンド）です。応答は次のとおりです。

```json
{
  "request_id": "450c44f785bf",
  "recipe": "online_retail",
  "model_version": "sha256:f9f77b8f85a9…",
  "items": [
    {"item_id": "22699", "score": 0.004269109157466163, "name": "ROSES REGENCY TEACUP AND SAUCER"},
    {"item_id": "22697", "score": 0.004136541888683193, "name": "GREEN REGENCY TEACUP AND SAUCER"},
    {"item_id": "84879", "score": 0.003650872262007739, "name": "ASSORTED COLOUR BIRD ORNAMENT"},
    {"item_id": "22698", "score": 0.003267707624469963, "name": "PINK REGENCY TEACUP AND SAUCER"},
    {"item_id": "47566", "score": 0.0031346500883767197, "name": "PARTY BUNTING"}
  ]
}
```

同じ Regency シリーズのティーカップ＆ソーサーが上位に入ります。モデルは商品名を一切読んでおらず、注文の履歴だけから学んだ結果です。

`score` は順位を表すもので、確率ではありません。値の大きさはアルゴリズムによって変わるので、固定のしきい値は設けないでください。

### 初めての訪問者

学習データにない顧客を指定すると `404` が返ります。

```json
{"detail":"user not seen during training","code":"UNKNOWN_USER"}
```

このときに何を表示するかは、アプリケーション側で決めます。カートに商品があれば、それを `seed_items` にして `:recommend-related` を呼びます。カートが空なら、自前の売れ筋一覧を表示します。

### まとめて取得する

メール配信などでは、複数の顧客を1回のリクエストで指定できます（最大 256 件）。

```bash
curl -sX POST http://localhost:8080/v1/recipes/online_retail:batch-recommend \
  -H "X-API-Key: $RECOTEM_API_PLAINTEXT" \
  -H "Content-Type: application/json" \
  -d '{"requests": [{"user_id": "13085", "limit": 3}, {"user_id": "12748", "limit": 3}]}'
```

`results` の各要素に `status` があるため、知らない顧客が1人混ざってもリクエスト全体は失敗しません。一括取得の応答は、`include_metadata` を指定しない限り `item_id` と `score` だけです。

## 運用する

新しい注文データを書き出し、CSV を作り直して学習します。

```bash
python prepare.py && recotem train recipes/online_retail.yaml
```

起動中のサーバーは新しいモデルを自動で読み込みます。詳しくは[定期実行](/2.1/ja/guide/batch)を参照してください。毎回 `best_score` も確認しましょう。急に下がった場合は、たいてい入力データが変わっています。

## 自社のデータで使うには

- 顧客 ID、商品 ID、日時を持つ「1購入 = 1行」のデータを書き出します。BigQuery やデータベースにある場合は [`bigquery`](/2.1/ja/docs/data-sources/bigquery) や [`sql`](/2.1/ja/docs/data-sources/sql) のソースを使い、絞り込みはクエリで行います。
- 「学習の前に直すこと」の表をもう一度確認してください。どの受注システムにも、`POST` に当たるものがあります。
- `algorithms` に `TopPop` を残しておくと、人気順だけの場合のスコアが常に分かります。
