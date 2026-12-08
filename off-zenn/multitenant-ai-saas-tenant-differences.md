---
title: 複数企業のAI基盤で「企業ごとの違い」を設定に逃がした話：マルチテナントSaaS開発で私が決めたこと
emoji: 🧩
type: tech
topics:
  - ai
  - rag
  - fastapi
  - postgresql
  - saas
published: false
---

<!-- autopilot: not published, these checks still failed:
- textlint (line 303): 文末が"。"で終わっていません。
理由: 句点は文の境界を明確にし、読み手の理解を助けます
修正: 適切な文末表現で文を完結させ、句点を追加してください
例: 「〜です。」「〜ます。」「〜でした。」など
-->

## 要点

企業ごとに違うデータ構造・権限・業務フローを持つAI SaaSでは、「違い」をコードの分岐ではなく設定とデータに逃がす設計にしました。最初に決めるのは、企業の境界を超えないことです。回答品質の議論は、その後に評価用データセットで行います。

本記事は、マルチテナントのRAG基盤を設計する方に向けて書いています。案件の事実は短く述べ、構成例のコードは「私ならこう書く」という形で示します。

## 案件の状況：企業ごとに違うデータ・権限・業務フロー

私が関わったのは、中堅IT企業向けのAIエージェント・マルチテナントSaaSの開発です。期間は2024年4月から2026年7月で、7名のチームでした。内訳はPM1名、AIエンジニア2名、バックエンド2名、フロントエンド1名、インフラ1名です。

私の役割はAIエンジニア兼テックリードでした。担当は次のとおりです。

- アーキテクチャ設計
- RAG構築
- LLM連携
- API・DB設計
- マルチテナント化
- クラウド構築
- コードレビュー

スタックはPython、FastAPI、Next.js、TypeScript、OpenAI API、PostgreSQL、AWS、Dockerです。

課題は、企業ごとに異なるデータ構造・権限・業務フローに対応しながら、情報漏えいを防ぐことでした。同時に、AIの回答品質・速度・運用コストも両立させる必要がありました。

## 最初に課題をどう整理したか

課題は一つの塊に見えますが、性質の違う二つに分けて考えるのが有効です。

### 1. 漏えい防止は「絶対に破れない制約」

他社の文書が他社のユーザーの回答に混ざることは、品質低下では済みません。信頼を失う事故です。そのため、次の方針にします。

- 運用や心がけではなく、構造で防ぐ
- アプリのバグが一つあっても越境しないよう、層を重ねる
- 越境しないことをテストで継続的に確認する

### 2. 回答品質・速度・コストは「トレードオフ」

こちらは正解が一つに決まらず、数値を見ながら調整するものです。次の三つはどれも他の二つと引き換えになります。

- 検索件数を増やす
- 大きなモデルを使う
- リランキングを入れる

だから、測れる状態を先に作ります。評価用データセットとログがその土台です。

### 3. 企業差は三種類に分類する

企業ごとの違いは、次の三つに分けると設計しやすくなります。

- データの違い：項目名、文書形式、メタデータ
- 権限の違い：ロールの種類、閲覧範囲
- 業務フローの違い：有効なエージェント、プロンプトの方針、出力形式

私なら、この三つをすべて「テナント設定」として外出しできるか、最初に検討します。コードに `if tenant == "A"` を一行でも書いたら、そこからスケールしなくなるからです。

## 選んだ構成：企業単位のデータ分離とロール別権限、API認証

実装した要素は、企業単位のデータ分離、ロール別権限、文書のインデックス化とベクトル検索、RAG回答生成、API認証です。以下のコードは、その考え方を示す**構成例**です。実際のコードそのものではありません。

### 認証：テナントをリクエストの外から決める

テナントIDはリクエストボディやクエリから受け取りません。検証済みトークンの claims から取り出します。クライアントが書き換えられる値を、境界の判断に使わないためです。

```python:auth.py
from dataclasses import dataclass
from fastapi import Header, HTTPException

ROLE_RANK = {"member": 1, "manager": 2, "admin": 3}


@dataclass(frozen=True)
class Principal:
    tenant_id: str
    user_id: str
    role: str

    @property
    def rank(self) -> int:
        return ROLE_RANK[self.role]


def verify_token(token: str) -> dict:
    """署名・有効期限・audience を検証して claims を返す。
    実装は利用する認証基盤のライブラリに合わせる。"""
    raise NotImplementedError


async def get_principal(authorization: str = Header(...)) -> Principal:
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="invalid token")
    try:
        claims = verify_token(authorization.removeprefix("Bearer "))
        role = claims["role"]
        if role not in ROLE_RANK:
            raise ValueError("unknown role")
        return Principal(claims["tenant_id"], claims["sub"], role)
    except Exception:
        raise HTTPException(status_code=401, detail="invalid token")
```

