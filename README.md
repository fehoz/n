# wedub

wedub is a small TypeScript tool for ini sort on environment files: it reads input, reports what it finds, and exits with a clear status code.

wedub: compact env utility for ini sort (typescript)


## Links

- [Releases](https://github.com/fehoz/n/releases) and [wiki](https://github.com/fehoz/n/wiki)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, variable expansion like ${VAR} is loader-specific.

## Usage

```sh
npx wedub input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.
- Multi-line values need quotes and are often mishandled.

## Install

```sh
npm install github:fehoz/n
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others.

## Example report

```
wedub: variable 1: fix - duplicate keys silently override earlier ones
wedub: variable 2: ok - variable expansion like ${VAR} is loader-specific
wedub: variable 3: fix - .env files have no single standard for quoting or escaping
wedub: variable 4: ok - secrets end up in .env files that get committed
wedub: variable 5: warn - multi-line values need quotes and are often mishandled
wedub: variable 6: warn - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

wedub only handles ini sort for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
