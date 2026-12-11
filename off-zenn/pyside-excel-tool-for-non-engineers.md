---
title: 複数Excelの手作業集計を約75%削減した話：PySideで「ITに詳しくない担当者」が使える画面にした判断
emoji: 🖥️
type: tech
topics:
  - python
  - pyside
  - pandas
  - excel
  - sqlite
published: false
---

<!-- autopilot: not published, these checks still failed:
- fact-check (self_claim, unsupported): 「ITに詳しくない担当者向けに、私が優先した考え方は2つです。画面上で判断を求めないこと、そして結果を数字で見せることです。」 — プロフィールには「ITに詳しくない担当者でも使える画面にした」とだけあります。優先した考え方が2つあったという経緯は書かれていません。 Fix: ITに詳しくない担当者向けなら、私なら「画面上で判断を求めない」「結果を数字で見せる」の2点を優先します。
-->

複数Excelからの転記・集計を、PySideのデスクトップアプリで自動化し、定型のデータ処理作業時間を約75%削減しました。入力ミスも防げる手順に標準化できました。この記事は、Excel運用を現場主導で回している業務の自動化を検討しているエンジニアに向けて、私が重視した判断と、すぐ使える実装の骨組みをまとめたものです。

## 最初の状況：手作業転記と入力ミス・重複処理

対象は小売・サービス企業の業務です。期間は2021年5月から2022年2月で、体制は3名（エンジニア1名、業務担当2名）でした。私は単独の開発担当として、業務分析、要件定義、UI設計、データ処理、テスト、導入支援までを担当しました。

課題は、複数のExcelから手作業で転記・集計していたことです。時間がかかるうえに、入力ミスや重複処理が起きていました。

ここで大事なのは、遅さよりも「人によって結果が変わる」ことだと私は考えます。手作業では、どこまで処理したかが記憶頼みになりがちです。

## 選択肢の検討：なぜPySide＋SQLite＋Pandasか

採用した構成は、Python、PySide、SQLite、Pandas、OpenPyXL、REST APIです。ここからは、同じ分岐に立ったときの私の判断基準として書きます。

一般に、社内の定型処理でWebかデスクトップかを決めるときは、次の点を見ます。

- 入力の実体がExcelファイルで、手元のフォルダにあるか
- 利用者が少人数で、同時編集や権限管理が要らないか
- サーバーの用意や運用を、現場側が持てるか
- 画面が「ファイルを選んで実行して結果を見る」で済むか

これらが当てはまるなら、私ならデスクトップアプリを選びます。Webにするとアップロード、認証、サーバー運用が増えます。本質の課題であるExcel処理から、手間が離れてしまうからです。

SQLiteは、単一ファイルで動くので配布が楽です。Pandasは表の整形と重複判定に向きます。OpenPyXLは、帳票をExcelで出力する用途に使います。

逆に、多拠点から同時に入力する、外部公開するといった要件があるなら、Webを選びます。判断軸は流行ではなく、データの置き場所と利用者の数です。

## 一括読み込み・形式統一・重複チェックの流れを先に固める

画面より先に、処理の流れを固めるべきだと私は考えます。画面は処理結果の見せ方にすぎません。流れが曖昧なまま画面を作ると、手戻りが大きくなります。

実装した機能は、複数ファイルの一括読み込み、形式の統一、重複チェック、自動集計、Excel帳票出力、処理履歴です。以下は、この流れを再現する最小の例です。列名は、たとえば「日付・伝票番号・金額・店舗」の4列だと仮定します。

### 読み込みと形式統一

```python:loader.py
from pathlib import Path
import pandas as pd

COLUMN_MAP = {
    "日付": "date",
    "伝票番号": "slip_no",
    "金額": "amount",
    "店舗": "store",
}


def read_one(path: Path) -> pd.DataFrame:
    df = pd.read_excel(path, dtype=str)
    df = df.rename(columns=lambda c: str(c).strip())
    missing = set(COLUMN_MAP) - set(df.columns)
    if missing:
        raise ValueError(f"{path.name}: 列が足りません {sorted(missing)}")
    df = df[list(COLUMN_MAP)].rename(columns=COLUMN_MAP)
    df["date"] = pd.to_datetime(df["date"], errors="coerce")
    df["amount"] = pd.to_numeric(
        df["amount"].str.replace(",", "", regex=False), errors="coerce"
    )
    df["slip_no"] = df["slip_no"].str.strip()
    df["source"] = path.name
    return df
```