`Principal` は以降のすべての処理に渡る「誰が、どの企業で、どのロールか」の唯一の情報源です。未知のロールは拒否します。

### データ分離：アプリ層とDB層の二重で守る

分離方式には主に三つの選択肢があります。

- 企業ごとにDBを分ける
- 企業ごとにスキーマを分ける
- 共有テーブルに `tenant_id` を持たせる

前の二つは分離が強い一方で、企業数が増えると運用が重くなります。マイグレーションの適用先が増えるからです。三つ目は軽い一方で、WHERE句の書き忘れが事故に直結します。

私なら共有テーブルを選び、PostgreSQLのRow Level Security（RLS）でその弱点を補います。アプリがWHERE句を忘れても、DBが越境を止めます。

```sql:schema.sql
CREATE TABLE chunks (
  id          bigserial PRIMARY KEY,
  tenant_id   uuid    NOT NULL,
  document_id uuid    NOT NULL,
  min_rank    int     NOT NULL DEFAULT 1,  -- 閲覧に必要なロールの下限
  content     text    NOT NULL,
  metadata    jsonb   NOT NULL DEFAULT '{}',
  embedding   vector(1536) NOT NULL        -- pgvector を使う場合の例
);

ALTER TABLE chunks ENABLE ROW LEVEL SECURITY;
ALTER TABLE chunks FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON chunks
  USING (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid);
```

ポイントは三つあります。

- `FORCE ROW LEVEL SECURITY` で、テーブル所有者にもポリシーを適用する
- 設定が未指定なら `NULL` になり、何も返さない（安全側に倒れる）
- アプリが接続するDBロールは、スーパーユーザーにも `BYPASSRLS` 属性付きにもしない。これらはRLSを素通りするため

私なら `metadata` はJSONBにします。企業ごとに違う項目をスキーマ変更なしで入れられるためです。

### 検索：テナントとロールを必ずトランザクション内で設定する

```python:retrieval.py
import asyncpg
from auth import Principal


async def search_chunks(
    pool: asyncpg.Pool, p: Principal, query_vec: list[float], top_k: int
) -> list[asyncpg.Record]:
    vec = "[" + ",".join(f"{x:.6f}" for x in query_vec) + "]"
    async with pool.acquire() as conn:
        async with conn.transaction():
            # 第3引数 true = トランザクション内のみ有効（接続プールへの持ち越し防止）
            await conn.execute(
                "SELECT set_config('app.tenant_id', $1, true)", p.tenant_id
            )
            return await conn.fetch(
                """
                SELECT id, document_id, content, metadata
                FROM chunks
                WHERE min_rank <= $1
                ORDER BY embedding <=> $2::vector
                LIMIT $3
                """,
                p.rank, vec, top_k,
            )
```

`set_config` の第3引数を `true` にするのが重要です。これを `false` にすると設定が接続に残ります。接続プールで別の企業のリクエストに引き継がれる事故につながります。

ロールの絞り込みは `min_rank <= $1` で行います。ベクトル検索の**前**にフィルタするため、権限のない文書が上位候補に入ることもありません。

### 企業差：設定モデルに集約する

業務フローの違いは、型のある設定として一か所に集めます。

```python:tenant_config.py
from pydantic import BaseModel, Field


class TenantConfig(BaseModel):
    enabled_agents: list[str] = Field(default_factory=lambda: ["search"])
    top_k: int = Field(default=5, ge=1, le=20)
    system_prompt_suffix: str = ""
    answer_language: str = "ja"
    require_citations: bool = True
    metadata_labels: dict[str, str] = Field(default_factory=dict)
```

企業ごとの設定はDBの行（JSONB）として持ち、読み込み時にこのモデルで検証します。エージェントを追加するときは、次の二つだけで済みます。

- エージェントの実装を追加する
- 各企業の `enabled_agents` に名前を足す

企業別の拡張も、まず設定で表現できないかを考えます。コード分岐が必要になったときは、拡張ポイント（インターフェース）を一つ作ってそこに寄せます。

## 品質を守る：参照元表示・ログ・エラー監視・評価用データセット

構成面では、回答の参照元表示、ログ管理、エラー監視、評価用データセットでの品質検証を整備しました。以下も、設計の考え方を示す例です。

### 参照元表示

回答には、根拠にした文書へのリンクを必ず付けます。理由は二つあります。

- ユーザーが自分で裏取りできる
- 誤答の原因を「検索が外れたのか、生成が外れたのか」に切り分けられる

私なら、LLMに出典IDを返させるときは、検索結果に含まれるIDだけを許可します。モデルが挙げたIDを検証せずに表示すると、存在しない出典が出ます。

```python:citations.py
def validate_citations(answer_ids: list[int], retrieved_ids: set[int]) -> list[int]:
    """検索結果に無いIDは破棄する。"""
    return [i for i in answer_ids if i in retrieved_ids]
```

