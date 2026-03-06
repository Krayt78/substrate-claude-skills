# PRDoc Schema Reference

Complete field reference for the Polkadot SDK PRDoc Schema (prdoc) v1.0.0.

Schema location: `prdoc/schema_user.json`

---

## Required Fields

### `title` (string)
Title for the PR. Shows up in release notes.
```yaml
title: Refactor multisig pallet to use fungible traits
```

### `doc` (array, min 1 item)
Documentation adapted to audience(s). Each entry has:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `audience` | string or array | yes | Target audience(s) |
| `description` | string | yes | Description of the change |
| `title` | string | no | Optional title override for this audience |

```yaml
doc:
  - audience: Runtime Dev
    description: |
      Multi-line description of changes.
      Can include code examples.
```

### `crates` (array)
Affected crates with version bump hints:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Crate name (as in Cargo.toml) |
| `bump` | string | yes | `major`, `minor`, `patch`, or `none` |
| `validate` | boolean | no | Whether to validate the bump (default: true) |
| `note` | string | no | Explanation for the bump level |

```yaml
crates:
  - name: pallet-multisig
    bump: major
    note: Config trait breaking change
  - name: kitchensink-runtime
    bump: patch
```

---

## Optional Fields

### `author` (string)
GitHub handle of the PR author.
```yaml
author: username
```

### `topic` (string)
Topic classification.
```yaml
topic: runtime
```

### `migrations` (object)
Storage and database migrations:

```yaml
migrations:
  db:
    - name: migration-name
      description: What the DB migration does
  runtime:
    - reference: pallet_example::migrations::v2::MigrateV1ToV2
      description: |
        What the runtime migration does.
```

#### `migrations.db` entries
| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | Migration identifier |
| `description` | yes | What the migration does |

#### `migrations.runtime` entries
| Field | Required | Description |
|-------|----------|-------------|
| `reference` | no | Rust path to migration struct |
| `description` | yes | What the migration does |

### `host_functions` (array)
Host functions involved in the PR:

```yaml
host_functions:
  - name: ext_storage_read
    description: Reads a value from storage
    notes: Optional additional context
```

---

## Audience Types

| Audience | Description |
|----------|-------------|
| `Runtime Dev` | Parachain teams using pallets, DApp developers. Care about the protocol (WASM). |
| `Node Dev` | Alternative client builders, RPC consumers. Care about the meta-protocol (client). |
| `Node Operator` | Those who don't write code and only run code. |
| `Runtime User` | Token holders, front-end developers. Anyone using the runtime. |

Multiple audiences in one entry:
```yaml
doc:
  - audience: [Node Dev, Node Operator]
    description: ...
```

---

## Semver Bump Levels

| Bump | Meaning | Example |
|------|---------|---------|
| `major` | Leftmost non-zero digit bump. Breaking changes. | Config trait change, removed public API |
| `minor` | Second leftmost non-zero digit bump. New features. | New extrinsic, new storage item |
| `patch` | Third leftmost non-zero digit bump. Bug fixes. | Bug fix, refactor, docs |
| `none` | No version bump needed. | Test-only changes |

Reference: [Cargo SemVer](https://doc.rust-lang.org/cargo/reference/semver.html)

---

## YAML Formatting Tips

### Literal block scalar (`|`)
Preserves newlines:
```yaml
description: |
  First line.
  Second line.

  Paragraph after blank line.
```

### Folded block scalar (`>`)
Folds newlines into spaces:
```yaml
description: >
  This will be
  a single line.
```

### Strip trailing newlines (`|-`)
```yaml
description: |-
  No trailing newline after this.
```
