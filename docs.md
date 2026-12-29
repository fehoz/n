# lotuh

This repository holds lotuh, a dependency-free TypeScript helper that makes crc32 lint on checksums and digests predictable.

lotuh: compact hash utility for crc32 lint (typescript)


## Links

- [Releases](https://github.com/fehoz/n/releases) and [wiki](https://github.com/fehoz/n/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: SRI strings prefix the algorithm name, which plain digests lack, and the same file hashed in text mode on Windows can differ.

## Usage

```sh
npx lotuh input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/n
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
lotuh: digest 1: warn - SRI strings prefix the algorithm name, which plain digests l
lotuh: digest 2: ok - the same file hashed in text mode on Windows can differ
lotuh: digest 3: warn - truncated digests are common in UIs but weaker
lotuh: digest 4: warn - line-ending conversion changes the hash of a text file
lotuh: digest 5: fix - hex digests may be upper or lower case for the same value
lotuh: digest 6: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

lotuh only handles crc32 lint for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
