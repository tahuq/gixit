# hihaj

hihaj reports GraphQL types that no chain of fields leads to from Query; a schema containing such orphans is still perfectly valid.

*Trim the types your clients have no road to.*

## Why dead types linger

Removing a field leaves its return type behind, along with the inputs and enums that only it used. Nothing fails, so the schema accumulates vocabulary that new engineers feel obliged to understand.

## Install

```sh
go install ./...
```

## Usage

```sh
hihaj schema.graphql
hihaj --roots Query,Mutation,Subscription 'schema/*.graphqls'
```

```go
schema, err := hihaj.ParseFiles("schema.graphql")
if err != nil {
    panic(err)
}
dead := schema.Unreachable(hihaj.Roots("Query", "Mutation"))
```

Expect `0` when the graph is fully connected and `1` when islands are found. Parse errors and references to undefined types exit with `2`.

## Options

| Flag | Role |
|---|---|
| `--roots` | Entry types to walk from; the default is `Query` alone |
| `--keep` | Names to treat as live, for federation entities or codegen needs |
| `--group-islands` | Cluster orphans that reference each other |
| `--fields-only` | Do not follow argument types while traversing |
| `--sdl` | Print the offending definitions as schema text |

## Edge cases it handles

- Reaching an interface also reaches every object that implements it, because any of them may be returned.
- Union members are reachable through the union.
- Input objects and enums used only in arguments, including directive arguments, are considered live.
- `extend type` blocks spread over files are merged before the walk.
- Built-in scalars and names beginning with `__` are never listed.

- Interfaces implementing other interfaces are followed transitively, so a deep hierarchy does not leave its lower members stranded.

## FAQ

**My mutation payloads are all flagged. Why?**
Only Query is a starting point unless told otherwise; pass the other root types with `--roots`.

**Are renamed roots understood?**
A `schema { query: RootQuery }` block is read, and `RootQuery` then stands in for the default.

**What is an island?**
A set of types pointing at one another with no path in from outside. Deleting it as a unit keeps the schema consistent.

## Limitations

Reachability is structural. A type that is reachable but never requested by any client passes, and answering that needs operation logs, which hihaj does not take. Types returned only through custom scalars such as `JSON` are invisible to the walk.

## Example report

```text
unreachable  type   LegacyInvoice       schema/billing.graphqls:12
unreachable  enum   LegacyInvoiceState  schema/billing.graphqls:30
unreachable  input  OldAddressInput     schema/user.graphqls:8
3 unreachable of 96 named types
```

## Testing

Golden files sit next to each sample schema. A fuzz target hammers the loader as well: `go test -fuzz=FuzzLoad`.

## Changelog

- v0.8 groups islands.
- v0.7 honours `schema` blocks.
- v0.6 merges type extensions.
