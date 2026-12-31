# zeheg

I wrote zeheg after the third time solar roster in dates and durations broke a release; it is one TypeScript file.

zeheg - solar roster for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx zeheg sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
zeheg [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
zeheg [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
zeheg [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
zeheg [repair] timestamp #4: the IANA time zone database changes several times a year
zeheg [repair] timestamp #5: adding a month to January 31 has no single right answer
zeheg [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
zeheg [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
zeheg [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zeheg only handles solar roster for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
