---
title: RAGの検索結果を「重複と近すぎる断片」で埋めない：MMRとスコア閾値をPythonで比較する
emoji: 🔎
type: tech
topics:
  - rag
  - python
  - llm
  - postgresql
published: true
published_at: 2026-12-08 09:00
---

RAGの上位`k`件が、同じ文書の改訂版や重複チャンクで埋まる問題は、MMRと類似度閾値で抑えられます。ただし効果と副作用は、評価用の質問セットで測らないと判断できません。この記事では、再ランキングと閾値のコードを示し、`Recall@k`・参照元の多様性・誤拒否を比較する手順まで載せます。対象は、自前でRAGの検索層を調整している方です。

先に私の立場を書きます。MMRは効きやすい一方で、パラメータを下げすぎると関連度の高い断片を捨てます。閾値は「分からない」判定に使えますが、強すぎると答えられる質問まで拒否します。だから私なら、必ず数値を取ってから入れます。

## なぜ上位`k`件が同じ内容で埋まるのか

ベクトル検索は、質問との類似度だけで並べます。断片同士が似ているかどうかは見ません。そのため、次のようなデータがあると上位が偏ります。

- 規程やマニュアルの改訂版が、旧版と新版の両方で取り込まれている
- 同じ文書がPDFとOffice形式の両方で入っている
- チャンクの重なり（オーバーラップ）で、隣り合う断片がほぼ同文になっている
- 別の資料に同じ定型文が転載されている

たとえば、ある規程の4つの版が各2チャンクで入っているとします。質問に近い規程があると、その8チャンクが上位を占めます。`k`=5なら、2つ目の文書は1件も入りません。LLMには似た文が5回渡るだけです。回答の根拠は偏り、参照元表示も1文書だけになります。

対策は大きく3つあります。

- 取り込み時に版を管理し、最新版だけを検索対象にする（根本対策）
- 検索後に近すぎる断片を間引く（MMRや重複除去）
- 類似度が低すぎる候補を落とす（閾値）

根本対策は取り込み側の設計の話なので、この記事では後ろの2つを扱います。ただし後半で書くとおり、私は根本対策を最優先にします。

## まず評価用質問で現状を測る

調整の前に、現状の数値を取ります。評価用の質問データを用意し、検索結果を採点します。調整の良し悪しは、体感ではなく数値で見るのが基本です。

### 質問セットの作り方

質問ごとに、次の情報を持たせます。

- 質問文
- 正解の `source_id`（集合）。版違いを束ねた論理的な文書IDを使う
- 回答不能な質問には、空集合を付ける

ポイントは、正解を「チャンクID」ではなく「論理文書ID」で持つことです。チャンク単位だと、旧版のチャンクが上位に来ても不正解扱いになり、重複の問題を正しく測れません。

複数の文書にまたがる質問も混ぜます。多様性の改善は、この種の質問でしか現れません。回答不能な質問も、閾値の評価に必要です。

### 見る指標

- `Recall@k`：正解の `source_id` のうち、上位`k`件に含まれる割合の平均
- 参照元の多様性：上位`k`件の `source_id` のユニーク数を`k`で割った値
- 冗長度：上位`k`件の断片同士の、コサイン類似度の平均
- 誤拒否：答えられる質問で、結果が0件になった数
- 正拒否：回答不能な質問で、結果が0件になった数

Recallだけ見ると、MMRの悪化は見逃しにくいですが、多様性の改善は見えません。逆に多様性だけ見ると、関連度の低い断片を混ぜて「良くなった」と誤解します。両方を並べるのが大事です。

## MMRの実装：Pythonで再ランキングする

MMR（Maximal Marginal Relevance）は、候補から1件ずつ選ぶ貪欲法です。各候補に「質問との類似度」から「すでに選んだ断片との最大類似度」を引いた値を付け、最大のものを選びます。式は次のとおりです。

`score = λ × sim(質問, 候補) − (1 − λ) × max sim(候補, 選択済み)`

λ=1で通常の類似度順に戻り、λを下げるほど多様性を重視します。

以下は、依存が `numpy` だけの完全なコードです。埋め込みは正規化済みを前提にするので、内積がコサイン類似度になります。

