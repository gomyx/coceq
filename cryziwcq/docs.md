# rakew

I wrote rakew after the third time extend scorecard in TOML files broke a release; it is one Python file.

rakew - extend scorecard for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m rakew sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings.

## Sample output

```
rakew [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
rakew [note] table #2: local date-times carry no offset and are easy to misread as 
rakew [pass] table #3: a table cannot be defined twice, even with the same keys
rakew [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
rakew [repair] table #5: dotted keys and table headers can define the same table in c
rakew [pass] table #6: integers are 64-bit, so larger values must be strings
rakew [repair] table #7: inline tables cannot span multiple lines in TOML 1.0
rakew [repair] table #8: local date-times carry no offset and are easy to misread as 
rakew [note] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

rakew only handles extend scorecard for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
