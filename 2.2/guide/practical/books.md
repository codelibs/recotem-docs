---
title: "Practical Guide: Books"
description: Turn book ratings into recommendations with Recotem, add item features, and check whether cold start really works before using it.
---

# Books: from ratings to recommendations

A book service wants "readers who liked this also liked" on each book page, personal picks for each reader, and a way to show new books that nobody has rated yet.

The first two work well below. The third needs a check before you rely on it, and this guide shows how.

Complete the [shared setup](/2.2/guide/practical/#setup) first.

## Get the data

[Goodbooks-10k](https://github.com/zygmuntz/goodbooks-10k) has about 6 million ratings of 10,000 popular books. Zajac, Z. (2017), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). If you pass on the files made below, the same licence applies to them.

```bash
B=https://raw.githubusercontent.com/zygmuntz/goodbooks-10k/6dd165b555a7b47b2dd36743a425776e641ff50c
for f in ratings books book_tags tags; do curl -sSfL -o $f.csv $B/$f.csv; done
```

| File | Contents |
|---|---|
| `ratings.csv` | `user_id`, `book_id`, `rating` (1 to 5) |
| `books.csv` | Title, authors, publication year and more, one row per book |
| `book_tags.csv`, `tags.csv` | The shelves readers put each book on, with counts |

## Before training: what to fix

| In the data | Why it matters | What we do |
|---|---|---|
| Ratings of 1 to 3 | Recotem reads every row as "liked". A 1-star rating would count the same as 5 | Keep 4 and above |
| No rating time | A time-based split is impossible | Use `scheme: random` |
| Shelves such as `to-read`, `owned`, `favorites` | They describe the reader, not the book | Filter them out |
| Translators and illustrators listed as authors | A shared translator links unrelated books | Left as is here; clean it if you can |
| 5,841 distinct authors, most with one book | Every value becomes a feature dimension | `min_frequency` in the recipe |

To test cold start, the script also removes 100 books from the interactions completely. They stay in the catalogue, so we can ask about them later as if they had just arrived. Your own service does not need this step.

Save this as `prepare.py`:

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

During training you will see a `feature_vocabulary_pruned` warning for `authors`: with `min_frequency: 3`, 3,215 of the 10,000 books carry no author feature. That is the price of the smaller feature set.

## Write the recipe

Save this as `recipes/goodbooks.yaml`:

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

- **`features.item`** gives the model the authors, shelves and year of each book. `multi_label` values are separated by `|`, and `min_frequency` drops rare ones. See [`features`](/2.2/docs/recipe-reference#features).
- **`algorithms: [IALS]`** because it is the algorithm that can use features.
- **`test_user_ratio: 0.2`** scores one reader in five, which is enough with 53,000 readers and saves time.

## Train

```bash
recotem validate recipes/goodbooks.yaml
recotem train recipes/goodbooks.yaml
recotem inspect artifacts/goodbooks.recotem
```

This is the slow step: 13 to 17 minutes and about 1.5 GB of memory on an 8-core laptop. It uses 4,079,026 interactions from 53,406 readers and 9,900 books.

| Model | NDCG@10 |
|---|---|
| `IALS` | **0.303** |
| `TopPop` (most popular books for everyone) | 0.085 |

The personalised model scores about three and a half times as high as popularity. The `TopPop` figure comes from a second run of the same recipe without `features:`, with `algorithms: [TopPop]` and `n_trials: 1`.

## Use it

```bash
recotem serve --recipes recipes --port 8080
```

### Readers who liked this also liked

Book `1` is *The Hunger Games*:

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

The two sequels come first.

### Personal picks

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

## New books: check before you rely on it {#cold-start}

Book `322`, Neil Gaiman's *Neverwhere*, is one of the held-out books. The model has never seen it, so we send its features:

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

The request succeeds, but the answer is useless: general best sellers, with scores near zero and nothing to do with *Neverwhere*.

### Why this happens

`recotem inspect` shows a parameter called `lambda_item_feature`, here about 660,000. It controls how strongly the features are used: **the larger it is, the less they count**. The search tries values from 1 to 1,000,000 and scores each candidate only on *known* books, so nothing checks what the value does to new ones. With these 10 trials the candidates are random draws, and the winner happens to have a value near the top, so new books get almost nothing from their features. `best_score` cannot show this, and `"active": true` in the artifact header does not either. See [Operations — What `best_score` is, and is not](/2.2/docs/operations#what-best-score-is-and-is-not). The value cannot be set in the recipe.

### Check it with your data

Save this as `check_cold_start.py`. It asks about all 100 held-out books and counts how often a suggestion shares an author with the book asked about:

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

One percent means the features are doing nothing here. There is no universal pass mark; also read the suggestions for a few books you know well.

Training the same recipe again on similar data draws the same candidates, so expect a similar result. A different `training.split.seed` or a larger `n_trials` gives other candidates, without any guarantee that the winner is better. Run this check after every retrain. Until it passes, do not show cold-start results to your visitors: for a new book, list other books by the same author or on the same shelf, straight from your catalogue. Once readers have rated the book and you retrain, it is recommended like any other.

## Use your own data

- Decide what counts as "liked": a purchase, a finished article, a rating above a threshold. Filter before writing the CSV.
- Add a time to each row if you can, and switch to `scheme: time_global` as in the [online store guide](/2.2/guide/practical/ecommerce).
- Use `features:` for attributes you already hold, and keep a list of held-back items to check cold start with.
