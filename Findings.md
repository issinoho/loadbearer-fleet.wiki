# Findings

Every rule the red-flag engine has, what fires it, and what it is asking you to
do about it. The [README](https://github.com/issinoho/loadbearer-fleet#three-queues-not-one-wall-of-red)
explains why they are split into three queues; this is the catalogue.

The `code` is stable — it is what `report --json` emits, what the **Finding**
filter on the dashboard selects on, and what to quote in a bug report about a
rule firing when it shouldn't.

## The machine

A hardware decision: repair, replace, reassign.

| Code | Severity | Headline you'll see | Fires when |
| --- | --- | --- | --- |
| `grade_low` | `critical` at F, `warning` at D | Graded D against the reference baseline | The overall grade is D or F. C is deliberately not a finding — it is the middle of the scale, not a fault. |
| `cohort_outlier` | `warning` | 22% slower than identical machines | The machine's modified z-score against its own cohort is past `cohort_z`, **and** the shortfall is at least `cohort_min_shortfall`. |
| `regressed` | `critical`, or `warning` if explained | 18% slower than its own earlier runs | This run is `regression_frac` below the median of the machine's earlier runs. Downgraded to a warning when the run was thermally limited, on battery or held back by its power settings, because then the drop is evidence about the run before it is evidence about the machine. |
| `component_weak` | `warning` | disk graded D on an otherwise B machine | A **graded** component is at D or F and at least two grades below the machine overall. Network and GPU are excluded, because loadbearer deliberately keeps them out of the grade. |
| `battery_worn` | `warning` | Battery at 62% of design capacity | Full-charge capacity is below `battery_health_pct` of design. |

`component_weak` is the one worth reading carefully: a failing SSD in an
otherwise healthy laptop is a part to replace rather than a machine to retire,
and that is a different purchase order.

## The measurement

The number can't be trusted until collection is fixed. **None of these say
anything is wrong with the machine.**

| Code | Severity | Headline you'll see | Fires when |
| --- | --- | --- | --- |
| `ram_backed_disk` | `critical` | Disk figures were measured against memory | `--target-dir` resolved to a tmpfs or RAM disk, so the disk score is measuring memory. Critical because the number is not merely shaky, it is meaningless — and it inflates rather than depresses, so nothing else flags it. |
| `thermal_limited` | `warning` | Clocks fell during the run | loadbearer watched the busiest core and saw clocks drop. The figures are what the chassis sustains rather than what the silicon can do. |
| `on_battery` | `warning` | Measured on battery | The run was on battery, where clocks are usually capped. Preventable with `--not-on-battery` in the deploy step. From 0.8.0 caught without the gate too, for runs from loadbearer 1.7.0+. |
| `power_limited` | `warning` | Held back by its power settings | The run had a setting in force that caps clocks — energy saver, Best power efficiency, a processor state below 100%, boost or turbo off, a low-power profile — as loadbearer 1.7.0+ recorded it. Not comparable with full-power runs; if it's how the machine is normally set, that's worth fixing on the machine. **0.8.0+.** |
| `partial_run` | `warning` | Not everything ran | The run finished but reported that some subtests did not. Usable for what did run, misleading if read as a full sweep. |
| `unstable_run` | `info` | 8 CPU subtests measured with low confidence | More than `unstable_cpu_subtests` **CPU** subtests had wide run-to-run spread. CPU-only on purpose — see below. |

**Why `unstable_run` counts only CPU.** Counting low confidence across every
component would fire on the whole estate: the seven real machines this was
built against carry three to six low-confidence subtests each, and they cluster
in disk writes and network, where wide spread is a device and a far end
behaving normally — an SLC cache filling, a link doing something else. CPU
kernels are deterministic, so spread *there* means something else was running
on the machine. Restricted that way the same seven runs give 0 or 1 on six of
them — including both thermally limited ones, so it is not throttling reported
twice — and 8 on the seventh. The threshold sits in that gap.

## The data we hold

About the estate's coverage, not about any machine. These are the ones that
tell you the dashboard is describing less than you think.

| Code | Severity | Headline you'll see | Fires when |
| --- | --- | --- | --- |
| `weak_identity` | `warning` | Attributed by hostname only | The result carried no firmware or OS identifier, so runs are grouped by a name that gets changed and reissued. This machine's history may be two machines, or may be sitting under an old name. Pre-1.3.0 loadbearer is the usual cause. |
| `stale` | `info` | Last measured 140 days ago | Nothing newer than `stale_days`. The machine has stopped reporting, or has left. |
| `reimage_resets_identity` | `info` | Attributed by OS install ID | Keyed on `machine_id`, which is always readable but resets on reimage — so a reimaged machine will arrive as a new one. Normal for an unprivileged Linux sweep, where the DMI serial and UUID are root-only. |
| `no_peer_group` | `info` | No peer group to compare against | Fewer than `min_cohort` machines share this hardware *and* configuration, so the comparison that matters most is switched off for it. |

The three `info` rules are hidden by default — `report --all`, or **Show N
informational** on the dashboard. On a small or varied estate almost every
machine carries one, and burying two critical findings under forty notices is
how a dashboard stops being read.

## Thresholds

Every one lives in a single struct with its reasoning attached, and
`report --json` emits the set in use under `thresholds`, so what a dashboard
decided can be reproduced.

| Threshold | Default | What it controls |
| --- | --- | --- |
| `min_cohort` | 4 | Members a cohort needs before its median is worth comparing against. With three machines, one bad machine is a third of the sample. |
| `cohort_z` | 3.5 | Modified z-score (Iglewicz–Hoaglin) at which a member is an outlier. |
| `cohort_min_shortfall` | 0.10 | A shortfall smaller than this is never named however unusual it is statistically, because nobody can act on 4%. |
| `mad_floor_frac` | 0.03 | MAD is floored at this fraction of the cohort median. On a cohort of clones this is the threshold that actually binds, and it puts the effective trigger near a 15% shortfall. |
| `regression_frac` | 0.15 | Drop against a machine's own earlier runs that counts as a regression. |
| `stale_days` | 90 | After this, a result is history rather than inventory. |
| `battery_health_pct` | 70 | Capacity as a percentage of design below which the battery is itself the finding. |
| `unstable_cpu_subtests` | 2 | Low-confidence CPU subtests before the run is too shaky to read. |

## Why the comparison is to peers first

The reference baseline answers *is this machine any good*. It is the wrong tool
for *is this machine broken*: loadbearer's own baseline header puts ±10–20%
uncertainty on its anchors, and some rest on three machines — so a 15%
shortfall against the baseline could be the baseline.

So the primary comparison is a machine against its peers, and the secondary one
is a machine against its own history, which is stronger still because the
hardware is held constant.

Cohorts use **median and median absolute deviation** rather than mean and
standard deviation, because the statistic has to survive the thing it is
looking for. Six machines at 1000 and two at 720 have a mean of 930 and a
standard deviation of 118, which puts the two bad ones 1.8σ out — invisible to
a 3.5σ rule, because each one's damage is partly absorbed into the spread the
other is measured against. The median stays at 1000 and names both.

**Cohort statistics do not narrow with the dashboard filter.** A peer group
that shrank to whatever you are currently looking at would make the same
machine's shortfall change depending on who was looking at it.
