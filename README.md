# CommaBalance | 合計が一致しても明細金額が正しいとは限らない

[配布ZIPをダウンロード](./CommaBalance-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


「1,234」は1,234にも1.234にもなり得ます。複数の取込バッチの小数点・桁区切り慣習が不明な場合、全体合計が一致しても、正負の相殺や別バッチの解釈の入替えにより明細が確定しないことがあります。

CommaBalanceは、バッチごとの数値書式を厳格に検証し、照合合計に一致する金額表の数、明細ごとの可能金額、全体で成立する組合せを表示します。金額表が1つに確定した場合だけ正規化CSVを作成する無料ローカルソフトです。

English（配布ZIP内: `README.en.md`） · 曖昧例（配布ZIP内: `examples/ambiguous/review.ja.html`） · 2行確認後（配布ZIP内: `examples/resolved/review.ja.html`） · 合計不一致（配布ZIP内: `examples/inconsistent/review.ja.html`） · 書式不一致（配布ZIP内: `examples/malformed/review.ja.html`） · 実Calc検証ブック（配布ZIP内: `examples/native/calc-probe.xlsx`） · 確定CSV（配布ZIP内: `examples/resolved/canonical.csv`） · 検証記録（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

## 使い方

Python3.10以上（標準ライブラリのみ）。通信・アカウント・追加ライブラリ不要。添付HTMLは展開して開くだけで確認できます。

```sh
python commabalance.py examples/mixed.csv examples/ambiguous.json my-review
python commabalance.py examples/mixed.csv examples/resolved.json my-resolved
```

UTF-8 CSV（BOM可）のヘッダーは batch,row,raw。識別子は英数字から開始するASCII文字列（英数字、ピリオド、下線、ハイフン、64文字以下）。同じバッチ内の行IDは重複不可。カンマを含む金額は A,A01,"1,234" のように引用符で囲みます。

JSONで照合合計を指定します。targetと確認金額valueは桁区切りなし・小数点がピリオドの数値文字列です。allowedで候補書式、confirmedで根拠が確認できた個別金額を指定できます。未指定バッチでは以下5書式をすべて比較します。

```json
{
  "target": "3702.5",
  "allowed": {"A": ["dot-comma", "comma-dot"]},
  "confirmed": [
    {"batch": "A", "row": "A01", "value": "1234"},
    {"batch": "B", "row": "B01", "value": "2500"}
  ]
}
```

- dot-comma：小数点ピリオド、桁区切りカンマ
- comma-dot：小数点カンマ、桁区切りピリオド
- comma-space / comma-nbsp / comma-nnbsp：小数点カンマ、桁区切りは通常空白 / 改行なし空白(U+00A0) / 細い改行なし空白(U+202F)

一つのバッチは一つの書式で統一。ASCII数字に限り、先頭の正負符号可、整数12桁以下、小数1〜6桁、桁区切りがある場合は最初1〜3桁・以後3桁単位。百分率・指数表記・通貨記号・丸括弧負数・空白の自動除去・丸めは非対応です。同一金額表になる複数書式は一つの候補にまとめます。

## 合成例

全体の照合合計は3702.5。Aは1,234と-1,234であり、1234/-1234でも1.234/-1.234でも小計0。Bの2,500とCの2.500は2500/2.5でも2.5/2500でも合計2502.5。Dは細い空白の桁区切りで1200、Eは小計0。全体合計3702.5は4通りの金額表に一致します。8行中4行が曖昧です。

A01=1234とB01=2500を原票で確認すると、C01も2.5に確定し、全8行の金額表が一つになります。正規化CSVはこのときだけ出力。別例で照合合計3703には一致せず、近接合計3702.5と6200を提示しますが採用しません。全書式不適合なら不成立の行と書式を示します。

## 表示内容と制限

- review.ja.html / review.en.html / review.json：全体一致金額表数、各行の可能金額、バッチ候補、小計、同じ金額になる書式、全体合計に適合する組合せ数、その具体的証拠、除外書式。JSONに入力ファイルのSHA-256も保存。
- 行ごとの選択肢を独立に組み合わせることはできません。必ず証拠として示す全バッチの組合せで確認してください。
- canonical.csv：金額表が1つの場合だけ生成。金額は厳密な十進文字列。表計算で精度やIDを守るには文字列として読み込む必要があります。表計算の浮動小数点演算では長い金額の精度が失われる可能性があります。
- 算術は小数6桁の固定倍率整数、組合せ数は正確な整数を十進文字列で出力。バッチの初出順にまとまった出力、バッチ内は原順序。
- 5000行、50バッチ、入力各2MiB、金額文字列64文字、照合合計整数16桁以下、状態25万・処理300万上限。上限超過では部分結果を返さず拒否します。
- 換算・丸め・税務判断・手数料推定・一つのバッチ内の混在書式は対象外。照合合計そのものが正確で追加費用がないことが前提。入力・候補書式・確認情報に条件付けされた結果であり、監査・実取引の判定ではありません。

## 既存機能との違い

ExcelやLibreOffice CalcのNUMBERVALUEは小数点・桁区切りを指定して数値化できます。CSVのインポートでも言語・文字列型を指定可能です。本作は書式が確定していない複数バッチの厳格な候補を照合合計に結び付け、同額小計の異なる明細やバッチ間の入替えを残す、移行前レビューです。CalcのNUMBERVALUEは本作が特定書式について拒否する9例のうち8例を数値化しました。書式を厳格にする用途との設計の違いであり、Calc一般の誤りという主張ではありません。

一次資料：[Excel NUMBERVALUE](https://support.microsoft.com/en-us/excel/functions/numbervalue-function)、[Calc NUMBERVALUE](https://help.libreoffice.org/latest/en-US/text/scalc/01/func_numbervalue.html)、[Calcテキスト取込](https://help.libreoffice.org/latest/en-US/text/shared/00/00000208.html?DbPAR=CALC)。
