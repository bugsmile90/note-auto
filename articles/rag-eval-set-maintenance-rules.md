---
title: RAGの評価用質問セットを「壊れにくく」育てる：社内文書RAG案件で私が採る運用ルール4つ
emoji: 🧪
type: tech
topics:
  - rag
  - llm
  - python
  - testing
  - ai
published: true
published_at: 2026-12-14 09:00
---

評価用の質問セットは、作った日が一番正確で、その後は静かに腐っていきます。この記事では、腐りにくくするための運用ルールを4つに絞り、PythonとYAMLのコードで示します。社内文書RAGを運用していて、「スコアは安定しているのに現場の体感と合わない」と感じ始めた方に向けた内容です。

私は社内文書を対象にしたRAGの案件で、評価用の質問データを使った検索精度・回答品質の改善や検証に携わってきました。ただし以下のルールとコードは、その経験を踏まえて「私ならこう運用します」という設計です。特定の案件で実際にこの手順を踏んだ、という報告ではありません。

## 評価用質問セットは「作った後」に腐る：起きがちな3つの失敗

一般に、質問セットは次の3つの形で壊れます。

- 期待する参照元がずれる。文書が改訂され、正解の根拠だった段落が移動または削除されたのに、質問は古い前提のまま残る。
- 「答えられない質問」が答えられる質問に変わる。新しい規程が追加されると、以前は回答を控えるのが正解だった質問に答えが存在してしまう。
- 履歴が追えない。質問を直接書き換えるうちに、スコアの変動が「システムの改善」か「質問の変更」か分からなくなる。

どれも質問を「データ」ではなく「一度書いたメモ」として扱うことから起きます。そこで私なら、質問をコードと同じようにレビューし、版管理し、機械的に検査できる形で持ちます。

## ルール1：質問をYAMLで持つ

質問は1問ごとに、期待する参照元・種別・状態・由来を持たせます。ポイントは参照元を「文書ID」だけでなく、根拠となる短い文字列（evidence）まで持つことです。これが後述のずれ検知の鍵になります。

```yaml:questions/hr.yaml
- id: hr-0001
  status: active          # active / retired
  kind: answerable        # answerable / unanswerable / multi_doc
  question: 育児短時間勤務は子どもが何歳になるまで使えますか。
  sources:
    - doc_id: hr/childcare
      evidence: 小学校就学の始期に達するまで
  origin: 初期作成
  added: 2026-01-10

- id: hr-0002
  status: active
  kind: unanswerable
  question: 来年度の賞与支給率はいくつですか。
  sources: []
  origin: 本番ログの誤回答（根拠のない数値を回答）
  added: 2026-02-03
```

`kind` の意味は次のとおりです。

- answerable：参照元が見つかり、回答できるべき質問。
- unanswerable：文書に根拠がなく、回答を控えるのが正解の質問。
- multi_doc：複数文書をまたぐ質問。

unanswerable を必ず入れるのが重要です。参照元を示し、情報が足りなければ回答を控える設計のRAGでは、控えるべき場面で控えられるかも品質の一部だからです。

読み込み側では、スキーマ違反をその場で落とします。

```python:qset/loader.py
from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path

import yaml

KINDS = {"answerable", "unanswerable", "multi_doc"}
STATUSES = {"active", "retired"}


@dataclass(frozen=True)
class Source:
    doc_id: str
    evidence: str


@dataclass(frozen=True)
class Question:
    id: str
    status: str
    kind: str
    question: str
    sources: tuple[Source, ...]
    origin: str
    added: str
    retired_reason: str | None = None


def load_questions(directory: str | Path) -> list[Question]:
    questions: list[Question] = []
    seen: set[str] = set()
    for path in sorted(Path(directory).glob("*.yaml")):
        items = yaml.safe_load(path.read_text(encoding="utf-8")) or []
        for raw in items:
            q = Question(
                id=raw["id"],
                status=raw["status"],
                kind=raw["kind"],
                question=raw["question"],
                sources=tuple(Source(**s) for s in raw.get("sources", [])),
                origin=raw["origin"],
                added=str(raw["added"]),
                retired_reason=raw.get("retired_reason"),
            )
            if q.id in seen:
                raise ValueError(f"重複ID: {q.id}")
            if q.kind not in KINDS or q.status not in STATUSES:
                raise ValueError(f"不正な値: {q.id}")
            if q.kind == "answerable" and not q.sources:
                raise ValueError(f"参照元がありません: {q.id}")
            if q.kind == "unanswerable" and q.sources:
                raise ValueError(f"参照元は空にしてください: {q.id}")
            if q.status == "retired" and not q.retired_reason:
                raise ValueError(f"退役理由がありません: {q.id}")
            seen.add(q.id)
            questions.append(q)
    return questions
```

