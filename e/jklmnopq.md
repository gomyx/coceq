# delid

I wrote delid after the third time folding listing in YAML documents broke a release; it is one TypeScript file.

delid - folding listing for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx delid sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
delid [repair] document #1: tabs are not allowed for indentation, only spaces
delid [repair] document #2: a document can hold several streams separated by ---
delid [repair] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
delid [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
delid [repair] document #5: anchors and aliases can expand exponentially (the billion la
delid [repair] document #6: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

delid only handles folding listing for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