```python:rag_eval.py
from dataclasses import dataclass
import numpy as np


@dataclass(frozen=True)
class Chunk:
    chunk_id: str
    source_id: str   # 版違いを束ねた論理的な文書ID
    text: str


def normalize(m: np.ndarray) -> np.ndarray:
    return m / np.linalg.norm(m, axis=-1, keepdims=True)


def search(q: np.ndarray, emb: np.ndarray, pool: int = 30):
    """コサイン類似度の上位pool件を (index, score) で返す。"""
    sims = emb @ q
    idx = np.argsort(-sims)[:pool]
    return [(int(i), float(sims[i])) for i in idx]


def mmr(cands, emb, k=5, lam=0.7):
    """cands: [(index, score)]。lam=1で通常の類似度順。"""
    selected, rest = [], list(cands)
    while rest and len(selected) < k:
        best, best_val = None, -1e9
        for i, s in rest:
            red = max((float(emb[i] @ emb[j]) for j, _ in selected), default=0.0)
            val = lam * s - (1 - lam) * red
            if val > best_val:
                best, best_val = (i, s), val
        selected.append(best)
        rest.remove(best)
    return selected


def apply_threshold(cands, min_score):
    return [(i, s) for i, s in cands if s >= min_score]
```

ポイントは3つです。

- `search` は、最終件数`k`より大きい候補プール（ここでは30件）を取る。プールが`k`と同じだと、MMRが入れ替える余地がない
- `mmr` の冗長度には、選択済みとの最大類似度を使う。平均だと、1件だけ同文でも見逃す
- 返すスコアは元の質問類似度のままである。後段の閾値は、この値で判定する

プールの大きさは、`k`より十分大きい値から試し、評価の数値を見て決めてください。大きくしすぎると、関連度の低い断片が混ざり、計算も増えます。件数が数百ならこの素朴なループで十分ですが、プールを大きくするなら行列演算にまとめてください。

## 評価ループと比較

採点部分は次のとおりです。

```python:rag_eval.py（続き）
def metrics(results, chunks, emb, gold_sources, k):
    top = results[:k]
    srcs = [chunks[i].source_id for i, _ in top]
    hit = len(gold_sources & set(srcs)) / len(gold_sources) if gold_sources else None
    div = len(set(srcs)) / k
    pairs = [float(emb[a] @ emb[b])
             for n, (a, _) in enumerate(top) for b, _ in top[n + 1:]]
    red = float(np.mean(pairs)) if pairs else 0.0
    return hit, div, red


def evaluate(name, run, questions, chunks, emb, k=5):
    hits, divs, reds = [], [], []
    refuse_ok = refuse_n = wrong_refuse = ans_n = 0
    for qvec, gold in questions:
        res = run(qvec)
        if not gold:                      # 回答不能の質問
            refuse_n += 1
            refuse_ok += int(len(res) == 0)
            continue
        ans_n += 1
        wrong_refuse += int(len(res) == 0)
        h, d, r = metrics(res, chunks, emb, gold, k)
        hits.append(h); divs.append(d); reds.append(r)
    print(f"{name:18s} recall@{k}={np.mean(hits):.3f} 多様性={np.mean(divs):.3f} "
          f"冗長度={np.mean(reds):.3f} 誤拒否={wrong_refuse}/{ans_n} "
          f"正拒否={refuse_ok}/{refuse_n}")
```

`run` は、質問ベクトルを受け取り `(index, score)` のリストを返す関数です。ベースライン、MMR、MMR＋閾値を、同じ質問セットで次のように比べます。

```python
k = 5
evaluate("baseline", lambda q: search(q, emb)[:k], qs, chunks, emb, k)
for lam in (0.7, 0.5):
    evaluate(f"mmr lam={lam}",
             lambda q: mmr(search(q, emb), emb, k, lam), qs, chunks, emb, k)
for th in (0.3, 0.5):
    evaluate(f"mmr+th {th}",
             lambda q: apply_threshold(mmr(search(q, emb), emb, k, 0.5), th),
             qs, chunks, emb, k)
```

### 結果の見方

数値の良し悪しは、データの重複の多さで大きく変わります。一般に、重複が多いデータでは次の傾向が出やすいと考えられます。

- baselineは多様性が低く、複数文書が必要な質問のRecallも落ちる
- 閾値を上げると正拒否は増えるが、Recallも同時に落ちる

ここで示した数値の出し方は、あくまで比較の手順です。実データでどこまで改善するかは、自分のデータで測ってください。

## 類似度の閾値と「分からない」判定の関係

「根拠が見つからなければ答えない」という挙動は、実運用で重要です。その実現手段の一つが、類似度の閾値です。

ただし、閾値には注意点が3つあります。

- スコアの分布は、埋め込みモデルごとに違う。他のモデルで決めた値は流用できない
- 質問の種類（短い語句か長い文か）でも、スコアの水準は変わる
- MMR後のスコアではなく、元の質問類似度で判定する。MMRの調整値は、閾値の意味を持たない

### 閾値の決め方

私なら、回答不能な質問と答えられる質問の、それぞれの最高スコアの分布を見ます。

