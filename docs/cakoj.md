# cakoj

cakoj lists Liquibase changesets lacking a rollback; change types such as `dropTable` or raw `sql` get no automatic reverse from Liquibase.

*Find out what you cannot undo while it is still cheap.*

## Why the gap bites late

Teams test `update` on every build and `rollback` almost never. The missing block is discovered during an incident, when the command aborts partway up the history and someone writes reversal SQL by hand under pressure.

## Install

```sh
pip install cakoj
```

## Usage

```sh
cakoj db/changelog-master.xml
cakoj --only-irreversible db/changelog.yaml
```

```python
from cakoj import load_changelog

log = load_changelog("db/changelog-master.xml")
bare = [cs.identifier for cs in log.changesets if not cs.has_rollback]
```

With nothing to report the status is `0`; unprotected changesets give `1`; an include that cannot be found, or a document that fails to parse, gives `2`.

## Options

| Flag | Function |
|---|---|
| `--only-irreversible` | Stay quiet about changes Liquibase can reverse by itself, such as `createTable` |
| `--context NAME` | Limit the audit to changesets active in that context |
| `--since-file PATH` | Skip everything already listed in a saved inventory |
| `--allow-empty` | Accept a deliberately blank rollback as a decision |
| `--write-inventory` | Record current findings to a file for later comparison |
| `--format junit` | Write results that test dashboards can display |

## Edge cases it handles

- `include` and `includeAll` are followed, honouring `relativeToChangelogFile`.
- Formatted SQL changelogs are supported: a `--rollback` comment after the changeset header counts.
- A changeset is identified by id, author and file path together, so repeated ids in different files stay distinct.
- One `rollback` element referring to another changeset through `changeSetId` is accepted if that target exists.
- XML, YAML and JSON variants may include one another within a single tree.

## FAQ

**Is an empty rollback cheating?**
It tells Liquibase that reversing does nothing. Sometimes that is honest, which is why you must opt in to accepting it.

**Do preconditions count as protection?**
No. They guard whether a change runs, not how to take it back.

**Can old history be grandfathered?**
Yes: generate an inventory once with `--write-inventory`, then feed it to `--since-file`.

## Limitations

cakoj confirms that a rollback is declared, never that it is correct. Custom change classes that implement their own reversal in Java are unknown to it and will be reported. Lost row data cannot be restored by any block it approves.

## Example report

```text
db/v3/orders.xml    41::mira     dropColumn   no rollback
db/v3/orders.xml    42::mira     sql          no rollback
db/v4/views.sql     7::ops       formatted    no rollback
3 of 118 changesets cannot be reversed as written
```

## Testing

The same logical changelog is stored in all four syntaxes, and a parametrised `pytest` case demands identical findings from each.

## Changelog

- 0.12 adds inventories.
- 0.11 reads formatted SQL.
- 0.10 reworked include resolution.
