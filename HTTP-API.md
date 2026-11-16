# HTTP API

Everything the dashboard does, it does through this — so anything on screen can
be scripted, diffed between two servers, or fed into something else. There is
no separate admin API and no second code path: `GET /api/snapshot` returns
exactly what the page draws.

Served on `127.0.0.1:8787` by default. It [refuses a wider
bind](https://github.com/issinoho/loadbearer-fleet#it-will-not-put-the-estate-on-the-wire-in-the-clear)
without sign-in and an https `public_url`, and it does not terminate TLS — put
a reverse proxy in front of it.

## Endpoints

| Method | Path | Who | Returns |
| --- | --- | --- | --- |
| `GET` | `/` | a signed-in caller, or anyone with `auth.mode = "none"` | The dashboard. HTML, with the CSS, JS and icon served from the same binary. Without a session the browser is sent to sign in. |
| `GET` | `/app.css`, `/app.js`, `/logo-mark.svg` | anyone | The dashboard's own assets. Reachable without a session because the sign-in failure page is styled by them; none of them says anything about the fleet. |
| `GET` | `/api/health` | anyone | `ok`, as `text/plain`. No index read, no authentication — for a load balancer or a container probe. |
| `GET` | `/api/me` | viewer | Who the caller is, their role, their tag scopes and what they may do. `401` when not signed in, which is how the dashboard knows to send you to the login page. See [below](#sessions). |
| `GET` | `/api/snapshot` | viewer | The whole projected fleet: summary, machines, cohorts, findings (as `flags`), thresholds and any threshold overrides. See [below](#findings-live-and-quieted). |
| `GET` | `/api/machine/{key}` | viewer | One machine's drilldown — score history, components, findings in full, its drives, every subtest of its latest run. `404` if the key is not in the caller's view. Takes no filter parameters. |
| `GET` | `/api/groups` | viewer | The machines in view grouped by one dimension. `?by=`. See [below](#groups-history-and-the-components-tab). |
| `GET` | `/api/timeline` | viewer | The fleet at each of the last weeks. `?weeks=`. See [below](#groups-history-and-the-components-tab). |
| `GET` | `/api/changes` | viewer | What changed between now and a week, four weeks or thirteen weeks ago. `?window=`. See [below](#groups-history-and-the-components-tab). |
| `GET` | `/api/distribution` | viewer | How one measure is spread across the machines in view. `?measure=`, `config=`, `split=`. See [below](#groups-history-and-the-components-tab). |
| `GET` | `/api/heatmap` | viewer | Every machine in view against every graded component. `?encoding=`, `sort=`, `dir=`. See [below](#groups-history-and-the-components-tab). |
| `GET` | `/api/machines.csv` | viewer | The machines in view as a CSV download. See [below](#csv). |
| `GET` | `/api/findings.csv` | viewer | Every finding on the machines in view as a CSV download, quieted ones included with their state. See [below](#csv). |
| `GET` | `/api/compare` | viewer | Two to four runs head to head. `?runs=4,2` by run id, or `?keys=a,b` for the latest run of each. See [below](#comparing-runs). |
| `POST` | `/api/triage` | **contributor** or **admin** | Acknowledge or snooze one finding on one machine, or clear either. See [below](#triage). |
| `GET` | `/api/suppressions` | viewer | The suppression rules the caller may see. See [below](#suppression-rules). |
| `POST` | `/api/suppressions` | **admin** | Make a suppression rule. `201` with the rule. See [below](#suppression-rules). |
| `DELETE` | `/api/suppressions/{id}` | **admin** | Remove a suppression rule. `204`. See [below](#suppression-rules). |
| `POST` | `/api/upload` | **contributor**, or an ingest token | Submit one result document, or one [run status record](#run-status-records). The only endpoint a token is accepted on. See [below](#submitting-a-result). |
| `POST` | `/api/rescan` | **admin** | Re-reads the collection folder and returns what the scan found. `403` for anyone else. |
| `GET` | `/metrics` | bearer token | Prometheus exposition. Off unless `[metrics] enabled = true`; `404` while it is off. See [Metrics](Metrics). |
| `GET` | `/auth/login` | anyone | Starts the OIDC redirect. `?next=` is honoured only if it stays on this site. |
| `GET` | `/auth/callback` | the provider | Completes sign-in and sets the session cookie. |
| `POST` | `/auth/logout` | anyone | Drops the session. A `POST` so a link someone is tricked into following cannot sign them out. |
| `GET` | `/auth/signed-out` | anyone | Where signing out lands: a page that says this dashboard has forgotten the session, and that the identity provider may not have. It needs no session and starts none. |

Every `/api/` route other than `/api/health` answers `401` without a session —
or, for `/api/upload`, without an ingest token either. The roles nest: a
contributor may do everything a viewer may, an admin everything a contributor
may. An ingest token is accepted on `/api/upload` and nowhere else, which
includes the triage and suppression routes.

With `auth.mode = "none"` every caller is an administrator, which is why that
mode is refused on anything but a loopback bind.

## Filtering

`/api/snapshot`, `/api/groups`, `/api/timeline`, `/api/changes`,
`/api/distribution`, `/api/heatmap`, `/api/machines.csv` and
`/api/findings.csv` take the same query parameters as the dashboard's filter
row, because the dashboard is just calling them. (`/api/machine/{key}`,
`/api/compare` and `/api/suppressions` take none of them.)

| Parameter | Example | Means |
| --- | --- | --- |
| `since_days` | `since_days=30` | Only machines measured within this many days. |
| `tags` | `tags=site=glasgow,ring=canary` | Only machines carrying all of these `--tag` labels. |
| `cohort` | `cohort=<cohort id>` | Only members of one hardware-and-configuration group. |
| `q` | `q=thinkpad` | Substring match on hostname, serial, asset tag, CPU model, and any tag **value**. Not tag keys — searching `site` should not return every machine that has one. |
| `flag` | `flag=stale` | Only machines carrying that [finding code](Findings). Quieted findings still count: "which machines have this" is a question about the machines. |
| `model` | `model=Dell Inc. Latitude 7440` | Only machines whose system model is exactly this, as the machine reports it. |
| `cpu` | `cpu=<CPU model>` | Only machines whose CPU model is exactly this. |
| `os` | `os=<OS>` | Only machines whose OS is exactly this. |
| `lifecycle` | `lifecycle=replace` | Only machines with that [lifecycle verdict](Findings#what-the-findings-lead-to): `replace`, `repair`, `investigate`, `watch` or `keep`. Anything else is a `400` naming the five, rather than an empty fleet. |
| `posture` | `posture=secure_boot_off` | **0.12.0.** Only machines where that security fact was **read** by the latest run: `secure_boot_off`, `secure_boot_on`, `legacy_bios`, `tpm_absent`, `tpm_present`, `tpm_1.2`, `disk_none_detected` or `disk_encrypted`; **0.14.0** adds `disk_not_encrypted`, `disk_partly_encrypted` and `disk_protection_off`, eleven in all, and `disk_encrypted` now also takes in an encrypted BitLocker volume. A machine whose run did not ask for the fact matches neither side. Anything else is a `400` naming the eleven. See [below](#run-os-memory-and-security). |

`model`, `cpu` and `os` are the exact values the [Groups view](#groups-history-and-the-components-tab)
groups by, so a group can be opened as a filter. An empty value is no filter.
A value that is not a number where one is wanted (`since_days=soon`) is a `400`.
A filter that matches nothing is not an error: it returns an empty fleet.

```
curl -s 'http://127.0.0.1:8787/api/snapshot?tags=site=glasgow&flag=grade_low' \
  | jq -r '.machines[] | [.hostname, .score, .grade] | @tsv'
```

**Scope is not one of these.** A tag-scoped viewer's restriction comes from
their session and is attached after this struct is parsed, so no combination of
query parameters widens what they can see. It is applied in the data layer
rather than the UI, and a machine outside a caller's scope is indistinguishable
from one that does not exist — hence `404` rather than `403` on the drilldown.

**Cohort statistics are fleet-wide regardless of the filter.** A peer group
that shrank to the current filter would make a machine's shortfall depend on
who was looking. One consequence worth knowing: a viewer scoped to one site can
infer aggregate performance of hardware they cannot otherwise see. If that
matters, run separate instances over separate folders rather than relying on
tag scoping.

## Sessions

Authorization code flow with PKCE, no client secret required. Sessions are held
**in memory**, keyed by the SHA-256 of an opaque random token, in a cookie that
is `HttpOnly`, `SameSite=Lax`, and `Secure` when `public_url` is https. A
restart signs everyone out; against a provider they are already signed in to
that is one redirect they will barely notice.

`GET /api/me` with `auth.mode = "none"` — the stand-in principal, which is why
the header says "Local access" rather than implying somebody signed in. With
sign-in configured, the same request without a session is a `401`:

```json
{
  "subject": "local",
  "name": "Local access",
  "email": null,
  "role": "admin",
  "scopes": [],
  "authenticated": false,
  "sign_in_enabled": false,
  "may_rescan": true,
  "may_upload": true,
  "may_triage": true,
  "may_suppress": true,
  "public_url": "http://127.0.0.1:8787"
}
```

`authenticated: false` with `role: admin` is the honest description of
`auth.mode = "none"`: nobody signed in, and everybody is an administrator.

The `may_*` flags are what the dashboard uses to decide which buttons to show,
and the server refuses regardless — hiding a button is courtesy, the refusal is
the control:

| Field | True for |
| --- | --- |
| `may_rescan` | `admin` |
| `may_upload` | `contributor` and `admin`; the upload still needs `upload_dir` |
| `may_triage` | `contributor` and `admin`: acknowledge, snooze, and clear either. See [Triage](#triage) |
| `may_suppress` | `admin`: create and remove suppression rules, a scoped admin only inside their scope. See [Suppression rules](#suppression-rules) |

`public_url` is `[server] public_url`, without a trailing slash. The printed
report names it as its source. It is the address every sign-in redirects back
to, so it holds nothing secret.

## Findings, live and quieted

`GET /api/snapshot` returns `version`, `build`, `generated_at`, `thresholds`,
`threshold_overrides`, `summary`, `machines`, `cohorts` and `flags` — the
findings. Each finding in `flags`, here and in `/api/machine/{key}`, carries:

| Field | Meaning |
| --- | --- |
| `severity` | `critical`, `warning` or `info`. |
| `kind` | The queue: `machine`, `measurement` or `coverage`. |
| `code` | The stable [rule code](Findings). |
| `machine_key`, `hostname` | The machine it is on. |
| `headline`, `detail` | The short line and the full explanation. Where the detail states a threshold it quotes the one *this machine* was judged by. |
| `triage` | **`null` while the finding is live.** Otherwise what somebody has said about it — see below. |

**0.10.0.** `triage` is an object when the finding has been
[acknowledged, snoozed or suppressed](Findings#acknowledge-snooze-suppress):

```json
{
  "state": "acknowledged",
  "by": "Local access",
  "at": "...",
  "note": "fan replaced on order",
  "severity": "warning"
}
```

| Field | Present |
| --- | --- |
| `state` | Always: `acknowledged`, `snoozed` or `suppressed`. |
| `by`, `at` | Always: the display name of who said so, and when, RFC 3339. `note` is there too, `null` when none was given. |
| `severity` | Acknowledgements and snoozes: the severity the finding had when it was recorded. It lapses if the finding gets worse than this. |
| `until` | Snoozes only: the day, UTC, the finding comes back, as `YYYY-MM-DD`. |
| `rule`, `reach`, `tags` | Suppressions only: the rule's id, what it reaches (`machine`, `tags` or `fleet`), and for a tag rule the tags. |

A quieted finding is still in `flags`: it is computed and kept, still counts
towards the lifecycle verdict, and the history ignores triage. What it stops
doing is counting as **needing attention**. So, in the summary and in each group:

- **`critical`, `warnings`, `info` and `machines_flagged` count live findings
  only.** With nothing acknowledged, snoozed or suppressed they are what they
  always were.
- **`quieted`** is new: `{ "acknowledged", "snoozed", "suppressed" }`, the
  quieted findings counted by how.

There is no `triage=` filter, since the client already has each finding's state.
In [`/metrics`](Metrics) the older `findings` and `machines_flagged` still count
every finding, so an alert written on them means what it did.

Each machine also carries its `lifecycle` — `{ "verdict", "reasons", "uncertain",
"caveats" }`, the verdict being `replace`, `repair`, `investigate`, `watch` or
`keep` — and an `age_estimate` of `{ "months", "basis" }`, the basis being
`upper_bound` (from the CPU's launch) or `firmware`. The counts per verdict are
`summary.lifecycle`. There is no endpoint of its own: filter with `lifecycle=`.

Each entry in a machine's `components` carries `cohort_delta_pct`: the
percentage difference from the median of the same component across the
machine's cohort, `null` when fewer than `min_cohort` machines measured it. Like
the cohort's own median it is worked out across the whole index, not the
filtered view.

## Thresholds and overrides

**0.10.0.** `GET /api/snapshot` — and `/api/groups` — carries the fleet-wide
`thresholds`, each by the name `[thresholds]` uses: `min_cohort`, `cohort_z`,
`cohort_min_shortfall`, `mad_floor_frac`, `regression_frac`, `stale_days`,
`battery_health_pct`, `unstable_cpu_subtests`, `drive_wear_pct`,
`drive_spare_pct`, `disk_free_pct`, `disk_free_critical_pct`,
`firmware_behind_days`, `firmware_old_years` and `replace_age_years`. What each
means is in [Findings](Findings#thresholds).

The snapshot also carries `threshold_overrides`, the
[`[[thresholds.overrides]]`](Findings#different-lines-for-some-machines) rules in
the order they are tried:

```json
{ "name": "kiosks", "system_model": "HP t640 Thin Client",
  "set": { "disk_free_pct": 5, "disk_free_critical_pct": 2 } }
```

`name` is as configured, or made from what the rule picks. `tags`,
`system_model` and `cpu_model` appear only when the rule gives them. `set` is
threshold name to value.

Each machine carries **`overridden_by`**: the rules that changed how it was
judged, each as `{ "name", "set" }`, holding only the thresholds that rule
supplied — a threshold an earlier rule supplied first is not listed against a
later one. An empty array means the fleet-wide lines applied. A machine's
findings, its stale state and its lifecycle verdict are all judged by its own
lines.

## Drives, disks and firmware

**0.10.0.** Each machine in `/api/snapshot` and `/api/machine/{key}` carries
what the drive, disk and firmware findings read:

| Field | Meaning |
| --- | --- |
| `bios_version`, `bios_date` | The firmware's own version string and its `YYYY-MM-DD` date. Absent for results from before loadbearer 1.6.0, and for runs indexed before 0.10.0 until `scan --reindex`. |
| `worst_drive_wear_pct` | The highest endurance used across every drive of the latest run; or the boot drive's, from the age evidence, where no drive table was recorded. |
| `disk_low_mount`, `disk_low_free_pct`, `disk_low_free_bytes` | The fixed volume with the least free space as a share of its size: which, and how much is free. Removable media and volumes under 8 GiB are left out. |

`/api/machine/{key}` adds **`drives`**: every drive of the latest run, in the
order the document listed them. Each has `position`, `device`, `interface`,
`model`, `power_on_hours`, `power_cycles`, `unsafe_shutdowns`,
`percentage_used`, `available_spare_pct`, `data_written_tb`, `media_errors` and
`critical_warning`. All but the hours may be `null`, and an absent figure is
never read as zero. `drives` is empty for a run from before loadbearer 1.6.0,
for one made without admin or root, and for one indexed before 0.10.0 until
`scan --reindex`.

## Run, OS, memory and security

**0.12.0.** Each machine in `/api/snapshot` and `/api/machine/{key}` carries
what loadbearer 1.9.0 or later records. Every field is optional, and
absent is unknown, never zero.

| Field | Meaning |
| --- | --- |
| `os_distro`, `os_version`, `os_build`, `os_edition` | The OS release in parts, from `machine.os_detail`. |
| `memory_slots`, `memory_populated`, `memory_types` | Slots on the board, slots filled, and the module types present. From `machine.memory`, which a Linux run without root does not have. |
| `run_uuid`, `run_duration_secs` | The run's own ID and how long its benchmarks took, from `run`. The ID names a run; it does not decide which documents are the same, which is still the content hash. |
| `run_collect`, `run_elevated` | The opt-in categories the run was asked for (`uptime`, `elevation`, `security`), and whether it was elevated. |
| `booted_at`, `uptime_secs` | When the machine last booted and how long it had been up **when the run was made**, not now. |
| `firmware_mode`, `secure_boot`, `tpm_present`, `tpm_version`, `disk_encryption`, `disk_encryption_method` | The security posture, from `machine.security`. |
| `disk_encryption_cipher`, `disk_protection` | **0.14.0.** BitLocker's cipher (`xts-aes-256`, `hardware`, …) and its protection, `on` or `off`; `off` on an encrypted volume is BitLocker suspended. Windows only, from `machine.security`. |

The posture fields have three states, and they are not the same. **Not asked:**
the category is not in `run_collect`, and the fields are `null`. This is every
run from before the option existed. **Asked but unreadable:** the category is
in `run_collect` and the field is `null`. **Read:** the field has a value. Nothing
treats "not asked" as off, absent or unencrypted, and `posture=` never matches
it. `disk_encryption` is `encrypted` or `none_detected`; `none_detected` means no
dm-crypt under `/`, not "unencrypted". **0.14.0** adds `not_encrypted`, which
is definitive, and `partly_encrypted` (encryption or decryption in progress or
paused), both Windows only, and the method `bitlocker`. The CLI reads BitLocker
from loadbearer 1.11.0, on an elevated run made with `--collect security`; an
unelevated Windows run, or one from an older loadbearer, is asked but unreadable,
and is never counted as unencrypted. A value this build does not know is shown as
it is and matches no `posture=` filter.

`/api/machine/{key}` adds **`memory_modules`**, one per filled slot, each with
`position`, `size_bytes`, `type`, `form_factor`, `speed_mts` and
`configured_speed_mts`, and gives each run in its history `duration_secs` and
`run_uuid`. A module running below its rated speed is reported, not flagged.

The posture is scoped like everything else: a caller sees it only for machines
they can see. The findings drawn from it are
[`secure_boot_off`](Findings#the-machine) and, from 0.14.0, `disk_not_encrypted`
and `disk_protection_off`.

## Groups, history and the Components tab

All five take the [filter parameters](#filtering), applied exactly as they are
to the snapshot, with the caller's scope applied first — so every count is made
of machines they can see. A malformed request is judged before the fleet is
looked at, and answered `400` with a message that names what is accepted.

### `GET /api/groups`

**0.10.0.** The machines in view grouped by one dimension. `?by=` is `model`,
`cpu`, `os` or `tag:<key>`; left out, it is the system model if any machine in
view recorded one, otherwise the first tag key (alphabetically), otherwise the CPU. Anything else
is a `400`.

The response has `by`, `dimensions` (everything the machines in view could have
been grouped by — a scoped caller is never offered a tag key that only exists on
machines they cannot see), `machines`, `thresholds` and `groups`. Each group:

| Field | Meaning |
| --- | --- |
| `value` | The group's value, or `null` for the machines with none — untagged, or no system model recorded. They are a group of their own, so the groups' `machines` add up to the machines in view. |
| `machines` | How many. |
| `grades`, `median_score`, `p10_score`, `p90_score` | Description: the grade mix and the score spread. |
| `median_cohort_delta_pct`, `with_cohort` | **The headline**: the median, over members that have one, of each machine's difference from the median of identical machines; and how many members it is drawn from. Raw score mostly measures how old a site's hardware is. |
| `thin` | `true` when `with_cohort` is below `min_cohort`: too few to compare. |
| `median_trend_pct`, `with_trend` | The same, for each machine against its own earlier runs. |
| `flagged`, `machines_critical` | Members with a live critical or warning finding, and with a live critical one. |
| `critical`, `warnings`, `info` | Live findings, not machines. |
| `quieted` | `{ acknowledged, snoozed, suppressed }`, as in the summary. |
| `queues` | Findings per queue: `{ machine, measurement, coverage }`. |
| `top_flags` | The commonest critical and warning findings among the members, at most three. |
| `stale`, `median_max_age_months`, `with_age` | Members past their stale line; the median upper-bound age of those whose CPU the launch table knows, and how many that is. |
| `replace`, `repair` | Members whose lifecycle verdict is replace, and repair. |

### `GET /api/timeline`

**0.10.0.** The fleet at each of the last weeks. `?weeks=` is a whole number
from 4 to 26; left out, you get all 26, which is what the server keeps. Anything
else is a `400`. The response is `generated_at`, `weeks` and `points`, oldest
first — fewer than `weeks` plus one when the data does not go back that far.
Each point has `at` (`YYYY-MM-DD`), `machines`, `grades`, `median_score`,
`machines_flagged`, `machines_critical`, `critical`, `warnings` and `info`
(findings, not machines), `queues` and `stale`.

The past is **reconstructed** from the runs already indexed, judged by today's
rules and thresholds, and shown under the tags each machine carries now. It is
judged by the rules alone: triage plays no part. What that means in practice is
in the
[README](https://github.com/issinoho/loadbearer-fleet#what-changed-and-the-fleet-over-time).

### `GET /api/changes`

**0.10.0.** What changed between now and a week, four weeks or thirteen weeks
ago. `?window=` is `1`, `4` or `13`, and left out it is `1`; anything else is a
`400` rather than being rounded. The response:

| Field | Meaning |
| --- | --- |
| `window_weeks`, `from`, `to` | The window, and the two dates compared, `YYYY-MM-DD`. |
| `baseline_empty` | `true` when nothing in view had been measured by `from`. Every list is then empty, rather than the whole fleet being reported as new. |
| `counts` | `new_findings`, `new_machine_findings` and `resolved`, each `{ critical, warning, info }`; and `worsened`, `eased`, `machines_added`, `machines_added_flagged`, `grades_down`, `grades_up`. |
| `new_findings`, `resolved` | Findings that appeared or went away: `machine_key`, `hostname`, `code`, `severity`, `kind`, `headline`, and `new_machine` for one on a machine not yet measured at `from`. |
| `worsened`, `eased` | The same finding at another severity: `machine_key`, `hostname`, `code`, `kind`, `from`, `to`, `headline`. |
| `machines_added` | `machine_key`, `hostname`, `grade`, `flagged`. |
| `grade_changes` | `machine_key`, `hostname`, `from`, `to`, and `direction`: `down`, `up` or `changed`. Down first. |

### `GET /api/distribution`

How one measure is spread across the machines in view: the Components tab's
histogram.

| Parameter | Means |
| --- | --- |
| `measure` | `overall` (the default), a component such as `disk`, or `component/subtest` such as `disk/seq_read`. |
| `config` | A measurement configuration, as `preset\|profile\|baseline\|build_isa`. Left out, the one with the most machines. |
| `split` | A grouping dimension, as `by=` on `/api/groups`: adds each group's p10-to-p90 range and median. |

A malformed `measure` or `split`, a measure no machine in view has, or a
`config` none of them was measured under, is a `400` naming what there is — made
from the caller's own view, so it names nothing they cannot see. The response
holds `measure`, `kind` (`overall`, `component` or `subtest`), `label`, `unit`
(`score`, or the subtest's own unit), `direction` and `direction_note`,
`statistic` (`median` or `peak`, for a subtest), `counted` (`false` for network,
GPU and informational subtests, which are never part of a grade), the `config`
drawn and its `config_label`, every `configurations` option with its machine
count, `machines`, `included`, `left_out`, `median`, `p10`, `p90`, `bins`,
`values` (one per machine drawn), `overall_machines`, `measures` (the picker),
`dimensions`, `split` and `min_cohort`.

**Nothing is left out silently**: `included` and every `left_out` entry add up
to `machines`. Each `left_out` entry has a `reason` — `not_measured`,
`other_configuration`, `other_unit` or `other_statistic` — a machine count and a
`detail`. A split marks groups of fewer than `min_cohort` machines `thin`.

### `GET /api/heatmap`

Every machine in view against every graded component.

| Parameter | Means |
| --- | --- |
| `encoding` | `cohort` (the default): each cell against the same component on identical machines. Or `grade`: the component's grade and score against the reference baseline. |
| `sort` | `overall` (the default, weakest first), `host`, or a graded component. |
| `dir` | `asc` (the default) or `desc`. Machines with no value for the sort go last either way. |

An unknown encoding, a sort that is not a column, or a `dir` that is not `asc`
or `desc` is a `400`. The response holds `encoding`, `sort`, `dir`, `components`
(one column each), `machines` in view, `shown`, `cap`, `weak`, `without_peers`,
`min_cohort` and `rows`. **At most 200 rows** come back, after sorting; `shown`
against `machines` says when there are more, and `weak` counts weak cells across
every machine in view, not only those shown. Each row has `key`, `hostname`,
`grade`, `score`, `cohort_delta_pct` and `cells`; each cell has `component`,
`measured`, `score`, `grade`, `cohort_delta_pct` and `weak`.

`cohort_delta_pct` is `null` where the cohort has fewer than `min_cohort`
measurements of that component: no peer group, which is not the same as average.
**`weak` is the [`component_weak`](Findings#the-machine) finding**, read from the
same rule, so a cell is never unmarked on a machine carrying it.

## Triage

**0.10.0.** `POST /api/triage` acknowledges or snoozes one finding on one
machine, or clears either. It needs a `contributor` or an `admin`, and the
machine has to be within their scope.

```json
{ "machine_key": "SN-WIN-0001", "code": "thermal_limited", "action": "acknowledge",
  "note": "fan replaced on order" }
```

| Field | |
| --- | --- |
| `machine_key`, `code` | The finding: the same rule on the same machine. |
| `action` | `acknowledge`, `snooze` or `clear`. |
| `until` | A snooze, and only a snooze: `YYYY-MM-DD`, UTC, the day the finding comes back. It has to be after today and at most 365 days out; longer than that is a suppression. |
| `note` | Optional. One line of plain text, at most 500 characters. |

The answer is the finding's triage afterwards, read back through the same
projection every view uses:

```json
{
  "machine_key": "SN-WIN-0001",
  "code": "thermal_limited",
  "triage": { "state": "acknowledged", "by": "Local access", "at": "...",
              "note": "fan replaced on order", "severity": "warning" }
}
```

`triage` is `null` when the finding is live, which after a `clear` it is —
unless a suppression rule still holds it, and then it says so.

The checks run cheapest and least revealing first:

| | |
| --- | --- |
| The caller may triage | `contributor` or `admin`. `403` for a viewer. |
| The body is `application/json` | The CSRF defence, as on upload. `400`. |
| The machine is in the caller's view | `404`, the same answer as a machine that does not exist. |
| The rule is one this server raises | `400` if the code is not a rule. |
| The finding is raised on that machine now | `400` for an acknowledge or snooze: one of an absent finding would apply, unannounced, whenever it next appears. `clear` is not asked this. |
| The fields make sense together | `400` for an unknown `action`, a snooze with no `until`, an `until` that is not a date or is out of range, an `until` on an acknowledgement, and a note that is too long or has a control character in it. |

There is one record per finding, so the latest word replaces the one before:
snoozing an acknowledged finding replaces the acknowledgement. A rule that can
raise more than one finding on a machine (`component_weak`) is triaged as one, by
the worst of them. When an acknowledgement or snooze ends is in
[Findings](Findings#acknowledge-snooze-suppress). Every change is logged with who
made it.

### Suppression rules

`GET /api/suppressions` lists the rules the caller may see, as an array. Any
signed-in caller may ask. A rule can name a machine and tag values, so a scoped
caller is shown only the rules that say nothing about machines outside their
scope: fleet-wide rules, rules for a machine they can see, and tag rules that
pick out one of their machines or sit wholly within their scope. An unscoped
caller sees them all. **0.13.0.** Each rule also says `removable`: `true` if this
caller may remove it, `false` for a rule a scoped caller can see but that
reaches wider than their scope. An unscoped caller's are all `true`.

`POST /api/suppressions` makes one, for an **admin**:

```json
{ "code": "partial_run", "note": "known collector quirk" }
```

| Field | |
| --- | --- |
| `code` | Required: a rule code. |
| `machine_key` | One machine. |
| `tags` | Every machine carrying all of these tags, as `{ "site": "edinburgh" }`. The dashboard's **Machines tagged…** (**0.13.0.**) sends this. |
| `note` | Optional, as above. |

Give `machine_key` or `tags`, not both; give neither for the whole fleet.
Unknown fields are refused. The answer is `201` and the rule:

```json
{ "id": 1, "code": "partial_run", "machine_key": null, "tags": null,
  "note": "known collector quirk", "by": "Local access", "at": "...",
  "reach": "fleet", "hostname": null, "removable": true }
```

`reach` is `machine`, `tags` or `fleet`; `hostname` is filled in for a machine
rule. Errors: `403` for anyone but an admin, and **0.13.0.** for a scoped
admin making a fleet-wide rule, or a rule by tag whose tags do not include every
tag of one of their scopes; `400` for a body that is not JSON,
a code that is not a rule, an empty `tags`, a tag with an empty key or value,
both `machine_key` and `tags`, or a bad note; `404` for a `machine_key` not in
the caller's view; and **`409`** when the same rule already exists, naming the
one that does, so it is not made twice and needing to be removed twice.

`DELETE /api/suppressions/{id}` removes one, for an **admin**, and answers `204`
with no body; `403` for anyone else, and **0.13.0.** for a scoped admin removing
a rule they can see but that reaches wider than their scope (`removable` is
`false`). A rule the caller could not see in the list is `404`, as if it did not
exist. With no body there is no content type to
require: the session cookie is `SameSite=Lax`, which a browser does not send on a
cross-site `DELETE`, and a cross-origin `DELETE` is preflighted and nothing here
answers CORS.

## CSV

`GET /api/machines.csv` and `GET /api/findings.csv` are the machine table and
the findings queue as files. They take the [filter parameters](#filtering) and
are projected for the caller exactly as `/api/snapshot` is — the same session
check, the same tag scope, the same filter — so a scoped caller's file holds
their machines and findings and nothing else. An unknown filter value is the
same `400`.

The response is `text/csv; charset=utf-8` with `Content-Disposition: attachment;
filename="loadbearer-fleet-machines-<date>.csv"` (or `-findings-`; the date is
UTC) and `Cache-Control: no-store`. The body starts with a **byte-order mark**,
because Excel on Windows reads UTF-8 without one as the local code page.
`report --csv machines|findings` writes the same rows without it.

The encoding is fixed so a program can read it as well as a person: a header
row, the column order as below, numbers as plain decimals (no thousands
separator, a `.` point), an empty cell for a missing value, times in RFC 3339
UTC to the second, RFC 4180 quoting, and CRLF line ends on every platform.
**A text cell that begins with `=`, `+`, `-`, `@`, a tab or a carriage return is
written with a `'` in front**, so a hostname, tag, note or finding cannot run as
a formula in a spreadsheet. A script reading the file should strip it. Numbers
are never prefixed.

**Machines**, one row each, by hostname: `hostname`, `machine_key`, `key_kind`,
`serial`, `asset_tag`, `system_model`, `cpu_model`, `cpu_cores`, `ram_bytes`,
`os`, `arch`, `grade`, `score`, `cohort`, `cohort_delta_pct`, `trend_pct`,
`lifecycle`, `lifecycle_reason` (the first reason), `lifecycle_remeasure_first`,
`age_estimate_months`, `age_estimate_basis`, `live_critical`, `live_warning`,
`taken_at`, `age_days`, `runs`, `bios_version`, `bios_date`,
`worst_drive_wear_pct`, `drive_power_on_hours`, `disk_low_mount`,
`disk_low_free_pct`, `disk_low_free_bytes` and `overridden_by` (the rule names,
separated by `; `). **0.12.0** adds twenty-four, after those and before the tags:
`os_distro`, `os_version`, `os_build`, `os_edition`, `memory_slots`,
`memory_populated`, `memory_types`, `memory_speed_mts`,
`memory_configured_speed_mts`, `memory_modules`, `run_duration_secs`,
`run_uuid`, `run_collect`, `run_elevated`, `booted_at`, `uptime_secs`,
`firmware_mode`, `secure_boot`, `tpm_present`, `tpm_version`,
`disk_encryption`, `disk_encryption_method`, `last_skip_at` and
`last_skip_reason`. **0.14.0** adds two more, `disk_encryption_cipher` and
`disk_protection`, after `disk_encryption_method` and before `last_skip_at`,
which makes sixty fixed columns in all. In the twelve posture columns
from `run_collect` on, a cell is empty when the run did not ask, `unknown` when it asked and the fact could not
be read, and `not_applicable` where the fact cannot exist (Secure Boot on a
legacy-BIOS boot; the cipher and protection where nothing is encrypted, or on Linux). Then one `tag:<key>` column for each tag key any machine in
the file carries, sorted by key — the prefix means a tag cannot be mistaken for
a fixed column, and a scoped caller's file has columns only for keys their
machines carry.

**Findings**, one row each, most severe first: `severity`, `queue`, `code`,
`hostname`, `machine_key`, `headline`, `detail`, `state` (`live`,
`acknowledged`, `snoozed` or `suppressed`), `triage_by`, `triage_at`,
`triage_until`, `triage_note`, `suppression_rule`, `suppression_reach` and
`severity_when_quieted`; then the machines' `tag:<key>` columns. **It holds every
finding in view** — informational, acknowledged, snoozed and suppressed ones
too, each with its state — however the queue on screen is filtered.

## Comparing runs

```
GET /api/compare?runs=4,2          two runs, by id
GET /api/compare?runs=4,2,7        up to four
GET /api/compare?keys=SN-A,SN-B    the latest run of each machine
```

Every subtest the runs share gets a **direction-adjusted ratio to the first
run**, and those roll up by geometric mean into a figure per component and one
overall. It is built from raw metrics, not from scores, so it does not depend
on the baseline or curve anything was graded against — two machines measured
eight months apart still compare.

The order matters: the first run is the reference, and every ratio is against
it. Over `1.00×` is better *whichever way the metric runs*, so a latency that
halved reads as `2.00×` exactly like a throughput that doubled.

```json
{
  "schema": "loadbearer-fleet.compare/1",
  "runs": [ { "run_id": 4, "label": "FLEET-WIN-01", "taken_at": "...", "comparability": {...} } ],
  "coverage": { "compared": 27, "left_out": 6 },
  "warnings": ["cpu/int_scale_8 is not in every run — left out."],
  "components": [
    { "id": "cpu", "label": "CPU", "graded": true, "rel": [1.0, 0.55],
      "subtests": [ { "id": "int_single", "direction": "higher_is_better",
                      "values": [16016, 11414], "rel": [1.0, 0.71], "scored": true } ] }
  ],
  "overall": { "rel": [1.0, 0.83], "ranking": [0, 1], "summary": "FLEET-WIN-01 leads by 21% …" }
}
```

**What it refuses to compare, and why.** Each of these would produce a
confident number that means nothing, so the subtest is dropped and named in
`warnings` rather than guessed at:

| | |
| --- | --- |
| A subtest with no recorded `direction` | A ratio has no sign without it. Runs indexed before 0.5.3 have none — `scan --reindex` fills them in from the documents. |
| A peak against a median | `representative` says which statistic a value is. Mixing them measures the statistic, not the machine. An *absent* one is a median: the field arrived in loadbearer 1.5.0 and everything older was one. |
| A subtest not in every run | Different loadbearer versions measure different things. |

**`graded` decides what counts.** Network and GPU are measured, shown with
their own ratios, and kept out of the overall figure — they depend on the host,
its drivers and whatever the network is doing. A verdict that counted them
would disagree with the scores on the same page.

**`coverage` is how much the verdict rests on.** A comparison can legitimately
end up with two shared measurements out of thirty, and that result should not
read like one built on all thirty — so the counts travel with it and the
`summary` says so in words when the basis is thin.

**Authorization.** Run ids are small integers a caller can guess, so each one
is resolved to its machine and that machine looked up in the caller's *own*
view. A run belonging to a machine outside their scope is `404`, the same
answer as one that does not exist. The request's own shape — two to four,
no repeats — is judged first, so "that is too many runs" cannot leak as "no
such run".

The same thing at a prompt, for scripting or a diff between two servers:

```bash
loadbearer-fleet compare FLEET-WIN-01 FLEET-LNX-01
loadbearer-fleet compare 4 2 --json
```

## Machine age

**0.7.0+.** Each machine in `/api/snapshot` and `/api/machine/{key}`, and each
run in `/api/compare`, carries how old it is and the evidence behind it:

| Field | Meaning |
| --- | --- |
| `max_age_months_now` | Upper bound on the machine's age **today**, in months: `cpu_launched` to now. The field to rank or compare by — it doesn't depend on when each machine was last measured. |
| `cpu_launched` | `YYYY-MM` the CPU's generation first shipped. The machine was built then or later. |
| `cpu_family` | The generation, as the launch table names it. Descriptive; may be reworded between releases. |
| `age_source` | `recorded` (loadbearer 1.6.0+ recorded it with the run) or `derived` (worked out here from `cpu_model`, for an older run). Absent when the CPU isn't in the table. |
| `max_age_months` | As `max_age_months_now`, but at the run. Snapshot and machine only. |
| `system_model` | "Dell Inc. Latitude 7440", from the firmware. |
| `firmware_dated` | `YYYY-MM` of the firmware the machine was running. |
| `firmware_likely_original` | `true` when the firmware is within a year of the CPU's launch, and so probably what the machine shipped with. Snapshot and machine only. |
| `drive_power_on_hours` | The first drive's power-on hours, as the drive reports them. |
| `drive_wear_pct` | Its endurance used, in percent. Absent for a hard disk. |
| `drive_hours_undercounted` | `true` when the drive averages minutes per power cycle — it stops counting when idle, so its hours are time spent working, not time in service. Consult it before ranking by hours. |

Everything but the `cpu_launched` / `cpu_family` / `age_source` /
`max_age_months*` group needs loadbearer 1.6.0 or later on the machine, and is
absent for older runs rather than guessed. The derivation happens when the
index is read, not when a run is ingested, so a correction to the launch table
reaches every run without `scan --reindex`.

## Power settings

**0.8.0+.** Each machine in `/api/snapshot` and `/api/machine/{key}`, and each
run in `/api/compare`, carries the power settings its run had:

| Field | Meaning |
| --- | --- |
| `on_ac` | `true` on mains, `false` on battery. From loadbearer's gate where the collector used `--not-on-battery`, otherwise from `machine.power` (loadbearer 1.7.0+). Already present before 0.8.0, but then only when a gate was asked for. |
| `power_plan` | The Windows power plan's name, in the machine's display language. |
| `power_mode` | The Windows power mode for the source the run was on — `best power efficiency`, `balanced` or `best performance` — or, with no `power_plan`, the Linux platform profile (`low-power`, `balanced`, `performance`). |
| `power_held_back` | What in the settings held the run back, battery power aside: an array of descriptive strings in snapshot and machine, one comma-joined string in compare. Key on whether it's empty. |

All need loadbearer 1.7.0 or later on the machine, and are absent (or, for
`power_held_back`, empty) for older runs.

## Submitting a result

```bash
curl -sS https://fleet.example.com/api/upload \
  -H 'Content-Type: application/json' \
  --data-binary @FLEET-WIN-01-20260911T163000.json
```

```json
{ "outcome": "added", "machine_key": "SN-WIN-0001", "hostname": "FLEET-WIN-01" }
```

`outcome` is `added` or **`already indexed`** — and the second is a normal
answer rather than a failure. Ingest is idempotent by content, so sending the
same document twice is a question already answered. That makes retrying safe:
a client that is unsure whether its last attempt landed can simply send again.

### Run status records

**0.12.0.** loadbearer 1.9.0 or later posts a **run status record** to
the same endpoint when a scheduled run is skipped because the machine was on
battery or busy. Before 0.12.0 the endpoint knew only results and answered
`400`, so an older server refuses the record.

```json
{
  "schema": "loadbearer.run-status/1",
  "timestamp": "2026-11-14T22:00:03Z",
  "status": "skipped",
  "reason": "on_battery",
  "detail": "skipped: the machine is on battery",
  "hostname": "lab-pc-014",
  "identity": { "serial": "SN-LAB-0014" },
  "tags": { "site": "glasgow" }
}
```

```json
{ "outcome": "recorded", "machine_key": "SN-LAB-0014", "hostname": "lab-pc-014" }
```

Only `schema` and `timestamp` are required. `status` is `skipped` and `reason` is
`on_battery` or `busy` so far; both are open strings. The record goes through
every check a result does, tag scope included, and is filed under the key a
result from that machine gets. It is kept as one file per machine,
`status-<hash>.json` in `upload_dir`, replaced by a newer record. An older record
is acknowledged and dropped, and the answer is `recorded` either way. A scan reads
these files into the index, and `scan --reindex` rebuilds them. A status file is
not counted as rejected.

What it changes:

- **`last_skip`** on a machine in `/api/snapshot`, with `at`, `reason` and
  `detail`, only when the record is newer than the machine's latest run. It is
  in the live view only, never in a reconstructed past week. The machine's
  [`stale`](Findings#the-data-we-hold) finding says why the last attempt did
  not measure.
- **`unmeasured`**, a top-level list in `/api/snapshot` (and `summary.unmeasured`,
  the count) of machines that have only ever been skipped and have no result.
  Each has `key`, `hostname`, `tags`, `at`, `reason` and `detail`. It is scoped
  and filtered with the machines, shows on the Overview as a **Tried, never
  measured** card when there is one, and is not a finding. `report` prints one
  line for them, with the count and no names, under the count of machines that
  need attention; `report --json` carries the list. The printed report in the
  browser (`#/report`) does not list them.
- **`status_records_total`** and **`machines_unmeasured`** in
  [Metrics](Metrics).

### Ingest tokens

The example above is a person's browser session in `curl` clothing. A machine
submitting its own result overnight has no session and nobody to sign in, so it
gets a bearer credential of its own. Generate it on any machine with the
binary — no config needed, nothing written:

```
loadbearer-fleet token new --name site-glasgow --tag site=glasgow
```

That prints the secret once, `lbf_` and 32 random bytes, for the machines, and
an entry for the config that holds only its SHA-256:

```toml
[[ingest.tokens]]
name = "site-glasgow"
token_sha256 = "57be38ae..."

# Optional. Same meaning as on a grant: this token may only submit results
# carrying these tags. Absent means the whole fleet.
# tags = { site = "glasgow" }

# Optional. Submissions a minute, in place of upload_limit_per_minute.
# limit_per_minute = 600

# Optional. The last day, UTC, it is accepted.
# expires = 2027-06-30
```

The server only ever has to recognise a token, never produce one, so it need
not hold it — and the digest is not itself accepted, so a copy of the config is
not a credential. A plain `token = "..."` of at least 32 characters still
works, for configs that predate this.

```bash
curl -sS https://fleet.example.com/api/upload \
  -H "Authorization: Bearer $FLEET_TOKEN" \
  -H 'Content-Type: application/json' \
  --data-binary @result.json
```

**A token may write and may not read.** This is a property of the code rather
than an intention: `/api/upload` is the only route that accepts one, and every
reading route wants a session and never looks at an `Authorization` header at
all. A token presented to `/api/snapshot` is a `401`, the same as no credential.
So a token leaking out of a deployment script leaks a write path, not the
estate.

The rest of it:

| | |
| --- | --- |
| It is a `contributor`, always | Not configurable. A credential in a script submits results; an administrator is a person. |
| `name` is the record | It appears as `token:<name>` in `uploaded_by` and in the log line, so a run can be traced to the credential that sent it. Names are unique, and configuration refuses two the same — revoking has to be unambiguous. |
| `tags` scope it | Exactly as they scope a person, through the same `scopes_allow`. A scoped token submitting for another site is a `403`. |
| Revoking is deleting | Remove the entry and restart. There is no store to clean up: the tokens are the configuration. |
| `expires` stops it on a date | Accepted through that day, UTC, and refused the day after with `401` and `{"error":"that ingest token expired after 2027-06-30; ask for a new one"}` — a different message from an unknown token, because the fix is different. The server also warns at startup about any that have lapsed. |
| `limit_per_minute` is its own | In place of `upload_limit_per_minute`, for this token only. See [below](#how-fast-you-may-submit). |
| Refusals are counted | `loadbearer_fleet_ingest_tokens_refused_total{reason="unknown"\|"expired"}`, and a log warning at most once a minute with a count. A rising count is machines whose results are not arriving. |
| 32 characters minimum | For a plain `token`. Refused at startup below that, with the command that generates one. A guessable bearer credential reachable from every machine in the estate is not worth a warning. |
| It needs `upload_dir` | Tokens with nowhere to put a result are refused at startup, rather than at the first submission with an error about a setting whoever holds the token cannot see. |

**A wrong token is fatal, not a reason to fall back to the cookie.** If a
request carries `Authorization: Bearer` and the token is not one this server
knows, it is refused there — even in a browser signed in as somebody who could
have uploaded anyway. Falling through would mean a revoked token carried on
working for as long as a session sat beside it.

**loadbearer 1.8.0 and later can send one**, when asked:
`run --upload https://fleet.example.com/api/upload --upload-token-file FILE`
posts the result when the run finishes. The token is read from a file or
`LOADBEARER_UPLOAD_TOKEN`, never from the command line or the URL; plain
`http://` is refused except to loopback, and redirects are not followed. A
failed upload exits `4`, with `--output` already written. Without `--upload`,
collecting the file and posting it remains a step your deployment tool owns.
[Uploading from loadbearer](Uploading-from-loadbearer) walks through it.

**Six things have to be true**, checked in this order — cheapest and least
revealing first. The first two are answered while only the headers have been
read, which is what keeps a refusal cheap for the server as well as quick for
the caller:

| | |
| --- | --- |
| The caller is somebody | A session, or an ingest token that is known and not past its `expires`. `401` — and an unrecognised or expired token stops here rather than falling back to whatever session sat beside it. |
| It is not going too fast | A cap per credential, with a `Retry-After`. `429`, and see [below](#how-fast-you-may-submit) |
| The server has an `upload_dir` | Unset means uploading is off entirely, whatever anybody's role says. `400` |
| The caller may upload | `contributor` or `admin`, whether that is a person or a token. `403` |
| The body is `application/json` | A cross-origin form can only send urlencoded, multipart or plain text, so this is the second lock after `SameSite=Lax`. `400` |
| It parses, and it is in scope | A document that is neither a `loadbearer.result/1` nor a `loadbearer.run-status/1` is refused in the parser's own words, before a byte of it is written. `400`, `403` for a scope, or `413` for a status record over 64 KB |

The body is capped at **16 MB**, the same limit the scanner applies to a file
on disk. A result is about 40 KB.

### Where it goes, and why that matters

An uploaded document becomes **an ordinary file in the collection folder**,
under `upload_dir`, which configuration requires to sit inside it. That is not
tidiness: the index is derived and
[documented as safe to delete](https://github.com/issinoho/loadbearer-fleet#upgrading),
so an upload stored anywhere else would be destroyed by a rebuild. Inside the
folder, a rescan finds it again like any other result.

The filename is built from the **document**, never from the request:

```
FLEET-WIN-01-20260911T163000-de1af510.json
```

Hostname, the document's own timestamp, and eight characters of the content
hash. A hostname is attacker-controlled text, so everything that is not plainly
a filename character becomes a hyphen — `../../etc/cron.d/x` produces a
hyphenated string that stays exactly where it was put.

### Scope applies to writing as well as reading

A contributor whose grant carries `tags` may only submit results carrying those
tags. It is the same `scopes_allow` that decides which machines they can *see*,
called from both places, so the two can never drift apart.

Two consequences worth knowing before you rely on it:

- **A scoped contributor must submit tagged results.** An untagged document
  matches no scope and is refused — if authority is defined by a tag, something
  carrying none cannot be shown to be yours. Whoever runs loadbearer has to
  pass `--tag`.
- **It is containment, not prevention.** The tags are checked against what the
  uploader sent, so a Glasgow contributor can still fabricate a machine tagged
  `site=glasgow`. What this stops is them reaching Edinburgh. An unscoped
  contributor is unconstrained, as an empty scope means the whole fleet
  everywhere else.

### How fast you may submit

`[server] upload_limit_per_minute` — 120 by default, zero for no limit — is the
most results **one credential** may submit per minute, and a token's own
`limit_per_minute` replaces it for that token. One token per site is one bucket
for every machine at the site, so give it roughly the number that finish in the
same minute, or spread them with loadbearer's `--jitter`. Over the limit, the
answer is `429` with a `Retry-After` in seconds:

```
HTTP/1.1 429 Too Many Requests
retry-after: 30
```

**Come back and resend.** Ingest is idempotent by content, so a client that is
unsure whether an earlier attempt landed loses nothing by sending again — the
answer is `already indexed`. A client that treats `429` as fatal throws away a
result instead.

This is a safety valve, not a defence. What it stops is a script retrying on a
timer somebody misread, or a leaked token filling a disk 40 KB at a time. It is
not DoS protection: that is the reverse proxy's job, and an unauthenticated
flood never reaches this, because a request with no credential is refused
before there is anything to count it against.

| | |
| --- | --- |
| Counted per credential | A person's subject, or a token's name. Never per address — behind a reverse proxy every request arrives from the proxy, and `X-Forwarded-For` is whatever the client wrote, so an address-keyed limit is either one bucket for the whole world or a limit the caller picks for themselves. |
| Idle time banks, up to a minute's worth | A fleet does not submit evenly. A rollout for two thousand machines at nine o'clock takes the first minute's worth at once and the rest at the sustained rate, each refusal saying when. |
| Refusals are free | A `429` takes no allowance, so a client hammering flat out cannot hold itself at zero — it recovers at the same rate as one that waited. |
| One credential cannot slow another | Separate buckets. A runaway script does not stop a person uploading from the dashboard. |
| A refusal costs the headers, not the body | The check runs at the point the caller is identified, which is *before* the body is read at all — so a credential in a loop cannot make the server buffer a 16 MB document per attempt. It is the reason the limit is applied where it is rather than beside the other checks. |

`loadbearer_fleet_uploads_rate_limited_total` counts the refusals — see
[Metrics](Metrics). It should be flat at zero.

`uploaded_by` and `uploaded_at` are recorded against the run and shown on the
drilldown. **They do not survive an index rebuild** and cannot — afterwards the
run arrived as a file like any other. The durable record is the log line
written at the time, which names the subject and the machine.

## Errors

Failures return the message, not a blank page: the readers are the people
running the estate, and a bare 500 wastes their afternoon. A message can name a
path or a config field, which is a deliberate trade.

```
$ curl -si http://127.0.0.1:8787/api/machine/nope | head -1
HTTP/1.1 404 Not Found
no machine keyed "nope" in the index
```

## Headers

Every asset comes from the binary — no CDN, no font service, nothing fetched at
runtime — which is what lets the policy be this tight and mean it:

```
content-security-policy: default-src 'self'; img-src 'self' data:; object-src 'none';
                         base-uri 'none'; frame-ancestors 'none'; form-action 'self'
x-content-type-options: nosniff
referrer-policy: no-referrer
cross-origin-opener-policy: same-origin
```
