---
title: 配送状況の確認を約70%短縮した案件と、ステータス更新口を一本化する設計の考え方
emoji: 🚚
type: tech
topics:
  - nodejs
  - react
  - postgresql
  - api
published: true
published_at: 2026-12-11 09:00
---

配送状況の確認にかかる時間を約70%短縮した案件がありました。この種の課題で、私なら一番効く判断として「ステータスの更新口を一本にすること」を挙げます。この記事は、配送・運行管理や、複数の表に状況が散らばる業務システムを作る、または引き継ぐエンジニアの方向けです。案件で実際にやったことと、同じ課題に向き合うときに私ならどう始めるかを分けて書きます。

## 始まりの状況：配送状況が電話と管理表に散らばっていた

対象は、中堅物流会社向けの配送・運行管理システム開発です。期間は2018年4月から2019年2月で、体制は6名（PM1・エンジニア3・物流業務担当2）でした。私はフルスタックエンジニアとして、画面・API・DB設計、配送情報管理、地図連携、テストを担当しました。

課題は、配送状況が電話や複数の管理表に分散していたことです。管理者が最新の状況をつかむまでに時間がかかっていました。

この手の問題で本当に困るのは、表が複数あること自体より「どれが最新か分からないこと」です。誰かが電話で聞いた内容を、別の誰かが別の表に書く。そうなると、同じ配送に対して複数の「事実」が並びます。

## 検討した選択肢：既存の管理表を整えるか、更新の入口を一本化するか

案件の記録として確かに言えるのは、一覧・担当者別検索・地図表示・ステータス更新・配送履歴を実装し、API連携で更新と共有を効率化した、という点です。以下の比較は、一般的な判断軸として書きます。

### 案A：既存の管理表を整える

表の書式を揃え、共有の運用ルールを決める案です。導入は軽く、現場の抵抗も小さいです。

一方で、更新の入口が複数のまま残ります。書式が揃っても、最新かどうかの保証は人の注意力に頼ることになります。

### 案B：更新の入口を一本化する

ステータスを書き換える経路をAPIひとつに絞り、一覧も地図も履歴もそこから派生させる案です。初期の実装コストはかかります。

ただし「表示は常に更新結果の写し」になるので、食い違いが構造的に起きにくくなります。私なら案Bを選びます。

私なら、情報が分散していて「どれが正しいか」が争点になっている現場では案Bを選びます。表を整えても、入口が複数ある限り同じ問題が再発するからです。

## 選んだ構成：ステータス更新API・配送履歴・地図表示

構成はReact、Node.js（Express）、PostgreSQL、REST API、Google Maps APIです。ここからのコードは、考え方を示すための一般的な例です。案件の実コードやテーブル定義そのものではありません。

### 現在値と履歴を同時に書く

ポイントは、配送の現在ステータスと履歴を同じトランザクションで更新することです。現在値だけを上書きすると、いつ誰が変えたか追えません。履歴だけだと、一覧のたびに集計が必要になります。

```sql:schema.sql
CREATE TABLE deliveries (
  id          BIGSERIAL PRIMARY KEY,
  driver_id   BIGINT NOT NULL,
  status      TEXT NOT NULL DEFAULT 'pending'
              CHECK (status IN ('pending','picked_up','in_transit','delivered','failed')),
  lat         DOUBLE PRECISION,
  lng         DOUBLE PRECISION,
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE delivery_events (
  id           BIGSERIAL PRIMARY KEY,
  delivery_id  BIGINT NOT NULL REFERENCES deliveries(id),
  from_status  TEXT NOT NULL,
  to_status    TEXT NOT NULL,
  note         TEXT,
  created_by   TEXT NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX ON delivery_events (delivery_id, created_at);
CREATE INDEX ON deliveries (driver_id, status);
```

`deliveries` が現在値、`delivery_events` が追記専用の履歴です。CHECK制約で、想定外のステータス文字列がDBに入らないようにしています。担当者別検索を想定して `driver_id` と `status` に索引を張っています。

### 更新APIは一本だけにする

```js:routes/status.js
import express from "express";
import pg from "pg";

const pool = new pg.Pool(); // 接続情報は環境変数から読む
export const router = express.Router();

// 許可する遷移。ここに無い変更は拒否する
const TRANSITIONS = {
  pending: ["picked_up", "failed"],
  picked_up: ["in_transit", "failed"],
  in_transit: ["delivered", "failed"],
  delivered: [],
  failed: ["pending"],
};

router.post("/deliveries/:id/status", async (req, res) => {
  const id = Number(req.params.id);
  const { to, note, lat, lng } = req.body;
  const user = req.user?.name ?? "unknown";

  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const cur = await client.query(
      "SELECT status FROM deliveries WHERE id = $1 FOR UPDATE",
      [id]
    );
    if (cur.rowCount === 0) {
      await client.query("ROLLBACK");
      return res.status(404).json({ error: "not_found" });
    }
    const from = cur.rows[0].status;
    if (!TRANSITIONS[from]?.includes(to)) {
      await client.query("ROLLBACK");
      return res.status(409).json({ error: "invalid_transition", from, to });
    }
    await client.query(
      `UPDATE deliveries
         SET status = $1, lat = COALESCE($2, lat),
             lng = COALESCE($3, lng), updated_at = now()
       WHERE id = $4`,
      [to, lat ?? null, lng ?? null, id]
    );
    await client.query(
      `INSERT INTO delivery_events
         (delivery_id, from_status, to_status, note, created_by)
       VALUES ($1, $2, $3, $4, $5)`,
      [id, from, to, note ?? null, user]
    );
    await client.query("COMMIT");
    res.json({ id, status: to });
  } catch (e) {
    await client.query("ROLLBACK");
    res.status(500).json({ error: "internal" });
  } finally {
    client.release();
  }
});
```

