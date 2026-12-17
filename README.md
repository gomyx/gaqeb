# gaqeb

gaqeb handles entrypoint scan for Dockerfiles with no configuration and no third-party packages.

gaqeb - entrypoint scan for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/gaqeb/releases) and [wiki](https://github.com/gomyx/gaqeb/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/gaqeb
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gaqeb sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
gaqeb [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
gaqeb [note] instruction #2: a .dockerignore file controls what reaches the build context
gaqeb [note] instruction #3: ADD auto-extracts local tar archives while COPY does not
gaqeb [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
gaqeb [note] instruction #5: build arguments declared before FROM are only visible to FRO
gaqeb [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
