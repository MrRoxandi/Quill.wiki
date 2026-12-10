# Config migrations

For plugin developers.

When the format of a config changes, the plugin moves its files to the new format with a chain of migrations. Every top-level file carries a `config-version` key, and the migrator runs the steps that take a file from its version to the newest one.

## Steps

```kotlin
import dev.roxandi.quill.core.ConfigMigration
import dev.roxandi.quill.core.MapEntry
import dev.roxandi.quill.core.MapNode
import dev.roxandi.quill.core.ScalarNode
import dev.roxandi.quill.core.ScalarType

val migrations = listOf(
    ConfigMigration(from = 1, to = 2) { root ->
        // version 2 renamed `lock` to `cooldown`
        val entries = LinkedHashMap(root.entries)
        val old = entries.remove("lock") ?: return@ConfigMigration root
        entries["cooldown"] = MapEntry(ScalarNode("cooldown", ScalarType.STRING, old.key.pos), old.value)
        MapNode(entries, root.pos)
    },
)
```

- A `ConfigMigration(from, to, transform)` turns the tree of version `from` into a tree of version `to`. `to` must be greater than `from`, or the constructor throws.
- `transform` receives the whole file as a `MapNode` and returns the new tree. It writes content only; the migrator sets `config-version` to `to` after the step.
- If `transform` throws, the file is not changed and the error is `QL-CFG-050` with the message of the exception.

## Running

```kotlin
import dev.roxandi.quill.core.ConfigMigrator
import dev.roxandi.quill.core.SystemClock
import java.nio.file.Path

val migrator = ConfigMigrator(migrations, SystemClock())
val problems = migrator.migrate(Path.of("plugins", "Example", "content", "drops", "crate.yml"))
```

- `migrate(file)` returns an empty list when the file was written, or when it needed no step. A non-empty list is the diagnostics, and nothing has been changed.
- The chain starts at the file's version and follows the steps by their `from` values. A file without a whole-number `config-version` is `QL-CFG-050`.
- `ConfigMigrator` refuses at construction two steps that start from the same version.

## Safety

Before a file is written, a copy of it is put into `.backup/<yyyy-MM-dd_HH-mm>/` next to the file, using the clock for the time stamp. The file itself is rewritten through the positions of its nodes, so comments outside the changed lines stay. The migrator reads the rewritten text back and compares it with the migrated tree; if they differ, nothing is written.

The `Clock` is passed to the migrator so that a test can fix the name of the backup folder with `VirtualClock`.

## Next

- [Diagnostics](Diagnostics) for reading `QL-CFG-050`.
- [Content files and packs](Content-files-and-packs) for the `config-version` line the authors see.
