---
title: RAGの回答に「参照元の一致チェック」を入れる：引用が本文に無い回答をPythonで弾く
emoji: 🔎
type: tech
topics:
  - rag
  - python
  - llm
  - fastapi
published: true
published_at: 2026-12-27 09:00
---

RAGの「参照元表示」だけでは、回答が根拠に基づく保証になりません。この記事では、回答中の引用文が検索結果のチャンク本文に実在するかをPythonで機械的に検証し、一致しない回答を弾く実装を示します。評価用質問で誤検知（正しい回答を弾く）と見逃し（誤った回答を通す）を測る方法も書きます。社内文書RAGを本番に出す、または出した後の品質に不安があるエンジニア向けです。

## 参照元を表示しても「根拠がある」とは限らない

RAGの回答に「参照: 就業規則.pdf p.12」のようなリンクを付けるのは、今や標準的な作りです。ただし、このリンクは多くの場合、次のどちらかで作られています。

- 検索で取得した上位チャンクのメタデータを、そのまま並べている
- LLMに「出典を書いて」と頼み、出てきた文字列を表示している

前者は「検索で引っかかった文書」であって、「回答の根拠」ではありません。後者はLLMが書いた文字列を信じているだけです。どちらも、回答の文と参照元の本文が対応しているかは確かめていません。

起こりやすい失敗は次のとおりです。

- 参照元の本文には「10日」とあるのに、回答は「15日」と書いている
- 参照元は正しい文書だが、書かれている条件（対象者・期間）が回答で落ちている
- 存在しないチャンクIDや、本文に無い引用文をLLMが作る

利用者は参照元が付いているだけで安心します。この安心感が誤回答の被害を大きくします。私は、参照元表示は「確認の手がかり」であって「保証」ではないと考えています。

私が関わった社内文書RAGの案件（中堅企業向け文書解析システム）では、回答に参照元を表示し、情報が足りないときは回答を控える仕組みにしました。評価用の質問データで検索精度と回答品質の改善も繰り返しました。この記事は、その「参照元つき・根拠不足は控える」方針をもう一歩進め、私ならこう実装するという内容です。以下のコードは、この記事用に書いた例です。

## 回答にチャンクIDと引用文を必ず返させる出力スキーマ

検証するには、回答を構造化して受け取る必要があります。ポイントは次の3つです。

- 回答できるかどうかを示す `answerable` を持たせる
- 引用は「チャンクID」と「チャンク本文からの逐語引用」のペアにする
- 根拠が無いときは `answerable=false` を許す

```python:schema.py
from pydantic import BaseModel, Field


class Citation(BaseModel):
    chunk_id: str
    quote: str = Field(description="chunk本文からの逐語引用。言い換え禁止")


class RagAnswer(BaseModel):
    answerable: bool
    answer: str
    citations: list[Citation] = Field(default_factory=list)
```

プロンプト側には次の趣旨を書きます。

- 回答は、渡したチャンクに書かれている内容だけで作る
- 各主張につき、根拠となる一文をそのまま `quote` に写す
- 根拠が足りなければ `answerable=false` にして、`answer` には理由を短く書く

JSONスキーマに沿った出力を強制する機能は、各LLM APIが提供しています。使い方はAPIや版で異なるので、実装時は利用するAPIの公式ドキュメントを確認してください。機能が使えない場合でも、JSONを返させてPydanticで `model_validate_json` するだけで十分に動きます。パースに失敗したら、それも検証失敗として扱います。

## 引用文が本文に存在するかを検証するPython実装

検証の中身は単純です。LLMの自己申告は信用せず、手元のチャンク本文と照合します。

```python:verify.py
import re
import unicodedata
from dataclasses import dataclass

from schema import RagAnswer

MIN_QUOTE_CHARS = 8


def normalize(text: str) -> str:
    text = unicodedata.normalize("NFKC", text).lower()
    return re.sub(r"\s+", "", text)


@dataclass
class VerifyResult:
    ok: bool
    reasons: list[str]


def verify(ans: RagAnswer, chunks: dict[str, str]) -> VerifyResult:
    if not ans.answerable:
        return VerifyResult(True, [])
    if not ans.citations:
        return VerifyResult(False, ["no_citation"])

    reasons: list[str] = []
    norm = {cid: normalize(body) for cid, body in chunks.items()}
    quoted: list[str] = []
    for c in ans.citations:
        q = normalize(c.quote)
        if c.chunk_id not in norm:
            reasons.append(f"unknown_chunk:{c.chunk_id}")
        elif len(q) < MIN_QUOTE_CHARS:
            reasons.append(f"quote_too_short:{c.chunk_id}")
        elif q not in norm[c.chunk_id]:
            reasons.append(f"quote_not_in_chunk:{c.chunk_id}")
        else:
            quoted.append(q)

    joined = "".join(quoted)
    for n in sorted(set(re.findall(r"\d+(?:\.\d+)?", normalize(ans.answer)))):
        if n not in joined:
            reasons.append(f"number_not_in_quotes:{n}")
    return VerifyResult(not reasons, reasons)
```

