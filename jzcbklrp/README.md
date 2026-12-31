# kubel

kubel exists because registry hygiene on Dockerfiles kept going wrong in our scripts.

kubel - registry hygiene for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: each RUN line creates a layer, so cleanup in a later line does not shrink the image. Also, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m kubel sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context.

## Sample output

```
kubel [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
kubel [note] instruction #2: build arguments declared before FROM are only visible to FRO
kubel [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
kubel [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
kubel [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
kubel [note] instruction #6: a .dockerignore file controls what reaches the build context
kubel [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
kubel [note] instruction #8: build arguments declared before FROM are only visible to FRO
kubel [note] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kubel only handles registry hygiene for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
