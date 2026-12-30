---
title: 店舗別Excelの集計を約75%減らした案件から考える、取り込み前に「形式を揃える」処理を分けるべき理由
emoji: 🧮
type: tech
topics:
  - python
  - pandas
  - excel
  - pyside
published: true
published_at: 2027-01-01 09:00
---

複数のExcelからの転記・集計を自動化した案件では、定型のデータ処理作業時間を約75%削減できました。この記事では、その設計の軸になった「取り込み前に形式を揃える処理を独立した段階にする」判断を、動くコードつきで解説します。店舗ごとにバラバラなExcelを扱う業務ツールを作る、または発注する立場のエンジニアに向けた内容です。

## 案件の状況：複数Excelから手作業で転記・集計していた

対象は小売・サービス企業向けの業務自動化デスクトップアプリ開発です。期間は2021年5月から2022年2月で、チームは3名（エンジニア1名・業務担当2名）でした。私は開発担当として、業務分析、要件定義、UI設計、データ処理、テスト、導入支援までを一人で担当しました。

課題は、複数のExcelから手作業で転記・集計していたことです。時間がかかるだけでなく、入力ミスや重複処理も起きていました。

実装した内容は次のとおりです。

- 複数ファイルの一括読み込み
- 形式の統一
- 重複チェック
- 自動集計
- Excel帳票出力
- 処理履歴
- ITに詳しくない担当者でも使える画面

技術スタックはPython、PySide、SQLite、Pandas、OpenPyXL、REST APIです。結果として、定型のデータ処理作業時間を約75%削減し、手順を標準化して入力ミスを防げました。

## 最初に考えた選択肢と、段階を分けると決めた理由

ここからは、この種の案件で一般に比較すべき選択肢と、私が段階分離を選ぶ理由です。

### 選択肢A：読み込みながらその場で集計する

最も短く書ける方法です。ファイルを開き、列を読み、そのまま合計します。ただしExcelごとに列名、日付の書式、金額の表記が違うと、分岐がすべて集計ロジックに入り込みます。

### 選択肢B：Excelのマクロや関数で寄せる

現場の担当者が直せる利点はあります。一方で、ファイル数が増えると履歴や重複の管理が難しくなります。テストもしづらくなります。

### 選択肢C：段階を分ける

読み込み、形式統一、重複チェック、集計、出力を別の関数にします。私ならこれを選びます。理由は三つあります。

- 壊れる場所が特定できる。集計がおかしいとき、形式統一の出力を見れば原因が入力側か計算側か分かる。
- 形式の違いが一か所に閉じる。新しい店舗の書式が増えても、直すのは統一段階だけだ。
- 重複チェックを「統一後」に置ける。表記ゆれが残ったままでは、同じ伝票を同じと判定できない。

特に3つ目が、取り込み前に形式を揃える最大の理由です。重複判定は比較の処理なので、比較対象が同じ形式でなければ意味がありません。

## 実装した構成：一括読み込み→形式統一→重複チェック→集計→Excel出力

以下は構成を示す最小のサンプルです。実際の案件のコードそのものではなく、同じ考え方で書き直した一例です。列名は仮のものです。

### 段階1：一括読み込み

```python:loader.py
from pathlib import Path
import pandas as pd


def load_all(folder: str) -> pd.DataFrame:
    frames = []
    for path in sorted(Path(folder).glob("*.xlsx")):
        df = pd.read_excel(path, dtype=str, engine="openpyxl")
        df["source_file"] = path.name
        frames.append(df)
    if not frames:
        raise FileNotFoundError("xlsxファイルが見つかりません")
    return pd.concat(frames, ignore_index=True)
```

ポイントは `dtype=str` です。この段階では型を推測させず、すべて文字列で受けます。変換は次の段階の責任にします。`source_file` 列を付けておくと、後で「どのファイル由来か」を追えます。

### 段階2：形式統一

