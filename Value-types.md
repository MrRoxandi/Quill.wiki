# Value types

For config authors.

Each key of a plugin has a type. A value that does not match gives `QL-CFG-021`, and the hint shows an example of a correct value. The examples below are valid entries; a few plugins may define more types, which the plugin documents.

Quote a text value when it could be read as another type or as YAML syntax: a value that starts with `*`, `&`, `#`, `@`, `[`, `{`, or contains `: ` or ` #`. Cron expressions, which start with a `*`, are the usual case.

## Numbers and text

| Type | Valid entries | Notes |
| --- | --- | --- |
| whole number | `3`, `-12` | no decimal point |
| decimal | `0.5`, `2`, `-1.25` | |
| text | `"x"`, `hello`, `"hello {player}"` | |
| boolean | `true`, `false` | |

`on`, `off`, `yes` and `no` are text, not booleans. Write `true` or `false` for a boolean.

## Durations

| Unit | Length | Ticks |
| --- | --- | --- |
| `t` | one tick | 1 |
| `s` | second | 20 |
| `m` | minute | 1 200 |
| `h` | hour | 72 000 |
| `d` | day | 1 728 000 |

A tick is 50 ms. Valid entries: `30s`, `20t`, `1h30m`, `2d`, `0.5s`. Parts add up, so `1h30m` is 90 minutes. A number without a unit is not a duration; only `0` is allowed without a unit. The plugin may add units of its own.

## Rates

An amount per a period: `6/s` (six per second), `4/h` (four per hour), `3/10m` (three per ten minutes). The period is a unit or a duration.

## Ratios

A count per a number of units: `6/4b` is six per four of the unit `b`. The unit is one the plugin defines; `b` is only an example.

## Ranges

A start and an end, both included: `3..6`, `0.8s..2.5s`. The start must not be greater than the end; otherwise the error is `QL-CFG-023`.

## Distributions

| Entry | Meaning |
| --- | --- |
| `normal(1.0, 0.1)` | normal, with mean and deviation |
| `uniform(2, 5)` | uniform, from and to |
| `weighted{a: 3, b: 1}` | one of the labels, by weight |

Labels in `weighted` use letters, digits, `_`, `.` and `-`.

## Chances

A share from 0 to 1, or a percentage: `0.05`, `5%`. `5%` and `0.05` are the same chance.

## Ids

`minecraft:barrel`, `roseloot:dungeon_rare`, `plain`. The form is `namespace:path`, or only a path. Both parts are lowercase: letters, digits, `_`, `.`, `-`, and `/` in the path.

## Tags

`#demo:open`, `#loot/rare`. A tag is `#` followed by a name of lowercase letters, digits, `_`, `.`, `/`, `:` and `-`.

## Colors

| Entry | Meaning |
| --- | --- |
| `"#ff9f1a"` | red, green, blue |
| `"#80ff9f1a"` | the same with alpha first (`80` is the alpha) |
| `gold` | one of the 16 MiniMessage color names, such as `black`, `dark_blue`, `white` |

Quote the hex forms, because `#` starts a comment in YAML.

## Times

| Type | Valid entries | Notes |
| --- | --- | --- |
| time of day | `18:00`, `07:30` | 24-hour `HH:mm` |
| time window | `18:00-23:30`, `"22:00-02:00"` | the start is included, the end is not; a window may cross midnight |
| day of the week | `MON`, `SAT`, `SUN` | three letters in capitals |


## Cron

Five fields: minute, hour, day of month, month, day of week.

```yaml
schedule: "0 18 * * FRI"          # 18:00 every Friday
schedule: "*/15 9-17 * * MON-FRI" # every 15 minutes from 9:00 to 17:59 on weekdays
schedule: "0 0 1 JAN *"          # midnight on 1 January
```

Supported: `*`, lists such as `1,3,5`, ranges such as `9-17`, steps such as `*/15` and `9-17/2`, and the names `MON` to `SUN` and `JAN` to `DEC`. Day of week `0` is also Sunday. An expression that never fires, such as `0 0 31 2 *`, is `QL-CFG-024`. Always quote a cron expression.

## Formulas

A formula is text that starts with `=`, followed by an expression. The expression syntax is in [Conditions](Conditions).

```yaml
weight: "=online > 25 ? 10 : 0"
```

Whether a key takes a formula is decided by the plugin.

## Choices

Some keys take one word out of a fixed list that the plugin documents. The spelling must match the list exactly.

## Lists and maps

```yaml
tags: [alpha, beta]
meta:
  color: "#c8a24a"
```

The plugin decides the type of each item.

## Next

- [Templates and merging](Templates-and-merging) for `+`, `-` and other suffixes on these values.
- [Diagnostic codes](Diagnostic-codes) for `QL-CFG-021` and the range and cron errors.