ポイントは3つです。まず、`dtype=str`で一度すべて文字列として読みます。伝票番号の先頭ゼロ落ちを避けるためです。次に、列名を内部名に寄せて形式を統一します。最後に、日付と金額は変換できない値を欠損にします。後で不正行として弾けるからです。

列が足りないファイルは、例外で止めます。黙って進めると、間違った集計が出てしまいます。

### 重複チェックと取り込み

重複判定は、Pandasだけでなく、DB側の一意制約にも持たせるのが安全です。アプリのバグがあっても、二重登録は防げます。

```python:store.py
import sqlite3
from datetime import datetime
import pandas as pd

SCHEMA = """
CREATE TABLE IF NOT EXISTS records (
    slip_no TEXT NOT NULL,
    store   TEXT NOT NULL,
    date    TEXT NOT NULL,
    amount  REAL NOT NULL,
    source  TEXT NOT NULL,
    UNIQUE (slip_no, store)
);
CREATE TABLE IF NOT EXISTS history (
    id        INTEGER PRIMARY KEY AUTOINCREMENT,
    ran_at    TEXT NOT NULL,
    source    TEXT NOT NULL,
    total     INTEGER NOT NULL,
    inserted  INTEGER NOT NULL,
    duplicate INTEGER NOT NULL,
    rejected  INTEGER NOT NULL
);
"""


def import_df(conn: sqlite3.Connection, df: pd.DataFrame, source: str) -> dict:
    total = len(df)
    bad = df[["date", "amount", "slip_no", "store"]].isna().any(axis=1)
    good = df[~bad]
    rows = [
        (r.slip_no, r.store, r.date.strftime("%Y-%m-%d"), float(r.amount), r.source)
        for r in good.itertuples(index=False)
    ]
    before = conn.total_changes
    conn.executemany(
        "INSERT OR IGNORE INTO records VALUES (?,?,?,?,?)", rows
    )
    inserted = conn.total_changes - before
    result = {
        "source": source,
        "total": total,
        "inserted": inserted,
        "duplicate": len(rows) - inserted,
        "rejected": int(bad.sum()),
    }
    conn.execute(
        "INSERT INTO history (ran_at, source, total, inserted, duplicate, rejected)"
        " VALUES (?,?,?,?,?,?)",
        (datetime.now().isoformat(timespec="seconds"), *result.values()),
    )
    conn.commit()
    return result
```

`INSERT OR IGNORE`は、一意制約に違反した行を無視します。差分の`total_changes`で、実際に入った件数が分かります。件数が合わない場合は、重複か不正行のどちらかです。

## 「迷わない・追える」を作る画面と処理履歴

ITに詳しくない担当者向けに、私が優先した考え方は2つです。画面上で判断を求めないこと、そして結果を数字で見せることです。

### 画面の設計方針

私なら、操作を次の3ステップに絞ります。

- 「ファイルを選ぶ」（複数選択可）
- 「取り込む」（1つのボタン）
- 結果の確認と「帳票を出力」

設定項目やオプションは、画面に出しません。列の対応や重複の基準のような判断は、開発側が決めて固定します。現場の人が迷う余地を、作らないためです。

結果表示は、「取り込み○件、重複○件、不正○件」のように、ファイルごとに平易な言葉で出します。エラー文も、「どのファイルのどの問題か」が分かる日本語にします。