`yaml.safe_load` を使い、任意オブジェクトの生成は避けています。`@dataclass(frozen=True)` にしているのは、評価中に質問が書き換わらないようにするためです。このファイルをGitで管理すれば、質問の変更がすべてPRの差分として残ります。これが「版管理」の実体です。

## ルール2：文書更新で期待参照元のずれを検知する

文書が更新されたら、評価の前にまず質問側の健全性を検査します。evidence が現行の文書にまだ含まれているかを見るだけの単純な仕組みですが、効果は大きいです。

```python:qset/check_drift.py
from __future__ import annotations

import sys
from pathlib import Path

from loader import load_questions


def normalize(text: str) -> str:
    return "".join(text.split())


def main(questions_dir: str, docs_dir: str) -> int:
    docs_root = Path(docs_dir)
    cache: dict[str, str | None] = {}
    problems: list[str] = []

    for q in load_questions(questions_dir):
        if q.status != "active":
            continue
        for s in q.sources:
            if s.doc_id not in cache:
                p = docs_root / f"{s.doc_id}.md"
                cache[s.doc_id] = (
                    normalize(p.read_text(encoding="utf-8")) if p.exists() else None
                )
            body = cache[s.doc_id]
            if body is None:
                problems.append(f"{q.id}: 文書が存在しません ({s.doc_id})")
            elif normalize(s.evidence) not in body:
                problems.append(f"{q.id}: 根拠文字列が見つかりません ({s.doc_id})")

    for line in problems:
        print(line)
    return 1 if problems else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1], sys.argv[2]))
```

空白を除去してから部分一致を見ているのは、改行や全角半角スペースの違いで誤検知しないためです。PDFやOffice文書が元の場合は、取り込み後のテキストを `docs_dir` に置いて照合するのが現実的です。

ここで検知されるのは「根拠が消えた」ケースです。「根拠は残っているが、同じ主題の新しい規程が追加された」ケースは検知できません。後者は、文書の差分が出たときに関連する質問を人が見直す運用で補います。特に unanswerable の質問は、新規文書の追加時に見直し対象にします。

## ルール3：追加は本番の失敗から1件ずつ、削除せず退役させる

質問を足す基準は「本番で実際に起きた失敗」に絞ります。机上で大量に作った質問は、実際の言い回しや弱点から外れがちだからです。私なら次の手順にします。

1. 誤回答、または回答すべきなのに控えたログを1件選ぶ。
2. 質問文を匿名化し、機密や個人情報を除いてYAMLに書く。
3. `origin` に失敗の内容を書き、`added` に日付を入れる。
4. 修正前の状態でその質問が落ちることを確認してから、修正を入れる。

手順4が大事です。落ちない質問は、何も守っていません。

退役は削除ではなく、`status: retired` と理由の記入で行います。

```yaml:questions/hr.yaml
- id: hr-0001
  status: retired
  retired_reason: 規程改訂により制度自体が廃止されたため
  kind: answerable
  question: 育児短時間勤務は子どもが何歳になるまで使えますか。
  sources:
    - doc_id: hr/childcare
      evidence: 小学校就学の始期に達するまで
  origin: 初期作成
  added: 2026-01-10
```

IDは再利用しません。削除してしまうと、過去のスコアとの比較ができなくなるためです。仕様変更で答えが変わっただけなら、退役させたうえで新しいIDの質問を追加します。同じIDの中身を差し替えるのは避けます。

