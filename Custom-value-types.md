# Custom value types and units

For plugin developers.

The built-in value types cover numbers, durations, rates, ranges, chances, ids, tags, colors, times and cron. A plugin adds its own types for anything else, and adds units to the duration and ratio types.

## The ValueType interface

```kotlin
interface ValueType<T> {
    val name: String                 // used in messages and in schemas
    val schema: ValueSchema          // described in the JSON Schema export
    fun parse(node: RawNode, sink: DiagnosticSink): T?
    fun format(value: T): String
}
```

- `parse` reads one node. A wrong value is reported to `sink` as `QL-CFG-021` at the node, with a hint that shows a correct example, and returns null.
- `format` writes a value back as text that `parse` reads as an equal value. The library relies on this round trip, so write it with care.
- `ValueSchema(type, description, pattern)` says what the value looks like: `type` is one of `string`, `integer`, `number` or `boolean`, and `pattern` is an optional regular expression.

Types must not read the clock or random numbers. Use the `Clock` and `RandomSource` of the plugin when a value depends on them.

## Example: a grid cell

A cell is written `x,y`, for example `3,-2`.

```kotlin
import dev.roxandi.quill.core.Diagnostic
import dev.roxandi.quill.core.DiagnosticCode
import dev.roxandi.quill.core.DiagnosticSink
import dev.roxandi.quill.core.RawNode
import dev.roxandi.quill.core.ScalarNode
import dev.roxandi.quill.core.value.ValueSchema
import dev.roxandi.quill.core.value.ValueType

data class Cell(val x: Int, val y: Int)

object CellType : ValueType<Cell> {
    private val shape = Regex("""(-?\d{1,9}),(-?\d{1,9})""")

    override val name = "cell"
    override val schema = ValueSchema("string", "A grid cell as x,y.", pattern = """-?\d+,-?\d+""")

    override fun parse(node: RawNode, sink: DiagnosticSink): Cell? {
        val match = (node as? ScalarNode)?.value?.let(shape::matchEntire)
        if (match == null) {
            sink.report(
                Diagnostic(DiagnosticCode.VALUE_TYPE, "expected a cell as x,y", node.pos, "for example: 3,-2"),
            )
            return null
        }
        return Cell(match.groupValues[1].toInt(), match.groupValues[2].toInt())
    }

    override fun format(value: Cell): String = "${value.x},${value.y}"
}
```

Register it before the schemas that use it, and use it in a key:

```kotlin
values.register(CellType)                      // a second type named "cell" throws
schemas.schema("drops") {
    key("at", type(CellType))
}
```

## Units

```kotlin
values.registerDurationUnit("gd", ticks = 24_000)  // a unit of the duration type
values.registerRatioUnit("b")                      // a unit of the ratio type
```

- A duration unit gives a number of ticks, which must be positive. Built-in units are `t`, `s`, `m`, `h` and `d`. A symbol already taken throws `IllegalArgumentException`.
- A ratio unit is a symbol of lowercase letters. `6/4b` needs the unit `b` to be registered.
- Units are part of the registry, so register them before any content is compiled and before any schema uses them.

## Looking up types

`ValueRegistry.get(name)` returns the type registered under `name`, or null. `ValueRegistry.all` lists them by name in registration order.

## Next

- [Schemas](Schemas) for using a type in a key.
- [Diagnostics](Diagnostics) for how the codes of a failed parse reach the operator.
