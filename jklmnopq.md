# xezih

I wrote xezih after the third time tls13 outline in TLS certificates broke a release; it is one Python file.

xezih - tls13 outline for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m xezih sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
xezih [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
xezih [note] certificate #2: public certificate lifetimes are capped and keep getting sho
xezih [note] certificate #3: intermediate certificates must be sent by the server; client
xezih [note] certificate #4: PEM bundles can hold certificates in any order, but servers 
xezih [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
xezih [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
xezih [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
xezih [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
xezih [pass] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
