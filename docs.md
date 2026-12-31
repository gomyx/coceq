# jikit

jikit is a Python utility that inspects TOML files for extend grade issues and returns a precise exit code.

jikit - extend grade for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Running it

```sh
python -m jikit sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings.

## Sample output

```
jikit [note] table #1: local date-times carry no offset and are easy to misread as 
jikit [pass] table #2: dotted keys and table headers can define the same table in c
jikit [note] table #3: a table cannot be defined twice, even with the same keys
jikit [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
jikit [pass] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
jikit [pass] table #6: integers are 64-bit, so larger values must be strings
jikit [note] table #7: local date-times carry no offset and are easy to misread as 
jikit [note] table #8: dotted keys and table headers can define the same table in c
jikit [note] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
