# suleh

I wrote suleh after the third time ksk measure in DNS records broke a release; it is one TypeScript file.

suleh - ksk measure for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx suleh sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
suleh [note] record #1: TXT records longer than 255 bytes are split into several str
suleh [note] record #2: SPF allows at most 10 DNS lookups during evaluation
suleh [note] record #3: wildcard records do not match names that exist with other ty
suleh [pass] record #4: trailing dots make a name absolute; without one it may be co
suleh [pass] record #5: a CNAME cannot coexist with other records at the same name
suleh [note] record #6: TTLs are cached by resolvers, so lowering one takes effect o
suleh [repair] record #7: TXT records longer than 255 bytes are split into several str
suleh [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
suleh [note] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
