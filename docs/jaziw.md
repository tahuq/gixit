# jaziw

jaziw catches Atom entries whose `updated` precedes `published`, an ordering that claims a post was last revised before it ever appeared.

*Time should only move forward in your feed.*

## Why the clocks disagree

The two elements often come from different places: `published` from front matter typed by an author, `updated` from a file's modification time or a commit date. Scheduled posts, written days early, invert the pair.

## Install

```sh
uv tool install jaziw
```

## Usage

```sh
jaziw atom.xml
jaziw --tolerance 120 dist/*.atom
```

```python
from pathlib import Path
from jaziw import inverted_entries

for entry in inverted_entries(Path("atom.xml").read_bytes()):
    print(entry.id, entry.lag)
```

A tidy feed returns `0`. One or more inversions return `1`. Unparseable XML or an unreadable timestamp returns `2`.

## Options

| Flag | Explanation |
|---|---|
| `--tolerance SECONDS` | Forgive small inversions caused by rounding |
| `--future` | Also flag dates later than the current time |
| `--feed-level` | Verify the feed's own `updated` is no older than its newest entry |
| `--now TIMESTAMP` | Freeze the reference clock for reproducible runs |

## Edge cases it handles

- RFC 3339 offsets are applied before comparing, so a later-looking local time can still be earlier.
- `published` is optional in Atom; entries without it are skipped silently.
- Fractional seconds are kept, not truncated.
- A missing `updated`, which the format requires, is reported as its own category.
- Entries copied into an `atom:source` block do not overwrite the outer entry's dates.

- Equal timestamps are fine: a post that was never revised normally carries the same instant twice.

## FAQ

**Is this ordering actually forbidden by the spec?**
It is not spelled out as an error. jaziw treats it as a data smell, since no sensible history produces it.

**Why did RSS files yield status 2?**
They have no `updated` or `published` elements in the Atom namespace, so the root is rejected.

**What fixes a scheduled post?**
Have the generator emit the later of the two values as `updated`.

**Can one bad entry be excused?**
Not per entry; raise the tolerance or correct the source metadata.

## Limitations

Only the dates are inspected. The checker will not notice an `updated` value that moves on every rebuild, provided it stays after publication, nor will it compare against a previous copy of the feed.

## Example report

```text
tag:blog,2026:/hello      published 2026-04-02T09:00Z  updated 2026-03-30T17:12Z
tag:blog,2026:/pricing    published 2026-06-01T00:00Z  updated 2026-05-31T23:00Z
feed updated is older than newest entry
3 findings
```

## Testing

`hypothesis` generates random offset pairs to confirm comparisons agree with timezone-aware arithmetic; a few handwritten feeds cover structure.

## Changelog

- 1.2: feed-level check.
- 1.1: `--now`.
- 1.0: entry comparison.
