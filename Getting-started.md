# Getting started

For plugin developers.

This page walks through the startup path of a plugin: register the vocabulary, describe the content, compile it, read it, and reload it.

## 1. Register value types and units

```kotlin
import dev.roxandi.quill.core.value.ValueRegistry

val values = ValueRegistry()
values.registerDurationUnit("gd", ticks = 24_000)  // a game day, in ticks
values.registerRatioUnit("b")                       // makes 6/4b valid
```

The built-in types are registered already. A unit symbol that is taken, or a type with a name that is already registered, throws `IllegalArgumentException` at registration.

## 2. Describe the schemas

```kotlin
import dev.roxandi.quill.core.SchemaRegistry

val schemas = SchemaRegistry(values)
schemas.schema("drops") {
    key("name", text(), required = true)
    key("amount", int(1..64), default = 1)
    key("cooldown", duration())
}
```

See [Schemas](Schemas) for the whole DSL.

## 3. Describe the content

```kotlin
import dev.roxandi.quill.core.Category
import dev.roxandi.quill.core.ContentSource
import java.nio.file.Path

val source = ContentSource(
    root = Path.of("plugins", "Example", "content"),
    categories = listOf(Category("drops", "drops")),
)
```

`Category(name, dir)`: `name` is the key the plugin uses in code, `dir` is the folder under the content root and under every pack. Packs are read from `packs/` by default; `ContentSource` takes another name in `packsDir`.

```text
content/
├─ drops/
│  ├─ crate.yml
│  └─ templates/base.yml
└─ packs/
   └─ winter/
      ├─ pack.yml
      └─ drops/frost.yml
```

`ContentSource` reads the files when it is constructed. A file added later is seen by a new source.

## 4. Compile

```kotlin
import dev.roxandi.quill.core.ContentCompiler

val result = ContentCompiler(schemas).compile(source)
val snapshot = result.snapshot ?: error(
    result.diagnostics.joinToString("\n") {
        "${it.pos.file}:${it.pos.line}:${it.pos.column} ${it.code.id} ${it.message}"
    },
)
```

- `CompileResult.snapshot` is null as soon as one error was reported. Warnings do not stop the compilation.
- `CompileResult.diagnostics` holds the problems of every file, not only the first one.
- `ContentCompiler` takes two optional parameters: `constants`, the values of `${name}` that are not template parameters, and `extraLayers`, a function that adds layers after a file.

## 5. Read the snapshot

```kotlin
import dev.roxandi.quill.core.CompiledObject
import dev.roxandi.quill.core.DiagnosticSink

val drops: List<CompiledObject> = snapshot.of("drops")
val frost: CompiledObject? = snapshot.find("drops", "winter:frost")

val sink = DiagnosticSink()
for (drop in drops) {
    val name = drop.tree["name"]?.let { values.text.parse(it, sink) }
    val amount = drop.tree["amount"]?.let { values.integer.parse(it, sink) }
}
```

Each `CompiledObject` has the `category`, the `id`, the `pack` (null for a file of the root) and the merged `tree`. The tree keeps the scalars as text, so the plugin reads a value with the `parse` of its type. Defaults from the schema are already in the tree.

A snapshot never changes after it is built, so it can be read from any thread.

## 6. Reload

Quill does not watch files. A reload builds a new source, compiles it, and replaces the snapshot only when the compilation succeeded:

```kotlin
import dev.roxandi.quill.core.Category
import dev.roxandi.quill.core.ContentSnapshot
import dev.roxandi.quill.core.ContentSource
import dev.roxandi.quill.core.Diagnostic
import java.nio.file.Path

@Volatile
private var current: ContentSnapshot? = null

fun reload(root: Path, categories: List<Category>): List<Diagnostic> {
    val result = ContentCompiler(schemas).compile(ContentSource(root, categories))
    result.snapshot?.let { current = it }
    return result.diagnostics
}
```

When the content has an error, the previous snapshot stays in use, and the diagnostics say what to fix. Show them to the operator; the library does not format them.

## Next

- [Schemas](Schemas), [Custom value types](Custom-value-types)
- [Diagnostics](Diagnostics) for reading the results
- [Expressions API](Expressions-API) and [Actions API](Actions-API) for the runtime parts
