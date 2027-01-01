---
title: AIが書いたコードを「読んで責任を持つ」ために、RAG案件で私がレビューに入れる5つの観点
emoji: 🔍
type: tech
topics:
  - ai
  - rag
  - codereview
  - python
  - security
published: true
published_at: 2027-01-03 09:00
---

AIが書いたコードのレビューで、私が必ず人の目で読むのは「権限の絞り込み」「参照元」「拒否判定」「ログ」「評価データ」の5か所です。文法やスタイルはAIと静的解析に任せられます。しかしRAGでは、この5か所が壊れても動作は一見正常なままです。RAGやマルチテナント基盤のレビューを任される方、AI生成コードを本番に入れる責任者の方に向けて書きます。

## AIが書く時代にレビューで見るべきものは変わったか

変わったのは「読む量」ではなく「読む場所の優先順位」だと私は考えています。

AIが生成するコードは、構文が正しく、テストも通り、見た目も整っています。一方でRAGの事故は、テストが通るのに起きます。他社の文書が検索に混ざる。根拠のない回答が自信満々に返る。品質が少しずつ落ちても誰も気づかない。

私は中堅IT企業向けのマルチテナントSaaS開発で、AIエンジニア兼テックリードとしてコードレビューも担当しました。課題は、企業ごとに異なる権限を守って情報漏えいを防ぎつつ、回答品質と速度、コストを両立することでした。以降は、その領域で「ここは人が読むべきだ」と私が考える観点を、Pythonの例で示します。例はすべて説明用の仮のコードです。

## 観点1：テナント・権限の絞り込みがLLM呼び出しより前にあるか

最優先で見るのは、テナントとロールによる絞り込みが、検索の段階で効いているかです。生成後に回答から消す方式は避けたいです。LLMに渡した時点で、権限外の文書は漏れたものとして扱います。

AIが書きがちな危ないコードは次のようなものです。

```python:bad_search.py
def answer(question: str, user) -> str:
    # 全文書から検索してしまう
    chunks = vector_store.search(question, top_k=5)
    # 後から権限で落とすと、件数が減って品質も不安定になる
    chunks = [c for c in chunks if c.tenant_id == user.tenant_id]
    return llm.generate(question, chunks)
```

後段で絞る方式には2つ問題があります。実装漏れが1か所でもあれば漏れること。そして上位5件が他社文書で埋まり、自社の該当文書が落ちることです。

私ならフィルタを検索クエリの条件にし、テナントIDを呼び出し側の引数にできない形にします。

```python:good_search.py
from dataclasses import dataclass

@dataclass(frozen=True)
class AuthContext:
    tenant_id: str
    roles: frozenset[str]

def search_chunks(ctx: AuthContext, query_vec: list[float], top_k: int = 5):
    # tenant_id と roles は認証済みコンテキストからのみ取る
    sql = """
        SELECT id, document_id, content
        FROM chunks
        WHERE tenant_id = %(tenant_id)s
          AND allowed_roles && %(roles)s
        ORDER BY embedding <=> %(vec)s
        LIMIT %(top_k)s
    """
    return db.fetch_all(sql, {
        "tenant_id": ctx.tenant_id,
        "roles": list(ctx.roles),
        "vec": query_vec,
        "top_k": top_k,
    })
```

ここで演算子 `<=>` はpgvectorのコサイン距離を想定した書き方です。`AuthContext` はリクエストボディではなく、認証ミドルウェアで作ったものだけを受け取ります。

レビューでの確認点は次のとおりです。

- 検索関数にテナント条件のない経路が存在しないか
- テナントIDをクライアント入力から受け取っていないか
- キャッシュのキーにテナントIDとロールが含まれているか
- 再ランキングや要約など、検索後の処理が別の取得経路を持っていないか

キャッシュのキー漏れは、AIが生成したコードで見落としやすい部分です。質問文だけをキーにすると、他テナントの回答が返ります。

## 観点2：参照元の表示と一致チェックが回答に結びついているか

参照元を表示するだけでは不十分です。表示している参照元が、本当にその回答の根拠になっているかを確認します。よくあるのは、検索結果の上位を無条件に「参考文献」として並べる実装です。LLMが使っていない文書が並ぶと、利用者は誤って信頼します。

