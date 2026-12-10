# Action strings and on blocks

For config authors.

An action string tells the plugin to do something: play a sound, send a message, run a command. An `on:` block lists the actions that run when an event happens. The mechanics, targeters, events and their arguments are defined by the plugin; the plugin documents them.

## Syntax

```text
action := mechanic ['{' args '}'] [' @' targeter ['{' args '}']] [' ?' condition] [' ~' delay]
args   := name=value, name=value
value  := number | duration | word | "text" | 'text' | [list]
```

```yaml
- sound{s=entity.generic.explode, volume=2} @here
- say{text="hello {player}"} @here{r=8} ?online >= 2
- command{cmd="rg remove demo_{drop.id}"} ~2s
```

- `mechanic` is the action: `sound`, `say`, `command`.
- `{...}` holds the arguments as `name=value`, separated by commas. A text value with spaces or special characters goes in quotes.
- `@targeter` says who the action applies to, such as `@here`. Some targeters take arguments too: `@here{r=8}`. Without a targeter, the action applies to the subject of the event.
- `?condition` is a condition. It runs up to the `~` or the end of the line. See [Conditions](Conditions).
- `~delay` runs the action after a duration, such as `~2s`.

### Symbols

| Symbol | Meaning |
| --- | --- |
| `@` | the targeter |
| `?` | a condition |
| `?!` | a negated condition: `!` is the negation inside the condition, as in `?!announce.precise` |
| `~` | a delay |

`!` is not a separate modifier: it is the negation of a condition.

## Long form

An action can also be a map. The keys are the mechanic, its arguments, and four reserved keys: `target`, `if`, `delay` and `mechanic`.

```yaml
- mechanic: say
  text: hello
  target: "@here"
  if: online >= 2
  delay: 2s
```

Quote the value of `target`, because YAML reads a leading `@` as reserved.

## Lines of delay

A line `delay{...}` inside a list holds back the actions after it:

```yaml
- say{text=one}
- delay{t=2s}
- say{text=two}
```

`delay{2s}`, `delay{t=2s}` and `delay{time=2s}` are the same.

## Flows

Flows group actions. Each flow takes its own `if:` and `delay:`.

**sequence** runs its actions one after another, in order:

```yaml
- sequence:
    - say{text=one}
    - delay{t=2s}
    - say{text=two}
```

**random** runs one of its choices. Each choice has a `weight`, and the default weight is 1. A choice with weight 0 never runs.

```yaml
- random:
    - weight: 3
      do:
        - say{text=common}
    - weight: 1
      do:
        - say{text=rare}
    - say{text=single}
```

**chance** runs `do:` with the given probability. Otherwise nothing runs.

```yaml
- chance: 30%
  do:
    - sound{s=entity.generic.explode}
```

**repeat** runs `do:` a number of times, from 1 to 100, with `every:` between the turns:

```yaml
- repeat: {times: 3, every: 1s}
  do:
    - say{text=tick}
```

`repeat: 3` with `every: 1s` written beside it, as its own key, works the same way. Repeats count toward the limit below.

**if** runs `then:` when the condition holds and `else:` when it does not:

```yaml
- if: online >= 10
  then:
    - say{text=busy}
  else:
    - say{text=quiet}
```

Flows can be nested.

## Placeholders

`{name}` inside a text argument is replaced at run time with the value of a variable that the event or the plugin provides:

```yaml
- say{text="hello {player}"}
- command{cmd="rg remove demo_{drop.id}"}
```

- A name is written without spaces: `{drop.id}` is a field of the object `drop`.
- A name that the plugin does not know is `QL-ACT-014`.
- `${name}` is a template parameter, not a placeholder. It is replaced when the file is compiled. See [Templates and merging](Templates-and-merging).

## on blocks

An `on:` block maps an event to its actions:

```yaml
on:
  start:
    - say{text=welcome}
    - say{text="hello {player}"} ?online >= 2
  tick{every=5s}:
    - sequence:
        - say{text=one}
        - delay{t=2s}
        - say{text=two}
  finish: ~
```

- An event with arguments is written with them in the key: `tick{every=5s}`.
- `finish: ~` deletes the inherited handler of `finish`. See [Templates and merging](Templates-and-merging).
- Inside an event, conditions and placeholders can use the variables that the event provides, plus the common ones. A variable that the event does not provide is `QL-ACT-013`.
- An event, a mechanic or a targeter that is not defined is `QL-ACT-011`. A bad argument is `QL-ACT-012`.

## Limits

- A `repeat` runs at most 100 turns.
- A list may hold at most **10 000 actions**, with every repeat counted as if it were written out. Nested repeats multiply, so `repeat: 100` inside `repeat: 100` already gives 10 000 actions. A longer list is `QL-ACT-001`, and nothing after the limit is built.

## Quoting

Action strings are written as **block lists**: a dash on each line, no brackets.

| Situation | Write |
| --- | --- |
| an action in a block list | `- say{text=hi}`, no quotes needed |
| an action inside flow notation `[ ... ]` or `{ ... }` | put it in quotes: `["say{text=hi}"]` |
| an action that contains `: ` (colon and space) | put the whole action in single quotes: `- 'command{cmd="say Cargo: {area}"}'` |
| a `${...}` value inside a flow map | quote it: `{ lock: "${lock}" }` |
| a `target:` value that starts with `@` | quote it: `target: "@here"` |

Without quotes, a flow-notation action breaks the YAML, and `QL-CFG-001` tells you so.

## Errors

| Code | Meaning |
| --- | --- |
| `QL-ACT-001` | the action does not parse, or the list has more than 10 000 actions |
| `QL-ACT-011` | an unknown event, mechanic or targeter |
| `QL-ACT-012` | a bad argument of a mechanic, a targeter or an event |
| `QL-ACT-013` | a variable that the event does not provide |
| `QL-ACT-014` | an unknown `{placeholder}` |
| `QL-ACT-020` | a mechanic failed while running; the other actions still ran |

A hint lists the names the plugin knows, when there are any.

## Next

- [Conditions](Conditions) for the syntax after `?`.
- [Diagnostic codes](Diagnostic-codes) for the full list.
