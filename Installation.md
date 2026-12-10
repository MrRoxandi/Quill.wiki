# Installation

For plugin developers.

## Requirements

- Java 21. The Gradle wrapper of the project is enough for the build; Quill itself needs nothing else.
- Quill is built with Kotlin 2.4 and its public API is checked for binary compatibility.

## Repository

Releases are published to Maven Central, so `mavenCentral()` is all a build needs.

## Artifacts

All four artifacts share the group `io.github.mrroxandi.quill` and the version `0.1.1`.

| Artifact | Contains | Add it when |
| --- | --- | --- |
| `quill-core` | YAML with positions, content sources and packs, value types, templates, merging, schemas, compiler, migrations | always |
| `quill-expr` | JEXL 3 conditions and formulas, the sandbox, `ExprScope` | the plugin reads conditions or formulas |
| `quill-actions` | action strings, `on:` blocks, the action runtime | the plugin runs actions |
| `quill-testkit` | test helpers: virtual clock, seeded randomness, golden files, diagnostic assertions | in tests only |

`quill-actions` brings `quill-core` and `quill-expr`, and `quill-testkit` brings all three, so a plugin usually names only the artifacts it uses directly.

```kotlin
dependencies {
    implementation("io.github.mrroxandi.quill:quill-core:0.1.1")
    implementation("io.github.mrroxandi.quill:quill-expr:0.1.1")
    implementation("io.github.mrroxandi.quill:quill-actions:0.1.1")
    testImplementation("io.github.mrroxandi.quill:quill-testkit:0.1.1")
}
```

## Shading

snakeyaml-engine (in `quill-core`) and Apache Commons JEXL 3 (in `quill-expr`) are `implementation` dependencies, but their classes still end up in a plugin jar that bundles Quill. Relocate both packages in the shadow configuration. Without this, the plugin clashes with any other plugin that ships another version of them.

```kotlin
tasks.shadowJar {
    relocate("org.snakeyaml.engine", "com.example.plugin.libs.snakeyaml")
    relocate("org.apache.commons.jexl3", "com.example.plugin.libs.jexl")
}
```

Replace `com.example.plugin.libs` with a package of your own.

## Building Quill locally

To test Quill changes in a plugin without publishing, run `./gradlew publishToMavenLocal` in the Quill repository. It writes the four artifacts with their POM files into `~/.m2`, and `mavenLocal()` then finds them.

## Next

[Getting started](Getting-started) shows the startup path of a plugin.
