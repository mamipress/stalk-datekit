# DateKit

[日本語](README.md) | English

A small date package for [s-talk](https://github.com/mamipress/s-talk). It adds 14 everyday methods to Cocoa's `NSDate`.
It is written in s-talk only (`NSDate extend [ … ]`).

```smalltalk
xmas := NSDate year: 2026 month: 12 day: 25.
xmas format: 'yyyy-MM-dd EEEE'.          "→ '2026-12-25 Friday'"
(xmas addDays: 10) format: 'yyyy/MM/dd'.  "→ '2027/01/04'"
NSDate today daysUntil: xmas.
```

## Usage

Requires s-talk 0.5.0 or later. In your project folder, run:

```sh
stalk pkg add https://github.com/mamipress/stalk-datekit
```

The package is installed in `Packages/DateKit/` and can be used from every file of the project.
In the IDE, enter the same URL in File ▸ Packages… ▸ Add….

## Methods

| Method | Meaning |
|---|---|
| `NSDate year: y month: m day: d` | Midnight of that day (months count from 1) |
| `NSDate today` | Midnight today |
| `year`, `month`, `day` | Year, month (1–12), day |
| `dayOfWeek` | Day of the week: 1 is Sunday, 7 is Saturday |
| `addDays: n`, `addMonths: n`, `addYears: n` | The date n days / months / years later (earlier if negative) |
| `beginningOfDay` | Midnight of that day |
| `daysUntil: aDate` | Calendar days until `aDate` |
| `isEarlierThan: aDate`, `isLaterThan: aDate` | Whether it is before / after `aDate` |
| `format: pattern` | A string in the given format (`NSDateFormatter` patterns) |

- Every method returns a new `NSDate`; the receiver does not change.
- Calculations use the calendar and time zone of the Mac.
- `format:` uses English month and weekday names on every Mac (`en_US_POSIX`).
  Use `NSDateFormatter` directly for other languages.
- Use `format:` rather than `printString` to look at a date: `printString` shows UTC.

## Note

This package adds methods to the Cocoa class `NSDate`, and the method names have no prefix
(names that read naturally, such as `addDays:`, were preferred). It cannot be used together with another
package that adds the same names to `NSDate`; s-talk reports that as a name collision when you add the package.

## License

MIT License (`LICENSE`).