```python:threshold_scan.py
import numpy as np
from rag_eval import search


def top1_scores(questions, emb):
    ans, unans = [], []
    for qvec, gold in questions:
        s = search(qvec, emb, pool=1)[0][1]
        (ans if gold else unans).append(s)
    return np.array(ans), np.array(unans)


def scan(questions, emb, ths):
    ans, unans = top1_scores(questions, emb)
    for th in ths:
        wrong_refuse = float(np.mean(ans < th))
        right_refuse = float(np.mean(unans < th))
        print(f"th={th:.2f} 誤拒否率={wrong_refuse:.2f} 正拒否率={right_refuse:.2f}")
```

誤拒否率と正拒否率のトレードオフを一覧し、業務として許容できる誤拒否率から閾値を選びます。社内検索なら「答えられるのに断る」不満が大きいことが多く、私なら誤拒否を低く抑える側に倒します。回答不能な質問の取りこぼしは、プロンプト側の「根拠が不十分なら回答しない」指示でも補えるからです。

回答不能な質問は、実際のログや現場の質問から集めるのが理想です。質問が少ないうちは、閾値を細かく決め込まないでください。

## 比較結果の読み方と、悪化したときの戻し方

数値が出たら、次の順に読みます。

- `Recall@k`が下がっていないか。下がっていれば、その設定は不採用とする
- 多様性が上がり、冗長度が下がっているか。ここが改善の本体である
- 誤拒否が増えていないか。閾値を入れたときだけ確認する
- 質問タイプ別に見て、単一文書で答えられる質問が悪化していないか

最後の点は、特に重要です。MMRは、単一文書に答えがある質問で、本来の関連断片を押し出すことがあります。平均では改善して見えても、質問タイプ別に割ると悪化が見つかります。

### 悪化したときの戻し方

- λを1に戻せば、MMRは無効になり通常の類似度順に戻る。まずここを切り替えスイッチにする
- 設定は環境変数や設定ファイルに置き、コードの変更なしで戻せるようにする
- 閾値は、いったん「なし」に戻せる値（0など）を既定にする
- 変更は1回に1つだけ入れる。MMRと閾値を同時に変えると、悪化の原因を切り分けられない
- 評価用の質問セットには、本番ログから見つかった失敗例を追加し続ける

設定の例です。

```python:retrieval_config.py
import os
from dataclasses import dataclass


@dataclass(frozen=True)
class RetrievalConfig:
    k: int = 5
    pool: int = 30
    mmr_lambda: float = 1.0   # 1.0でMMR無効
    min_score: float = 0.0    # 0.0で閾値無効

    @classmethod
    def from_env(cls):
        return cls(
            k=int(os.getenv("RAG_K", "5")),
            pool=int(os.getenv("RAG_POOL", "30")),
            mmr_lambda=float(os.getenv("RAG_MMR_LAMBDA", "1.0")),
            min_score=float(os.getenv("RAG_MIN_SCORE", "0.0")),
        )
```

既定値を「何もしない」にしておくと、導入も撤回も設定の変更だけで済みます。

## 私が本番で入れる順序と、採らない選択

ここからは、私ならこうする、という方針です。

### 入れる順序

- 評価用の質問セットを作り、baselineを測る
- 取り込み時の重複対策（最新版のみ、内容ハッシュでの重複除去、チャンクの重なりの見直し）をする
- それでも偏る場合に、MMRを入れる。λは1.0から0.9、0.8、0.7と段階的に下げて測る
- 最後に閾値を入れる。誤拒否率を見て、控えめな値から始める
- 本番の参照元表示とログで、失敗例を評価セットへ戻す

### 採らない選択

- 取り込み側の重複を放置して、MMRだけで解決しようとすること。旧版が検索対象に残れば、古い情報が根拠になるリスクが残る
- λを0.5以下まで一気に下げること。関連度が低い断片を混ぜる副作用が出やすい
- 他のモデルや他社事例で決めた閾値の流用
- 平均値だけで判断すること。質問タイプ別と失敗例の目視を必ず併用する
- 評価セットなしでの導入。閾値は正拒否と引き換えにRecallを落とすことがある

## まとめ

- 上位`k`件の偏りは、版違いやチャンクの重なりで起きる。まず取り込み側で減らす
- 調整の前に、`Recall@k`・参照元の多様性・冗長度・誤拒否を測る
- MMRは候補プールを大きめに取って再ランキングする。λ=1で元に戻せる設計にする
- 閾値は、元の質問類似度で判定する。誤拒否率と正拒否率を一覧して決める
- 1回に1つだけ変更し、質問タイプ別に悪化を確認する

---

私は「AIチャットボット・社内文書検索（RAG）」をお仕事としてお受けしています。検索結果の重複や偏りの調整と、評価用データでの効果検証は、社内文書検索の回答品質を安定させるために欠かせない工程です。
→ [AIチャットボット・社内文書検索（RAG）について](https://shanaiai.com/services/ai-chatbot/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
