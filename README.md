# rinub

Need next summary for cron schedules without pulling in a framework? rinub does that one job in plain TypeScript.

rinub: compact cron utility for next summary (typescript)


## Links

- [Releases](https://github.com/fehoz/n/releases) and [wiki](https://github.com/fehoz/n/wiki)

## Why

The tool exists because some implementations accept seconds as a sixth field and others reject it. A related trap is that quiet hours spanning midnight need wrap-around logic.

## Usage

```sh
npx rinub input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/n
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
rinub: expression 1: warn - some implementations accept seconds as a sixth field and oth
rinub: expression 2: ok - quiet hours spanning midnight need wrap-around logic
rinub: expression 3: ok - time zones must be explicit or the host clock decides
rinub: expression 4: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
rinub: expression 5: warn - @reboot and other macros are not portable across schedulers
rinub: expression 6: ok - daylight-saving transitions can skip or repeat a scheduled h
rinub: expression 7: fix - some implementations accept seconds as a sixth field and oth
rinub: expression 8: warn - quiet hours spanning midnight need wrap-around logic
rinub: expression 9: fix - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
