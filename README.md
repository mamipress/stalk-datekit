# DateKit

日本語 | [English](README.en.md)

[s-talk](https://github.com/mamipress/s-talk) のための、日付の小さなパッケージです。Cocoa の `NSDate` に、
よく使う操作を 14 個のメソッドとして足します。s-talk だけで書かれています (`NSDate extend [ … ]`)。

```smalltalk
xmas := NSDate year: 2026 month: 12 day: 25.
xmas format: 'yyyy-MM-dd EEEE'.          "→ '2026-12-25 Friday'"
(xmas addDays: 10) format: 'yyyy/MM/dd'.  "→ '2027/01/04'"
NSDate today daysUntil: xmas.
```

## 使い方

s-talk 0.5.0 以降が必要です。プロジェクトのフォルダで、次のコマンドを実行します。

```sh
stalk pkg add https://github.com/mamipress/stalk-datekit
```

`Packages/DateKit/` に取り込まれ、プロジェクトのどのファイルからでも使えるようになります。
IDE では、File ▸ Packages… ▸ Add… に同じ URL を入れます。

## メソッド

| メソッド | 意味 |
|---|---|
| `NSDate year: y month: m day: d` | その日の 0 時 (月は 1 から数える) |
| `NSDate today` | 今日の 0 時 |
| `year`、`month`、`day` | 年・月 (1〜12)・日 |
| `dayOfWeek` | 曜日。1 が日曜、7 が土曜 |
| `addDays: n`、`addMonths: n`、`addYears: n` | n 日・n か月・n 年後の日付 (負の数なら前) |
| `beginningOfDay` | その日の 0 時 |
| `daysUntil: aDate` | `aDate` まで何日あるか (暦の上の日数) |
| `isEarlierThan: aDate`、`isLaterThan: aDate` | `aDate` より前か、後か |
| `format: pattern` | 書式を指定して文字列にする (`NSDateFormatter` の書式) |

- どのメソッドも新しい `NSDate` を返します。元の日付は変わりません。
- 計算は、その Mac の暦と時間帯で行います。
- `format:` の月や曜日の名前は、どの Mac でも同じになるように英語に固定しています (`en_US_POSIX`)。
  ほかの言語で表示したいときは、`NSDateFormatter` を直接使ってください。
- 日付を見るときは `printString` ではなく `format:` を使ってください。`printString` は世界標準時 (UTC) で表示します。

## 注意

このパッケージは、Cocoa のクラス `NSDate` にメソッドを足します。メソッドの名前に接頭辞は付けていません
(`addDays:` のように、そのまま読める名前を選びました)。同じ名前を `NSDate` に足す別のパッケージとは、
一緒に使えません (取り込むときに、名前の衝突として知らされます)。

## ライセンス

MIT License (`LICENSE`)。
