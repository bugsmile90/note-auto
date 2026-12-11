---
title: 認証・認可がバラバラな既存アプリで、まず「どこに穴があるか」を棚卸しした話：OWASP観点の調査と再テスト
emoji: 🔐
type: tech
topics:
  - security
  - owasp
  - nodejs
  - typescript
  - oauth
published: true
published_at: 2026-12-13 09:00
---

認証・認可の実装が機能ごとにばらばらな既存アプリでは、修正に着手する前に「どこに穴があるか」を一覧にする棚卸しが最初の一手になります。私が担当した中堅IT企業向けWebアプリの改善案件では、調査、修正、再テストの順で進め、認証・認可の処理を統一できました。この記事では、その案件の流れと、持ち帰って使える棚卸し表の考え方、TypeScriptの実装例とテスト例を紹介します。既存システムのセキュリティを引き継いだバックエンドエンジニアや、これから診断を依頼する立場の方に向けた内容です。

## 案件の状況：機能ごとに認証・権限の実装がばらばらだった

案件は2022年4月から2023年2月まで続いた、中堅IT企業向けWebアプリのセキュリティ強化です。体制はPM1名、エンジニア3名、運用担当1名の5名でした。私の役割はバックエンド側で、既存システム調査、認証設計、API保護、権限管理、セキュリティテストを担当しました。スタックはNode.js、TypeScript、PostgreSQL、AWSで、認証にはOAuth 2.0とJWTを使いました。

課題は次の2点でした。

- 機能ごとに認証・権限管理の実装がばらばらで、アクセス制御に一貫性がないこと
- 不適切なデータアクセスへの対策が必要だったこと

機能ごとに別々の人が別々の時期に作った既存アプリでは、こうした状態になりがちです。ある画面は独自のセッション確認、別のAPIはトークン検証のみ、また別の処理は画面側でボタンを隠しているだけ、といった具合です。一般に、このような状態では「全体として安全か」を誰も説明できなくなります。

## 最初に直さず、まず棚卸しを選んだ理由

穴が見えた箇所から順に直したくなりますが、私なら先に棚卸しをします。理由は3つあります。

1. 直す対象の全体量が分からないまま修正すると、同じ種類の穴を別の機能に残しやすい。
2. 修正の優先度を、影響の大きさで決められる。
3. 再テストの範囲を、表そのものから決められる。

アクセス制御の不備は、実際に多い問題です。[OWASP Top 10:2025のA01](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/)によると、アクセス制御の不備は1位を維持しており、テストされたアプリケーションの100%に何らかの形で見つかっています。また同ページには、アクセス制御の仕組みを一度実装して、アプリ全体で再利用することが防御策として挙げられています。つまり「統一する」ことは、見た目の整理ではなく、防御策そのものです。

そのためには、統一先の姿を決める前に、現状の差異を把握する必要があります。これが棚卸しです。

## 棚卸し表に載せた観点（認証・認可・入力値検証・操作ログ）

棚卸しの単位は、画面ではなくAPIエンドポイント（と、それに相当する処理）にします。画面はボタンを隠せますが、攻撃者はAPIを直接呼べるからです。私なら、次のような表を作ります。

| エンドポイント | 認証 | 認可（ロール） | 所有者チェック |
|---|---|---|---|
| GET /api/orders/:id | JWT検証あり | なし | なし |
| POST /api/users | 独自セッション | 管理者のみ | 対象外 |
| DELETE /api/files/:id | なし | なし | なし |

上の3行は、観点の使い方を示すためのたとえばの例です。実在の案件のデータではありません。さらに、別の表かシートで次の観点も同じ行に紐づけます。

### 認証

- 何で本人確認しているか（独自セッション、JWT、APIキーなど）
- トークンの署名アルゴリズム、有効期限、失効の方法
- 認証なしで到達できる経路が意図したものか

### 認可

- ロールや権限の判定が、どこで行われているか（共通層か、各ハンドラか）
- 「管理者かどうか」だけでなく、「その行のデータの持ち主か」まで見ているか
- 何も指定がなければ拒否する、deny by defaultになっているか

