---
title: 社内情報の検索時間を約60%短縮した案件を踏まえ、文書の「取り込み」を先に作り込むべき理由
emoji: 🗂️
type: tech
topics:
  - elasticsearch
  - django
  - postgresql
  - python
  - backend
published: true
published_at: 2026-12-12 09:00
---

中堅企業向けの社内文書検索・ナレッジ管理システムの開発で、社内情報の検索時間を約60%削減し、担当者への問い合わせも減らせました。この記事では、検索エンジンの選定より先に文書の「取り込み」を設計すべき理由と、その具体的な形を書きます。資料が複数の場所に散らばっている社内検索を作る、あるいは作り直す方に向けた内容です。

## 最初の状況：資料がばらばらの場所と形式にあった

この案件（2019年5月〜2020年3月、5名体制）の課題は、資料が複数の場所にばらばらの形式で保存され、必要な情報を探すのに時間がかかることでした。チームはPM1名、エンジニア2名、業務担当2名です。

私の役割はバックエンドエンジニアで、検索基盤の設計、文書取り込み、全文検索API、DB設計、権限管理を担当しました。スタックはPython、Django、PostgreSQL、Elasticsearch、JavaScript、REST APIです。

実装したのは、文書の自動取り込み、テキスト抽出、全文検索インデックス、カテゴリ・キーワード検索、閲覧権限です。あわせて検索条件とデータ構造を最適化しました。

以降の設計論は、この経験を踏まえた一般的な考え方として書きます。実案件での具体的な進め方や構成を説明するものではありません。コードは説明用の簡略版で、実案件のコードではありません。

## 検索エンジンより先に「取り込み」を考える理由

社内検索というと、Elasticsearchのチューニングやランキングに目が行きがちです。しかし私は、検索の品質は入力の品質で決まると考えています。

理由は3つあります。

- インデックスに入っていない文書は、どんな検索条件でも見つからない。
- テキスト抽出に失敗した文書は、見た目は存在しても検索上は空である。
- 取り込みが手作業だと、更新が止まった時点で検索結果が古くなり、利用者が信用しなくなる。

検索エンジンは後から差し替えられますが、取り込みの設計は保存場所やメタデータの持ち方に絡むため、後から直すと手戻りが大きくなります。そこで私は、取り込みを先に固める方針をお勧めします。

## お勧めする構成

私なら次の流れで構成します。

1. コネクタが各保存場所から文書を列挙して取得する
2. 形式ごとの抽出器でテキストを取り出す
3. PostgreSQLに文書のメタデータと権限を保存する
4. Elasticsearchに全文インデックスを作る
5. 検索時に閲覧権限で絞り込む

正とするデータはPostgreSQLに置き、Elasticsearchは検索用の派生データと割り切ります。インデックスが壊れても、DBから再構築できるからです。

### 取り込みの設計原則

私が重視するのは次の点です。

- 冪等にする：同じ文書を何度取り込んでも結果が同じになる
- 内容のハッシュで差分判定し、変更がなければ再抽出しない
- 失敗を握りつぶさず、抽出失敗の状態を記録して可視化する
- 保存場所ごとの差はコネクタに閉じ込め、後段は共通の形で扱う

### モデルの例

```python:models.py
from django.db import models


class Document(models.Model):
    source = models.CharField(max_length=50)  # 保存場所の識別子
    source_path = models.TextField()          # 保存場所内のパス
    title = models.CharField(max_length=300)
    category = models.CharField(max_length=100, blank=True)
    content_hash = models.CharField(max_length=64, blank=True)
    extract_status = models.CharField(max_length=20, default="pending")
    allowed_groups = models.JSONField(default=list)  # 閲覧可能なグループ
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["source", "source_path"], name="uniq_source_path"
            )
        ]
```

`source` と `source_path` の組を一意にすることで、再取り込み時に同じ行を更新できます。`extract_status` は、抽出に失敗した文書を後で洗い出すために持ちます。

### テキスト抽出

形式ごとに抽出関数を用意し、拡張子で振り分けます。PDFには `pypdf` を使う例です。

```python:extract.py
from pathlib import Path
from pypdf import PdfReader


def extract_pdf(path: Path) -> str:
    reader = PdfReader(str(path))
    return "\n".join((page.extract_text() or "") for page in reader.pages)


def extract_text_file(path: Path) -> str:
    return path.read_text(encoding="utf-8", errors="replace")


EXTRACTORS = {".pdf": extract_pdf, ".txt": extract_text_file}


def extract(path: Path) -> str:
    fn = EXTRACTORS.get(path.suffix.lower())
    if fn is None:
        raise ValueError(f"unsupported format: {path.suffix}")
    return fn(path)
```

未対応の形式は黙って捨てず、例外にして状態に残します。スキャン画像のPDFはテキストが空になるので、「抽出結果が極端に短い」場合も失敗扱いにする基準を決めておくと安全です。

### 取り込みとインデックス登録

