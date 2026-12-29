# herav

herav checks cron schedules for cron count problems and prints a short, stable report you can diff in CI.

herav: compact cron utility for cron count (typescript)


## Links

- [Releases](https://github.com/fehoz/n/releases) and [wiki](https://github.com/fehoz/n/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: daylight-saving transitions can skip or repeat a scheduled hour, and day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Install

```sh
npm install github:fehoz/n
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx herav input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.
- Some implementations accept seconds as a sixth field and others reject it.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides.

## Example report

```
herav: expression 1: ok - daylight-saving transitions can skip or repeat a scheduled h
herav: expression 2: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
herav: expression 3: ok - @reboot and other macros are not portable across schedulers
herav: expression 4: warn - quiet hours spanning midnight need wrap-around logic
herav: expression 5: warn - some implementations accept seconds as a sixth field and oth
herav: expression 6: warn - time zones must be explicit or the host clock decides
herav: expression 7: fix - daylight-saving transitions can skip or repeat a scheduled h
herav: expression 8: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
herav: expression 9: ok - @reboot and other macros are not portable across schedulers
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