### 入力値検証

- パスパラメータ、クエリ、ボディの型と範囲を検証しているか
- SQLを文字列連結で組み立てていないか
- 受け取った値を、そのままDBの更新項目に流していないか

### 操作ログ

- 誰が、いつ、何に対して、何をしたかが残るか
- 認可エラーなど拒否された操作も残るか
- ログにトークンや個人情報を書き出していないか

行ごとに「差異」が見えると、どの実装を標準にするかが決めやすくなります。穴の重大度は、データの機微度と到達しやすさの掛け算で、高・中・低の3段階程度に分けます。細かく採点しすぎると、棚卸し自体が終わらなくなります。

## 脆弱性につながる処理の修正と再テスト

案件では、脆弱性につながる処理を調べて修正し、再テストしました。ここでは、同じ状況で私ならこうする、という実装例を示します。これは案件のコードそのものではありません。

### 認証と認可を共通ミドルウェアに寄せる

ポイントは、認証、ロール判定、所有者判定を共通の関数にして、各ハンドラが個別に書かないことです。次の例はExpressとjoseを使った最小構成です。

```ts:auth.ts
import type { Request, Response, NextFunction } from "express";
import { jwtVerify } from "jose";

export type Role = "admin" | "member";
export interface AuthUser { id: string; role: Role }

const secret = new TextEncoder().encode(process.env.JWT_SECRET);

declare module "express-serve-static-core" {
  interface Request { user?: AuthUser }
}

export async function requireAuth(req: Request, res: Response, next: NextFunction) {
  const header = req.header("authorization") ?? "";
  const token = header.startsWith("Bearer ") ? header.slice(7) : "";
  if (!token) return res.status(401).json({ error: "unauthorized" });
  try {
    const { payload } = await jwtVerify(token, secret, {
      algorithms: ["HS256"],
      issuer: process.env.JWT_ISSUER,
      audience: process.env.JWT_AUDIENCE,
    });
    req.user = { id: String(payload.sub), role: payload.role as Role };
    next();
  } catch {
    res.status(401).json({ error: "unauthorized" });
  }
}

export function requireRole(...roles: Role[]) {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!req.user || !roles.includes(req.user.role)) {
      return res.status(403).json({ error: "forbidden" });
    }
    next();
  };
}
```

`jwtVerify`の`algorithms`を明示することで、想定外のアルゴリズムのトークンを受け付けません。`issuer`と`audience`も固定します。実際の運用では、OAuth 2.0の認可サーバーが発行するトークンなら、公開鍵で検証する構成が一般的です。ここでは短くするため共有鍵にしています。

### 所有者チェックはクエリ条件に埋め込む

IDを指定してデータを返すAPIで、ロールだけ見て所有者を見ない実装は、他人のデータを読める典型的な穴です。私なら、取得クエリの条件にユーザーIDを入れます。

```ts:orders.ts
import { Router } from "express";
import { Pool } from "pg";
import { z } from "zod";
import { requireAuth } from "./auth";

const pool = new Pool();
export const orders = Router();

const params = z.object({ id: z.string().uuid() });

orders.get("/api/orders/:id", requireAuth, async (req, res) => {
  const parsed = params.safeParse(req.params);
  if (!parsed.success) return res.status(400).json({ error: "bad_request" });

  const { rows } = await pool.query(
    "SELECT id, total, status FROM orders WHERE id = $1 AND owner_id = $2",
    [parsed.data.id, req.user!.id],
  );
  if (rows.length === 0) return res.status(404).json({ error: "not_found" });
  res.json(rows[0]);
});
```

ここでは3つのことをしています。zodでIDの形式を検証し、プレースホルダでSQLを組み立て、`owner_id`を条件に入れています。他人のIDを指定した場合は403ではなく404を返します。リソースの存在そのものを知らせないための選択です。管理者が全件を見られる要件なら、その分岐は共通層に置きます。

### 操作ログを同じ層で残す

認可の拒否を含めて、ログは共通層で残すと漏れません。

