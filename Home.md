# Quill

Quill is a configuration and DSL library for Kotlin plugins. It is written in pure Kotlin and knows nothing about Minecraft or any other platform: the plugin registers its own value types, schema keys, expression functions, mechanics and events.

Quill gives a plugin:

- YAML 1.2 loading where every node remembers its file, line and column.
- Templates with `extends`, `${...}` parameters, merge suffixes, layers and pack patches.
- Value types such as durations, rates, ranges, chances, colors, time windows and cron expressions.
- Schemas whose diagnostics have stable `QL-...` codes that the plugin can translate.
- Sandboxed JEXL 3 expressions, type checked when they are compiled.
- Action strings and `on:` blocks, run through a host that the plugin implements.

**Current version: 0.1.1**. Quill is pre-1.0, so the API may still change; every breaking change is listed in the [CHANGELOG](https://github.com/MrRoxandi/Quill/blob/main/CHANGELOG.md). The contract the library follows is [docs/SPEC.md](https://github.com/MrRoxandi/Quill/blob/main/docs/SPEC.md).

## Who the pages are for

Each page says at the top who it is for.

- **For plugin developers** are Kotlin developers who embed Quill in a plugin: installation, the API, schemas, custom value types, expressions, actions, migrations, diagnostics and testing.
- **For config authors** write the YAML of a plugin built on Quill. They never see Kotlin: content files and packs, templates and merging, value types, conditions, action strings and diagnostic codes.

## For plugin developers

- [Installation](Installation) - Maven Central coordinates, the four artifacts, shading.
- [Getting started](Getting-started) - registries, content source, compiler, snapshot, reload.
- [Schemas](Schemas) - the schema DSL, defaults, required keys, JSON Schema export.
- [Custom value types](Custom-value-types) - `ValueType`, units, registration.
- [Expressions API](Expressions-API) - `ExprScope`, `ExpressionCompiler`, sandbox guarantees.
- [Actions API](Actions-API) - registry, compiler, runtime and the host.
- [Config migrations](Config-migrations) - `ConfigMigration` and `ConfigMigrator`.
- [Diagnostics](Diagnostics) - `Diagnostic`, codes, translating messages.
- [Testing](Testing) - `quill-testkit`.

## For config authors

- [Content files and packs](Content-files-and-packs) - ids, `pack.yml`, priority, `requires`, patches.
- [Templates and merging](Templates-and-merging) - `extends`, `params`, `${...}`, merge suffixes, layers.
- [Value types](Value-types) - every type with examples of valid entries.
- [Conditions](Conditions) - shorthand, `all`/`any`/`not` groups, what is forbidden.
- [Action strings and on blocks](Action-strings-and-on-blocks) - syntax, flows, quoting, limits.
- [Diagnostic codes](Diagnostic-codes) - every code, its level and what to do.
