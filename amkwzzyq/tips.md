# bovep

bovep exists because pascal baseline on measured quantities kept going wrong in our scripts.

bovep - pascal baseline for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bovep sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
bovep [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
bovep [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
bovep [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
bovep [pass] quantity #4: dimensionless ratios still need a stated base to compare
bovep [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
bovep [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

bovep only handles pascal baseline for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
