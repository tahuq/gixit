# gixit

gixit checks currency stored as floats, how dollars round to cents, USD and EUR codes, and line items that disagree with totals.

Half lint checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about half lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/gixit/releases) and [wiki](https://github.com/tahuq/gixit/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/gixit
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gixit sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.


## Details

It applies banker's rounding to tax amounts, flags more than two fractional digits, validates USD and EUR codes, and finds line items that disagree with the total.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: ISO 4217 codes change when currencies are redenominated; and separately, currencies have different minor units: JPY has none, KWD has three.

## Checks

- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[OK] gixit amount=1 ISO 4217 codes change when currencies are redenominated
[OK] gixit amount=2 currencies have different minor units: JPY has none, KWD has
[OK] gixit amount=3 a symbol like $ is shared by many currencies
[FIXABLE] gixit amount=4 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] gixit amount=5 rounding rules (half-even vs half-up) change totals
[OK] gixit amount=6 splitting an amount three ways must place the leftover cent 
[OK] gixit amount=7 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