各部分の役割は次のとおりです。

- `FOR UPDATE`：同じ配送への同時更新を直列化し、遷移判定が古い値に基づくのを防ぐ。
- `TRANSITIONS`：遷移表である。画面からの誤操作や二重送信を409で弾ける。
- 同一トランザクション：現在値と履歴の片方だけが書かれる状態を作らない。

`req.user` の認証部分は省略しています。本番では認証ミドルウェアを必ず前段に置いてください。

### 一覧・地図・履歴は読み取り専用にする

一覧は `deliveries` を `driver_id` や `status` で絞って返すだけです。履歴は `delivery_events` を時系列で返します。地図はフロントで一覧のレスポンスの `lat` と `lng` をマーカーにします。

```jsx:DeliveryMap.jsx
import { GoogleMap, Marker, useJsApiLoader } from "@react-google-maps/api";

export function DeliveryMap({ deliveries }) {
  const { isLoaded } = useJsApiLoader({
    googleMapsApiKey: import.meta.env.VITE_MAPS_KEY, // 環境変数。コードに直書きしない
  });
  if (!isLoaded) return null;
  return (
    <GoogleMap
      mapContainerStyle={{ width: "100%", height: "480px" }}
      center={{ lat: 35.68, lng: 139.76 }}
      zoom={10}
    >
      {deliveries
        .filter((d) => d.lat != null && d.lng != null)
        .map((d) => (
          <Marker key={d.id} position={{ lat: d.lat, lng: d.lng }} title={d.status} />
        ))}
    </GoogleMap>
  );
}
```

表示側に更新ロジックを持たせないことが肝心です。一覧も地図も同じ現在値を見るので、画面ごとの食い違いが起きません。センター座標は例示の値です。

## 結果：配送状況の確認にかかる時間を約70%短縮

結果として、配送状況の確認にかかる時間を約70%短縮できました。おそらく、電話や複数の管理表を見比べる作業が、一覧と地図を見る作業に置き換わったことが大きいと考えます。ただし、短縮の要因ごとの内訳は案件の記録にないため、断定はしません。

## 同じ課題に向き合うなら最初にやること

ここからは、私ならこうするという話です。

### 1. 状況の「書き手」と「読み手」を洗い出す

誰がどの手段で状況を書き換えているかを、まず一覧にします。たとえば、ドライバーが電話で報告し、事務担当が表Aに転記し、別の担当者が表Bにも写している、という流れがあるとします。この場合、書き換えの入口は3つです。まずここを数えます。

### 2. ステータスの遷移を紙に書く

画面より先に、状態と許可する遷移を決めます。上のコードの `TRANSITIONS` に相当するものです。業務担当者と一緒に書くと、例外運用（再配達など）が早く出てきます。

### 3. 現在値と履歴を同時に書く最小のAPIを作る

画面は後からで構いません。私なら最初に更新APIと履歴テーブルだけを作り、既存の表をその結果から出力して並走させます。ずれが見つかれば、入口の抜けが分かります。

### 4. 一覧から作る

地図は見栄えが良いのですが、価値の中心は「最新が一か所で分かる」ことです。一覧と担当者別検索を先に出し、地図は次に回します。

## 落とし穴

- 遷移表を作らず、自由にステータスを書き換えられるようにすると、入口を絞った意味が薄れる。
- 履歴を後付けにすると、導入前の経緯が残らない。最初から入れるのが望ましい。
- 現場が使いにくい更新画面だと、電話と表に戻る。更新操作は最小の手数にする。
- 位置情報は更新時に取る設計にすると、取得タイミングの運用ルールが必要である。早めに業務側と合意しておく。
- 地図APIのキーは環境変数で管理し、利用元の制限を設定する。

## まとめ

- 分散した状況管理は、表の整備より更新の入口の一本化で解くのが私の方針である。
- 現在値と履歴は同一トランザクションで書き、一覧・地図・履歴は読み取りに徹させる。
- この案件では配送状況の確認にかかる時間を約70%短縮できた。
- 最初の一手は、書き手の洗い出しと遷移表の作成である。

---

私は「Web・業務システム／アプリ開発」をお仕事としてお受けしています。配送状況のように複数の表に分散した業務情報を、更新API・履歴・一覧にまとめる設計は、このサービスの典型的な領域です。
→ [Web・業務システム／アプリ開発について](https://shanaiai.com/services/system/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
