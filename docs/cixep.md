# cixep

cixep verifies that autoload entries in composer.json point at real files and folders; a wrong PSR-4 path only surfaces as "class not found".

*Dead mappings, found before a request finds them.*

## Why nothing complains

Composer happily records a PSR-4 prefix whose directory was moved or renamed. The install succeeds, and the failure waits for the first code path that asks for a class from that namespace, sometimes a rarely used queue job.

## Install

```sh
npm i -g cixep
```

## Usage

```sh
cixep composer.json
cixep --include-dev --case-sensitive packages/*/composer.json
```

```typescript
import { validateAutoload } from "cixep";

const { missing } = validateAutoload("./composer.json", { dev: true });
if (missing.length > 0) process.exitCode = 1;
```

Exit statuses are few: `0` for intact mappings, `1` for at least one absent target, `2` for a manifest that is not valid JSON.

## Options

| Argument | Reach for it to |
|---|---|
| `--include-dev` | Check `autoload-dev` alongside `autoload` |
| `--case-sensitive` | Reject paths that differ from disk only by letter case |
| `--empty-dirs` | Report mapped folders containing no `.php` files |
| `--base <dir>` | Resolve relative paths from somewhere other than the manifest's folder |
| `--json` | Produce structured findings for other tooling |

## Edge cases it handles

- PSR-4 prefixes mapped to several directories have each of them tested separately.
- `files` entries must be files; `classmap` entries may be either files or directories.
- Wildcards inside `classmap` paths are expanded, and a pattern with zero hits is a finding.
- The empty prefix `""` is a legal fallback and is validated like any namespace.
- Entries under `exclude-from-classmap` are filters, not sources, so their absence is ignored.

## FAQ

**Is `composer dump-autoload --strict-psr` not enough?**
That inspects classes it can find against their namespaces. A folder that vanished contains no classes to inspect.

**Why does my Mac pass while CI fails?**
Default macOS volumes ignore case. Turn on `--case-sensitive` to reproduce the Linux behaviour locally.

**Are vendor packages scanned?**
Only manifests you name on the command line.

## Limitations

Existence is the whole test. A directory can be present yet hold classes under the wrong namespace, and cixep will not open PHP source to find out. Paths created by a build step must exist before you run it.

## Example report

```text
composer.json
  psr-4     App\Billing\   src/Billing/       missing
  files     -              app/helpers.php    missing
  classmap  -              database/seeds     missing
3 broken autoload paths
```

## Testing

A fixture project with intentionally broken and healthy mappings lives in `fixtures/`. `npm run check` type-checks and then runs the assertions.

## Changelog

- 0.4: case checking.
- 0.3: classmap wildcards.
- 0.2: array-valued prefixes no longer crash the run.
