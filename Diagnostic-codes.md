# Diagnostic codes

For config authors.

When a file has a problem, the plugin shows a line with the file, the line and column, the code, a message and sometimes a hint:

```text
drops/crate.yml:4:9 QL-CFG-021 expected a whole number, got "many" (for example: 3)
```

The wording depends on the plugin's display; the code, the position and the hint are what matter.

- **Error**: the content is not loaded, and the plugin keeps the previous content. Fix the error and reload.
- **Warning**: the content loads, and the rest of the file works. Fix it when you can.

The codes are stable: a code always means the same thing.

## Files and templates

| Code | Level | Meaning | What to do |
| --- | --- | --- | --- |
| `QL-CFG-001` | error | the file is not valid YAML, or it cannot be read | fix the syntax at the position. If the line is an action in flow notation, quote it; see [Action strings](Action-strings-and-on-blocks#quoting) |
| `QL-CFG-002` | error | the `id:` key does not match the file path | remove `id:`, or make it the path without the extension, with the pack prefix for a pack file |
| `QL-CFG-010` | error | templates extend each other in a cycle | break the loop; the message shows the path |
| `QL-CFG-011` | error | `${name}` is not a parameter of the template | declare the parameter in `params:`, or fix the spelling |
| `QL-CFG-012` | error | a template named in `extends` is not found | check the id and the folder; for a template of a pack, check the prefix and that the pack is loaded |
| `QL-CFG-013` | warning | a merge suffix on a key the parent does not have | check the spelling of the key, or add the key to the parent. The value is applied anyway |

## Keys and values

| Code | Level | Meaning | What to do |
| --- | --- | --- | --- |
| `QL-CFG-020` | warning | a key is not known to the plugin | fix the spelling; the hint names the closest known key |
| `QL-CFG-021` | error | a value has the wrong type or form | write it like the example in the hint; see [Value types](Value-types) |
| `QL-CFG-022` | error | a required key is missing | add the key to the file or to a template the file extends. Checked after merging, and not for abstract templates |
| `QL-CFG-023` | error | a range starts after it ends | swap the two ends, as in `3..6` |
| `QL-CFG-024` | error | a cron expression is not valid, or never fires | write five fields; check the ranges and the names. See [Cron](Value-types#cron) |
| `QL-CFG-030` | warning | a key needs a feature that the plugin does not have | install the plugin that provides it, or remove the key. The rules of that key are off |

## Packs

| Code | Level | Meaning | What to do |
| --- | --- | --- | --- |
| `QL-CFG-040` | error | a pack is not loaded because a pack it `requires` is missing, or the requirements form a cycle | install the required pack, or remove it from `requires` |
| `QL-CFG-041` | error | `pack.yml` is not valid, or the pack id is already used by an earlier pack; the pack is not loaded | make `priority` a whole number and `requires` a list of ids; give the pack a unique `id`, or remove one of the folders |
| `QL-CFG-042` | error | a patch names a file that does not exist, so it was not applied | check the target path: `<category>/<file>.yml` for the root, `<pack>/<category>/<file>.yml` for another pack |

## Migrations

| Code | Level | Meaning | What to do |
| --- | --- | --- | --- |
| `QL-CFG-050` | error | a config migration failed; the file was not changed | the message names the step. Fix the file by hand, or report the message to the plugin author |

## Expressions

| Code | Level | Meaning | What to do |
| --- | --- | --- | --- |
| `QL-EXP-001` | error | an unknown function or variable | check the name and the spelling against the plugin's list |
| `QL-EXP-002` | error | an argument is not one of the listed words | use one of the words in the hint |
| `QL-EXP-003` | error | a function gets the wrong number or type of arguments | check the arguments against the function's documented form |
| `QL-EXP-004` | error | the expression gives a number where true or false is expected | write a comparison, such as `energy > 0`, instead of `energy` |
| `QL-EXP-005` | error | the expression does not parse | check the parentheses, the quotes and the operators; see [Conditions](Conditions) |
| `QL-EXP-010` | error | the expression uses a forbidden construct | rewrite it with operators and the plugin's functions; see [What is forbidden](Conditions#what-is-forbidden) |
| `QL-EXP-020` | warning | the expression failed while the plugin evaluated it; at most once a minute per expression | the condition counted as false, or the formula gave its fallback. Check for division by zero and for values that may be missing |

## Action strings

| Code | Level | Meaning | What to do |
| --- | --- | --- | --- |
| `QL-ACT-001` | error | the action string does not parse, or the list has more than 10 000 actions | check the syntax `mechanic{args} @target ?condition ~delay`; quote the action in flow notation; lower the repeat counts |
| `QL-ACT-011` | error | an unknown event, mechanic or targeter | check the name against the plugin's list; the hint shows the known names |
| `QL-ACT-012` | error | a bad argument of a mechanic, targeter or event | use the argument names and value types that the plugin documents |
| `QL-ACT-013` | error | a variable is not available in this event | use a variable that the event provides; the hint lists them |
| `QL-ACT-014` | error | an unknown `{placeholder}` | fix the name, or use a variable the plugin provides. `${...}` is a template parameter, not a placeholder |
| `QL-ACT-020` | warning | a mechanic failed while it ran; the other actions still ran | check the arguments of that action. If they are valid, report it to the plugin author |
