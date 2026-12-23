# motip

motip scans HAR captures for cookies still recorded on requests or responses, where one session cookie can be enough to take over a login.

*Check the recording before you attach it to a ticket.*

## Why a bug report can leak access

Browser developer tools export network traffic as JSON that is easy to share and tedious to read. Depending on the browser and its settings, `Cookie` and `Set-Cookie` values go along, buried among hundreds of entries.

## Install

```sh
pip install --user motip
```

## Usage

```sh
motip trace.har
motip --redact clean.har trace.har
```

```python
import json
import motip

with open("trace.har", encoding="utf-8") as fh:
    hits = motip.find_cookies(json.load(fh))
```

Status `0`: no cookie material. Status `1`: something sensitive remains, even if a redacted copy was written. Status `2`: the input is not a HAR.

## Options

| Flag | Outcome |
|---|---|
| `--redact OUT` | Save a copy with cookie values replaced, leaving the original untouched |
| `--auth-headers` | Extend the search to `Authorization` and proxy credentials |
| `--ignore-name PATTERN` | Disregard harmless cookies, such as theme preferences |
| `--summary` | Group by cookie name and host instead of listing each request |

## Edge cases it handles

- Cookies live in two places, the `headers` array and the parsed `cookies` array; both are examined and both are redacted.
- Header names are matched case-insensitively, since HTTP/2 traffic shows them in lowercase.
- Several `Set-Cookie` values joined by newlines in one header string are split apart.
- Exports saved with a leading BOM load normally.
- Values are never printed; the report gives names and lengths only.

- Entries whose response was blocked or aborted often have empty header lists, which are read without error.

## FAQ

**After redaction, is the file safe to publish?**
Not necessarily. Tokens also hide in query strings, POST bodies and response content, which call for a manual look.

**Will redaction break viewers?**
The structure is preserved and only values change, so the trace still loads.

**Can I gate uploads with it?**
Yes, run it in a pre-commit hook on `*.har` files and let the non-zero status block the commit.

**Which hosts does it consider?**
All of them, third-party analytics and embedded widgets included, because their identifiers can be personal too.

## Limitations

WebSocket message extensions that some browsers add are not searched. Base64-encoded bodies are left as they are. Detection relies on where cookies are recorded, not on recognising secret-looking strings elsewhere.

## Example report

```text
#12  GET  api.example.test/me        request   sessionid (64 chars)
#12  GET  api.example.test/me        request   csrftoken (32 chars)
#31  POST auth.example.test/login    response  refresh (212 chars)
3 cookie values present
```

## Testing

Synthetic captures with fake secrets back the tests, and one of them asserts that no planted value ever reaches standard output.

## Changelog

- 0.4 writes redacted copies.
- 0.3 splits folded headers.
- 0.2 adds name filtering.
