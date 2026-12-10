# Schemas

For plugin developers.

A schema describes the keys of one category. The plugin registers it once, before any content is compiled, and the compiler checks every file of the category against it.

## Registering a schema

```kotlin
import dev.roxandi.quill.core.SchemaRegistry

val schemas = SchemaRegistry(values)

schemas.schema("drops") {
    key("name", text(), required = true)
    key("rows", int(1..6), default = 3)
    key("phases") {
        key("landed") {
            key("lock", duration())
        }
    }
    key("on", handlers(events = listOf("start", "tick", "finish")))
    key("flag", text(), requiresFeature = "worldguard")
    open("params")
}
```

- `schema(name) { ... }` registers the category `name`. A second registration of the same name throws.
- `extend(name) { ... }` adds keys to a schema, so a module can extend a section of the core. A key declared twice throws. Extending a category without a schema throws.
- `section(name)` returns the registered `SectionOf`, or null.
- `names` lists the registered categories.

Registration is a setup step and is not thread safe.

## The key function

```kotlin
key(name, type, required = false, default = null, requiresFeature = null)
key(name, required = false, requiresFeature = null) { ... }   // a nested section
open(name, value = any(), requiresFeature = null)              // any keys the author chooses
```

| Argument | Meaning |
| --- | --- |
| `required` | the key must be present after merging; a missing one is `QL-CFG-022` |
| `default` | the value used when the file leaves the key out; checked against the type when the key is declared |
| `requiresFeature` | the key needs a feature of the plugin; see below |

A required key is checked only in files that are not abstract. A default is put into the tree before the required keys are checked.

## Type functions

Each function returns the `SchemaType` of a key.

| Function | Value | Note |
| --- | --- | --- |
| `text()` | text | |
| `bool()` | `true` or `false` | |
| `int(range)` | whole number | `int(1..6)` bounds it |
| `decimal()` | decimal number | |
| `duration()` | duration | units from [Value types](Value-types) |
| `rate()` | rate | |
| `ratio()` | ratio | needs the plugin's ratio units |
| `numberRange()`, `durationRange()` | range | |
| `distribution()` | distribution | |
| `chance()` | chance | |
| `id()`, `tag()`, `color()` | id, tag, color | |
| `time()`, `dayOfWeek()`, `cron()`, `timeWindow()` | time of day, day, cron, window | |
| `type(valueType)` | a type the plugin registered | see [Custom value types](Custom-value-types) |
| `choice("a", "b")` | one of the listed words | the spelling must match exactly |
| `list(item)` | list of `item` | |
| `map(value)` | map of the author's keys to `value` | |
| `anyOf(a, b)` | either type | |
| `handlers(events)` | an `on:` block | the event names are the plugin's |
| `any()` | anything | not checked |

## Unknown keys

A key that the schema does not declare is warning `QL-CFG-020`. The hint names the closest known key when the spelling is at most two edits away.

## Features

`SchemaRegistry` takes a second constructor parameter, a function that says whether a feature is available:

```kotlin
val schemas = SchemaRegistry(values, hasFeature = { feature -> feature in installedFeatures })
```

When a key needs a feature that is not available, the compiler reports warning `QL-CFG-030`, turns off the rules of that key, and loads the rest. Nothing else under that key is reported, so a required key below it is not missing.

## Categories without a schema

A category with no schema is compiled without key checks: merging and templates still apply.

## JSON Schema export

`JsonSchemaExporter` writes a JSON Schema (draft 2020-12) for editors, so that they can complete keys and flag wrong values.

```kotlin
import dev.roxandi.quill.core.JsonSchemaExporter

val exporter = JsonSchemaExporter(schemas)
val drops: String? = exporter.export("drops")       // null when the category has no schema
val all: Map<String, String> = exporter.exportAll() // by category name
```

The export is a function of the registered schemas: a change to a schema shows in the next export.

## Next

- [Value types](Value-types) lists what each type accepts, for the authors of the YAML.
- [Custom value types](Custom-value-types) adds your own.
