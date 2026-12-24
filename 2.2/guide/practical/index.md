---
title: Practical Guides
description: End-to-end Recotem walkthroughs on open datasets, from the business question to a working recommendation API.
---

# Practical Guides

Each guide takes one open dataset from download to a working recommendation API, and points out what tends to go wrong on the way. Do the [Tutorial](/2.2/guide/tutorial/) first if you have not run Recotem yet.

| Guide | Data | Licence | What you learn |
|---|---|---|---|
| [Online store: products to suggest](/2.2/guide/practical/ecommerce) | UCI Online Retail II, about 1 million purchase lines | CC BY 4.0 | Cancellations and missing customer ids, a time-based split, related products |
| [Books: from ratings to recommendations](/2.2/guide/practical/books) | Goodbooks-10k, about 6 million ratings | CC BY-SA 4.0 | Turning ratings into interactions, item features, checking cold start |

## Setup {#setup}

You need Python 3.12 or newer on a [platform irspack supports](/2.2/guide/installation). Give each guide its own directory, and run every command from inside it: the paths in the recipes are relative to the directory you run `recotem` from.

```bash
mkdir guide && cd guide
python3 -m venv .venv
source .venv/bin/activate
pip install recotem pandas openpyxl
```

Create a key to sign models and a key to call the API:

```bash
export $(recotem keygen --type signing --kid dev | grep '^env_entry=' | sed 's/^env_entry=//')
recotem keygen --type api --kid dev
```

The second command prints a `plaintext=` line and an `env_entry=` line. Export both values:

```bash
export RECOTEM_API_KEYS="dev:sha256:<hash from env_entry>"
export RECOTEM_API_PLAINTEXT="<value of plaintext>"
```

## The same steps in every guide

1. Decide who will use the recommendations, and where.
2. Get the data and turn it into one row per interaction: a user id, an item id, and a time if you have one.
3. Write a [recipe](/2.2/docs/recipe-reference).
4. Run `recotem train`, then compare the score with plain popularity (`TopPop`).
5. Run `recotem serve` and call the API.
6. Retrain on a schedule.

The scores and recommendations shown in these guides come from real runs with the Recotem 2.2 development build. Yours will differ somewhat: a run is [not fully reproducible](/2.2/docs/recipe-reference#reproducibility), and a different algorithm can win a close race.
