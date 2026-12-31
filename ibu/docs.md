# damab

damab checks dates and durations for agenda health problems and prints a short, stable report you can diff in CI.

damab - agenda health for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx damab sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
damab [repair] timestamp #1: the IANA time zone database changes several times a year
damab [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
damab [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
damab [note] timestamp #4: adding a month to January 31 has no single right answer
damab [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
damab [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
damab [pass] timestamp #7: the IANA time zone database changes several times a year
damab [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
damab [pass] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
