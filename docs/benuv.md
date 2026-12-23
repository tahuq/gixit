# benuv

benuv looks for skipped numbers in Flyway migration filenames, since Flyway itself applies a sequence with holes without any objection.

*Where did V7 go?*

## Why a hole deserves a look

A gap often means a script is still sitting on an unmerged branch. When it finally arrives with a lower number than what production has applied, validation fails unless `outOfOrder` is enabled.

## Install

```sh
pnpm add -D benuv
```

## Usage

```sh
pnpm benuv src/main/resources/db/migration
pnpm benuv --start 100 db/core db/reporting
```

```typescript
import { findGaps } from "benuv";

for (const gap of findGaps(["db/core"])) {
  console.warn(`missing ${gap.from}..${gap.to}`);
}
```

Contiguous numbering ends with status 0; any hole or duplicate ends with 1; a folder that is missing or holds no versioned scripts ends with 2.

## Options

| Option | Description |
|---|---|
| `--start <n>` | Expected first version, for projects that began from a baseline |
| `--known-gap <n>` | Accept a number that was retired on purpose |
| `--prefix <text>` | Match a customised `sqlMigrationPrefix` |
| `--separator <text>` | Match a customised name separator, normally `__` |
| `--majors-only` | Ignore minor parts when judging continuity |
| `--duplicates-only` | Skip the hole search and report repeated numbers |

## Edge cases it handles

- `V2_1__x.sql` and `V2.1__x.sql` denote one version, so the pair is reported as a duplicate.
- Versions compare numerically: `V10` follows `V9`, and leading zeros are insignificant.
- Repeatable `R__` scripts carry no number and are left out.
- Undo files beginning with `U` are paired with their versioned partner rather than counted again.
- Several locations are pooled, because Flyway treats them as a single history.

## FAQ

**We version by timestamp. Is this useful?**
Not for gaps, which are meaningless between dates. Duplicate detection still works if you pass `--duplicates-only`.

**Does it read the schema history table?**
No. Filenames are the only input.

**How are dotted versions judged?**
Within a major number, minors must count upward without jumps; across majors, only the major step is checked.

**What if two branches both claim V15?**
After the merge the folder holds both files, and benuv names the pair so one can be renumbered before anyone migrates.

## Limitations

Java-based migrations are recognised only when their class filenames follow the same `V<n>__` convention. SQL content is never opened, and a renumbering that leaves no hole will not be noticed even if checksums now disagree.

## Example report

```text
db/core: 14 versioned scripts
gap        V7        between V6__add_roles.sql and V8__audit.sql
gap        V11..V12
duplicate  V13       V13__tax.sql, V13__vat.sql
3 problems
```

## Testing

Tests pass arrays of filenames straight to the comparison logic, so no filesystem setup is needed; `pnpm test` finishes the lot.

## Changelog

- 3.0.0 renames `--ignore` to `--known-gap`.
- 2.2.0 handles undo scripts.
- 2.0.0 rewrote version comparison.