私ならLLMに根拠のチャンクIDを返させ、検索結果に含まれるIDだけを通します。

```python:citations.py
from pydantic import BaseModel

class Answer(BaseModel):
    text: str
    cited_chunk_ids: list[str]

def verify_citations(ans: Answer, retrieved_ids: set[str]) -> Answer:
    valid = [cid for cid in ans.cited_chunk_ids if cid in retrieved_ids]
    invalid = set(ans.cited_chunk_ids) - retrieved_ids
    if invalid:
        logger.warning("invalid_citation", extra={"ids": sorted(invalid)})
    if not valid:
        # 根拠を示せない回答は出さない
        raise NoGroundingError()
    return Answer(text=ans.text, cited_chunk_ids=valid)
```

ポイントは3つです。

- 検索で取得していないIDを、存在しないものとして落とす
- 有効な参照元が0件なら、回答を出さない
- 不正なIDの発生をログに残す

なお、IDの一致は「引用が実在する」ことしか保証しません。内容が回答を支持するかまでは別の問題で、これは観点5の評価データで見ます。

## 観点3：根拠不足で「分からない」と返す分岐が消えていないか

RAGで最も静かに消えるのが、拒否の分岐です。AIにコードを書き直させると、「親切に答える」方向に整理され、閾値判定や空結果の分岐が削られることがあります。差分が小さいので気づきにくいです。

```python:rag.py
MIN_SCORE = 0.35  # 値は評価データで決める

def generate_answer(ctx: AuthContext, question: str) -> dict:
    chunks = search_chunks(ctx, embed(question))
    grounded = [c for c in chunks if c.score >= MIN_SCORE]

    if not grounded:
        logger.info("refused_no_grounding", extra={"tenant": ctx.tenant_id})
        return {"text": "該当する情報が見つかりませんでした。", "sources": []}

    ans = call_llm(question, grounded)
    ans = verify_citations(ans, {c.id for c in grounded})
    return {"text": ans.text, "sources": ans.cited_chunk_ids}
```

ここで見るのは次の点です。

- 検索結果が空のとき、LLMを呼ばずに返しているか
- 閾値の値がハードコードではなく、設定と根拠を持っているか
- プロンプトに「文脈にない場合は分からないと答える」指示があるか
- 例外時に、フォールバックとしてLLM単体の回答を返していないか

最後の点は重要です。検索が失敗した際に、モデルの知識だけで答えるフォールバックを、AIは親切心で入れることがあります。RAGとしては、根拠のない回答を出す経路になります。

閾値の具体的な数値はモデルや距離関数で変わります。上の0.35は仮の値です。評価データで、拒否すべき質問と答えるべき質問の両方を流して決めます。

回帰を防ぐテストも、人が書いておく価値があります。

```python:test_refusal.py
def test_refuses_when_no_grounding(monkeypatch):
    monkeypatch.setattr("rag.search_chunks", lambda *a, **k: [])
    called = []
    monkeypatch.setattr("rag.call_llm", lambda *a, **k: called.append(1))
    res = generate_answer(ctx, "社内に存在しない制度について")
    assert res["sources"] == []
    assert not called  # LLMは呼ばれない
```

## 観点4：エラーとログが静かな品質劣化を拾えるか

RAGの障害は、例外にならず品質の低下として現れます。したがって `except Exception: return "エラーが発生しました"` のような実装は、私なら差し戻します。原因が何も残らないからです。

私が確認するログ項目は次のとおりです。

- リクエストID、テナントID（質問本文は個人情報や機密を含みうるので、扱いを決める）
- 検索件数、上位スコア、閾値で落ちた件数
- 拒否したか、その理由
- 参照元の検証で落ちたIDの数
- モデル名、レイテンシ、トークン数

```python:observability.py
import logging, time, uuid

logger = logging.getLogger("rag")

def log_request(ctx, *, hits, top_score, refused, invalid_cites, started):
    logger.info("rag_request", extra={
        "request_id": str(uuid.uuid4()),
        "tenant": ctx.tenant_id,
        "hits": hits,
        "top_score": top_score,
        "refused": refused,
        "invalid_cites": invalid_cites,
        "latency_ms": int((time.monotonic() - started) * 1000),
    })
```