`chunks` には、そのリクエストで実際にLLMへ渡したチャンクだけを入れます。`{チャンクID: 本文}` の辞書です。全文書を入れると、検索に出ていない文書の引用も通ってしまいます。

各チェックの意味は次のとおりです。

- `normalize`: NFKCで全角半角や互換文字を揃え、小文字化し、空白と改行を除く。PDF抽出では改行位置が変わりやすく、空白を無視しないと誤検知が増える
- `unknown_chunk`: 渡していないチャンクIDを引用した場合。IDの捏造を弾く
- `quote_too_short`: 数文字の短い引用は偶然一致するため、最小文字数を設ける。8は出発点の値で、後述の評価で調整する
- `quote_not_in_chunk`: 引用文が、指定チャンクの本文に部分文字列として存在しない場合。これが中心のチェックである
- `number_not_in_quotes`: 回答中の数字が、検証済みの引用の中に無い場合。日数・金額・期限は誤回答の被害が大きいので、追加で見ている

動作確認用の小さな例です。

```python:demo.py
from schema import Citation, RagAnswer
from verify import verify

chunks = {
    "c1": "有給休暇は入社6か月後に10日付与されます。",
    "c2": "経費精算は翌月5日までに申請します。",
}
good = RagAnswer(
    answerable=True,
    answer="入社6か月後に10日付与されます。",
    citations=[Citation(chunk_id="c1", quote="入社6か月後に 10日付与されます")],
)
wrong_number = RagAnswer(
    answerable=True,
    answer="15日付与されます。",
    citations=[Citation(chunk_id="c1", quote="10日付与されます。")],
)
print(verify(good, chunks).ok)           # True
print(verify(wrong_number, chunks).reasons)  # ['number_not_in_quotes:15']
```

このコードでは、`good` は通過し、`wrong_number` は `number_not_in_quotes:15` で弾かれる想定です。引用は本物でも、回答の数字が引用と食い違うケースを拾えます。

### この検証が保証しないこと

正直に限界も書きます。このチェックが保証するのは「引用文が本文に実在する」ことと「回答中の数字が引用に含まれる」ことまでです。引用と回答の意味が合っているか（条件の取りこぼしや否定の見落とし）は判定できません。

そこまで見たい場合は、NLIモデルやLLMによる二次判定を足す選択肢があります。ただし判定器自体が誤るので、私ならまず文字列検証で確実な誤りを止め、二次判定は評価結果を見てから追加します。

## 検証に失敗したときの挙動：再生成より「控える」を選ぶ理由

失敗時の選択肢は主に3つです。

- 同じ入力で再生成する
- 検証エラーをプロンプトに添えて再生成する
- 回答を控え、参照元候補だけを見せる

私なら、社内文書のように誤回答のコストが高い用途では、最初は3つ目を選びます。理由は次のとおりです。

- 再生成は遅延とAPI費用が増える。ピーク時に検証失敗が重なると、体感速度が落ちる
- 再生成で検証を通っても、「通るまで試した」回答になる。通過率が上がる一方で、根拠の質が上がった保証はない
- 失敗の多くは、そもそも検索でいい根拠が取れていないことが原因である。材料が同じなら、LLMに再挑戦させても結果は変わりにくい

控えるときの返答は、行き止まりにしないのがコツです。たとえば次のようにします。

```python:fallback.py
from schema import RagAnswer
from verify import VerifyResult


def finalize(ans: RagAnswer, result: VerifyResult, chunk_titles: dict[str, str]) -> dict:
    if ans.answerable and result.ok:
        return {"status": "answered", "answer": ans.answer,
                "citations": [c.model_dump() for c in ans.citations]}
    return {
        "status": "abstained",
        "message": "確かな根拠を確認できなかったため、回答を控えます。以下の文書をご確認ください。",
        "candidates": list(chunk_titles.values()),
    }
```

候補文書のタイトルを返せば、利用者は自分で原文に当たれます。「答えない」ことが体験として許容されるのは、次の行動が示されているときです。

再生成を完全に否定するわけではありません。評価結果から「失敗の原因が出力の形式崩れ（JSONの崩れなど）に集中している」と分かったなら、形式エラーに限って1回だけ再試行するのは合理的です。内容の不一致は再試行せず控える、と分けるのが私の好みです。

## 評価用質問で誤検知と見逃しを測る

検証ロジックは、しきい値や正規化の選び方で挙動が変わります。感覚で決めず、評価用の質問セットで測ります。

### 評価データの作り方

1件ごとに次を持たせます。

- 質問
- LLMに渡したチャンク（`chunks`）
- LLMの出力（`RagAnswer`のJSON）
- 人手のラベル: `grounded`（根拠あり）または `ungrounded`（根拠なし）

ラベルは人が原文と見比べて付けます。数十件でも、最初の調整には役立ちます。次の2種類を意図的に混ぜるのが重要です。

- 根拠なしの例: 数字を変えた回答、別チャンクの引用、言い換えただけの引用、存在しないID
- 難しい正例: 改行や全角半角が混じる原文、表を抽出した本文、箇条書きの引用

### 指標を出すスクリプト

