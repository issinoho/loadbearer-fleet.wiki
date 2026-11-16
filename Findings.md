# Findings

Every rule the red-flag engine has — twenty-four — what fires it, and what it is
asking you to do about it. The [README](https://github.com/issinoho/loadbearer-fleet#three-queues-not-one-wall-of-red)
explains why they are split into three queues; this is the catalogue.

The `code` is stable — it is what `report --json` emits, what the **Finding**
filter on the dashboard selects on, what a [suppression](#acknowledge-snooze-suppress)
names, and what to quote in a bug report about a rule firing when it shouldn't.

Where a finding's detail text states the line it was judged against — a number
of days, a percentage — it quotes the line **this machine** was judged by, which
may not be the fleet-wide one: see [Different lines for some
machines](#different-lines-for-some-machines). The headlines in the tables
below are written with the defaults.

## The machine

A hardware decision: repair, replace, reassign.

| Code | Severity | Headline you'll see | Fires when |
| --- | --- | --- | --- |
| `grade_low` | `critical` at F, `warning` at D | Graded D against the reference baseline | The overall grade is D or F. C is deliberately not a finding — it is the middle of the scale, not a fault. |
| `cohort_outlier` | `warning`, or `critical` at a 25% shortfall or more | 22% slower than identical machines | The machine's modified z-score against its own cohort is past `cohort_z`, **and** the shortfall is at least `cohort_min_shortfall`. |
| `regressed` | `critical`, or `warning` if explained | 18% slower than its own earlier runs | This run is `regression_frac` below the median of the machine's earlier runs. Downgraded to a warning when the run was thermally limited, on battery or held back by its power settings, because then the drop is evidence about the run before it is evidence about the machine. |
| `component_weak` | `warning` | disk graded D on an otherwise B machine | A **graded** component is at D or F and at least two grades below the machine overall. Network and GPU are excluded, because loadbearer deliberately keeps them out of the grade. This is also what the **weak** mark in the Components tab's heatmap shows: a cell is marked by the same rule that raises this finding, so a cell never looks fine on a machine carrying it. |
| `battery_worn` | `warning` | Battery at 62% of design capacity | Full-charge capacity is below `battery_health_pct` of design. |
| `secure_boot_off` | `warning` | Secure Boot is off | The machine booted through UEFI and its latest run read Secure Boot as off. **0.12.0.** |
| `disk_not_encrypted` | `warning` | The system drive is not encrypted | The latest run read the Windows system volume as not encrypted, BitLocker's own answer on an elevated run. **0.14.0.** |
| `disk_protection_off` | `warning` | BitLocker protection is off | The latest run read an encrypted or partly encrypted system volume with BitLocker protection off: suspended. **0.14.0.** |
| `drive_failing` | `critical` | *drive* is reporting a critical warning | A drive's own health log has a critical-warning flag set — spare exhausted, overheating, reliability degraded, gone read-only. That is the drive saying it is in trouble, not an inference from a slow run. **0.10.0.** |
| `drive_media_errors` | `warning` | *drive* has recorded N media error(s) | A drive has recorded at least one media error: a read it could not correct. A healthy drive's count is zero and stays there. **0.10.0.** |
| `drive_worn` | `warning`, `critical` at 100% | *drive* has used N% of its rated endurance, or *drive* is down to N% spare capacity | A drive has used at least `drive_wear_pct` of its rated endurance, or has fewer than `drive_spare_pct` of its spare blocks left. Critical once the endurance used reaches 100%. The endurance figure is the vendor's estimate, not a failure prediction. A drive that reports no wear or spare figure — most hard disks, some SATA SSDs — is never guessed at. **0.10.0.** |
| `disk_nearly_full` | `warning`, or `critical` below `disk_free_critical_pct` | Only 3.0% free on D:\ | The fixed volume with the least free space, as a share of its size, has less than `disk_free_pct` free. A percentage rather than bytes on purpose: an SSD slows as it fills, whatever its size. Removable media and volumes under 8 GiB (EFI and recovery partitions, loop mounts) are left out. **0.10.0.** |
| `firmware_behind_peers` | `info` | Firmware older than on other machines of this model | The machine's BIOS is at least `firmware_behind_days` older than the newest seen on the same system model. The newest is worked out across the whole index, not the filtered view. **0.10.0.** |
| `firmware_old` | `info` | Firmware N years old when measured | The BIOS was more than `firmware_old_years` old on the day of the run and `firmware_behind_peers` has not already named it — which is when no machine of the same model shows a BIOS far enough ahead to compare against. **0.10.0.** |

Every drive is judged, not only the boot drive, with one finding per rule per
machine naming the worst. Unsafe-shutdown counts are recorded and shown on the
machine page but never flagged: a healthy laptop collects hundreds from lid
closes and flat batteries. The drive and BIOS details need a result from
loadbearer 1.6.0 or later, and the drive health counters need it run with admin
or root. They are empty for runs indexed before 0.10.0 until `scan --reindex`.
`disk_nearly_full` reads `machine.disks`, so it works on results from any
version.

`secure_boot_off` needs a run made with `--collect security`, from loadbearer
1.9.0 or later. It is raised only when Secure Boot was **read** as off on a
UEFI boot. A run that did not ask, a run that could not read it, a legacy-BIOS
boot, and "off" beside a firmware mode that is missing or unknown all raise
nothing. The detail says where the value comes from (`UEFISecureBootEnabled` in
the registry on Windows, the `SecureBoot` EFI variable on Linux) and how to
confirm it on the machine (`Confirm-SecureBootUEFI`, `mokutil --sb-state`).
Off is sometimes deliberate, on lab and build machines and for unsigned drivers
or kernels, so [suppress it](#acknowledge-snooze-suppress) for those by machine
or by tag. It has no threshold and no part in the lifecycle verdict. It is the
first finding drawn from the security posture: no TPM, no dm-crypt detected and a
long uptime raise nothing. It is never sent to the critical webhook, and the
digest counts it among the warnings without naming the machine. `report` lists it
by machine like any other warning, and `report --json` carries it in `flags` with
the machine's key and hostname.

**0.14.0.** `disk_not_encrypted` and `disk_protection_off` are drawn from the same
posture. They need a run made with `--collect security` from loadbearer 1.11.0 or
later, **elevated**, because that is the only way the CLI reads BitLocker on
Windows. `disk_not_encrypted` fires when the latest run read the system volume
as `not_encrypted`. It does not fire for `none_detected` (on Linux other kinds of
encryption are not looked for), for `partly_encrypted` (encryption is on its way
on or off), for a run that did not ask or asked and was not elevated, or for a
value this build does not know. `disk_protection_off` fires when the latest run
read an encrypted or partly encrypted system volume with BitLocker protection
`off`: BitLocker is suspended, so the volume is encrypted but its key is
available without the protector. It does not fire with protection on, beside
`not_encrypted`, or where protection was not read. The detail of each says the
value comes from `Win32_EncryptableVolume` as loadbearer recorded it, and that
`manage-bde -status C:` confirms it on the machine. Both can be deliberate, on
lab machines or around a firmware update, so [suppress them](#acknowledge-snooze-suppress)
for those by machine or by tag. Neither has a threshold or a part in the
lifecycle verdict, and neither is sent to the critical webhook; the digest counts
them among the warnings without naming the machine.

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
| `unstable_run` | `info` | 8 CPU subtests measured with low confidence | At least `unstable_cpu_subtests` **CPU** subtests had wide run-to-run spread. CPU-only on purpose — see below. |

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
| `stale` | `info` | Last measured 140 days ago | Nothing newer than `stale_days`. The machine has stopped reporting, or has left. From 0.12.0, if the machine has since told the server that a scheduled run was skipped, the detail adds that the collector is running and why the last attempt did not measure. The headline, severity and code do not change. |
| `reimage_resets_identity` | `info` | Attributed by OS install ID | Keyed on `machine_id`, which is always readable but resets on reimage — so a reimaged machine will arrive as a new one. Normal for an unprivileged Linux sweep, where the DMI serial and UUID are root-only. |
| `no_peer_group` | `info` | No peer group to compare against | Fewer than `min_cohort` machines share this hardware *and* configuration, so the comparison that matters most is switched off for it. |

A machine that has **only ever** been skipped has no result, so it is not a
machine and raises no finding. It is listed apart as "tried, never measured":
see [Run status records](HTTP-API#run-status-records).

The `info` rules — the three above, `unstable_run`, `firmware_behind_peers` and
`firmware_old` — are hidden by default: `report --all`, or **Show N
informational** on the dashboard. On a small or varied estate almost every
machine carries one, and burying two critical findings under forty notices is
how a dashboard stops being read.

## Thresholds

Every one lives in a single struct with its reasoning attached, and
`report --json` emits the set in use under `thresholds`, so what a dashboard
decided can be reproduced. Every one can be set in the `[thresholds]` section
of the configuration file; one left unset keeps its default, so a file without
the section judges the fleet exactly as the table says. **0.10.0.**

| Threshold | Default | What it controls |
| --- | --- | --- |
| `min_cohort` | 4 | Members a cohort needs before its median is worth comparing against. With three machines, one bad machine is a third of the sample. |
| `cohort_z` | 3.5 | Modified z-score (Iglewicz–Hoaglin) at which a member is an outlier. |
| `cohort_min_shortfall` | 0.10 | A shortfall smaller than this is never named however unusual it is statistically, because nobody can act on 4%. |
| `mad_floor_frac` | 0.03 | MAD is floored at this fraction of the cohort median. On a cohort of clones this is the threshold that actually binds, and it puts the effective trigger near a 15% shortfall. |
| `regression_frac` | 0.15 | Drop against a machine's own earlier runs that counts as a regression. |
| `stale_days` | 90 | After this, a result is history rather than inventory. |
| `battery_health_pct` | 70 | Capacity as a percentage of design below which the battery is itself the finding. |
| `unstable_cpu_subtests` | 2 | Low-confidence CPU subtests at which the run is too shaky to read. |
| `drive_wear_pct` | 80 | Rated endurance used, as a percentage, at which a drive is worn. 100 is critical whatever this says. |
| `drive_spare_pct` | 20 | Spare blocks left, as a percentage, below which a drive is worn. |
| `disk_free_pct` | 10 | Free space on the fullest fixed volume, as a percentage, below which the disk is nearly full. |
| `disk_free_critical_pct` | 5 | Below this, nearly full is critical. Never above `disk_free_pct`. |
| `firmware_behind_days` | 90 | How far behind the newest firmware seen on the same system model a machine's has to be before it is named. |
| `firmware_old_years` | 4 | Firmware older than this when the machine was measured is named even with no peer to compare against. |
| `replace_age_years` | 5 | From this best-estimate age a machine counts as old, for the [lifecycle verdict](#what-the-findings-lead-to). |

The first four rows — `min_cohort`, `cohort_z`, `cohort_min_shortfall` and
`mad_floor_frac` — are the ones a machine cannot have its own line for, as
explained below. Every other threshold can be overridden for some machines.

### Different lines for some machines

A lab measured once a year is not stale at ninety days, and a kiosk with a small
fixed image runs mostly full by design. **0.10.0.** `[[thresholds.overrides]]`
sets some thresholds for the machines a rule picks — by `tags`, by
`system_model`, by `cpu_model`, or by a combination, everything given having to
match. For each threshold a machine takes the value from the first rule in the
file that picks it and sets that threshold, then `[thresholds]`, then the
default.

- **The four cohort thresholds are fleet-wide only**, and an override that sets
  one is refused at startup. A cohort is one calculation over every identical
  machine in the index, and a value for some members would be a different
  calculation over the same cohort.
- **It is visible, not silent.** A machine's page says which rules changed how
  it was judged and what they set, the findings quote the line they were drawn
  against, and `report` names the rules. In the API the snapshot carries
  `threshold_overrides` and each machine its `overridden_by` — see
  [HTTP API](HTTP-API#thresholds-and-overrides).
- **A threshold is configuration, not history.** Changing one, or adding a rule,
  re-judges the past as well as the present, and takes effect at restart.

The syntax, a worked example and the rules for how overrides combine are in the
[README](https://github.com/issinoho/loadbearer-fleet#thresholds-and-different-lines-for-some-machines);
every key is in [Command line and configuration](Command-Line-and-Configuration).

## Acknowledge, snooze, suppress

**0.10.0.** A finding nobody can mark as seen is a finding read every morning,
so each one can be quieted, three ways:

| | Means | Lasts until |
| --- | --- | --- |
| **Acknowledge** | Seen, in hand. Records who, when, the severity it had, and an optional note. | The finding goes away — then it is spent, so the same rule firing on the same machine months later is news again — or it gets *more severe* than it was when acknowledged. |
| **Snooze** | Not now. The same, with a date: a week, a month or three months from the dashboard, any day up to a year over the API. | That day (UTC), by the clock — no rescan or restart needed — or the finding getting more severe, whichever is first. |
| **Suppress** | Not news here, by rule: one finding code on one machine, on every machine carrying a set of tags, or across the whole fleet. Records who, when and a note. | Somebody removes the rule. It does not lapse when the finding gets worse — that is what makes it a rule rather than an acknowledgement. |

If more than one applies, a suppression wins over a snooze and a snooze over an
acknowledgement. A finding has at most one of the last two: the latest word
replaces the one before. "The same finding" means the same rule on the same
machine, as everywhere else; `component_weak`, the one rule that can raise more
than one finding on a machine, is quieted as one, by the worst of them. A note
is one line of plain text, at most 500 characters.

**What it changes, and what it does not.** It is an attention layer, not a
change to the rules. A quieted finding is still computed, still in the
snapshot and in `report --json` with what was said about it in its `triage`
field, and still drives the [lifecycle verdict](#what-the-findings-lead-to).
The history and "What changed" are judged by the rules and ignore it entirely.
What changes is whether the finding **needs attention**: the headline, the
critical and warning counts, each group's flagged count and the findings queue
leave it out and say beside themselves how many were quieted, and a quieted
critical finding is never sent to the [webhook](Notifications). The queue hides
snoozed and suppressed findings until asked, and shows acknowledged ones after
the live ones; a machine's own page shows every finding with what was said about
it. The `flag=` filter still finds a machine whether or not its finding is
quieted, because "which machines have this" is a question about the machines.

**Who may.** A viewer sees it. A `contributor` or `admin` may acknowledge,
snooze or undo either, on the machines in their scope. Only an `admin` may
create or remove a suppression, because a rule by tag or across the fleet
reaches past any one scope. On the dashboard an admin suppresses for **This
machine**, for **Machines tagged…** — **0.13.0.** a key and a value picked from
the tags the machines in view carry, offered only where some machine has a tag —
or for **Fleet-wide**; the same rule is `POST /api/suppressions` with `tags`.

**0.13.0.** A rule made by an admin whose grant is limited to tags stays inside
their scope. They cannot make a fleet-wide rule, or a rule by tag that does not
include every tag of one of their scopes; the dashboard hides **Fleet-wide** for
them and adds their scope's tags to a rule by tag. They can remove only a rule
wholly inside their scope, and **Remove rule** is not offered on one they can
see that reaches wider. An unscoped admin is unchanged, and rules made before
0.13.0 are not altered; only an unscoped admin can remove one that reaches
wider. Every change is logged with who made it. The
endpoints are in [HTTP API](HTTP-API#triage).

**How an acknowledgement ends.** Each time the snapshot is rebuilt — after a
scan, an upload or a change by another process — an acknowledgement or snooze
whose finding is no longer raised on a machine still in the index is dropped,
as is one whose finding has got worse or whose snooze has run out, and the log
says which and why. A machine missing from the index altogether keeps its marks,
so an index rebuilt by an upgrade, which is empty until its first scan, does not
wipe them. A finding that goes away because a
[threshold](#different-lines-for-some-machines) was changed is spent the same
way, at the restart that read the new value.

**Where it is kept: the state file.** Not in the index. The index is derived and
safe to delete; what people have recorded about findings is not derived, and
nothing in the collection folder can bring it back. It is a file of its own
beside the index — `fleet-index.state.db` next to `fleet-index.db`, or wherever
`[server] state` says. **Back it up**: `backup` copies it beside the index
snapshot, and `forget` also clears that machine's acknowledgements, snoozes and
its own suppression rules. A release that cannot read the version it finds
refuses to start, rather than begin empty. `report` reads it and shows what a
running server would, without writing to it; `report --all` lists the quieted
findings with who said what. See [Deploying as a
service](Deploying-as-a-Service#the-state-file).

## What the findings lead to

**0.10.0.** Findings say what is wrong with a machine. The decision that
follows is a separate question, and every machine carries one of five
**lifecycle** verdicts — replace, repair, investigate, watch or keep — with the
reasons for it, drawn from its findings and its age and never from a score
alone. It is the Lifecycle tab, the `lifecycle=` filter and `report --lifecycle`.

| Verdict | When (first match wins) |
| --- | --- |
| **Replace** | Graded F; or old, and either graded D or F or with a part problem |
| **Repair** | A part problem, on a machine that does not qualify for replace |
| **Investigate** | Slower than identical machines, or than its own earlier runs |
| **Watch** | Old, or graded D |
| **Keep** | None of the above |

- **A part problem** is `battery_worn`, `drive_failing`, `drive_media_errors`,
  `drive_worn` or `component_weak`. Not `disk_nearly_full`, which is
  housekeeping, and not firmware.
- **Slower than identical machines or its own past** is `cohort_outlier` or
  `regressed`.
- **Old** is a best-estimate age of at least `replace_age_years` (five by
  default). A machine with no age evidence is never old.
- **Quieted findings still count.** Acknowledging a `drive_worn` finding does
  not move the machine out of *repair*.

A verdict that rests on a performance figure is marked **re-measure first** when
the same run was throttled, on battery, held back by its power settings,
incomplete or measured against a RAM-backed disk. The reasoning, the age
evidence and the tab itself are in the
[README](https://github.com/issinoho/loadbearer-fleet#what-to-do-about-each-machine).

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