```python:ingest.py
import hashlib
from pathlib import Path
from elasticsearch import Elasticsearch
from .extract import extract
from .models import Document

es = Elasticsearch("http://localhost:9200")  # 例：環境に合わせて変更
INDEX = "documents"


def ingest(source: str, path: Path, groups: list[str]) -> None:
    digest = hashlib.sha256(path.read_bytes()).hexdigest()
    doc, _ = Document.objects.get_or_create(
        source=source,
        source_path=str(path),
        defaults={"title": path.stem},
    )
    if doc.content_hash == digest and doc.extract_status == "ok":
        return  # 変更なし
    try:
        text = extract(path)
        if len(text.strip()) < 10:
            raise ValueError("empty extraction")
    except Exception:
        doc.extract_status = "failed"
        doc.save()
        raise
    doc.content_hash = digest
    doc.extract_status = "ok"
    doc.allowed_groups = groups
    doc.save()
    es.index(
        index=INDEX,
        id=str(doc.pk),
        document={
            "title": doc.title,
            "category": doc.category,
            "body": text,
            "allowed_groups": groups,
        },
    )
```

ドキュメントIDにDBの主キーを使うので、再取り込みは上書きになります。これで冪等性が保てます。

## 検索条件とデータ構造の最適化で見るべきこと

### マッピング

日本語の全文検索では、形態素解析の設定が効きます。kuromojiプラグインを導入できる環境なら、次のようなインデックス定義が出発点になります。プラグインの導入可否は、運用環境ごとに事前に確認してください。

```python:create_index.py
es.indices.create(
    index="documents",
    settings={
        "analysis": {
            "analyzer": {
                "ja": {
                    "type": "custom",
                    "tokenizer": "kuromoji_tokenizer",
                    "filter": ["kuromoji_baseform", "lowercase"],
                }
            }
        }
    },
    mappings={
        "properties": {
            "title": {"type": "text", "analyzer": "ja"},
            "body": {"type": "text", "analyzer": "ja"},
            "category": {"type": "keyword"},
            "allowed_groups": {"type": "keyword"},
        }
    },
)
```

カテゴリや権限グループは完全一致で絞るので、`keyword` にします。`text` にすると、絞り込みが意図通りに動かなくなります。

### 検索クエリと権限フィルタ

```python:search.py
def search(q: str, user_groups: list[str], category: str | None = None):
    filters = [{"terms": {"allowed_groups": user_groups}}]
    if category:
        filters.append({"term": {"category": category}})
    return es.search(
        index="documents",
        query={
            "bool": {
                "must": [
                    {
                        "multi_match": {
                            "query": q,
                            "fields": ["title^3", "body"],
                        }
                    }
                ],
                "filter": filters,
            }
        },
        size=20,
    )
```

ポイントは次の2つです。

- 権限とカテゴリは `filter` に入れる。スコア計算に関与せず、絞り込みだけに使える
- タイトルに重みを付け、題名での一致を上位に出す

権限をアプリ側で検索後に落とすと、件数やページングが狂います。検索クエリの時点で絞るのが安全です。

## 結果

この案件では、社内情報の検索時間を約60%削減でき、担当者への問い合わせも減りました。私なら、取り込みから権限までを一続きで作ることで、散在資料を一つの検索で探せる状態にします。

## 同じ課題に直面したら、最初にやる3つの確認

### 1. 資料の棚卸し

どこに、どの形式で、どれだけあるかを一覧にします。形式ごとに抽出できるかを、少数のサンプルで先に試します。ここで抽出不能な形式が見つかれば、スコープに直結します。

### 2. 更新と権限のルール

誰がいつ更新するのか、誰に見せてよいのかを確認します。権限は元の保存場所の設定を引き継ぐのか、検索側で別に持つのかを、最初に決めておきます。後付けは最も手戻りが大きい部分です。

### 3. 「見つからなかった」を測る方法

検索時間の短縮を示すには、導入前の基準が要ります。たとえば、代表的な探し物を数件選び、探すのにかかる時間を事前に計っておく方法があります。また、抽出失敗の件数を常時見られるようにしておくと、品質の劣化に気づけます。

## 落とし穴

- 抽出結果が空でも成功扱いにしてしまい、検索に出ない文書が溜まる
- インデックスを正のデータにしてしまい、再構築できなくなる
- 権限を検索後に処理し、他人の文書の件数が漏れる

## まとめ

検索エンジンの前に、取り込み・抽出・権限という入力側を固めると、検索の品質が安定します。私は、正のデータをDBに置き、冪等な取り込みと失敗の可視化を最初に作ることをお勧めします。

---

私は「Web・業務システム／アプリ開発」をお仕事としてお受けしています。社内文書の取り込みから全文検索、権限管理までを一続きで設計したい場合に、この記事の考え方をお役立てできます。
→ [Web・業務システム／アプリ開発について](https://shanaiai.com/services/system/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
