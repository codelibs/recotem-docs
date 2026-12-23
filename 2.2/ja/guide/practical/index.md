---
title: 実践ガイド
description: 公開データを使い、業務の課題設定からレコメンド API の利用までを通しで試す Recotem の実践ガイドです。
---

# 実践ガイド

各ガイドでは、公開データのダウンロードからレコメンド API が動くまでを、途中でつまずきやすい点と一緒に説明します。Recotem を初めて使う場合は、先に[チュートリアル](/2.2/ja/guide/tutorial/)を試してください。

| ガイド | データ | ライセンス | 学べること |
|---|---|---|---|
| [ネットショップ：おすすめ商品を出す](/2.2/ja/guide/practical/ecommerce) | UCI Online Retail II（購入明細 約100万行） | CC BY 4.0 | キャンセルや顧客 ID の欠損への対処、時系列での分割、関連商品 |
| [本：評価データからおすすめを作る](/2.2/ja/guide/practical/books) | Goodbooks-10k（評価 約600万件） | CC BY-SA 4.0 | 評価値をインタラクションに変える、アイテム特徴量、コールドスタートの確認 |

## 準備 {#setup}

[irspack が対応するプラットフォーム](/2.2/ja/guide/installation)上の Python 3.12 以上が必要です。ガイドごとに作業ディレクトリを分け、コマンドはすべてその中で実行してください。recipe に書くパスは、`recotem` を実行したディレクトリからの相対パスです。

```bash
mkdir guide && cd guide
python3 -m venv .venv
source .venv/bin/activate
pip install recotem pandas openpyxl
```

モデルに署名する鍵と、API を呼び出す鍵を作ります。

```bash
export $(recotem keygen --type signing --kid dev | grep '^env_entry=' | sed 's/^env_entry=//')
recotem keygen --type api --kid dev
```

2つ目のコマンドは `plaintext=` の行と `env_entry=` の行を表示します。両方の値を環境変数に設定してください。

```bash
export RECOTEM_API_KEYS="dev:sha256:<env_entry のハッシュ>"
export RECOTEM_API_PLAINTEXT="<plaintext の値>"
```

## どのガイドも同じ流れ

1. 推薦結果を、誰がどこで使うかを決める。
2. データを入手し、「1行 = 1件のインタラクション」（ユーザー ID、アイテム ID、あれば日時）の形にする。
3. [recipe](/2.2/ja/docs/recipe-reference) を書く。
4. `recotem train` を実行し、単純な人気順（`TopPop`）とスコアを比べる。
5. `recotem serve` を起動して API を呼び出す。
6. 定期的に学習し直す。

掲載しているスコアと推薦結果は、Recotem 2.2 の開発版で実際に実行したものです。学習は[完全には再現しない](/2.2/ja/docs/recipe-reference#再現性)ため、手元の結果は多少異なります。僅差の場合は、選ばれるアルゴリズムが変わることもあります。
