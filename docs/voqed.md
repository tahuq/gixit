# voqed

voqed audits logrotate configs for big logs rotated without compression; `compress` is off unless a config turns it on.

Old copies should not cost full price.

## Why
A stanza that rotates faithfully can still fill a volume, because four retained copies of a 2 GB file are 8 GB of plain text. Distributions often ship `#compress` commented out in the main file, so packages that never set it inherit nothing.

## Install
```sh
go build -trimpath -o /usr/local/bin/voqed .
```

## Usage
```sh
voqed -min-size 200M /etc/logrotate.conf
```
```go
set, err := voqed.Parse("/etc/logrotate.conf")
if err != nil {
    return err
}
report := voqed.Audit(set, voqed.MinBytes(200<<20))
fmt.Print(report)
```
A clean audit exits 0; bulky uncompressed logs give 1, and a config that will not parse gives 2.

Fixing a finding is normally two lines in the stanza: `compress`, plus `delaycompress` if the writer reopens its file late. Confirm the change with `logrotate -d`, which previews actions without performing them.

## Options
| Flag | Description |
|---|---|
| `-min-size` | size at which a matched log counts as large (default 100M) |
| `-root` | prefix applied to every path, for mounted images |
| `-assume-size` | treat unmatched patterns as this big |
| `-estimate` | add the disk held by retained copies, using `rotate` counts |
| `-ignore` | glob of log paths to leave out |

A useful first run keeps the default threshold and simply reads the list; raise `-min-size` afterwards if small debug logs add noise. Each line says whether the setting was inherited or written locally, which tells you where to edit.

## Edge cases it handles
- Global directives apply to later stanzas, and a local `nocompress` overrides a global `compress`.
- `include` of a directory reads its files in name order, skipping suffixes listed by `tabooext`.
- `delaycompress` without `compress` does nothing, and is called out as such.
- Quoted paths, several patterns before one brace, and `postrotate` scripts containing braces are parsed correctly.

## FAQ
**Where do the sizes come from?** From the files each pattern matches right now. On a fresh host, use `-assume-size` to audit the intent.

**Is `delaycompress` considered a problem?** No. It leaves only the newest rotated copy uncompressed, which is normal for services that keep the handle open.

**Does it run logrotate?** Never, and it does not touch the state file.

## Limitations
Rotation performed by an application itself, or by the journal, is invisible here. The estimate uses current size, not growth rate.

## Example report
```
/var/log/nginx/access.log   1.4G  rotate 14  nocompress (local)
/var/log/app/*.log          820M  rotate 7   compress never set
/var/log/mail.log           310M  rotate 4   delaycompress only
retained plain text, worst case: 26.6G
```

## Testing
`go test -race ./...` parses fixture trees and uses sparse files to fake large logs cheaply.

Parser bugs are best reported with the smallest stanza that triggers them.

## Changelog
- v0.5: space estimate
- v0.4: honors `tabooext`
- v0.3: `-root` prefixing
