# Testing

For plugin developers.

`quill-testkit` holds the helpers that Quill's own tests use, so a plugin can test its content and its actions the same way. Add it with `testImplementation` only; see [Installation](Installation).

| Helper | Use it for |
| --- | --- |
| `VirtualClock` | a clock that moves only when the test moves it |
| `SeededRandom` | reproducible randomness with an explicit seed |
| `GoldenFile` | comparing text with a file kept in the test sources |
| `FixtureLoader` | reading the YAML examples of the Quill repository |
| `shouldHaveDiagnostic`, `shouldHaveNoDiagnostics` | asserting codes and positions |
| `FakeActionHost` | an `ActionHost` that records calls and runs delays on a virtual clock |

## Virtual time

```kotlin
import dev.roxandi.quill.testkit.VirtualClock
import java.time.ZoneId
import java.time.ZonedDateTime
import kotlin.time.Duration.Companion.seconds

val clock = VirtualClock(startMillis = 0L, zone = ZoneId.of("UTC"))  // UTC is the default zone
clock.advance(5.seconds)     // kotlin.time.Duration
clock.advanceTicks(20)       // 20 ticks = 1 second
clock.setZoned(ZonedDateTime.parse("2026-12-11T18:00:00+01:00[Europe/Warsaw]"))
```

`VirtualClock` is a `Clock`, so the compiler and the migrator accept it wherever they take a clock. A negative move throws.

## Randomness

```kotlin
import dev.roxandi.quill.testkit.SeededRandom

val random = SeededRandom(seed = 42L)
val stream = random.fork(7L)   // depends only on the seed and the key
```

`SeededRandom` is a typealias of the core class with the same name. Use one seed per test so that a failure can be replayed.

## Diagnostics in tests

```kotlin
import dev.roxandi.quill.testkit.shouldHaveDiagnostic
import dev.roxandi.quill.testkit.shouldHaveNoDiagnostics

val result = ContentCompiler(schemas).compile(source)

result.diagnostics.shouldHaveDiagnostic("QL-CFG-022", file = "drops/crate.yml")
result.diagnostics.shouldHaveNoDiagnostics()   // on a clean file
```

`shouldHaveDiagnostic(code, line, column, file)` returns the diagnostic that matched, and checks only the arguments you pass. The failure lists everything that was reported.

## Actions in tests

```kotlin
import dev.roxandi.quill.actions.ActionContext
import dev.roxandi.quill.actions.ActionRuntime
import dev.roxandi.quill.testkit.FakeActionHost
import kotlin.test.assertEquals

val host = FakeActionHost(clock)
host.targets = listOf("player-1")          // what resolve returns; empty means skip

ActionRuntime(warn = {}).run(plan, ActionContext(event = "start", expr = context), host)

assertEquals(listOf("say"), host.executed.map { it.mechanic })
host.advance(2.seconds)                     // runs the delayed actions that are due
```

- `executed` lists every mechanic that ran, with its arguments and targets. `resolved` lists the targeters that were asked for.
- `failing` is a set of mechanic names that throw, to check that one failure does not stop the list.
- `scheduled` is the number of delayed tasks that still wait.

## Golden files

```kotlin
import dev.roxandi.quill.testkit.GoldenFile

GoldenFile.assertMatches("drops-crate.json", actualJson)
```

The file is `src/test/resources/golden/drops-crate.json` by default. When it is missing or different, the assertion fails and says which line differs. Setting the system property `golden.update` to `true` writes the file instead of comparing. Quill's build passes `-Pgolden.update=true` through to this property; in another build, set the property yourself or pass `update = true`.

## The examples

`FixtureLoader` reads the YAML examples in `docs/examples` of the Quill repository, relative to the module under test. A plugin outside that repository should copy the files it needs into its own test resources.

```kotlin
val box = FixtureLoader.text("things/box.yml")
```

## Next

- [Diagnostics](Diagnostics) for the codes you assert.
- [Actions API](Actions-API) for the host you test.
