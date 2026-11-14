# Metrics

Prometheus exposition on `/metrics`, off unless you ask for it:

```toml
[metrics]
enabled = true
token = "a long random string"
```

Behind a bearer token when one is set — a scrape has no session and cannot get
one, so the token is the whole control. Enabling metrics **without** a token on
a non-loopback bind is refused rather than warned about.

```
curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8787/metrics
```

Every name below is prefixed `loadbearer_fleet_`.

## Alert on these three

| Metric | What it means when it fires |
| --- | --- |
| `scan_last_success_timestamp_seconds` | **Collection has stopped.** The failure that hides every other one, because a dashboard full of yesterday's green looks exactly like a healthy estate. |
| `newest_run_age_seconds` | The **machines** have stopped reporting — a different fault from this service having stopped reading, and it needs a different person to fix it. Absent while the index holds no run. |
| `scan_files_rejected` | Something is writing files this cannot parse. One is a truncated upload; a hundred is a broken collector. A run status record's `status-<hash>.json` file is not a rejected file and is not counted here. |

**Alert on absence as well as age.** The four `scan_*` detail metrics —
`scan_last_success_timestamp_seconds`, `scan_files_seen`,
`scan_files_ingested`, `scan_files_rejected` — are only emitted once a scan has
succeeded. A process that has never managed to read the folder does not export
a stale timestamp, it exports nothing at all, so a rule written only as
`time() - scan_last_success_timestamp_seconds > 3600` stays silent through
exactly the outage it was written for:

```promql
absent(loadbearer_fleet_scan_last_success_timestamp_seconds)
  or time() - loadbearer_fleet_scan_last_success_timestamp_seconds > 3600
```

`scans_total` and `scan_failures_total` are always present, so the ratio
between them is the other useful signal — a share that is intermittently
unreachable increments both.

## The fleet

| Metric | Type | What it counts |
| --- | --- | --- |
| `machines` | gauge | Machines in the index. |
| `runs` | gauge | Result files indexed. |
| `machines_unmeasured` | gauge | **0.12.0.** Machines that have told the server a scheduled run was skipped and have never been measured. Not counted in `machines`, which counts machines with a result. Not a finding. |
| `machines_flagged` | gauge | Machines carrying at least one warning or critical finding, **whether or not anybody has acknowledged, snoozed or suppressed it**. Counts **machines, not findings** — one machine can raise several, and the number you report upwards is how many need attention. |
| `machines_flagged_live` | gauge | The same, counting only findings nobody has quieted. What the dashboard's headline shows. |
| `machines_by_grade` | gauge | Labelled `grade="S".."F"`, and `grade="unrecognised"` if a result carries a grade this build does not know. Against the reference baseline, so it tracks the age of the estate as much as its condition. |
| `findings` | gauge | Labelled `severity="critical"/"warning"/"info"`. Counts **every** open finding, whether or not it has been acknowledged, snoozed or suppressed. |
| `findings_live` | gauge | Labelled `severity="critical"/"warning"/"info"`. Open findings that nobody has [acknowledged, snoozed or suppressed](Findings#acknowledge-snooze-suppress). |
| `findings_quieted` | gauge | Labelled `state="acknowledged"/"snoozed"/"suppressed"`. Open findings somebody has quieted, by how. |
| `score` | gauge | Labelled `quantile="0.1"/"0.5"/"0.9"`. Not a histogram — these are the percentiles the dashboard shows. `NaN` when there are no machines. |
| `cohorts` | gauge | Distinct hardware-and-configuration groups. |
| `cohorts_comparable` | gauge | Those with enough members for their median to be worth anything. The gap between this and `cohorts` is how much of the estate has no peer comparison. |
| `configurations` | gauge | Distinct measurement configurations. **More than one means part of the estate cannot be compared with the rest** — usually a `--duration` that drifted between deployment rings. |

### Which to alert on

**`findings` and `machines_flagged` have always counted every finding, and
still do**, so an alert written on them means what it did when it was written.
A finding somebody has acknowledged is still in them.

If an acknowledgement, a snooze or a suppression should **silence** the alert,
write it on `findings_live` or `machines_flagged_live` instead: those leave the
quieted findings out, and are the numbers the dashboard's headline and its
critical and warning counts show. `findings_quieted` says how many have been
set aside, and how.

```promql
loadbearer_fleet_findings_live{severity="critical"} > 0
```

Like every metric here these are fleet-wide: computed unscoped, whatever any
one person's sign-in scope allows them to see.

## Data quality

One gauge per coverage problem, so a collection fault is alertable rather than
something you notice on the dashboard eventually.

| Metric | What it counts |
| --- | --- |
| `machines_stale` | Last result older than the machine's own `stale_days` — the fleet-wide value, or the one a [threshold override](Findings#different-lines-for-some-machines) gives it. |
| `machines_thermally_limited` | Last run's figures are what the chassis sustains, not what the silicon can do. |
| `machines_partial_run` | Last run did not complete everything it was asked to. |
| `machines_weak_identity` | Attributed by an identifier that does not survive a reimage. |
| `machines_without_peer_group` | No cohort large enough to compare them against. |

Each has a matching [finding](Findings), so a number here can be turned into a
list with `report --json` or `?flag=`.

## The process

| Metric | What it is |
| --- | --- |
| `build_info` | Always 1; labelled `version` (a bare semver) and `build` (the commit, `-dirty` if the tree was not clean). The version alone cannot identify a build — every commit between two releases reports the same one. |
| `uptime_seconds` | How long this process has been running. A restart is also a sign-out, since sessions are in memory. |
| `scans_total` | Folder scans attempted since startup. |
| `scan_failures_total` | Scans that could not be completed at all — an unreachable share, rather than one unreadable file. |
| `uploads_total` | Results accepted through `POST /api/upload` since startup, new or already indexed. Zero on an estate that collects through a share, which is the normal case. |
| `status_records_total` | **0.12.0.** [Run status records](HTTP-API#run-status-records) accepted through `POST /api/upload` since startup, whether or not each replaced the one held. Counted apart from `uploads_total`. |
| `uploads_rate_limited_total` | Submissions refused for going too fast. Nothing here is routine: steadily above zero is a client in a loop, or a credential worth revoking. |
| `ingest_tokens_refused_total` | Labelled `reason="unknown"/"expired"`. Submissions refused because their [ingest token](HTTP-API#ingest-tokens) was not accepted — a revoked, mistyped or foreign token, or a rotation nobody carried out. Either rising means machines whose results are not arriving. |
| `notifications_total` | Labelled `event="findings.critical"/"digest"` and `result="sent"/"failed"/"dropped"`. Webhook deliveries since startup — see [Notifications](Notifications). `failed` is a receiver that refused or never answered, after three tries; `dropped` is an event never sent because too many were already waiting. Every combination is present and zero when no webhook is configured, so an alert on `failed` has a series to watch before the first failure. A `failed` that rises means alerts are not reaching anybody, which is worth an alert of its own through some other route. |

## Nothing per-machine, deliberately

No hostname, serial, asset tag or cohort ever appears in a label. Two reasons,
and both are the kind that do not get better with scale:

- **A metrics store is usually less protected than this service is.**
  Per-machine series would copy the estate's inventory into it.
- **Cardinality.** It would multiply the fleet's size by every label, and the
  fleet is the thing that grows.

The dashboard is the place to ask about a machine. This is the place to ask
whether the dashboard can be trusted.

It is still not nothing: fleet size, grade distribution and how much of the
estate is failing are all inferable from these numbers. That is why the token
exists.
