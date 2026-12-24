---
title: 在庫更新の約80%を自動化した案件から考える、販売サイトごとの商品コードのズレを先に潰す理由
emoji: 📦
type: tech
topics:
  - backend
  - database
  - api
  - mysql
  - python
published: true
published_at: 2026-12-25 09:00
---

複数の販売サイトの在庫を統合する案件で、私なら在庫同期APIより先に商品マスターの統一から着手します。この案件では在庫更新作業の約80%を自動化できました。この記事は、複数チャネルの在庫連携を任された方や、同期処理の設計で迷っている方に向けて、その理由と最初にやることを整理したものです。

## 最初の状況：サイトごとに商品コードも在庫の形式も違った

ここで振り返るのは、2017年5月から11月にかけて関わった、中堅EC事業者向けの商品・在庫統合システム開発です。体制は5名（PM1名、エンジニア2名、EC運営担当2名）で、私はバックエンド開発を担当しました。範囲はDB設計、API連携、在庫同期、受注データ処理、エラー管理、テストです。使った技術はPHP、Python、MySQL、REST API、JavaScript、Cronです。

課題は、販売サイトごとに商品コードも在庫データの形式も違うことでした。手作業で更新していると、在庫のずれが起きます。ずれは販売機会の損失につながるおそれがありました。

## 同期処理より先に「商品マスターの統一」を考えた理由

在庫同期は、突き詰めると「同じ商品の数量を、各サイトに正しく反映する」処理です。ここで「同じ商品」を判定できなければ、同期処理をどれだけ作り込んでも意味がありません。

そのため私なら、次の順で考えます。

- 商品の正本を一つ決める（社内の商品マスター）
- 各サイトの商品コードを、その正本に紐づける
- 在庫数は、正本のIDに対して一つだけ持つ

同期APIから作ると、サイトごとの例外処理が同期ロジックに混ざります。コード変換と在庫計算とAPI呼び出しが絡み、不具合の原因を切り分けにくくなります。マスターを先に固めれば、同期処理は「IDで引いて数量を送る」だけの単純な処理にできます。

### マスターとコード対応表のスキーマ例

以下は考え方を示す例です。実際の案件のスキーマそのものではありません。

```sql:schema.sql
CREATE TABLE products (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  master_sku VARCHAR(64) NOT NULL UNIQUE,
  name VARCHAR(255) NOT NULL,
  stock INT NOT NULL DEFAULT 0,
  version INT NOT NULL DEFAULT 0,
  updated_at DATETIME NOT NULL
) ENGINE=InnoDB;

CREATE TABLE channel_codes (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  product_id BIGINT UNSIGNED NOT NULL,
  channel VARCHAR(32) NOT NULL,
  channel_sku VARCHAR(128) NOT NULL,
  UNIQUE KEY uq_channel_sku (channel, channel_sku),
  UNIQUE KEY uq_product_channel (product_id, channel),
  FOREIGN KEY (product_id) REFERENCES products(id)
) ENGINE=InnoDB;
```

`products` が正本で、`channel_codes` がサイトごとのコードとの対応表です。`UNIQUE` 制約を二つ付けているのがポイントです。一つのサイトコードが複数の商品に紐づくことも、一つの商品が同じサイトに二重登録されることも、DBが拒否します。コードのズレを運用ではなく制約で防ぐ考え方です。

`version` 列は、後述する競合対策に使います。

## 在庫同期API・定期バッチ・更新履歴をどう組み合わせたか

この案件で実装したのは、商品マスターの統一、在庫同期API、定期実行バッチ、更新履歴、エラー通知、再試行処理です。以降の構成の細部は、設計としての私の考え方です。

私なら役割を次のように分けます。

- 在庫同期API：在庫の増減を受け付ける入口。マスターを更新する
- 定期バッチ：Cronで回し、マスターと各サイトの差分を反映する
- 更新履歴：誰が、どの経路で、何を、いくつ変えたかを残す