```ts:audit.ts
import type { Request, Response, NextFunction } from "express";

export function audit(req: Request, res: Response, next: NextFunction) {
  res.on("finish", () => {
    console.log(JSON.stringify({
      at: new Date().toISOString(),
      user: req.user?.id ?? null,
      method: req.method,
      path: req.route?.path ?? req.path,
      status: res.statusCode,
    }));
  });
  next();
}
```

ログにはパスのテンプレートを出し、実際のクエリ文字列やトークンは出しません。本番ではconsoleではなく、構造化ログの仕組みに送ります。

### 再テストは「穴の再現テスト」を残す

修正したら、棚卸し表の穴ごとに、その穴を突くテストを書いて自動テストに残します。私ならこうします。

```ts:orders.test.ts
import request from "supertest";
import { describe, it, expect } from "vitest";
import { app } from "./app";
import { tokenFor } from "./test-helpers";

describe("GET /api/orders/:id", () => {
  const otherUsersOrderId = "00000000-0000-4000-8000-000000000001";

  it("トークンなしは401", async () => {
    const res = await request(app).get(`/api/orders/${otherUsersOrderId}`);
    expect(res.status).toBe(401);
  });

  it("他人の注文は404", async () => {
    const res = await request(app)
      .get(`/api/orders/${otherUsersOrderId}`)
      .set("Authorization", `Bearer ${await tokenFor("user-a", "member")}`);
    expect(res.status).toBe(404);
  });

  it("不正なIDは400", async () => {
    const res = await request(app)
      .get("/api/orders/not-a-uuid")
      .set("Authorization", `Bearer ${await tokenFor("user-a", "member")}`);
    expect(res.status).toBe(400);
  });
});
```

`tokenFor`はテスト用のトークン発行ヘルパーで、各自で用意します。`otherUsersOrderId`はテストデータとして、user-a以外の持ち物にしておく前提です。

テストは、棚卸し表の行と1対1で対応させます。行が「済」になる条件を「穴を突くテストが通ること」と決めると、再テストの範囲と完了の定義が曖昧になりません。

## 結果：認証・認可を統一し、アクセス管理の運用負担を軽減

この案件の結果は、認証・認可の処理を統一し、アクセス管理の運用負担を軽減できたことです。安全に運用を続けられる基盤も整えました。実施した内容は、OAuth 2.0、トークン管理、ロールベースアクセス制御、入力値検証、API認可、操作ログの整備です。

運用負担が下がる理由は、一般に次のとおりです。権限の判定が1か所にあれば、ロールの追加や変更が1か所で済みます。調査の際にも、機能ごとの実装を読み比べる必要がなくなります。

## 同じ課題に直面したら、最初にやること3つ

1. **エンドポイント単位の棚卸し表を作る。** 認証、ロール、所有者チェック、入力値検証、ログの有無を1行ずつ埋める。画面ではなくAPIを単位にする。
2. **標準の実装を1つ決めて、共通層に置く。** 認証、認可、ログは各ハンドラに書かせない。未指定なら拒否の方針にする。
3. **穴ごとに再現テストを書く。** 修正と同時にテストを残し、表の行と対応させる。

### 落とし穴

- 画面側でボタンを隠すだけで認可した気になる。APIを直接呼ばれると破られる。
- ロール判定だけで所有者判定を忘れる。IDを書き換えるだけで他人のデータが見える。
- 棚卸しを完璧にしようとして終わらない。重大度の高い行から先に埋める。
- ログに機微情報を出してしまう。ログ自体が漏えい元になる。

## まとめ

ばらばらな認証・認可を直すときは、先に棚卸しで現状の差異を見えるようにします。次に共通層へ寄せ、穴ごとの再現テストで再テストします。この順序なら、修正の優先度も、完了の判断も、表を根拠に説明できます。

---

私は「不具合調査・コードレビュー・セキュリティ診断」をお仕事としてお受けしています。今回の棚卸しと再テストは、既存アプリの認証・認可を調査して修正する、まさにこの種のご依頼に当たります。
→ [不具合調査・コードレビュー・セキュリティ診断について](https://shanaiai.com/services/quality/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
