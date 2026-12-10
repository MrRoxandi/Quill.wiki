# Diagnostics

For plugin developers.

Quill never prints a message or throws at the caller on bad config. It reports every problem as a `Diagnostic` and leaves the output to the plugin.

## The Diagnostic type

```kotlin
data class Diagnostic(
    val code: DiagnosticCode,
    val message: String,
    val pos: SourcePos,
    val hint: String? = null,
) {
    val severity: Severity   // the level of the code
}
```

- `code.id` is the code as written in the docs, such as `QL-CFG-022`. `code` is the `DiagnosticCode` enum constant, such as `REQUIRED_KEY`.
- `code.severity` is `Severity.ERROR` or `Severity.WARNING`.
- `pos` is a `SourcePos(file, line, column)`. The file is the path from the content root, such as `drops/crate.yml`. Lines and columns start at 1.
- `message` and `hint` are English. The hint, when present, shows the correct form of the value.

## Sinks and results

- `DiagnosticSink` collects diagnostics: `report(...)`, `diagnostics`, and `hasErrors()`. The loader, the compiler and the schema checks all report into one.
- `CompileResult` has `snapshot` and `diagnostics`, and `hasErrors()`. The snapshot is null when there is an error.
- The runtime reports `QL-ACT-020` and the expression evaluator reports `QL-EXP-020` through the `warn` callbacks that you pass in.

An error means the content must not replace the current content. A warning is shown, and the rest of the content loads.

## Rendering

Quill does not format diagnostics: no ANSI codes and no MiniMessage. A plain rendering:

```kotlin
fun Diagnostic.render(): String =
    "${pos.file}:${pos.line}:${pos.column} ${code.id} $message" + (hint?.let { " ($it)" } ?: "")
```

## Translating

The messages are English. To translate, key on the code and write your own sentence. A message is free text, so do not parse it. The position and the code are stable.

```kotlin
val texts: Map<DiagnosticCode, String> = mapOf(
    DiagnosticCode.REQUIRED_KEY to "A required key is missing",
    DiagnosticCode.VALUE_TYPE to "A value has the wrong type",
    DiagnosticCode.UNKNOWN_KEY to "This key is not known",
)

fun Diagnostic.localized(): String = texts[code] ?: message
```

Show the original `message` and `hint` as detail when the translation is missing. The full list of codes is in [Diagnostic codes](Diagnostic-codes); it is the table of the spec.

## The code list

`DiagnosticCode` has one constant per code. A code is never reused for another meaning. A new code is added to the table of the spec in the same change that adds it.

Codes are grouped by area:

- `QL-CFG-...` for files, templates, merging, schemas, ranges, cron, features, packs and migrations.
- `QL-EXP-...` for expressions.
- `QL-ACT-...` for action strings and `on:` blocks.

## Next

- [Testing](Testing) shows how to assert a code and its position in a test.
