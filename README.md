# xigit

xigit validates HTML pages for table fix and reports problems in a stable, sortable format.

Table fix checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/xigit/releases) and [wiki](https://github.com/tahuq/xigit/wiki)

## The problem

What goes wrong in practice: relative links resolve against the base element when one is present; and separately, heading levels are often skipped, which hurts navigation for screen readers.

## Quick start

```sh
npx xigit sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Inline event handlers block a strict content security policy.
- A canonical link only helps when it points to a reachable page.
- The lang attribute affects hyphenation and screen reader voice.
- Browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/xigit
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers.

## Example run

```
[WARN] xigit page=1 relative links resolve against the base element when one is 
[WARN] xigit page=2 heading levels are often skipped, which hurts navigation for
[WARN] xigit page=3 inline event handlers block a strict content security policy
[FIXABLE] xigit page=4 a canonical link only helps when it points to a reachable pa
[OK] xigit page=5 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] xigit page=6 browsers repair broken markup differently than strict parser
[FIXABLE] xigit page=7 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xigit only handles table fix for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
