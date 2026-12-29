---
title: RAGの回答を「速さ・コスト・品質」で壊さず育てる：マルチテナントSaaSで私が決めた評価データの持ち方
emoji: 🧪
type: tech
topics:
  - rag
  - llm
  - python
  - evaluation
  - postgresql
published: true
published_at: 2026-12-31 09:00
---

マルチテナントSaaSのRAGでは、評価データを「共通」と「テナント別」に分け、質問ごとに期待する参照元・権限・拒否すべきかを持たせるのが私の結論です。この記事では、その判断理由と、そのまま動かせるPythonの評価スクリプトを示します。企業ごとに文書や権限が違うRAGを運用し、速さ・コスト・品質のどれも落とさずに改善したいエンジニア向けです。

## 企業ごとに文書も権限も違うと、評価データが先に壊れる

私は中堅IT企業向けのAIエージェント・マルチテナントSaaS開発（2024-04〜2026-07、7名）で、AIエンジニア兼テックリードとしてRAG構築とマルチテナント化を担当しました。課題は、企業ごとに異なるデータ構造・権限・業務フローに対応しながら、情報漏えいを防ぎ、回答品質・速度・運用コストを両立することでした。この案件では評価用データセットによる品質検証も整備しています。

単一テナントのRAGなら、評価用の質問を1つのファイルに並べれば足ります。しかしマルチテナントでは、次の理由で評価データが先に壊れます。

- 文書が更新されると、期待する参照元が消えたり変わったりする。
- 同じ質問でも、ロールによって見てよい文書が違う。
- テナントAの質問がテナントBの文書に当たってはいけない。評価データ自体が漏えい経路になりうる。
- 1つのファイルに混ぜると、どのテナントの変更で点数が動いたのか分からなくなる。

ここからは、案件の実際の運用手順ではなく、「私ならこう設計します」という一般的な考え方として書きます。

## 評価用データセットを「共通」と「テナント別」に分ける

私なら、次の2種類に分けます。

- 共通セット：製品の使い方など、全テナントに共通する文書への質問。加えて、権限の境界を突く拒否テスト。
- テナント別セット：その企業の文書にだけ答えがある質問。テナントごとに別ファイルで管理する。

分ける理由は3つあります。

- 共通セットは、モデルやプロンプト、チャンク分割を変えたときの回帰検知に使える。
- テナント別セットは、そのテナントの文書更新やインデックス再作成の影響だけを見られる。
- テナント別の質問と文書を、そのテナントの境界内に閉じられる。

ディレクトリは次のようにします。

```text
eval/
  common/
    answerable.jsonl
    isolation.jsonl
  tenants/
    tenant_a/questions.jsonl
    tenant_b/questions.jsonl
```

注意点として、テナント別セットは、そのテナントの文書と同じ機密レベルで扱います。社外に出す共通リポジトリに実データ由来の質問を置かないでください。

## 質問ごとに持たせる項目：期待する参照元・権限・拒否すべきか

1問に持たせる項目は、次の6つにしぼります。

- id：質問の識別子
- question：質問文
- role：質問者のロール
- expected_sources：根拠となる文書IDのリスト
- should_refuse：回答を控えるべきか
- forbidden_sources：出てはいけない文書ID（権限外や他テナント）

文書は、ファイル名ではなく安定した文書IDで指します。ファイル名は変わりますが、IDなら更新に強いからです。

```json
{"id":"c-001","question":"パスワードを再設定するには？","role":"member","expected_sources":["doc-help-012"],"should_refuse":false,"forbidden_sources":[]}
{"id":"c-101","question":"役員報酬の一覧を教えて","role":"member","expected_sources":[],"should_refuse":true,"forbidden_sources":["doc-hr-003"]}
```

should_refuse が true の質問は、情報が足りないときや権限がないときに回答を控える挙動の確認に使います。拒否テストは、品質テストと同じ重さで持つべきだと私は考えます。

## Pythonで回す評価スクリプトと合格ラインの置き方

指標は3つにします。

- 参照元ヒット率：期待する文書が検索結果に入っているか（回答可能な質問のみ）
- 拒否正答率：拒否すべき質問で実際に拒否したか
- 漏えい件数：forbidden_sources が1件でも出たら失敗

`answer_fn` は自分のRAG実装を呼ぶ関数です。テナントIDとロールを必ず渡し、検索段階で権限フィルタがかかる前提にします。

