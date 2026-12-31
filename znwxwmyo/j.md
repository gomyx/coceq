# nobix

nobix exists because midnight rating on dates and durations kept going wrong in our scripts.

nobix - midnight rating for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx nobix sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year.

## Sample output

```
nobix [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
nobix [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
nobix [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
nobix [repair] timestamp #4: adding a month to January 31 has no single right answer
nobix [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nobix only handles midnight rating for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

nobix only handles midnight rating for dates and durations. Anything else is left to other tools.
