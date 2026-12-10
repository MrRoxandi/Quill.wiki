# Conditions

For config authors.

A condition is a yes or no question that the plugin asks at run time, for example "are enough players online?". Conditions appear after `?` in action strings and in the keys that the plugin marks as conditions. Quill checks each one when the content loads, so a broken condition is reported with its position.

## Shorthand

Write the condition as plain text. Quill translates it when the content is compiled.

```yaml
- say{text="hello {player}"} ?online >= 2
```

| Write | Means |
| --- | --- |
| `a = b` | `a` equals `b`. A single `=` here is equality, not assignment |
| `a == b`, `a != b`, `<`, `<=`, `>`, `>=` | comparisons |
| `a & b`, `a \| b` | and, or |
| `x in 0.2..0.5` | `x` is between the two values, both included |
| `x between a and b` | the same as `x in a..b` |
| `x in [rest, sleep]` | `x` is one of the listed words |
| `phase == announced` | a bare word next to a text variable is text |
| `30s` | a duration, counted in the unit of the plugin (ticks by default) |
| `#demo:open` | the tag `demo:open` is set |
| `!announce.precise` | not: `announce.precise` is false |
| `random() < 0.5` | a random number from 0 to 1, drawn each time |

The variables, functions and tags are the ones the plugin declares. The plugin documents them.

Standard JEXL operators are accepted too, such as `&&`, `||`, `!`, `==`, `!=` and the conditional `? :`.

## Lists and groups

A list of conditions is their conjunction, meaning all of them must hold:

```yaml
conditions: [online >= 10, phase == announced]
```

Groups combine conditions in any nesting:

```yaml
conditions:
  all:
    - online >= 10
    - not: maintenance = true
  any:
    - phase == announced
    - "#demo:open"
```

| Group | Holds when |
| --- | --- |
| `all: [...]` | every item holds; an empty list holds |
| `any: [...]` | at least one item holds; an empty list does not hold |
| `not: x` | `x` does not hold |

The key that holds the conditions is named by the plugin. The examples use `conditions`.

## Errors

| Problem | Code |
| --- | --- |
| the text does not parse | `QL-EXP-005` |
| a name is not a variable or function of the plugin | `QL-EXP-001` |
| a function gets the wrong number or type of arguments | `QL-EXP-003` |
| an argument is not one of the listed words | `QL-EXP-002` |
| the condition does not give true or false | `QL-EXP-004` |
| a forbidden construct is used | `QL-EXP-010` |

Inside an `on:` block, a variable that the event does not provide is `QL-ACT-013`, not `QL-EXP-001`. See [Action strings and on blocks](Action-strings-and-on-blocks).

## What is forbidden

The condition language is a calculator with names. It does not run programs. These are forbidden and give `QL-EXP-010`:

- loops and other statements,
- assignments, which is why `a = b` means equality,
- creating objects, and calling constructors,
- reading Java or Kotlin classes, their methods or their fields,
- lambdas, imports and directives.

Write the logic with operators and the functions the plugin provides.

## Evaluation

A condition is evaluated each time it is needed. If it fails at run time, for example by dividing by zero, it counts as false, and a warning is logged at most once a minute for that condition. The plugin keeps running.

## Next

- [Action strings and on blocks](Action-strings-and-on-blocks) for where conditions go.
- [Value types](Value-types) for the literal values used in conditions.
