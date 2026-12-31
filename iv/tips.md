# befip

befip is a TypeScript utility that inspects measured quantities for hectare overview issues and returns a precise exit code.

befip - hectare overview for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx befip sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
befip [pass] quantity #1: dimensionless ratios still need a stated base to compare
befip [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
befip [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
befip [note] quantity #4: the abbreviation m can mean metre or minute depending on con
befip [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
befip [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
befip [repair] quantity #7: dimensionless ratios still need a stated base to compare
befip [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
befip [pass] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