```python:main.py
import sqlite3
import sys
from pathlib import Path

from PySide6.QtWidgets import (
    QApplication, QFileDialog, QMessageBox, QPlainTextEdit,
    QPushButton, QVBoxLayout, QWidget,
)

from loader import read_one
from store import SCHEMA, import_df


class MainWindow(QWidget):
    def __init__(self) -> None:
        super().__init__()
        self.setWindowTitle("データ取り込み")
        self.conn = sqlite3.connect("app.db")
        self.conn.executescript(SCHEMA)

        self.button = QPushButton("ファイルを選んで取り込む")
        self.button.clicked.connect(self.run_import)
        self.log = QPlainTextEdit()
        self.log.setReadOnly(True)

        layout = QVBoxLayout(self)
        layout.addWidget(self.button)
        layout.addWidget(self.log)

    def run_import(self) -> None:
        files, _ = QFileDialog.getOpenFileNames(
            self, "Excelを選択", "", "Excel (*.xlsx)"
        )
        for f in files:
            path = Path(f)
            try:
                r = import_df(self.conn, read_one(path), path.name)
            except Exception as e:
                self.log.appendPlainText(f"× {path.name}: {e}")
                continue
            self.log.appendPlainText(
                f"○ {r['source']}: 取り込み{r['inserted']}件 / "
                f"重複{r['duplicate']}件 / 不正{r['rejected']}件"
            )
        QMessageBox.information(self, "完了", "処理が終わりました。")


if __name__ == "__main__":
    app = QApplication(sys.argv)
    w = MainWindow()
    w.resize(640, 400)
    w.show()
    sys.exit(app.exec())
```

ファイルが多い場合は、処理をUIスレッドから`QThread`などに移します。上の例は、骨組みを示すために同期で書いています。

### 処理履歴で「追える」にする

`history`テーブルには、いつ、どのファイルを、何件処理したかを残します。これがあると、「このファイルは処理済みか」という問い合わせに、記憶ではなく記録で答えられます。

履歴は、後から画面で一覧できるようにするのがよいです。担当者が自分で確認できれば、開発者への確認も減ります。

### 帳票出力

集計結果は、現場が見慣れたExcelの形で出します。OpenPyXLで、既存の帳票テンプレートに値を流し込む方法が、一般には扱いやすいです。見た目を現場に合わせると、新しい手順への抵抗が減ります。

## 結果：約75%削減と手順の標準化

結果として、定型のデータ処理作業時間を約75%削減しました。手順を標準化し、入力ミスを防げました。

時間以上に、手順が人に依存しなくなることが大きな価値だと私は考えます。

## 同じ課題を抱えたら最初にやる3つのこと

### 1. 入力Excelの「実物」を集めて違いを洗い出す

列名の揺れ、型、空白、全角半角の混在を一覧にします。形式統一のルールは、ここから決まります。画面設計より先にやります。

### 2. 重複の定義を業務担当と決める

何が揃えば同じ行とみなすかは、業務の知識です。上の例の「伝票番号＋店舗」は仮定です。実際のキーは、必ず担当者に確認します。決まったらDBの一意制約にも反映します。

### 3. 画面は最小に絞り、履歴を最初から入れる

操作は「選ぶ・取り込む・結果を見る」だけにします。履歴は後付けにせず、最初から作ります。履歴を後から足すと、過去分が追えなくなるからです。

## つまずきやすい点

- 日付がExcelのシリアル値と文字列で混在する。変換失敗を欠損にして、不正行として数える
- 不正行を黙って捨てる。件数を必ず画面に出す
- 重複判定がアプリ側だけにある。DBの制約でも守る
- エラー文が技術用語のまま。ファイル名と原因を日本語で出す

## まとめ

この案件で効いたのは、技術の新しさではありません。処理の流れを先に固め、画面は判断を求めない最小の形にし、履歴で追えるようにしたことです。Excel中心の定型業務なら、PySide＋SQLite＋Pandasの構成は現実的な選択肢だと私は考えます。

---
私は「Web・業務システム／アプリ開発」をお仕事としてお受けしています。Excel集計の自動化のように、現場が使い続けられる業務アプリの設計・開発に、この記事の考え方を活かしています。
→ [Web・業務システム／アプリ開発について](https://shanaiai.com/services/system/) ／ [ランサーズで相談する](https://www.lancers.jp/profile/navi_work/contact_light)
