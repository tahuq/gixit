# tabiv

tabiv validates Avro field defaults against declared types, including the rule that a union's default matches its first branch (Avro 1.11).

*A wrong default sleeps until a reader needs it.*

## Why production finds it first

Defaults are used during schema resolution, when a reader expects a field the writer never sent. Many parsers accept a mismatched value at registration, so the error waits for the first old record decoded by a new consumer.

## Install

```sh
cargo install tabiv --locked
```

## Usage

```sh
tabiv schemas/*.avsc
tabiv --latest-union-rule order.avsc
```

```rust
let text = std::fs::read_to_string("order.avsc")?;
let problems = tabiv::lint(&text)?;
problems.iter().for_each(|p| println!("{}: {}", p.path, p.message));
```

Success is exit 0. Mismatched defaults are exit 1. Input that is not JSON, or not a schema, is exit 2.

## Options

| Argument | Effect |
|---|---|
| `--include <dir>` | Load named types defined in neighbouring `.avsc` files |
| `--latest-union-rule` | Accept a default matching any union branch, as newer spec text permits |
| `--require-defaults` | Also report fields lacking a default altogether |
| `--machine` | One tab-separated finding per line |

## Edge cases it handles

- `["null","string"]` demands `null`; writing `["string","null"]` flips what is acceptable.
- The string `"null"` is not the JSON value `null`, a frequent typo.
- `bytes` and `fixed` defaults are strings whose code points lie between 0 and 255, and `fixed` length must equal `size`.
- An `int` default outside the 32-bit range fails even though JSON allows the number.
- Enum defaults must be one of the listed symbols; record defaults are checked field by field.

- A name defined once and referenced later is checked against its full definition, including inside `items` and `values` of arrays and maps.

## FAQ

**Which union rule should we use?**
Stick with the strict one unless every consumer runs a library that follows the relaxed wording.

**Do logical types get special treatment?**
Their underlying type is what counts, so a `timestamp-millis` default has to be a long, not a date string.

**Is this a compatibility checker?**
No. It examines one schema version at a time.

## Limitations

Protocol files (`.avpr`) and IDL sources are not read. tabiv does not check that a decimal default's bytes fit the declared precision, and it makes no claim about how a particular client library behaves.

## Example report

```text
order.avsc  Order.coupon     union first branch is null, default is "none"
order.avsc  Order.quantity   int expected, default is 1.5
order.avsc  Order.status     "DONE" is not a symbol of Status
3 bad defaults
```

## Testing

A corpus of paired valid and invalid schemas drives the unit tests; each invalid file names, in a sibling `.expected`, the field that should be caught.

## Changelog

- 0.3: nested record defaults.
- 0.2: cross-file named types.
- 0.1: primitives and unions.
