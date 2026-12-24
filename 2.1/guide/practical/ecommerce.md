---
title: "Practical Guide: Online Store"
description: Build product recommendations from real retail transactions with Recotem, from data cleaning to a time-based evaluation and an API.
---

# Online store: products to suggest

An online gift shop wants two things: "you may also like" for a returning customer, and "related products" on a product page. All it has is the order history.

Complete the [shared setup](/2.1/guide/practical/#setup) first.

## Get the data

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) holds the transactions of a UK online retailer from December 2009 to December 2011. Chen, D. (2012), UCI Machine Learning Repository, [doi:10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The script below modifies it.

```bash
curl -sSfL -o retail.zip https://archive.ics.uci.edu/static/public/502/online+retail+ii.zip
unzip retail.zip
```

You get `online_retail_II.xlsx`, one sheet per year, 1,067,371 rows in total:

| Column | Meaning |
|---|---|
| `Invoice` | Order number. A leading `C` marks a cancellation |
| `StockCode` | Product code |
| `Description` | Product name |
| `Quantity` | Units; negative for returns |
| `InvoiceDate` | Time of the order |
| `Price` | Unit price in GBP |
| `Customer ID` | Customer number, often empty |
| `Country` | Customer's country |

## Before training: what to fix

A row in an order system is not the same as "this customer wanted this product".

| In the data | Why it hurts | What we do |
|---|---|---|
| Cancellations (`C…`) and negative quantities | A returned item is counted as a liked item | Drop |
| Price 0 | Write-offs and corrections | Drop |
| Codes such as `POST`, `DOT`, `M`, `BANK CHARGES` | "Postage" gets recommended | Keep only codes starting with five digits |
| `85123a` and `85123A` | One product becomes two | Upper-case the codes |
| No `Customer ID` | Cannot be linked to anyone | Leave empty; Recotem drops these rows |
| `Customer ID` read as a decimal | The API would expect `13085.0` | Convert to an integer |
| Rows not in time order | `dedup: keep_last` keeps the last row, not the latest one | Sort by time |

Save this as `prepare.py`:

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

It writes `interactions.csv` (`user_id,item_id,ts`) and `items.csv` (`item_id,name`).

This cleaning is deliberately simple. A cancelled order's original rows stay in the data; if returns matter in your business, match each cancellation to its order and remove both.

## Write the recipe

Save this as `recipes/online_retail.yaml`:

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

Three choices matter here.

- **`scheme: time_global`** hides the newest 10% of interactions (here, roughly from mid-November 2011) and asks the model to predict them from the past. That is what production does. A `random` split lets the model learn from the future and usually reports a more flattering number.
- **`dedup: keep_last`** turns repeat orders of one product by one customer into a single interaction, dated at the latest order.
- **`TopPop`** is "show everyone the best sellers". It costs nothing, so a model is only worth running if it clearly beats it. It has nothing to tune, so one trial is enough.

## Train

```bash
recotem validate recipes/online_retail.yaml
recotem train recipes/online_retail.yaml
recotem inspect artifacts/online_retail.recotem
```

Training takes two to three minutes on an 8-core laptop. It uses 480,971 interactions from 5,852 customers and 4,619 products.

## Read the result

`recotem train` logs one `trial_done` line per trial. The best score of each algorithm in our run:

| Algorithm | NDCG@10 |
|---|---|
| `RP3beta` | **0.215** |
| `IALS` | 0.214 |
| `CosineKNN` | 0.165 |
| `TopPop` | 0.104 |

NDCG@10 rates the top ten suggestions: it is higher when products the customer really bought afterwards appear, and appear near the top. It is not a percentage of correct answers, and it can only be compared between runs on the same data and split.

What to take from the table:

- The personalised model scores about **twice** as high as best sellers, so it is worth serving.
- `IALS` and `RP3beta` are close. Which one wins can change from run to run; `best_class` in `recotem inspect` tells you which you got.
- An offline score does not predict sales. Before relying on it, show recommendations to some visitors and best sellers to others, and compare.

## Serve

```bash
recotem serve --recipes recipes --port 8080
```

In another terminal, with `RECOTEM_API_PLAINTEXT` set:

### Suggestions for a returning customer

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

::: warning Products already bought are never suggested
`:recommend` leaves out everything this customer bought before. That suits discovery, but not reminders to reorder consumables: build those from the order history itself.
:::

### Related products

```bash
curl -sX POST http://localhost:8080/v1/recipes/online_retail:recommend-related \
  -H "X-API-Key: $RECOTEM_API_PLAINTEXT" \
  -H "Content-Type: application/json" \
  -d '{"seed_items": ["22423"], "limit": 5}'
```

Product `22423` is `REGENCY CAKESTAND 3 TIER`. The answer:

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

The teacups and saucers of the same Regency range are among the top suggestions, although the model never read a product name: it learned this from orders alone.

Treat `score` as an order, not a probability. Its scale depends on the algorithm, so do not put a fixed threshold on it.

### A first-time visitor

A customer the model has not seen gets `404`:

```json
{"detail":"user not seen during training","code":"UNKNOWN_USER"}
```

Decide in your application what to show then. While the visitor has items in the cart, call `:recommend-related` with them as `seed_items`; with an empty cart, show your own best-seller list.

### Many customers at once

For an e-mail campaign, ask for several customers in one request (up to 256):

```bash
curl -sX POST http://localhost:8080/v1/recipes/online_retail:batch-recommend \
  -H "X-API-Key: $RECOTEM_API_PLAINTEXT" \
  -H "Content-Type: application/json" \
  -d '{"requests": [{"user_id": "13085", "limit": 3}, {"user_id": "12748", "limit": 3}]}'
```

Each entry of `results` has its own `status`, so one unknown customer does not fail the request. In the response, batch items carry `item_id` and `score` only, unless you set `include_metadata`.

## Keep it up to date

Export fresh orders, rebuild the CSV files, and train again:

```bash
python prepare.py && recotem train recipes/online_retail.yaml
```

The running server picks up the new model by itself. See [Batch & Scheduling](/2.1/guide/batch), and check `best_score` after each run: a sudden fall usually means the input changed.

## Use your own data

- Export one row per purchase with a customer id, a product id and a time. If the data is in BigQuery or a database, use a [`bigquery`](/2.1/docs/data-sources/bigquery) or [`sql`](/2.1/docs/data-sources/sql) source and do the filtering in the query.
- Go through the table under "what to fix" again. Every order system has its own version of `POST`.
- Keep `TopPop` in `algorithms`, so you always know what popularity alone would score.
