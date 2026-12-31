# gudut

I wrote gudut after the third time publish baseline in Dockerfiles broke a release; it is one Python file.

gudut - publish baseline for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m gudut sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
gudut [note] instruction #1: the latest tag is mutable and breaks reproducible builds
gudut [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
gudut [note] instruction #3: ADD auto-extracts local tar archives while COPY does not
gudut [pass] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
gudut [pass] instruction #5: a .dockerignore file controls what reaches the build context
gudut [note] instruction #6: build arguments declared before FROM are only visible to FRO
gudut [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
gudut [repair] instruction #8: each RUN line creates a layer, so cleanup in a later line do
gudut [repair] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gudut only handles publish baseline for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
