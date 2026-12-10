# Content files and packs

For config authors.

The plugin's content is a folder of YAML files. The plugin defines the categories, that is the folders such as `drops/`. Each file describes one object of its category, and packs add more files on top of the root.

## Layout

```text
content/
├─ drops/                    category "drops"
│  ├─ crate.yml              id: crate
│  └─ templates/base.yml     id: templates/base
└─ packs/
   └─ winter/
      ├─ pack.yml
      ├─ drops/frost.yml     id: winter:frost
      └─ patches/drops/crate.yml
```

Every file starts with its format version:

```yaml
config-version: 1
```

## File ids

The id of a file is its path inside the category folder, without the extension and with `/` as the separator:

- `drops/templates/sky_crate.yml` has the id `templates/sky_crate`.
- A file in a pack has the pack id in front: `packs/winter/drops/frost.yml` has the id `winter:frost`.

The `id:` key is optional. If you write it, it must match the path: `frost` for a root file, `winter:frost` for a file of the pack `winter`. A mismatch is `QL-CFG-002`.

References follow the same rule:

- A reference without a prefix, such as `templates/base`, is looked up in the same pack first and then in the root.
- A reference with a prefix, such as `winter:frost`, is looked up only in that pack.

## Packs

A pack is a folder in `packs/`. Its `pack.yml` describes it:

| Key | Default | Meaning |
| --- | --- | --- |
| `id` | the folder name | the pack id, used in prefixes and `requires` |
| `priority` | `0` | a whole number; packs with a higher priority are applied later |
| `requires` | `[]` | a list of pack ids that must be loaded too |

```yaml
config-version: 1
id: demo
priority: 10
requires: []
```

An empty `pack.yml` is a pack with the defaults.

- A `pack.yml` that is not a map, has a `priority` that is not a whole number, or has `requires` that is not a list of ids is `QL-CFG-041`. The pack is not loaded.
- Two packs with the same id: the one that comes first in folder name order is loaded, and the other is `QL-CFG-041`.
- A pack whose `requires` names a pack that is not loaded, or a cycle of requirements, is `QL-CFG-040`. The pack is not loaded. A chain of requirements works whatever the folder order.

## Patches

A pack can change files of other packs or of the root without copying them. A patch file lives in `patches/` of the pack, under the category and the file name it changes:

```text
packs/<pack>/patches/<category>/<file>.yml
```

The patch changes the file written as:

- `<category>/<file>.yml` for a file of the root,
- `<pack>/<category>/<file>.yml` for a file of another pack.

A patch is applied after the file it changes, with the same merge suffixes as [Templates and merging](Templates-and-merging). Patches of packs with a higher `priority` are applied later. A patch that names no file of the content is `QL-CFG-042`, and the content is not replaced.

Example: `packs/demo/patches/things/box.yml` changes the root file `things/box.yml`:

```yaml
size: "+5"
tags+: [from_pack]
```

## When the content has errors

The plugin loads all files and reports every problem at once, so you get the full list, not only the first error. If there is an error, the plugin keeps the content it had before. Warnings do not stop the load.

A file that cannot be read is reported as `QL-CFG-001`.

## Next

- [Templates and merging](Templates-and-merging) for `extends` and the merge rules.
- [Diagnostic codes](Diagnostic-codes) for every code.
