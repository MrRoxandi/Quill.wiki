# Expressions API

For plugin developers.

Conditions and formulas are compiled from text with Apache Commons JEXL 3 and a shorthand that Quill translates into JEXL. The plugin declares what an expression may see; Quill compiles it once and evaluates it without throwing.

## Components

| Class | Role |
| --- | --- |
| `ExprScope` | the vocabulary: variables, object variables and functions, with their types |
| `ExpressionCompiler` | compiles conditions and formulas into `CompiledExpr` |
| `CompiledExpr<T>` | a compiled expression; thread safe |
| `ExprContext` | the values of one evaluation, implemented by the plugin |
| `ShorthandTranslator` | returns the JEXL of a shorthand text, for debugging |
| `DurationUnit` | whether a duration in an expression counts ticks or milliseconds |

## Declaring the vocabulary

```kotlin
import dev.roxandi.quill.expr.ExprScope

val scope = ExprScope()
scope.variable("online", Int::class)
scope.objectVariable("drop", "tier" to String::class, "chance" to Double::class)
scope.function("players_near", listOf(Region::class, Double::class), Int::class)
scope.function("need", listOf(String::class), Boolean::class)
scope.allow("need", 0, "hunger", "thirst")        // argument 0 must be one of these words
```

- `variable(name, type)` declares a variable. `Boolean` is a boolean, `String` and `CharSequence` are text, other `Number`s are numbers, and any other class is passed through as it is.
- `objectVariable(name, fields...)` declares a variable whose fields are reachable as `name.field`, such as `drop.tier`.
- `function(name, args, returns)` declares a function with typed arguments and result. The compiler checks the arguments and the result against it.
- `allow(function, index, values...)` limits an argument to a set of words. Another word is `QL-EXP-002`.
- `declares(name)` tells whether a name is a variable or object variable.
- `copy()` returns an independent copy. Use it to add the variables of one event on top of the common scope.

A name must be an identifier that is not a keyword, is not `tag` or `random`, and is registered only once. A repeated name throws at registration.

## Compiling

```kotlin
import dev.roxandi.quill.core.DiagnosticSink
import dev.roxandi.quill.core.SourcePos
import dev.roxandi.quill.core.SystemClock
import dev.roxandi.quill.expr.CompiledExpr
import dev.roxandi.quill.expr.DurationUnit
import dev.roxandi.quill.expr.ExpressionCompiler

val compiler = ExpressionCompiler(
    scope,
    clock = SystemClock(),
    durations = DurationUnit.TICKS,
) { warning ->
    logger.warn(warning.message)   // at most once a minute per expression
}

val diagnostics = DiagnosticSink()
val at = SourcePos("drops/crate.yml", 4, 9)
val condition: CompiledExpr<Boolean>? = compiler.condition("online >= 10", at, diagnostics)
val formula: CompiledExpr<Double>? = compiler.formula("online / 10", at, diagnostics)
```

- `condition` returns a `CompiledExpr<Boolean>`. `formula` returns a `CompiledExpr<Double>` whose result must be a finite number.
- The text is the expression without a leading `=`. A config file marks a formula with `=`; the plugin strips it before compiling.
- `condition(node, diagnostics)` accepts a `RawNode` that is a text, a list of conditions joined with `&&`, or a map with `all`, `any` and `not` groups.
- A failure returns null and reports the reason to `diagnostics`.

`DurationUnit` decides what a duration such as `30s` means inside an expression: its number of ticks, or of milliseconds.

## Evaluating

```kotlin
import dev.roxandi.quill.expr.ExprContext
import dev.roxandi.quill.core.RandomSource

class Snapshot(
    override val random: RandomSource,
    private val online: Int,
) : ExprContext {
    override fun value(name: String, args: List<Any>): Any? = when (name) {
        "online" -> online
        else -> null  // unknown or missing values are null
    }
}

val context = Snapshot(random, online = 12)
val isBusy: Boolean = condition!!.test(context)         // false when the evaluation fails
val share: Double = formula!!.evaluate(context, 0.0)    // the fallback when the evaluation fails
```

- `ExprContext.value(name, args)` returns the value of a variable, an object field (`name` is `drop.tier`), or a function call (`args` are the evaluated arguments: numbers as `Double`, text as `String`). A null value is an error at evaluation.
- `ExprContext.random` is the source of `random()`. An expression draws from nothing else.
- `CompiledExpr.evaluate(context, fallback)` returns the fallback when the evaluation fails. `CompiledExpr<Boolean>.test(context)` is `false` when it fails.
- One compiled expression serves many threads. Each call uses its own context.

## Sandbox guarantees

Expressions come from config files, so the sandbox is part of the contract:

- An expression sees only what the scope declares: its variables, object fields and functions, and the built-in `tag(...)` and `random()`. It cannot reach Java or Kotlin classes, constructors or methods of the values the plugin passes in. Values reach the expression as numbers, text and booleans.
- Statements are not available: loops, assignments, object creation, lambdas, pragmas and imports are switched off in the JEXL features. Such a construct is `QL-EXP-010`.
- Text values are limited to 1 024 characters, and numbers must be finite.
- An evaluation failure is caught and never thrown to the caller. A condition becomes `false` and a formula takes the fallback. The failure is reported through the `warn` callback of `ExpressionCompiler`, at most once a minute per expression, as `QL-EXP-020`.
- The shorthand is translated before JEXL sees the text, so JEXL receives only operators, literals and registered names.

Do not weaken the sandbox in a plugin. Pass plain values (numbers, text, booleans) through `ExprContext` rather than live objects of the platform.

## Errors

Compile errors are `QL-EXP-001` to `QL-EXP-005`, a forbidden construct is `QL-EXP-010`, and an evaluation failure is `QL-EXP-020`. The meanings are in [Diagnostics](Diagnostics) and [Diagnostic codes](Diagnostic-codes).

## Next

- [Actions API](Actions-API) uses these scopes for conditions and substitutions inside actions.
- [Conditions](Conditions) shows the syntax the config authors write.
