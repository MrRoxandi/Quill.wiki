# Templates and merging

For config authors.

A file can inherit from templates, take parameters, and change inherited values with merge suffixes. The result is one tree per file.

## Templates with extends

```yaml
# things/templates/base.yml
config-version: 1
abstract: true
params:
  lock: 60s
  label: "base"
name: "Thing ${label}"
lock: ${lock}
size: 10
tags: [alpha, beta, gamma]
meta:
  color: "#c8a24a"
  shape: square
on:
  start:
    - say{text="start ${label}"}
  finish:
    - say{text=bye}
```

```yaml
# things/box.yml
config-version: 1
extends: [templates/base, templates/loud]
params: { lock: 90s, label: box }
size: "*1.5"
tags+: [delta]
tags-: [beta]
meta!: { shape: circle }
on:
  start+:
    - say{text="hello {player}"} ?online >= 2
  finish: ~
```

- `extends` names templates of the same category, by id. They apply from left to right, so the last one wins on a key that both have. The file itself applies last.
- `abstract: true` marks a template. It is not an object of its own; it exists only as a parent.
- A chain of `extends` that comes back to itself is `QL-CFG-010`. A template that does not exist is `QL-CFG-012`.

## Parameters

- `params:` in a template declares parameters with their default values.
- A file that extends the template sets the parameters in its own `params:`. The values are merged by key.
- `${name}` is replaced in any text value. When the whole value is `${name}`, the value takes the type of the parameter, so `lock: ${lock}` with `lock: 90s` gives a duration.
- The type of a parameter is the type of its default. A value of another type is `QL-CFG-021`.
- A `${name}` that is not a parameter of the template is `QL-CFG-011`.
- The plugin may define constants, which work like parameters that every file can use. A parameter of a template overrides a constant with the same name.

`${...}` is only for parameters and constants. An action string uses `{name}` for values that are known at run time; see [Action strings and on blocks](Action-strings-and-on-blocks).

## Merge rules

Maps merge key by key, deeper maps too. Lists and scalars are replaced by the later value. The suffixes on a key change this:

| Written | Result | Example |
| --- | --- | --- |
| `key: value` | replaces the inherited value | `size: 20` |
| `list+: [x]` | appends to the inherited list | `tags+: [delta]` |
| `list-: [x]` | removes elements, compared by their value | `tags-: [beta]` |
| `map!: {...}` | replaces the whole inherited map | `meta!: { shape: circle }` |
| `key: ~` | deletes the inherited key | `finish: ~` |
| `num: "*1.5"` | multiplies the inherited number | `size: "*1.5"` |
| `num: "+5"` | adds to the inherited number | `size: "+5"` |
| `num: "-5"` | subtracts from the inherited number | `size: "-5"` |

- A suffix on a key the parent does not have is warning `QL-CFG-013`. The value is then applied as if there were no suffix.

Example from above: `size: 10` in the base template, `20` in the second template `loud`, so the file starts at 20; `"*1.5"` gives 30.

### Handlers in on blocks

An `on:` block merges per event, with the same suffixes:

- `start+:` adds actions to the inherited actions of `start`.
- `start:` replaces them.
- `finish: ~` deletes the inherited handler of `finish`.

## Layers

A file is compiled from layers, applied in this order. Later layers win:

1. the layers the plugin provides first, such as defaults
2. the templates of `extends`, in their order
3. the file itself, followed by the pack patches that change it
4. the layers the plugin adds after the file, such as a per-world file

Because a patch is applied right after the file it changes, a change to a template reaches every file that extends it.

## Next

- [Value types](Value-types) for the values the merged keys hold.
- [Content files and packs](Content-files-and-packs) for `extends` across packs.
