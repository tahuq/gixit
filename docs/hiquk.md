# hiquk

hiquk detects an Alembic revision tree with more than one head, a state in which `alembic upgrade head` refuses to run.

*Two merged branches, one failed deploy: spot it at review time.*

## Why git does not warn you

Two developers each generate a migration from the same parent. The files have different names, so the merge is conflict-free, yet both carry the same `down_revision` and the history now forks.

## Install

```sh
cargo install --path crates/hiquk
```

## Usage

```sh
hiquk migrations/versions
hiquk --config alembic.ini --graph
```

```rust
let tree = hiquk::RevisionTree::load("migrations/versions")?;
if tree.heads().len() > 1 {
    eprintln!("fork after {:?}", tree.common_ancestor());
}
```

A single head exits 0. Multiple heads exit 1. Broken links, such as a parent ID that no file defines, or a duplicated revision ID, exit 2.

## Options

| Flag | Purpose |
|---|---|
| `--config <ini>` | Read `script_location` and `version_locations` from Alembic's settings |
| `--graph` | Draw the region around the fork as ASCII |
| `--allow-labels <list>` | Permit one head for each named branch label |
| `--fix-hint` | Print the `alembic merge` command that would join the heads |

## Edge cases it handles

- A merge revision stores `down_revision` as a tuple; both parents then stop being heads.
- `depends_on` orders execution but does not make its target a child, so it is excluded from head counting.
- Independent bases declared with `branch_labels` are legitimate and can be allowed by name.
- Typed assignments like `down_revision: Union[str, None] = "ab12"` from newer templates are parsed.
- Files whose names start with `__` are passed over.

## FAQ

**Can't `alembic heads` tell me this?**
It can, by importing your script directory, which needs the project's dependencies installed. hiquk only reads source text.

**Which head should win?**
Neither. Create a merge revision, or rebase your unapplied migration onto the other one by editing its `down_revision`.

**Does the database matter?**
Not at all; no connection is opened and `alembic_version` is never queried.

**Can it run as a pre-commit hook?**
It starts quickly and takes a directory argument, so point the hook at your versions folder and disable per-file arguments.

## Limitations

Revision identifiers built by code at import time cannot be followed. hiquk also ignores what the migrations do, so two branches that alter one column will merge cleanly in the graph and still conflict in SQL.

## Example report

```text
heads: 2
  7c1e9a  add_invoice_status     migrations/versions/7c1e9a_.py
  d40b2f  index_customer_email   migrations/versions/d40b2f_.py
forked from 91ab33
hint: alembic merge -m "join" 7c1e9a d40b2f
```

## Testing

Small revision sets under `tests/graphs/` model forks, merges and cycles; property tests shuffle file order to prove the output does not depend on it.

## Changelog

- 1.1: `--fix-hint`.
- 1.0: stable exit statuses.
- 0.7: multiple version directories.
