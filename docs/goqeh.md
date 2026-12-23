# goqeh

goqeh reads text summaries of packet captures and fails when TCP retransmissions pass your limit, a standard symptom of loss on a path.

*Put a number on "the network felt slow".*

## Why averages hide it

An overall rate of 0.3% can conceal one connection that resends a fifth of its segments while hundreds of healthy ones dilute it. Judging each conversation separately is what exposes the sick link.

## Install

```sh
cargo install --path . --root ~/.local
```

## Usage

```sh
tshark -r run.pcapng -T fields -E header=y -e tcp.stream -e ip.src -e ip.dst \
  -e tcp.len -e tcp.analysis.retransmission > summary.tsv
goqeh --max-rate 2.0 summary.tsv
```

```rust
let flows = goqeh::parse_tsv(std::io::stdin().lock())?;
let noisy: Vec<_> = flows.iter().filter(|f| f.retransmit_rate() > 0.02).collect();
```

Under the limit everywhere, the exit value is 0; over it anywhere, 1; if required columns are absent, 2.

## Options

| Flag | Tunes |
|---|---|
| `--max-rate <percent>` | Highest tolerated share of retransmitted data segments per stream |
| `--min-segments <n>` | Ignore streams too short for a percentage to mean anything |
| `--overall` | Judge the capture as a whole instead of stream by stream |
| `--top <n>` | Show only the worst n offenders |
| `--per-direction` | Split each conversation by sender |

## Edge cases it handles

- Pure ACKs carry no payload and are excluded from the denominator.
- Fields left empty by `tshark` mean "not flagged", not zero-length.
- IPv6 captures work when `ipv6.src` and `ipv6.dst` are exported in place of the IPv4 columns.
- Stream numbers restart in each capture file, so multiple inputs are kept in separate namespaces.

- Port reuse opens a new stream index in Wireshark, so two successive connections between the same sockets are scored apart.

## FAQ

**Why not parse pcap directly?**
Retransmission analysis is subtle, and Wireshark's dissector already does it. goqeh only applies policy to its verdicts.

**What threshold is sensible?**
It depends on the link; record a healthy baseline and set the limit somewhat above that.

**Are fast retransmissions included?**
Yes, they also carry the general retransmission flag.

**Do I need the capture itself in CI?**
Only the exported columns. That keeps payload bytes out of build artifacts.

## Limitations

A capture taken on the sending host with segmentation offload shows oversized segments, which skews counts. Loss occurring before the capture point can appear as out-of-order or missing data instead, and goqeh does not tally those.

## Example report

```text
stream  endpoints                    segs   retrans  rate
14      10.0.0.5 <> 10.0.2.9          812        97  11.9%
31      10.0.0.5 <> 10.0.3.4          240         9   3.8%
2 of 188 streams exceed 2.0%
```

## Testing

Tiny TSV files with known arithmetic verify the rate calculation, and no live traffic is needed for `cargo test`.

## Changelog

- 0.3.2 handles empty IP columns.
- 0.3.0 adds direction splitting.
- 0.2.0 sets a minimum stream size.