これらを集計すれば、「拒否率が急に上がった」「上位スコアの平均が下がった」といった兆候を拾えます。インデックス更新の失敗や、埋め込みモデルの変更による劣化は、こうした指標に出ます。

エラー処理では、握りつぶしを禁止し、外部APIの失敗は分類して再試行とタイムアウトを明示させます。ログに秘密情報を出していないかも、人が見る項目です。

## 観点5：評価用の質問セットを通してから取り込む

AI生成の変更は、たとえ小さくても検索や回答に影響します。チャンク分割の設定、プロンプトの一文、埋め込みの変更。どれも単体テストでは検出できません。そこで、評価用の質問セットを通してからマージする運用を私は勧めます。

質問セットは、次の3種類を含めるのが基本です。

- 答えられる質問と、期待する参照文書
- 答えてはいけない質問(文書に根拠がないもの)
- 他テナントの文書にしか答えがない質問(権限の確認)

```python:eval_rag.py
import json, sys

def run_eval(path: str) -> dict:
    total = hit = refuse_ok = refuse_total = leak = 0
    for line in open(path, encoding="utf-8"):
        case = json.loads(line)
        ctx = AuthContext(case["tenant_id"], frozenset(case["roles"]))
        res = generate_answer(ctx, case["question"])
        if case["expect"] == "refuse":
            refuse_total += 1
            refuse_ok += res["sources"] == []
        else:
            total += 1
            hit += bool(set(res["sources"]) & set(case["expected_chunks"]))
        leak += any(s in case.get("forbidden_chunks", []) for s in res["sources"])
    return {"hit": hit, "total": total,
            "refuse_ok": refuse_ok, "refuse_total": refuse_total, "leak": leak}

if __name__ == "__main__":
    r = run_eval(sys.argv[1])
    print(r)
    sys.exit(1 if r["leak"] > 0 else 0)
```

`leak` が1件でもあれば失敗にするのがポイントです。精度は多少の上下を許容できますが、漏えいは許容できません。hit率や拒否の正答数は、前回の値と比べて悪化していないかをCIで確認します。

これは、私が文書解析RAGの案件で、評価用の質問データで検索精度と回答品質の改善を繰り返した経験と同じ考え方です。AIが生成するコードの量が増えるほど、この確認の価値は上がると私は見ています。

## 私ならこう運用する：人が必ず読む範囲とAIに任せる範囲

あくまで私見ですが、線引きは「間違えたときに静かに被害が出るか」です。

人が必ず読む範囲は次のとおりです。

- 認証・認可、テナント分離、検索クエリの条件
- キャッシュのキー設計
- 拒否判定の分岐と閾値
- 参照元の検証ロジック
- ログに出す項目と、出してはいけない項目
- 評価データと、その合否基準

AIに任せてよい範囲は次のとおりです。

- DTOやスキーマ、CRUDなど定型のコード
- テストの雛形(ただし期待値は人が確認する)
- リファクタリング(評価セットが通ることが条件)
- ドキュメントやコメントの下書き

運用の流れは次のとおりです。

1. 変更がどの範囲に触れるかを、PRのテンプレートに書かせる
2. 上記の「人が読む範囲」に触れる場合は、必ず人が差分を読む
3. 評価セットとテナント分離のテストをCIで必須にする
4. 本番では拒否率や上位スコアを監視し、変化があれば調べる

「読んで責任を持つ」とは、全行を読むことではありません。壊れると被害が静かに広がる箇所を特定し、そこは人が読み、残りは機械的な検証で守る。その設計をすることだと私は考えています。

## まとめ

- 権限の絞り込みは、検索クエリの段階で、認証済みコンテキストから行う
- 参照元は、取得済みIDとの一致を検証し、無効なら回答しない
- 拒否の分岐は、AIの書き直しで消えやすい。テストで固定する
- ログは、拒否率やスコアなど、静かな劣化を拾える項目を残す
- 評価セットを通し、漏えいが1件でもあれば止める

---
私は「不具合調査・コードレビュー・セキュリティ診断」をお仕事としてお受けしています。AI生成コードを含むRAG基盤の権限分離や拒否判定の確認は、まさにこのレビューの対象です。
→ [不具合調査・コードレビュー・セキュリティ診断について](https://shanaiai.com/services/quality/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
