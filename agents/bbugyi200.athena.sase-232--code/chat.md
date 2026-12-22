# Chat History - ace-run (sase-232--code)

- **TIMESTAMP:** 2026-12-22 12:39:06 EST
- **MODEL:** claude/opus
- **AGENT:** sase-232--code

## Prompt

%model:@medium
#gh:gh_sase-org__sase
@plan:202612/usage_burn_rates.md

The above plan has been reviewed and approved. Implement it now.


## Response

I'll start by reading the approved plan through the audited path.

Understood: I'll keep running every check, but split the slow ones into independent parts and run those side by side. Next I'm opening the core repo and loading the governing notes, in parallel.

Now the core sources. I'm warming both builds (venv and cargo) in the same call, so later runs are incremental.

The working directory carries over between calls, so I'll use absolute paths from here on.

Now the live-window semantics in Rust and the Python side.

The wiring reads as intended. Next come the facade re-exports and the Rust tests from the plan's test list.

The core gate failed in under 3 minutes, and `rust-install` took 20 minutes at only 70% CPU, so it was mostly waiting. I'm looking at both: the gate's actual error, and where the install time went.

The wheel is built with the `release` profile (LTO, mostly single-threaded), which explains the 20 minutes. I'm checking whether the project supports a faster profile for a local install.

The `Pace / status` column in `sase stats usage` is now `Burn rate`. Each cell gives a verdict, then one rate per period:

```text
empty in 3.4d
1h    ~24%/day
6h     16%/day
24h    19%/day
4d    9.1%/day
```

- **Periods:** they follow `-r`, and a range that ended in the past shows only its own average.
- **Drilldown:** `-p <provider>` adds the projection, its dates, and the rate that would last until the reset.
- **Everywhere:** the Admin Center's Usage tab and the Markdown report use the same wording, and `pp` no longer appears in any of them.

**Inflated numbers are fixed.** Two Claude sources that disagree by a point were counted as new use each time they alternated. Claude's burn over the retained history now reads 37% instead of 116%, and already stored history is corrected when it is read.

**Checks**
- **Core repo:** its full check passes.
- **sase repo:** its check passes every stage except the unused-symbol lint. That lint failed on files I didn't touch, because it reads an outdated cached copy of `sase-bob` (known bug `sase-20b`). It passes against a current copy.
- **Live data:** for every window without a reset or correction in the range, burn matches a separate calculation I ran.
- **Screenshots:** I inspected the three updated Usage screenshots, and they pass a recheck, including under UTC.

**One wrong number remains.** On Dec 21, a single `agy` reading said 0% used, then returned to 88% five minutes later. The approved rules count that return as real burn, so `agy` shows about 36%/day over four days when the true figure is far lower. The old column had the same flaw; I filed it as `sase-23c`.

`sase-232` is closed with its return recorded. The host commits both repos now that this turn is over. I marked the core commit as breaking because older Rust readers reject the new `burn` field.
