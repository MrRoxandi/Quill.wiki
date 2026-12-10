# Actions API

For plugin developers.

Action strings such as `sound{s=entity.generic.explode} @here ?online >= 2` are parsed and checked against a registry that the plugin fills. The compiled result is a `HandlerSet` for an `on:` block or a plain list of `CompiledAction`s. The runtime runs them through an `ActionHost` that the plugin implements, so the library never knows what a mechanic does.

## Components

| Class | Role |
| --- | --- |
| `ActionRegistry` | the mechanics, targeters and events the plugin registers |
| `MechanicDef`, `TargeterDef`, `EventDef` | definitions of those words |
| `ActionCompiler` | turns `on:` blocks and action lists into `HandlerSet` and `CompiledAction` |
| `HandlerSet` | the handlers of an `on:` block, by event |
| `ActionRuntime` | runs a plan through a host |
| `ActionContext` | the event that fired and the expression context of the run |
| `ActionHost` | the plugin's side: resolves targets, runs mechanics, schedules delays |

## Registering the vocabulary

```kotlin
import dev.roxandi.quill.actions.ActionRegistry
import dev.roxandi.quill.actions.EventDef
import dev.roxandi.quill.actions.MechanicDef
import dev.roxandi.quill.actions.TargeterDef

val registry = ActionRegistry()
registry.mechanic(MechanicDef("say", args = mapOf("text" to values.text), targeters = setOf("here")))
registry.mechanic(MechanicDef("sound", args = mapOf("s" to values.text, "volume" to values.decimal)))
registry.targeter(TargeterDef("here", args = mapOf("r" to values.decimal)))
registry.event(EventDef("start"))
registry.event(EventDef("tick", args = mapOf("every" to values.duration), provides = mapOf("online" to Int::class)))
```

- `MechanicDef(name, args, targeters)`: `args` maps each argument name to its value type. An empty `targeters` set accepts every registered targeter.
- `TargeterDef(name, args)`: the word after `@`, with its arguments.
- `EventDef(name, args, provides)`: the key of an `on:` block. `provides` lists the variables the event gives to its conditions and substitutions, with their types (R-ACT-06 in the spec).

A name is registered once. A repeated name throws `IllegalArgumentException` at registration, not a diagnostic. A name must match letters, digits, `_`, `.`, `:` or `-`.

Registration is a setup step and is not thread safe.

## Compiling

```kotlin
import dev.roxandi.quill.actions.ActionCompiler
import dev.roxandi.quill.actions.HandlerSet
import dev.roxandi.quill.core.DiagnosticSink
import dev.roxandi.quill.core.RawNode
import dev.roxandi.quill.core.SystemClock

val compiler = ActionCompiler(
    registry = registry,
    scope = scope,                 // the common ExprScope, see Expressions API
    values = values,
    clock = SystemClock(),
    warn = { warning -> logger.warn(warning.message) },
)

val diagnostics = DiagnosticSink()
val plan: HandlerSet = compiler.compile(onNode, diagnostics)   // onNode: the "on" value of an object
```

- `compile(node, diagnostics)` compiles an `on:` block. A handler that does not compile is left out, and its reasons are in `diagnostics`.
- `actions(node, diagnostics)` compiles a list of actions that is not inside an `on:` block; it sees only the common scope.
- `ActionCompiler` takes `durations` too, as `ExpressionCompiler` does.
- `HandlerSet.handlers` lists every handler in file order, and `HandlerSet.of(event)` lists the handlers of one event.

The compiled objects are immutable and safe to run from any thread.

## Running

```kotlin
import dev.roxandi.quill.actions.ActionContext
import dev.roxandi.quill.actions.ActionRuntime

val runtime = ActionRuntime(warn = { warning -> logger.warn(warning.message) })

runtime.run(plan, ActionContext(event = "start", expr = context), host)
```

- `run(plan, ctx, host)` runs the handlers of `ctx.event` only.
- `run(actions, ctx, host)` runs one action list in order.
- The runtime keeps nothing between calls, so one instance serves many threads.
- An action with a delay is handed to `host.schedule`; the rest of the list does not wait for it.
- A condition that is false runs the `else` branch of an `if`, and nothing otherwise.
- `random` and `chance` draw from the `RandomSource` of `ctx.expr`.
- A mechanic that throws does not stop the list. Its exception is reported to `warn` as `QL-ACT-020` with the mechanic name and the position in the file.

## The host

```kotlin
interface ActionHost {
    fun resolve(targeter: String, args: Map<String, Any>, ctx: ActionContext): List<Any>
    fun execute(mechanic: String, args: Map<String, Any>, targets: List<Any>, ctx: ActionContext)
    fun schedule(delay: QDuration, task: () -> Unit)
}
```

- `resolve` returns the subjects of a targeter. An empty list means nobody to act on: the action is skipped without an error.
- `execute` runs a mechanic on its targets. An empty `targets` list means the action has no targeter, so the host acts on the subject of the event, which it knows itself.
- `schedule` runs `task` after `delay`. The host chooses the clock and the thread, and must not run the task earlier than the delay.
- The argument values are already parsed by their value types: a `duration` is a `QDuration`, a `decimal` a `Double`, and text is a `String` in which `{name}` placeholders have been replaced by the values of the context.

A sketch of a host:

```kotlin
class PlatformHost(private val scheduler: Scheduler) : ActionHost {
    override fun resolve(targeter: String, args: Map<String, Any>, ctx: ActionContext): List<Any> =
        nearby(args["r"] as? Double ?: 8.0)

    override fun execute(mechanic: String, args: Map<String, Any>, targets: List<Any>, ctx: ActionContext) {
        when (mechanic) {
            "say" -> targets.forEach { send(it, args["text"] as String) }
            else -> error("unknown mechanic $mechanic")
        }
    }

    override fun schedule(delay: QDuration, task: () -> Unit) = scheduler.later(delay.millis, task)
}
```

`nearby`, `send` and `Scheduler` are the plugin's own code.

## Testing a host

`quill-testkit` provides `FakeActionHost`, which records the calls and runs delays on a virtual clock. See [Testing](Testing).

## Next

- [Action strings and on blocks](Action-strings-and-on-blocks) is the syntax the authors write.
- [Diagnostics](Diagnostics) lists the `QL-ACT-...` codes.