APIとバッチを併用する利点は、リアルタイム性と取りこぼし回収を分けられることです。APIが失敗しても、バッチが次の周期で差分を拾います。履歴があれば、後から「なぜこの数量なのか」を追えます。

### 履歴を残す更新処理の例

```python:update_stock.py
import pymysql

def change_stock(conn, product_id, delta, source, expected_version):
    with conn.cursor() as cur:
        cur.execute(
            "UPDATE products SET stock = stock + %s, version = version + 1, "
            "updated_at = NOW() WHERE id = %s AND version = %s AND stock + %s >= 0",
            (delta, product_id, expected_version, delta),
        )
        if cur.rowcount != 1:
            conn.rollback()
            raise RuntimeError("conflict or insufficient stock")
        cur.execute(
            "INSERT INTO stock_history (product_id, delta, source, created_at) "
            "VALUES (%s, %s, %s, NOW())",
            (product_id, delta, source),
        )
    conn.commit()
```

この関数は在庫の増減を、`version` が期待値と一致するときだけ反映します。これが楽観ロックです。同時に別の更新が入っていれば `rowcount` が0になり、例外で止まります。`stock + %s >= 0` の条件で、在庫のマイナスも防ぎます。履歴の挿入は同じトランザクション内で行うので、在庫だけ変わって履歴がない状態は起きません。`stock_history` テーブルは別途作る前提です。

## 競合・重複・失敗への備え：エラー通知と再試行

この案件では、更新の競合や重複を防ぐ仕組み、エラー通知、再試行処理を実装しました。一般に、外部APIへの反映では次の三つを分けて考えると整理しやすくなります。

- 競合：同時更新。上のバージョン確認で検出する
- 重複：同じ更新要求の二重処理。要求ごとに一意なキーを持たせて弾く
- 失敗：通信エラーや相手側の障害。再試行し、尽きたら通知する

### 再試行の例

```python:retry.py
import time

def push_with_retry(send, payload, max_attempts=4, base_delay=2):
    for attempt in range(1, max_attempts + 1):
        try:
            return send(payload)
        except ConnectionError as e:
            if attempt == max_attempts:
                notify_error(payload, e)
                raise
            time.sleep(base_delay * 2 ** (attempt - 1))

def notify_error(payload, error):
    # 実運用ではメールやチャットへ送る。ここでは標準出力のみ
    print(f"FAILED: {payload} / {error}")
```

待ち時間を2秒、4秒、8秒と伸ばし、最後まで失敗したら通知します。再試行は、相手に同じ更新を複数回送る可能性があります。そのため、送る内容は「増減」ではなく「この時点の絶対数量」にするほうが安全です。絶対数量なら、二重に届いても結果は変わりません。この点は設計で重視したい部分です。

## 結果：在庫更新作業の約80%を自動化

結果として、在庫更新作業の約80%を自動化し、複数チャネルの管理負担を減らしました。残りの部分については、案件の記録に内訳がないため、ここでは触れません。

## 同じ問題に直面したら最初にやること3つ

- 商品の正本を決め、全サイトのコードを対応表に集める。突き合わせで見つかる未対応や重複が、最初の成果になる
- 一意制約で不整合を拒否する。運用ルールより、DBの制約のほうが確実である
- 更新履歴とエラー通知を先に入れる。自動化の後で「なぜずれたか」を追えるようにするためである

## まとめ

在庫同期の難しさは、通信より「同じ商品とは何か」の定義にあります。私なら商品マスターを先に統一し、その上にAPI、バッチ、履歴、通知、再試行を載せます。まずコードの対応表を作ることをお勧めします。

---

私は「Web・業務システム／アプリ開発」をお仕事としてお受けしています。複数の販売サイトの在庫統合や商品マスターの整理は、まさにこの領域のご相談です。
→ [Web・業務システム／アプリ開発について](https://shanaiai.com/services/system/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