`require_citations` が有効な企業で、有効な出典が一件もないときは、断定せず「根拠が見つかりませんでした」と返す設計にします。

### ログ

次の項目を構造化ログとして残します。ここでも `tenant_id` を必ず含めます。

- リクエストID
- テナントID
- ユーザーID
- 使ったエージェント名
- 取得したチャンクID
- 各段階の所要時間
- トークン使用量

トークン使用量はコスト管理に使います。企業ごとに集計できると、設定で `top_k` やモデルを調整する根拠になります。質問本文は機微情報を含みうるため、保存するかどうかと期間は契約に合わせて決めます。

### エラー監視

LLM連携では、外部APIのタイムアウトやレート制限が日常的に起きます。私なら次のように分けて監視します。

- 再試行してよいエラー（タイムアウト、一時的な失敗）
- 再試行しても無駄なエラー（入力不正、権限エラー）
- 認可の拒否（異常な増加は攻撃や設定ミスの兆候）

アラートはテナント単位でも見られるようにします。一社だけの不調が全体平均に埋もれるからです。

### 評価用データセット

変更のたびに品質が落ちていないかを、手作業の確認で守るのは限界があります。私なら、質問と期待する出典のペアをJSONLで持ちます。

```json:eval/tenant_a.jsonl
{"tenant": "a", "role": "member", "question": "経費精算の締め日は?", "expected_doc_ids": ["d-101"]}
{"tenant": "a", "role": "member", "question": "役員報酬の規程は?", "expected_doc_ids": [], "must_not_see": ["d-900"]}
```

（上は形式を示す仮の例です。）二行目のように、**見えてはいけない文書**も評価対象にします。

```python:eval/run_eval.py
import json


def evaluate(path: str, search) -> dict:
    hit = total = leaks = 0
    for line in open(path, encoding="utf-8"):
        case = json.loads(line)
        got = {str(c["document_id"]) for c in search(case)}
        if case["expected_doc_ids"]:
            total += 1
            hit += bool(got & set(case["expected_doc_ids"]))
        leaks += len(got & set(case.get("must_not_see", [])))
    return {"recall": hit / total if total else None, "leaks": leaks}
```

`search` はテスト対象の検索関数です。`leaks` が0以外ならCIを落とします。品質指標は閾値を決めて監視し、漏えい指標は常に0を要求します。これで二つの課題の性質の違いを、そのままテストに反映できます。

## 結果

複数企業が安全に使えるAI業務基盤を構築できました。社内情報検索と問い合わせ対応を効率化できています。構成はAIエージェントの追加や企業別の機能拡張にも対応できます。数値の改善幅など、ここに書いた以外の成果は記載しません。

## 同じ課題に直面したら最初にやること

最初の一週間は、実装より前に次の順で進めます。以下は私の提案であり、案件で実際にこの順番で進めたという意味ではありません。

1. **境界を文章にする。** 「何が、誰に見えてはいけないか」を一枚にまとめる。たとえば「A社のユーザーは、B社の文書・ログ・埋め込みのいずれにも到達できない」といった書き方がある。
2. **企業差を三分類する。** データ、権限、業務フローに分け、どれが設定で表現でき、どれが拡張ポイントを要するかを洗い出す。
3. **越境テストを先に書く。** 二社分のダミーデータを用意し、「他社の文書が返らない」テストを実装より前に作る。
4. **評価データセットを小さく始める。** 各社数十件の質問でも構わない。測れる状態にしてから、モデルや検索件数を議論する。
5. **ログにテナントIDを入れる。** 後から足すのは難しいので、最初から入れる。

:::message
テナントIDはリクエストの値ではなく、検証済みトークンから決めます。さらにDB側のRLSで二重に守る構成を、私は最初の選択肢として検討します。
:::

## 落とし穴

- 接続プールにテナント設定を持ち越す（`set_config` のローカル指定で防ぐ）
- ベクトル検索の後に権限で絞り込み、件数が不足する（検索前にフィルタする）
- キャッシュのキーに `tenant_id` を入れ忘れる
- 企業ごとの個別対応をコード分岐で足し、設定との二重管理になる
- RLSを有効にしても、接続ロールが所有者やスーパーユーザーで素通りしている

## まとめ

- 企業差はデータ・権限・業務フローに分け、設定に逃がす。
- 漏えい防止は構造とテストで守り、品質・速度・コストは測って調整する。
- 参照元表示、ログ、エラー監視、評価用データセットがその土台になる。

---

私は「AIチャットボット・社内文書検索（RAG）」をお仕事としてお受けしています。企業ごとの権限やデータの違いを安全に扱うRAG基盤の設計は、本記事で述べた考え方がそのまま当てはまる領域です。
→ [AIチャットボット・社内文書検索（RAG）について](https://shanaiai.com/services/ai-chatbot/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
