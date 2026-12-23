# nubuh

nubuh finds a `loc` that appears more than once in XML sitemaps with disagreeing `lastmod` values, leaving crawlers two answers for one page.

*One address, one modification date.*

## Why generators produce this

Large sites assemble sitemaps from several sources: a CMS export, a static route list, a product feed. Where those overlap, the same URL gets written twice, and search engines may learn to distrust dates that contradict each other.

## Install

```sh
yarn add --dev nubuh
```

## Usage

```sh
yarn nubuh public/sitemap.xml
yarn nubuh --day-precision public/sitemap-index.xml
```

```typescript
import { conflicts } from "nubuh";

const found = await conflicts("public/sitemap.xml");
process.stdout.write(`${found.size} contested URLs\n`);
```

Three outcomes are possible: `0`, dates are consistent; `1`, at least one URL is contested; `2`, a sitemap could not be parsed or opened.

## Options

| Flag | Meaning |
|---|---|
| `--day-precision` | Compare calendar dates and discard the time of day |
| `--any-duplicate` | Report repeats even when their dates agree |
| `--local-base <url=dir>` | Read child sitemaps of an index from disk |
| `--limit <n>` | Stop printing after n contested URLs |

## Edge cases it handles

- Gzipped `.xml.gz` sitemaps are decompressed on the fly.
- Timestamps are compared as instants, so `12:00+02:00` equals `10:00Z`.
- Entities such as `&amp;` are decoded before URLs are matched.
- A copy with `lastmod` and another without it counts as a disagreement and is shown as `(none)`.
- Index files are expanded, and duplicates spanning two child sitemaps are caught.

- The `loc` text is trimmed of surrounding whitespace, which pretty-printers sometimes introduce inside the element.

## FAQ

**Are trailing slashes merged?**
No. `/docs` and `/docs/` are different URLs to a server, and nubuh will not guess that yours treats them alike.

**What about `hreflang` alternates?**
Links inside `xhtml:link` elements are not entries, so they are not counted.

**Which date is right?**
The tool cannot tell. Fix whichever producer is guessing, often the one stamping build time on everything.

**Does a repeat with matching dates matter?**
It wastes space but sends no mixed signal, hence it stays silent unless you ask with `--any-duplicate`.

## Limitations

Nothing is requested from your site, so a `lastmod` that is unanimous and wrong goes unnoticed. Image and video extension tags are ignored. Very large indexes are held in memory as a URL map.

## Example report

```text
shop.example/lamps
    2026-03-01   sitemap-products.xml:44
    2026-05-19   sitemap-pages.xml:7
shop.example/about   2025-11-02 | (none)
2 contested URLs out of 5,210
```

## Testing

XML samples, plain and compressed, live under `test/maps`. Running `yarn test` also checks time zone arithmetic with a fixed `TZ`.

## Changelog

- 1.0.2: entity decoding fix.
- 1.0.0: index expansion.
- 0.9.0: day-level comparison.
