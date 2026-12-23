---
title: "実践ガイド：本の推薦"
description: 本の評価データから Recotem でおすすめを作ります。アイテム特徴量の使い方と、コールドスタートが効くかの確認方法を説明します。
---

# 本：評価データからおすすめを作る

ある読書サービスが、各書籍ページの「この本が好きな人はこんな本も」、読者ごとのおすすめ、そしてまだ誰も評価していない新刊の紹介を実現したいと考えています。

最初の2つは下の手順でうまく動きます。3つ目は使う前に確認が必要で、このガイドではその方法も示します。

先に[共通の準備](/2.2/ja/guide/practical/#setup)を済ませてください。

## データを入手する

[Goodbooks-10k](https://github.com/zygmuntz/goodbooks-10k) は、人気の本1万冊に対する約600万件の評価データです。Zajac, Z. (2017)、ライセンスは [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) です。以下で作るファイルを配布する場合は、同じライセンスが適用されます。

```bash
B=https://raw.githubusercontent.com/zygmuntz/goodbooks-10k/6dd165b555a7b47b2dd36743a425776e641ff50c
for f in ratings books book_tags tags; do curl -sSfL -o $f.csv $B/$f.csv; done
```

| ファイル | 内容 |
|---|---|
| `ratings.csv` | `user_id`、`book_id`、`rating`（1〜5） |
| `books.csv` | タイトル、著者、出版年など。1冊1行 |
| `book_tags.csv`、`tags.csv` | 読者が本を分類した「棚」の名前と件数 |

## 学習の前に直すこと

| データの状態 | 困ること | 対処 |
|---|---|---|
| 1〜3 の低い評価 | Recotem はすべての行を「好き」として読むため、1点も5点も同じ扱いになる | 4以上だけ残す |
| 評価日時がない | 時系列での分割ができない | `scheme: random` を使う |
| `to-read`、`owned`、`favorites` などの棚 | 本ではなく読者の状況を表している | 除外する |
| 翻訳者や挿絵画家も著者欄に並ぶ | 翻訳者が同じだけで無関係な本が結びつく | ここではそのまま。できれば整理する |
| 著者は 5,841 人で、多くは1冊だけ | 値の種類だけ特徴量の次元が増える | recipe の `min_frequency` で絞る |

コールドスタートを試すため、スクリプトは 100 冊をインタラクションから完全に取り除きます。カタログには残るので、後で「入荷したばかりの本」として問い合わせられます。自社のサービスでは、この手順は不要です。

次の内容を `prepare.py` として保存します。

```python
"""Turn goodbooks-10k into interactions.csv and items.csv."""

import pandas as pd

ratings = pd.read_csv("ratings.csv")
liked = ratings[ratings["rating"] >= 4]  # a low rating is not a recommendation signal

# Keep 100 books out of training entirely, to try cold start on them afterwards.
books = pd.read_csv("books.csv")
cold = books["book_id"].sample(100, random_state=42)
cold.to_csv("cold_books.csv", index=False)
liked = liked[~liked["book_id"].isin(cold)]
liked[["user_id", "book_id"]].rename(columns={"book_id": "item_id"}).to_csv(
    "interactions.csv", index=False
)
print(f"interactions: {len(liked):,} (from {len(ratings):,} ratings)")

# Tags are free-form shelf names; drop the ones that describe the reader, not the book.
tags = pd.read_csv("book_tags.csv").merge(pd.read_csv("tags.csv"), on="tag_id")
not_about_the_book = (
    r"read|own|favou?rite|library|buy|wish|kindle|book|audio|default|abandoned"
    r"|finish|have|^my"
)
tags = tags[~tags["tag_name"].str.contains(not_about_the_book, na=False)]
tags = tags.sort_values(["goodreads_book_id", "count"], ascending=[True, False])
top_tags = (
    tags.groupby("goodreads_book_id").head(10)
    .groupby("goodreads_book_id")["tag_name"]
    .agg("|".join)
)

items = pd.DataFrame(
    {
        "item_id": books["book_id"],
        "title": books["title"],
        "authors": books["authors"].str.replace(", ", "|"),
        "year": books["original_publication_year"].astype("Int64"),
        "tags": books["goodreads_book_id"].map(top_tags),
    }
)
items.to_csv("items.csv", index=False)
print(f"books: {len(items):,}, held out for cold start: {len(cold)}")
```

```bash
python prepare.py
```

```
interactions: 4,079,026 (from 5,976,479 ratings)
books: 10,000, held out for cold start: 100
```

学習中に `authors` についての `feature_vocabulary_pruned` という警告が出ます。`min_frequency: 3` により、10,000 冊のうち 3,215 冊は著者の特徴量を持たなくなります。特徴量を小さくするための代償です。

## recipe を書く

次の内容を `recipes/goodbooks.yaml` として保存します。

```yaml
name: goodbooks

source:
  type: csv
  path: ./interactions.csv
  dtype:
    user_id: str
    item_id: str

schema:
  user_column: user_id
  item_column: item_id

item_metadata:
  type: csv
  path: ./items.csv
  fields: [title, authors]

features:
  item:
    source:
      type: csv
      path: ./items.csv
      dtype:
        item_id: str
    id_column: item_id
    columns:
      - {name: authors, encoding: multi_label, min_frequency: 3}
      - {name: tags, encoding: multi_label, min_frequency: 20}
      - {name: year, encoding: numerical}

cleansing:
  min_rows: 100000
  min_users: 1000
  min_items: 1000

training:
  algorithms: [IALS]
  metric: ndcg
  cutoff: 10
  n_trials: 10
  split:
    scheme: random
    heldout_ratio: 0.2
    test_user_ratio: 0.2
    seed: 42

output:
  path: ./artifacts/goodbooks.recotem
```

- **`features.item`**：本の著者、棚、出版年をモデルに与えます。`multi_label` の値は `|` 区切りで、`min_frequency` はまれな値を除きます。[`features`](/2.2/ja/docs/recipe-reference#features) を参照してください。
- **`algorithms: [IALS]`**：特徴量を利用できるアルゴリズムだからです。
- **`test_user_ratio: 0.2`**：読者の5人に1人で評価します。読者が5万人以上いるのでこれで十分で、時間も節約できます。

## 学習する

```bash
recotem validate recipes/goodbooks.yaml
recotem train recipes/goodbooks.yaml
recotem inspect artifacts/goodbooks.recotem
```

ここは時間がかかります。8コアのノート PC で13〜17分、メモリは約 1.5 GB です。読者 53,406 人、本 9,900 冊、インタラクション 4,079,026 件を使います。

| モデル | NDCG@10 |
|---|---|
| `IALS` | **0.303** |
| `TopPop`（全員に人気の本） | 0.085 |

個人ごとのモデルのスコアは、人気順の約3.5倍です。`TopPop` の値は、同じ recipe から `features:` を除き、`algorithms: [TopPop]`、`n_trials: 1` にして別に実行したものです。

## 使う

```bash
recotem serve --recipes recipes --port 8080
```

### この本が好きな人はこんな本も

本 `1` は『The Hunger Games』（ハンガー・ゲーム）です。

```bash
curl -sX POST http://localhost:8080/v1/recipes/goodbooks:recommend-related \
  -H "X-API-Key: $RECOTEM_API_PLAINTEXT" \
  -H "Content-Type: application/json" \
  -d '{"seed_items": ["1"], "limit": 5}'
```

```json
{
  "request_id": "aa4df2d0279a",
  "recipe": "goodbooks",
  "model_version": "sha256:f521cf2db2e1…",
  "items": [
    {"item_id": "17", "score": 0.49447211623191833, "title": "Catching Fire (The Hunger Games, #2)", "authors": "Suzanne Collins"},
    {"item_id": "20", "score": 0.455322802066803, "title": "Mockingjay (The Hunger Games, #3)", "authors": "Suzanne Collins"},
    {"item_id": "2", "score": 0.1918114721775055, "title": "Harry Potter and the Sorcerer's Stone (Harry Potter, #1)", "authors": "J.K. Rowling|Mary GrandPré"},
    {"item_id": "12", "score": 0.0813031792640686, "title": "Divergent (Divergent, #1)", "authors": "Veronica Roth"},
    {"item_id": "3", "score": 0.07954154163599014, "title": "Twilight (Twilight, #1)", "authors": "Stephenie Meyer"}
  ]
}
```

続編の2冊が先頭に並びます。

### 読者ごとのおすすめ

```bash
curl -sX POST http://localhost:8080/v1/recipes/goodbooks:recommend \
  -H "X-API-Key: $RECOTEM_API_PLAINTEXT" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "1", "limit": 5}'
```

```json
{
  "request_id": "6f01babee056",
  "recipe": "goodbooks",
  "model_version": "sha256:f521cf2db2e1…",
  "items": [
    {"item_id": "172", "score": 0.8487298488616943, "title": "Anna Karenina", "authors": "Leo Tolstoy|Louise Maude|Leo Tolstoj|Aylmer Maude"},
    {"item_id": "47", "score": 0.7848415374755859, "title": "The Book Thief", "authors": "Markus Zusak"},
    {"item_id": "67", "score": 0.768636167049408, "title": "A Thousand Splendid Suns", "authors": "Khaled Hosseini"},
    {"item_id": "94", "score": 0.7312015295028687, "title": "One Hundred Years of Solitude", "authors": "Gabriel García Márquez|Gregory Rabassa"},
    {"item_id": "80", "score": 0.7303605675697327, "title": "The Little Prince", "authors": "Antoine de Saint-Exupéry|Richard Howard|Dom Marcos Barbosa|Melina Karakosta"}
  ]
}
```

## 新刊：使う前に必ず確認する {#cold-start}

本 `322`（Neil Gaiman の『Neverwhere』）は、学習から外した本の1冊です。モデルは知らない本なので、特徴量を一緒に送ります。

```bash
curl -sX POST http://localhost:8080/v1/recipes/goodbooks:recommend-related \
  -H "X-API-Key: $RECOTEM_API_PLAINTEXT" \
  -H "Content-Type: application/json" \
  -d '{"seed_items": ["322"], "limit": 5, "item_features": {"322": {"authors": "Neil Gaiman", "tags": "fantasy|urban-fantasy|neil-gaiman", "year": "1996"}}}'
```

```json
{
  "request_id": "64844d341b66",
  "recipe": "goodbooks",
  "model_version": "sha256:f521cf2db2e1…",
  "items": [
    {"item_id": "1", "score": 6.350658077280968e-05, "title": "The Hunger Games (The Hunger Games, #1)", "authors": "Suzanne Collins"},
    {"item_id": "6", "score": 5.9736339608207345e-05, "title": "The Fault in Our Stars", "authors": "John Green"},
    {"item_id": "20", "score": 4.7463527153013274e-05, "title": "Mockingjay (The Hunger Games, #3)", "authors": "Suzanne Collins"},
    {"item_id": "17", "score": 4.644966247724369e-05, "title": "Catching Fire (The Hunger Games, #2)", "authors": "Suzanne Collins"},
    {"item_id": "31", "score": 4.408792665344663e-05, "title": "The Help", "authors": "Kathryn Stockett"}
  ]
}
```

リクエストは成功しますが、答えは役に立ちません。『Neverwhere』と関係のない一般的な人気作が、ほぼ 0 のスコアで並んでいます。

### なぜこうなるのか

`recotem inspect` には `lambda_item_feature` というパラメータがあり、ここでは約 660,000 です。これは特徴量の効き具合を決める値で、**大きいほど特徴量は効かなくなります**。探索は 1〜1,000,000 の範囲の値を試し、各候補を「学習に含まれる本」だけで採点します。そのため、この値が新しい本にどう影響するかは誰も確認していません。今回の10回の試行では候補は乱数で選ばれ、勝った候補の値がたまたま上限に近かったため、新しい本は特徴量からほとんど何も得られません。`best_score` からはこの状態が分からず、アーティファクトのヘッダーの `"active": true` でも分かりません。[運用ガイドの「`best_score` が意味するもの、意味しないもの」](/2.2/ja/docs/operations#best-score-が意味するもの、意味しないもの)も参照してください。この値は recipe で指定できません。

### 自分のデータで確認する

次の内容を `check_cold_start.py` として保存します。外した 100 冊すべてについて問い合わせ、返ってきた本が同じ著者を含む割合を数えます。

```python
"""How often do the books suggested for an unseen book share an author with it?"""

import csv
import json
import os
import urllib.request

items = {row["item_id"]: row for row in csv.DictReader(open("items.csv"))}
cold = [row["book_id"] for row in csv.DictReader(open("cold_books.csv"))]


def authors(item_id):
    return set(items[item_id]["authors"].split("|"))


requests = [
    {
        "seed_items": [i],
        "limit": 10,
        "item_features": {
            i: {k: items[i][k] for k in ("authors", "tags", "year") if items[i][k]}
        },
    }
    for i in cold
]
request = urllib.request.Request(
    "http://localhost:8080/v1/recipes/goodbooks:batch-recommend-related",
    json.dumps({"requests": requests}).encode(),
    {
        "X-API-Key": os.environ["RECOTEM_API_PLAINTEXT"],
        "Content-Type": "application/json",
    },
)
results = json.load(urllib.request.urlopen(request))["results"]

same = total = 0
for book, result in zip(cold, results):
    for item in result.get("items", []):
        total += 1
        same += bool(authors(book) & authors(item["item_id"]))
print(f"{same} of {total} suggestions share an author ({same / total:.0%})")
```

```bash
python check_cold_start.py
```

```
11 of 1000 suggestions share an author (1%)
```

1% は、ここでは特徴量がまったく働いていないことを意味します。合格ラインに一律の基準はないので、よく知っている本をいくつか選んで、返ってくる内容も読んで確認してください。

同じ recipe を似たデータで学習し直すと同じ候補が引かれるため、結果も似たものになると考えてください。`training.split.seed` を変えるか `n_trials` を増やすと別の候補になりますが、良くなる保証はありません。再学習のたびにこの確認を行ってください。合格するまでは、コールドスタートの結果を利用者に見せないでください。新刊には、同じ著者や同じ棚の本をカタログから直接表示します。読者の評価が集まって再学習すれば、ほかの本と同じように推薦されます。

## 自社のデータで使うには

- 何を「好き」とみなすかを決めます（購入、記事の読了、一定以上の評価など）。CSV を書き出す前に絞り込んでください。
- 可能なら各行に日時を付け、[ネットショップのガイド](/2.2/ja/guide/practical/ecommerce)と同じように `scheme: time_global` を使います。
- 手元にある属性は `features:` で利用し、コールドスタートを確認するために取り分けておくアイテムを用意してください。
