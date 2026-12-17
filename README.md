# pemej

Lint-style aria watch checks for HTML pages, implemented in TypeScript with zero dependencies.

Aria watch checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about aria watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/pemej/releases) and [wiki](https://github.com/tahuq/pemej/wiki)

## Quick start

```sh
npx pemej sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: heading levels are often skipped, which hurts navigation for screen readers; and separately, inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/pemej
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Browsers repair broken markup differently than strict parsers.
- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present.

## Example run

```
[WARN] pemej page=1 heading levels are often skipped, which hurts navigation for
[WARN] pemej page=2 inline event handlers block a strict content security policy
[WARN] pemej page=3 browsers repair broken markup differently than strict parser
[WARN] pemej page=4 the lang attribute affects hyphenation and screen reader voi
[OK] pemej page=5 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