```python:normalize.py
import pandas as pd

COLUMN_MAP = {
    "店舗": "store", "店舗名": "store",
    "日付": "date", "売上日": "date",
    "伝票番号": "slip_no", "伝票No": "slip_no",
    "金額": "amount", "売上金額": "amount",
}


def normalize(df: pd.DataFrame) -> tuple[pd.DataFrame, pd.DataFrame]:
    df = df.rename(columns=COLUMN_MAP)
    required = ["store", "date", "slip_no", "amount"]
    missing = [c for c in required if c not in df.columns]
    if missing:
        raise ValueError(f"必須列が不足しています: {missing}")

    out = df[required + ["source_file"]].copy()
    for col in ["store", "slip_no"]:
        out[col] = out[col].str.normalize("NFKC").str.strip()
    out["date"] = pd.to_datetime(out["date"], errors="coerce")
    cleaned = out["amount"].str.normalize("NFKC").str.replace(
        r"[,¥円\s]", "", regex=True
    )
    out["amount"] = pd.to_numeric(cleaned, errors="coerce")

    bad = out[out[["store", "date", "slip_no", "amount"]].isna().any(axis=1)]
    good = out.drop(bad.index)
    return good, bad
```

ここでの設計判断は三つです。

- 列名の別名を辞書に集約する。新しい書式が来たら辞書に足すだけだ。
- 全角半角を `NFKC` で揃え、空白を除く。
- 変換できない行は捨てずに `bad` として返す。握りつぶさず、利用者に見せるためだ。

### 段階3：重複チェック

```python:dedupe.py
import pandas as pd

KEY = ["store", "slip_no", "date"]


def split_duplicates(df: pd.DataFrame) -> tuple[pd.DataFrame, pd.DataFrame]:
    dup_mask = df.duplicated(subset=KEY, keep="first")
    return df[~dup_mask], df[dup_mask]
```

`keep="first"` で最初の1件を残し、残りを重複として別に返します。自動で消して終わりにせず、重複分を一覧として出せる形にします。何を除いたかを説明できないツールは、現場で信用されません。

### 段階4：集計

```python:aggregate.py
import pandas as pd


def monthly_by_store(df: pd.DataFrame) -> pd.DataFrame:
    work = df.assign(month=df["date"].dt.to_period("M").astype(str))
    return (
        work.groupby(["store", "month"], as_index=False)
        .agg(total=("amount", "sum"), count=("slip_no", "count"))
    )
```

集計は、統一済み・重複除去済みのデータだけを受け取ります。形式の分岐が一切ないので、短く、テストしやすくなります。

### 段階5：Excel出力

```python:export.py
import pandas as pd


def export_report(summary, dups, bad, path: str) -> None:
    with pd.ExcelWriter(path, engine="openpyxl") as writer:
        summary.to_excel(writer, sheet_name="集計", index=False)
        dups.to_excel(writer, sheet_name="重複除外", index=False)
        bad.to_excel(writer, sheet_name="要確認", index=False)
        ws = writer.sheets["集計"]
        for col, width in zip("ABCD", [16, 10, 14, 8]):
            ws.column_dimensions[col].width = width
```

集計だけでなく、除外した重複と要確認行も別シートに出します。担当者はExcelを開けば、何が起きたかを確認できます。

### 全体をつなぐ

```python:pipeline.py
from loader import load_all
from normalize import normalize
from dedupe import split_duplicates
from aggregate import monthly_by_store
from export import export_report


def run(folder: str, out_path: str) -> dict:
    raw = load_all(folder)
    good, bad = normalize(raw)
    unique, dups = split_duplicates(good)
    summary = monthly_by_store(unique)
    export_report(summary, dups, bad, out_path)
    return {"read": len(raw), "ok": len(unique),
            "duplicates": len(dups), "invalid": len(bad)}
```

戻り値の件数が、そのまま画面表示と履歴の材料になります。読み込み件数と、残った件数、重複件数、不正件数の合計が一致するか見れば、行が消えていないことを確認できます。

## 処理履歴を残した理由と、ITに詳しくない担当者向けの画面

この案件では処理履歴を実装し、ITに詳しくない担当者でも使える画面にしました。ここでは、そう設計する理由を一般論として述べます。

自動化すると、「誰が、いつ、どのファイルを処理したか」が見えなくなります。手作業なら担当者の記憶に残っていたことが、ツールでは残りません。重複処理が問題だった現場では、二重実行を防ぐ根拠としても履歴が要ります。

私なら、SQLiteに次のような記録を残します。

