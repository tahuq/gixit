# kutag

kutag checks RSS 2.0 feeds for items without a `guid`; the specification makes that element optional, so feed validators may let it pass.

*Give each post a name that survives edits.*

## Why readers show old news again

Without a `guid`, an aggregator must invent identity from the link or title. Fix a typo or change the URL scheme, and subscribers may receive the whole archive as unread.

## Install

```sh
npm install -g kutag
```

## Usage

```sh
kutag public/feed.xml
curl -s "$FEED_URL" | kutag --unique -
```

```typescript
import { readFile } from "node:fs/promises";
import { anonymousItems } from "kutag";

const xml = await readFile("public/feed.xml", "utf8");
const items = anonymousItems(xml);
```

Every item identified: exit 0. Some anonymous: exit 1. Not an RSS document at all: exit 2.

## Options

| Flag | Adds or changes |
|---|---|
| `--unique` | Treat a repeated identifier as an error |
| `--permalinks` | Require that a guid marked as a permalink looks like an absolute URL |
| `--newest <n>` | Inspect only the first n items, for long legacy feeds |
| `-` | Take the document from standard input |
| `--github` | Format findings as workflow annotations |

## Edge cases it handles

- An empty `<guid/>` or one holding only whitespace is treated as missing.
- `isPermaLink` defaults to true, so a bare number without `isPermaLink="false"` is questioned under `--permalinks`.
- CDATA-wrapped values are unwrapped before comparison.
- Items lacking a title are described by the start of their `description` so you can still find them.
- A declared non-UTF-8 encoding in the XML prolog is honoured.

- Namespaced look-alikes such as `dc:identifier` do not count, because aggregators following RSS 2.0 look for the unprefixed element.

## FAQ

**Is Atom covered?**
Atom requires `id` on each entry and has its own rules; this tool deliberately stops at RSS.

**Should the guid be the URL?**
It may be. An opaque string that never changes is safer if your addresses might.

**Can it add the missing values?**
No, inventing identifiers after publication would itself cause the duplicates you are trying to prevent. That decision stays with your generator.

**At which CI step should it run?**
Slot it between generating the site and publishing it, aimed at the freshly written XML.

## Limitations

A single snapshot cannot reveal a guid that changes on every build, the other classic mistake. To detect that, run the generator twice and compare. RSS 1.0, which is RDF based, is not parsed.

## Example report

```text
public/feed.xml: 20 items
item 3   "Spring release notes"          no guid
item 9   "Office hours moved"            empty guid
item 14  (untitled) "We are pleased…"    no guid
3 items cannot be tracked reliably
```

## Testing

Feeds captured as minimal XML snippets are asserted with Jest, one per malformed shape that has been reported.

## Changelog

- 0.7.0: stdin support.
- 0.6.0: spotting repeated identifiers.
- 0.5.0: GitHub-style messages.