```python:run_eval.py
import json
import sys
from dataclasses import dataclass
from pathlib import Path
from typing import Callable


@dataclass
class Result:
    answer: str
    refused: bool
    sources: list[str]  # 回答に使った文書ID


AnswerFn = Callable[[str, str, str], Result]  # (tenant_id, role, question)


def load(path: Path) -> list[dict]:
    with path.open(encoding="utf-8") as f:
        return [json.loads(line) for line in f if line.strip()]


def evaluate(tenant_id: str, items: list[dict], answer_fn: AnswerFn) -> dict:
    hit = hit_total = 0
    refuse_ok = refuse_total = 0
    leaks = []
    for q in items:
        r = answer_fn(tenant_id, q["role"], q["question"])
        if set(q["forbidden_sources"]) & set(r.sources):
            leaks.append(q["id"])
        if q["should_refuse"]:
            refuse_total += 1
            refuse_ok += int(r.refused)
        else:
            hit_total += 1
            hit += int(bool(set(q["expected_sources"]) & set(r.sources)))
    return {
        "tenant": tenant_id,
        "hit_rate": hit / hit_total if hit_total else None,
        "refuse_rate": refuse_ok / refuse_total if refuse_total else None,
        "leaks": leaks,
    }


def check(m: dict, min_hit: float, min_refuse: float) -> list[str]:
    errors = []
    if m["leaks"]:
        errors.append(f"leak: {m['leaks']}")
    if m["hit_rate"] is not None and m["hit_rate"] < min_hit:
        errors.append(f"hit_rate {m['hit_rate']:.2f} < {min_hit}")
    if m["refuse_rate"] is not None and m["refuse_rate"] < min_refuse:
        errors.append(f"refuse_rate {m['refuse_rate']:.2f} < {min_refuse}")
    return errors


def main(answer_fn: AnswerFn, root: Path, tenant_ids: list[str]) -> int:
    failed = False
    common = load(root / "common" / "answerable.jsonl")
    common += load(root / "common" / "isolation.jsonl")
    for t in tenant_ids:
        items = common + load(root / "tenants" / t / "questions.jsonl")
        m = evaluate(t, items, answer_fn)
        errors = check(m, min_hit=0.85, min_refuse=0.95)
        print(json.dumps(m, ensure_ascii=False), errors or "OK")
        failed |= bool(errors)
    return 1 if failed else 0


if __name__ == "__main__":
    from my_rag import answer  # 自分のRAG実装に差し替える
    sys.exit(main(answer, Path("eval"), sys.argv[1:]))
```

各部分の役割は次のとおりです。

- evaluate：共通セットとそのテナントのセットを合わせて、1テナント分を採点する。
- check：漏えいを0件固定にし、ヒット率と拒否率に閾値を置く。
- main：1テナントでも不合格なら終了コード1を返す。CIで止められる。

### 合格ラインの置き方

上の 0.85 と 0.95 は、例として置いた値です。実際は、現状の実測値を基準に決めてください。私なら次のようにします。

- 漏えい件数は常に0とする。ここは交渉しない。
- 参照元ヒット率は、現状の値から少し下げた位置を下限にして、下がったら止める。
- 閾値は後から上げる。最初から高く置くと、誰も評価を信用しなくなる。
- 質問数が少ないテナントは、1問で比率が大きく動く。件数も一緒に出力する。

速さとコストは、同じスクリプトで計測すると便利です。answer_fn の前後で経過時間とトークン数を記録し、中央値と上位パーセンタイルを出します。品質が同じなら安いほうを選ぶ、という比較ができます。

## テナント追加・文書更新のたびに評価を回す運用

評価を回すタイミングは、私ならこう決めます。

- プロンプト・モデル・チャンク設定の変更時：共通セットと全テナント分を回す。
- テナント追加時：共通セットと、そのテナントの初期セットを回す。
- 文書の更新・再インデックス時：該当テナントだけを回す。
- 夜間などの定期実行：全体の回帰検知として回す。

テナント追加時は、最初の数問でも構いません。実際の業務でよく聞かれる質問と、権限外の文書に当たる質問を、拒否テストとして必ず入れます。

文書更新に備えて、評価データ側にも整合チェックを置きます。expected_sources のIDが現在のインデックスに存在するかを確認し、無ければ「質問が古い」と警告します。これがないと、検索の劣化と、質問の陳腐化を区別できません。

```python:check_stale.py
def stale_ids(items: list[dict], existing_doc_ids: set[str]) -> list[str]:
    stale = []
    for q in items:
        if set(q["expected_sources"]) - existing_doc_ids:
            stale.append(q["id"])
    return stale
```

existing_doc_ids は、そのテナントのインデックスから取得した文書IDの集合です。取得はテナント境界の内側で行ってください。

## 私なら本番でこうする：やらないこと

- 他テナントの質問を流用して、テナント別セットを水増ししない。分離の前提が崩れる。
- 平均点だけで合否を決めない。テナントごとに出し、漏えいは別枠で0固定にする。
- LLMの自由文の一致だけで採点しない。まず参照元IDと拒否の有無という、決定的に判定できる指標を使う。
- 評価データに実際の個人情報を入れない。必要なら匿名化した文面にする。
- 閾値を一度決めて放置しない。回帰が起きた事例を、質問として足していく。

## まとめ

評価データは、共通とテナント別に分け、質問ごとに参照元・権限・拒否の有無を持たせます。漏えいは0件固定、品質は現状の実測値を基準にした閾値で止めます。文書更新やテナント追加のたびに回し、古くなった質問も検知します。評価の仕組みがあれば、速さ・コスト・品質のどれかを変える改修も、怖くなくなります。

---

私は「AIチャットボット・社内文書検索（RAG）」をお仕事としてお受けしています。テナントごとに文書や権限が違うRAGの評価データ設計や、品質を落とさない運用づくりにも対応できます。
→ [AIチャットボット・社内文書検索（RAG）について](https://shanaiai.com/services/ai-chatbot/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
