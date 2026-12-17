# gizox

gizox validates media types for magic diff and reports problems in a stable, sortable format.

Magic diff checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/gizox/releases) and [wiki](https://github.com/tahuq/gizox/wiki)

## The problem

What goes wrong in practice: file extensions map to types differently across operating systems; and separately, application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/gizox
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx gizox sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Checks

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Type and subtype are case-insensitive, parameter values may not be.
- Multipart boundaries must not appear inside any part body.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[FIXABLE] gizox type=1 file extensions map to types differently across operating sy
[OK] gizox type=2 application/octet-stream is the safe default for unknown bin
[WARN] gizox type=3 browsers sniff content and may ignore a declared type unless
[FIXABLE] gizox type=4 type and subtype are case-insensitive, parameter values may 
[WARN] gizox type=5 multipart boundaries must not appear inside any part body
[FIXABLE] gizox type=6 parameters like charset are part of the media type and chang
[OK] gizox type=7 file extensions map to types differently across operating sy
[FIXABLE] gizox type=8 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
