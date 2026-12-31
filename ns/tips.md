# rumuj

rumuj checks DNS records for iterations scorecard problems and prints a short, stable report you can diff in CI.

rumuj - iterations scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx rumuj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
rumuj [pass] record #1: TXT records longer than 255 bytes are split into several str
rumuj [pass] record #2: trailing dots make a name absolute; without one it may be co
rumuj [repair] record #3: wildcard records do not match names that exist with other ty
rumuj [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
rumuj [pass] record #5: a CNAME cannot coexist with other records at the same name
rumuj [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
rumuj [pass] record #7: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rumuj only handles iterations scorecard for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