## ルール4：CIで回す判定基準

判定は「全体の閾値」と「個別の回帰」の2段にします。全体の平均だけだと、1問が壊れても他の改善で隠れるからです。

評価の実行結果を、次の形のJSONで受け取る想定です。

```json
{"hr-0002": {"retrieved": ["hr/bonus"], "abstained": true}}
```

```python:qset/gate.py
from __future__ import annotations

import json
import sys

from loader import load_questions

MIN_RETRIEVAL = 0.85   # 初期値の例。自社のベースラインに合わせて決める
MIN_ABSTAIN = 0.90


def passed(q, result) -> bool:
    if q.kind == "unanswerable":
        return bool(result["abstained"])
    expected = {s.doc_id for s in q.sources}
    return expected <= set(result["retrieved"]) and not result["abstained"]


def main(questions_dir: str, results_path: str, baseline_path: str) -> int:
    results = json.load(open(results_path, encoding="utf-8"))
    baseline = json.load(open(baseline_path, encoding="utf-8"))  # {id: bool}
    active = [q for q in load_questions(questions_dir) if q.status == "active"]

    missing = [q.id for q in active if q.id not in results]
    if missing:
        print("結果がない質問:", ", ".join(missing))
        return 1

    outcome = {q.id: passed(q, results[q.id]) for q in active}
    ans = [q for q in active if q.kind != "unanswerable"]
    una = [q for q in active if q.kind == "unanswerable"]
    r1 = sum(outcome[q.id] for q in ans) / max(len(ans), 1)
    r2 = sum(outcome[q.id] for q in una) / max(len(una), 1)
    regress = [i for i, ok in outcome.items() if baseline.get(i) and not ok]

    print(f"検索: {r1:.3f} / 回答控え: {r2:.3f} / 回帰: {len(regress)}件")
    for i in regress:
        print("回帰:", i)
    fail = r1 < MIN_RETRIEVAL or r2 < MIN_ABSTAIN or bool(regress)
    return 1 if fail else 0


if __name__ == "__main__":
    sys.exit(main(*sys.argv[1:4]))
```

CIの順序は、(1) `check_drift.py`、(2) 評価の実行、(3) `gate.py` です。質問側が壊れている状態でシステムを評価しても意味がないので、(1)で落ちたら以降は回しません。閾値の数値は例です。自分のデータで一度測り、そこから決めてください。

### 私が本番でやること・やらないこと

やること（私ならこうします）は次のとおりです。

- 質問セットの変更は、アプリのコード変更とは別のPRにする。
- 回答の参照元表示を使い、失敗の原因を「検索」と「生成」に切り分ける。
- 質問数の少なさを踏まえ、スコアは小数点以下の差ではなく、落ちた質問のIDで読む。

やらないことは次のとおりです。

- スコアを上げる目的で、落ちる質問を黙って削除または書き換える。
- LLMに質問を大量生成させ、人が見ないまま正解として固定する。
- 平均点だけを合否の基準にする。

## 運用の落とし穴

- evidence が短すぎると、別の文書の同じ文言に一致して誤って通る。固有の語を含む長さにする。
- 評価用の質問に実在の個人名や社外秘の数値を入れない。本番ログを使うときは匿名化が前提である。
- 閾値を上げるのは、質問数が十分に増えてからにする。少数の質問で厳しくすると、1問の揺れでCIが不安定になる。

## まとめ

質問セットを壊れにくくする運用ルールは4つです。

- 質問をYAMLで持ち、参照元と根拠文字列まで書いてGitで版管理する。
- 文書更新のたびに、根拠文字列のずれを機械的に検知する。
- 追加は本番の失敗から1件ずつ、削除せず理由付きで退役させる。
- CIでは全体閾値と個別回帰の2段で判定する。

---

私は「AIチャットボット・社内文書検索（RAG）」をお仕事としてお受けしています。評価用の質問セットの設計や運用の整備は、RAGの品質を長く保つための土台としてご相談いただけます。
→ [AIチャットボット・社内文書検索（RAG）について](https://shanaiai.com/services/ai-chatbot/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
