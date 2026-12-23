# lopuh

lopuh flags Gemfile entries that carry no version requirement, which lets `bundle update` move those gems across major releases.

*Say how far each gem is allowed to wander.*

## Why the lockfile is not enough

Gemfile.lock freezes today's resolution, so an unconstrained line looks harmless for a long while. Then someone runs a broad update to patch one advisory, and an unrelated gem jumps two majors in the same pull request.

## Install

```sh
npm install --save-dev lopuh
```

## Usage

```sh
npx lopuh Gemfile
npx lopuh --suggest-from Gemfile.lock engines/*/Gemfile
```

```typescript
import { inspectGemfile } from "lopuh";

const loose = await inspectGemfile("Gemfile");
console.log(loose.map((g) => `${g.name}:${g.line}`).join("\n"));
```

A return code of 0 says all gems are bounded. 1 says some are open. 2 means the Gemfile itself would not open.

## Options

| Switch | Result |
|---|---|
| `--suggest-from <lock>` | Offer a `~>` requirement based on the resolved version |
| `--require-upper` | Treat a lone `>= 2.0` as unbounded too |
| `--skip-group <name>` | Disregard gems in a group such as `development` |
| `--allow <gem,...>` | Exempt gems you intend to float |
| `--annotations` | Emit CI annotation lines with file and position |

## Edge cases it handles

- `git:`, `github:` and `path:` sources take no registry version; a git gem without `ref:` or `tag:` is flagged separately.
- Block forms like `group :test do ... end` are tracked so group filtering applies to each line inside.
- Several requirements on one gem, for instance `'>= 6.1', '< 8'`, count as bounded.
- The `gemspec` directive pulls constraints from the gemspec, and those dependencies are not re-reported.
- Trailing `require: false` or `platforms:` options are never mistaken for versions.

## FAQ

**Why TypeScript for a Ruby file?**
Many repositories already run Node in their lint stage, and this avoids booting a Ruby toolchain there.

**Does a pessimistic operator always satisfy the check?**
Yes. `~> 7.1` has a ceiling below 8.0, which is what lopuh looks for.

**Are conditionals evaluated?**
Both arms of an `if ENV[...]` are read, so a gem may appear twice in the output.

## Limitations

A Gemfile is executable Ruby. Gems declared through `eval_gemfile`, loops, or string interpolation may be missed, and lopuh prints a warning when it sees those constructs. Wisdom of a chosen ceiling and known advisories are outside its remit.

## Example report

```text
Gemfile:8   puma        no requirement        try "~> 6.4"
Gemfile:12  sidekiq     lower bound only      try "~> 7.2"
Gemfile:27  debug_tool  git source, no ref
3 open entries (41 gems read)
```

## Testing

Vitest covers the line scanner with sample Gemfiles stored as fixtures, including a deliberately messy one. The whole suite starts with `npm test`.

## Changelog

- 1.3.0 adds CI annotations.
- 1.2.0 understands `gemspec`.
- 1.1.0 introduced lockfile-based suggestions.