```python:evaluate.py
import json
from collections import Counter

from schema import RagAnswer
from verify import verify


def evaluate(path: str) -> None:
    counts = Counter()
    missed, false_rejects = [], []
    with open(path, encoding="utf-8") as f:
        for line in f:
            row = json.loads(line)
            ans = RagAnswer.model_validate(row["answer"])
            res = verify(ans, row["chunks"])
            label = row["label"]  # "grounded" or "ungrounded"
            if label == "grounded" and not res.ok:
                counts["false_reject"] += 1
                false_rejects.append((row["id"], res.reasons))
            elif label == "ungrounded" and res.ok:
                counts["missed"] += 1
                missed.append(row["id"])
            counts[label] += 1

    g, u = counts["grounded"], counts["ungrounded"]
    print(f"誤検知率: {counts['false_reject']}/{g}")
    print(f"見逃し率: {counts['missed']}/{u}")
    print("誤検知の内訳:", false_rejects)
    print("見逃しID:", missed)


if __name__ == "__main__":
    evaluate("eval_set.jsonl")
```

データは1行1件のJSON Linesです。

```json
{"id": "q001", "label": "grounded", "chunks": {"c1": "経費精算は翌月5日までに申請します。"}, "answer": {"answerable": true, "answer": "翌月5日までです。", "citations": [{"chunk_id": "c1", "quote": "経費精算は翌月5日までに申請します"}]}}
```

### 結果の読み方

- 誤検知が多い: 理由コードを見る。`quote_not_in_chunk` が多いなら、正規化が足りない可能性が高い。たとえば句読点や中点の揺れを吸収する処理を足す
- 見逃しが出る: 見逃しIDの中身を読む。意味のズレが原因なら、文字列検証の限界である。二次判定の追加を検討する材料になる
- `quote_too_short` が多い: プロンプトで「一文まるごと写す」を強めるか、最小文字数を下げて見逃しの増え方を確認する

指標は変更のたびに比較します。正規化を緩めると誤検知は減り、見逃しは増えます。この相反を数値で見て決めるのが、評価セットを持つ意味です。

## 本番で入れるログと監視、私ならここまでやる

評価セットで決めた設定も、本番の質問分布とずれていきます。私なら次をやります。

### 1. 検証結果を必ず構造化ログに残す

1リクエストごとに次を記録します。

- リクエストID、テナントまたは部署の識別子、検索クエリ
- 渡したチャンクIDの一覧
- 検証結果（`ok`）と理由コード
- 最終ステータス（`answered` / `abstained`）
- 使用モデル名とプロンプトのバージョン

回答本文や引用文は機微情報を含みうるため、保存期間とアクセス権を別途決めます。マルチテナントなら、ログも企業単位で分離します。参照元表示、ログ管理、エラー監視を整えることは、私が携わったマルチテナントのAI業務基盤の案件でも重視した点です。

### 2. 控え率と理由コード別の件数を監視する

見るのは次の指標です。

- 控え率（`abstained` の割合）
- 理由コード別の件数
- チャンクID捏造（`unknown_chunk`）の件数

控え率が急に上がったら、文書の更新による検索品質の低下や、モデル・プロンプト変更の影響を疑います。逆に急に下がったら、検証をすり抜ける変更が入っていないかを疑います。控え率は低いほど良い指標ではなく、安定していることが大事です。

### 3. 控えた質問を評価セットに戻す

控えた質問のうち、実際には文書に答えがあったものは、検索側の改善対象です。反対に、文書に無い質問は、正しく控えられた例です。どちらも評価セットに追加すると、セットが実運用に近づきます。利用者に「役に立たなかった」ボタンを付けておくと、見逃しの発見にも使えます。

### 4. 変更時は評価セットでリグレッションを見る

モデルの切り替え、プロンプト変更、チャンク分割の変更のたびに `evaluate.py` を回します。誤検知率と見逃し率が悪化していたら、リリースしません。CIに組み込めば手間はほぼありません。

### 5. 検証の速度は気にしすぎない

この検証は文字列の部分一致なので、LLM呼び出しに比べれば誤差の範囲です。チャンク数が数十、引用が数件なら、遅延の心配は通常要りません。

## まとめ

- 参照元の表示は、回答が根拠に基づく保証ではない。表示と検証は別物である
- 出力スキーマで「チャンクID＋逐語引用」を必須にし、手元のチャンク本文と照合する
- 引用の実在確認に数字の一致確認を足すと、被害の大きい誤りを拾える
- 失敗時は再生成より「控える」を基本にし、候補文書を返して行き止まりを避ける
- 評価セットで誤検知と見逃しを測り、本番では控え率と理由コードを監視する

文字列検証は万能ではありませんが、実装が軽く、効果が説明しやすい最初の一手です。意味のズレは、評価結果を見たうえで二次判定を足すかを決めるのが現実的だと私は考えています。

---

私は「AIチャットボット・社内文書検索（RAG）」をお仕事としてお受けしています。参照元の一致チェックや控える挙動、評価用質問での検証は、社内文書RAGを安心して使える品質に近づけるための設計項目です。
→ [AIチャットボット・社内文書検索（RAG）について](https://shanaiai.com/services/ai-chatbot/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
