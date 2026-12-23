# gudaq

gudaq follows each `$ref` in your JSON Schema files and reports dead ones, which some validators only hit when instance data reaches them.

*Every pointer should land somewhere.*

## Why a green test run proves little

A broken reference inside a rarely exercised `oneOf` branch can survive indefinitely with lazy validators. Refactors such as renaming `definitions` to `$defs` are the usual culprit.

## Install

```sh
npm install gudaq
```

## Usage

```sh
npx gudaq schemas/
npx gudaq --map 'urn:acme:=./vendor/' api.schema.json
```

```typescript
import { resolveAll } from "gudaq";

const report = await resolveAll(["schemas/"], { remote: false });
report.dangling.forEach(({ from, ref }) => console.log(from, ref));
```

The command finishes with 0 once every target is found, 1 when something dangles, and 2 for unreadable or non-JSON files.

## Options

| Setting | Behaviour it alters |
|---|---|
| `--map <prefix=dir>` | Translate URI prefixes into local directories |
| `--allow-remote` | Fetch `http` targets instead of listing them as skipped |
| `--draft <version>` | Assume this dialect when `$schema` is absent |
| `--cycles` | Additionally describe reference loops |
| `--strict-pointers` | Refuse refs that point into keywords that are not schema positions |

## Edge cases it handles

- JSON Pointer escapes are decoded, `~1` to `/` and `~0` to `~`, after any percent-encoding in the fragment.
- A nested `$id` changes the base URI for relative references beneath it.
- Plain-name anchors via `$anchor` resolve, as do the older `#name` style `$id` values from draft 7.
- A property literally called `$ref` inside `enum` or `const` data is ignored.
- Recursive schemas terminate, since visited targets are remembered.

- Array positions in a pointer must be plain decimal indices; `01` or `-` never identify an existing element here.

## FAQ

**Is a cycle an error?**
Not by itself. Trees and linked lists are described that way, so loops are informational.

**Why are remote refs skipped by default?**
CI results should not flip because somebody else's server is down.

**Can it handle OpenAPI documents?**
JSON ones can be scanned for local pointers, but dialect differences are not modelled.

## Limitations

YAML input is unsupported. `$dynamicRef` is only checked for the existence of its initial target, and gudaq never validates an instance against anything, so a ref that resolves to the wrong definition passes.

## Example report

```text
schemas/order.json  /properties/buyer   #/definitions/Person   no such pointer
schemas/order.json  /items/0            ./sku.json             file not found
schemas/user.json   /allOf/1            #address               unknown anchor
3 unresolved, 1 remote skipped
```

## Testing

Cases adapted by hand from the specification's resolution examples run through `node --test`.

## Changelog

- 2.1.0: anchors.
- 2.0.0: remote fetching became opt-in.
- 1.5.0: URI prefix mapping.
