# vuqat

A tiny TypeScript checker: table sort for HTML pages, readable in one sitting.

Table sort checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about table sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/vuqat/releases) and [wiki](https://github.com/tahuq/vuqat/wiki)

## Setup

```sh
npm install github:tahuq/vuqat
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx vuqat sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |

## The problem

Relative links resolve against the base element when one is present. That alone justifies a check. Add the fact that a canonical link only helps when it points to a reachable page.

## Checks

- Browsers repair broken markup differently than strict parsers.
- Heading levels are often skipped, which hurts navigation for screen readers.
- The lang attribute affects hyphenation and screen reader voice.
- Inline event handlers block a strict content security policy.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy.

## Example run

```
[FIXABLE] vuqat page=1 relative links resolve against the base element when one is 
[FIXABLE] vuqat page=2 a canonical link only helps when it points to a reachable pa
[FIXABLE] vuqat page=3 browsers repair broken markup differently than strict parser
[WARN] vuqat page=4 heading levels are often skipped, which hurts navigation for
[WARN] vuqat page=5 the lang attribute affects hyphenation and screen reader voi
[WARN] vuqat page=6 inline event handlers block a strict content security policy
[FIXABLE] vuqat page=7 relative links resolve against the base element when one is 
[OK] vuqat page=8 a canonical link only helps when it points to a reachable pa
[WARN] vuqat page=9 browsers repair broken markup differently than strict parser
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