```python:history.py
import sqlite3
from datetime import datetime

DDL = """
CREATE TABLE IF NOT EXISTS run_history (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ran_at TEXT NOT NULL,
  folder TEXT NOT NULL,
  read_count INTEGER NOT NULL,
  ok_count INTEGER NOT NULL,
  dup_count INTEGER NOT NULL,
  invalid_count INTEGER NOT NULL,
  output_path TEXT NOT NULL
)
"""


def record(db_path: str, folder: str, stats: dict, output_path: str) -> None:
    with sqlite3.connect(db_path) as con:
        con.execute(DDL)
        con.execute(
            "INSERT INTO run_history (ran_at, folder, read_count, ok_count,"
            " dup_count, invalid_count, output_path) VALUES (?,?,?,?,?,?,?)",
            (datetime.now().isoformat(timespec="seconds"), folder,
             stats["read"], stats["ok"], stats["duplicates"],
             stats["invalid"], output_path),
        )
```

画面については、次の方針を私なら採ります。

- 操作はフォルダ選択と実行ボタンの2つに絞る。
- 結果は「何件読み、何件除外したか」を日本語で出す。
- エラーは例外の文面ではなく、「列『金額』が見つかりません」のように直す手がかりを示す。
- 履歴は画面から一覧で見られるようにする。

PySideなどのGUIは、`pipeline.run` を呼ぶだけの薄い層にします。処理が段階ごとに分かれていれば、画面は後から差し替えられます。

## 結果：定型のデータ処理時間を約75%削減

この案件の結果は、定型のデータ処理作業時間の約75%削減です。あわせて手順を標準化し、入力ミスを防げました。

数字そのもの以上に重要なのは、手順が一本になったことです。担当者ごとの転記のやり方が、同じ流れに揃いました。

## 同じ課題に直面したら最初にやること

私なら、コードを書く前に次の順で進めます。

### 1. 実物のExcelを集めて、違いを書き出す

実際に使われているファイルを全部見て、差を一覧にします。見るのは列名、日付と金額の表記、ヘッダー行の位置、結合セル、シート構成です。ここが形式統一の仕様になります。

たとえば、A店は「売上金額」で「1,200円」と文字で入力し、B店は「金額」で数値、C店は日付が「2024/4/1」と「R6.4.1」の混在、という状況を想定します。この一覧があれば、辞書に足す別名と、変換ルールがほぼ決まります。

### 2. 重複の定義を業務担当と決める

何をもって同じ行とするかは、コードでは決められません。たとえば「店舗と伝票番号と日付が同じなら重複」と仮置きし、現場に確認します。金額違いの同一伝票が来たときの扱いも、この時点で決めておきます。

### 3. 「除外・不正の行を見せる」前提で出力を設計する

捨てた行を出さないツールは、結果が合わないときに調査できません。最初から重複シートと要確認シートを出力に含めます。

### 4. 段階ごとにテストを書く

形式統一は、表記ゆれのサンプルを入力にして、期待する型と値を確認します。集計は、統一済みの小さな表で検証します。

```python:test_normalize.py
import pandas as pd
from normalize import normalize


def test_amount_and_width():
    df = pd.DataFrame({
        "店舗名": [" 東店 "], "売上日": ["2024-04-01"],
        "伝票No": ["Ａ001"], "売上金額": ["1,200円"],
        "source_file": ["a.xlsx"],
    })
    good, bad = normalize(df)
    assert len(bad) == 0
    assert good.iloc[0]["amount"] == 1200
    assert good.iloc[0]["slip_no"] == "A001"
```

## 落とし穴

- Excelの日付シリアル値は、`dtype=str` で読むと数字の文字列になる。`to_datetime` だけでは変換できないので、混在する場合は専用の分岐が要る。
- 先頭ゼロのコード類は、数値として読むと消える。文字列で受ける理由の一つだ。
- 巨大なファイルを大量に読むと時間とメモリを使う。必要なら列を絞る `usecols` を検討する。
- 辞書にない列名は、黙って無視せずエラーにする。静かな欠落が一番危険だ。
- 重複除去を集計の中に混ぜない。除外結果を見せられなくなる。

## まとめ

- 読み込み、形式統一、重複チェック、集計、出力を分けると、違いは統一段階に閉じ込められる。
- 重複判定は形式が揃った後でないと意味がない。これが「取り込み前に揃える」理由だ。
- 除外した行と不正な行は捨てず、利用者が確認できる形で出す。
- 履歴と平易な画面が、自動化を現場で使い続けてもらう土台になる。
- 最初にやるのは、実物のExcelの差の洗い出しと、重複の定義の合意だ。

---
私は「Web・業務システム／アプリ開発」をお仕事としてお受けしています。複数Excelの集計を段階に分けて自動化する設計も、ご相談をお受けします。
→ [Web・業務システム／アプリ開発について](https://shanaiai.com/services/system/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
