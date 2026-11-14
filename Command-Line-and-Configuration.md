# Command line and configuration

Generated from the definitions in the source by `loadbearer-fleet reference`, so it cannot drift from what the binary accepts. If this page and `--help` ever disagree, `--help` is right and this page is stale — please open an issue.

## What wins

Settings come from three places, and the nearer one wins: **the command line**,
then **the configuration file**, then the built-in default. Logging has a fourth
in front of the others — `RUST_LOG` beats `--log-level` beats `[log] level` —
because the environment is what someone reaches for while debugging a service
they cannot easily reconfigure.

Two things about paths in the configuration file, both of which exist because a
service does not start where you do — Windows starts one in `System32` and
systemd in `/`:

- **Relative paths resolve beside the configuration file**, not against the
  working directory, so the answer is the same however the process was started.
- **`service install` refuses a relative `--config`**, for the same reason.

## Commands

| Command | What it does |
| --- | --- |
| [`scan`](#loadbearer-fleet-scan) | Index a folder of result files, then report what it found. |
| [`status`](#loadbearer-fleet-status) | What's in the index right now. |
| [`report`](#loadbearer-fleet-report) | Executive summary, cohorts and red flags across the whole index. |
| [`serve`](#loadbearer-fleet-serve) | Serve the web dashboard. |
| [`forget`](#loadbearer-fleet-forget) | Remove a machine from the index, the documents archived for it, and what has been recorded about its findings. |
| [`compare`](#loadbearer-fleet-compare) | Compare two to four runs head to head. |
| [`backup`](#loadbearer-fleet-backup) | Take a consistent copy of the index and the state file, safe to run while it is serving. |
| [`init-config`](#loadbearer-fleet-init-config) | Print a starter configuration file, placeholders included. |
| [`token`](#loadbearer-fleet-token) | Ingest tokens: the credentials machines submit their own results with. |
| [`reference`](#loadbearer-fleet-reference) | Print the command-line and configuration reference as Markdown. |
| [`check-auth`](#loadbearer-fleet-check-auth) | Contact the identity provider and report what the settings resolve to, so a wrong tenant fails at deploy time rather than at first sign-in. |
| [`notify`](#loadbearer-fleet-notify) | The `[notify]` webhook. |
| [`service`](#loadbearer-fleet-service) | Run as a service. |

## Global options

Accepted by every command, and shown once here rather than repeated below.

| Option | What it does |
| --- | --- |
| `--index <FILE>` | Where the index lives. Derived data — safe to delete. Overrides the config file. |
| `--config <FILE>` | Configuration file. Written by `init-config`. |
| `--log-level <LEVEL>` | Overrides the config file. `RUST_LOG` overrides both. |

## `loadbearer-fleet scan`

Index a folder of result files, then report what it found.

| Argument | Required | What it is |
| --- | --- | --- |
| `DIR` | no | Folder to walk. A local path or a UNC share. Optional when the configuration names a `collection_dir`, which is the folder this would be scanning anyway. |

| Option | What it does |
| --- | --- |
| `--reindex` | Re-read every document, including the ones already indexed. A scan skips a file whose contents it has seen before, which is what keeps a large share cheap to rescan — and what stops a field this version records from ever appearing for an older run. This rebuilds those runs from the same documents. Slower, and safe to repeat. |

## `loadbearer-fleet status`

What's in the index right now.

## `loadbearer-fleet report`

Executive summary, cohorts and red flags across the whole index.

Machines that have only ever reported a skipped run have no result, so they are counted on one line, not listed; `--json` carries the list.

| Option | What it does |
| --- | --- |
| `--json` | Emit the whole snapshot as JSON — the same shape the web UI will consume, so what the dashboard shows can be diffed and scripted. |
| `--all` | Show informational flags too, and the findings somebody has acknowledged, snoozed or suppressed, each with what was said. Off by default: on a small or varied estate almost every machine carries an informational flag, and burying two critical findings under forty notices is how a dashboard stops being read. |
| `--by <DIMENSION>` | Group the machines instead: `model`, `cpu`, `os`, or `tag:<key>` for one of the tags the deployment tool passed (`tag:site`). Each group is compared by the median of its members' standing against identical machines, not by raw score — so a site with old hardware is not mistaken for a site with a problem. With `--json`, the same document `/api/groups` sends. |
| `--changes <WEEKS>` | What changed since 1, 4 or 13 weeks ago (1 if no number is given): findings new, resolved, worse or eased, machines added, grades moved. The past is reconstructed from the runs the index already holds — each machine as it was last measured by then, judged by today's rules — so it needs nothing recorded in advance. With `--json`, the same document `/api/changes` sends; `--all` lists informational changes too. |
| `--lifecycle` | What to do about each machine: the replace, repair and investigate candidates, each with the reasons its verdict rests on (`--all` adds the machines to watch). A short rule over the findings and the best estimate of each machine's age — replace a failing or old-and-struggling machine, repair a part, investigate one slower than its own hardware should be — and a verdict resting on a run with a measurement caveat says to re-measure first. With `--json`, every machine that is not "keep", with the counts. |
| `--distribution <MEASURE>` | How one measure is spread across the fleet: `overall`, a component (`disk`), or a component and one of its subtests (`disk/seq_read`). Drawn from one configuration — the one with the most machines — because a number is only comparable with another measured the same way; the machines left out are counted, with the reason, and the other configurations listed. A subtest is its raw value in its own unit. With `--json`, the same document `/api/distribution` sends. |
| `--heatmap` | Every machine against every graded component: each component against the same component on identical machines, weakest machine first, with the weak components marked. With `--json`, the same document `/api/heatmap` sends, which holds at most 200 machines and says how many there were. |
| `--csv <TABLE>` | The machine table or every finding as CSV: `machines` or `findings`. The same rows and columns as `/api/machines.csv` and `/api/findings.csv`, without the byte-order mark the download carries for Excel. Findings include informational and quieted ones, each with its state, whatever `--all` says: a spreadsheet can filter a row out, but not back in. A text cell starting `=`, `+`, `-` or `@` is prefixed with `'` so a spreadsheet does not run it. |

## `loadbearer-fleet serve`

Serve the web dashboard.

| Argument | Required | What it is |
| --- | --- | --- |
| `DIR` | no | The collection folder. Scanned on startup, and again whenever an admin hits Rescan. Overrides the config file; omit both to serve an existing index read-only. |

| Option | What it does |
| --- | --- |
| `--bind <ADDR>` | Address to listen on. Overrides the config file. |
| `--allow-remote` | Listen on a network interface anyway, without sign-in or without TLS. The refusal message explains what you are agreeing to. |
| `--no-scan` | Skip the startup scan and serve whatever the index already holds. |

## `loadbearer-fleet forget`

Remove a machine from the index, the documents archived for it, and what has been recorded about its findings.

For a decommissioned machine, or a removal request. Deleting its result file from the collection folder is not enough on its own: a scan only ever adds, so the run stays indexed until something removes it. Its acknowledgements, snoozes and the suppressions naming it alone go from the state file too; rules by tag or across the fleet stay. Its run status record goes as well, so a machine that was only ever skipped can be forgotten the same way; a status file still in the upload folder is listed, since the next scan would read it again.

| Argument | Required | What it is |
| --- | --- | --- |
| `MACHINE` | yes | Hostname, or the machine key shown in the dashboard. |

| Option | What it does |
| --- | --- |
| `--dry-run` | Say what would go, change nothing. |

## `loadbearer-fleet compare`

Compare two to four runs head to head.

The verdict comes from raw metrics rather than from scores, so it does not depend on the baseline anything was graded against — which is what makes it usable across machines measured months apart. Anything that would make the numbers mean something else is left out and named: a subtest missing a direction, a peak against a median, a component that is measured but never graded.

| Argument | Required | What it is |
| --- | --- | --- |
| `MACHINE\|RUN` | no | Machines, or run ids. A bare number is a run id; anything else is a machine name, meaning its most recent run. Name the same machine twice with two run ids to compare it against its own past. |

| Option | What it does |
| --- | --- |
| `--json` | Emit the whole comparison as JSON, the same shape `/api/compare` sends. |

## `loadbearer-fleet backup`

Take a consistent copy of the index and the state file, safe to run while it is serving.

For a backup agent to call. The collection folder is the thing actually worth backing up — this covers the run history the index holds that the folder may not, when a collector overwrites one file per machine, and the acknowledgements, snoozes and suppressions, which nothing else holds. The state file's copy is written beside FILE with `.state` before its extension: `fleet.db` and `fleet.state.db`.

| Argument | Required | What it is |
| --- | --- | --- |
| `FILE` | yes | Where to write the snapshot. Neither it nor its `.state` sibling may already exist. |

## `loadbearer-fleet init-config`

Print a starter configuration file, placeholders included.

## `loadbearer-fleet token`

Ingest tokens: the credentials machines submit their own results with.

### `loadbearer-fleet token new`

Generate an ingest token: the secret, once, for the machines, and an `[[ingest.tokens]]` entry for the config that holds only its digest.

Nothing is written anywhere. The server reads tokens at startup, so paste the entry into the config and restart it.

| Option | What it does |
| --- | --- |
| `--name <NAME>` | What the token is for — a site, a ring, a deployment tool. It is what the log shows against everything the token submits, and what you revoke it by. |
| `--tag <KEY=VALUE>` | Only accept results carrying this tag, as KEY=VALUE. Repeat for more than one. loadbearer must be run with the same `--tag`. |
| `--expires <DATE>` | The last day, UTC, the token is accepted, as YYYY-MM-DD. |
| `--limit-per-minute <N>` | Submissions a minute for this token, in place of the server's `upload_limit_per_minute`. A token shared by a whole site wants roughly the number of its machines that finish in the same minute. |

## `loadbearer-fleet reference`

Print the command-line and configuration reference as Markdown.

Generated from the definitions in this binary, so it describes the version you are holding rather than whatever the documentation says. The wiki page is this output.

## `loadbearer-fleet check-auth`

Contact the identity provider and report what the settings resolve to, so a wrong tenant fails at deploy time rather than at first sign-in.

## `loadbearer-fleet notify`

The `[notify]` webhook.

### `loadbearer-fleet notify test`

Send a `test` event to the configured webhook and say what it answered, so the wiring can be checked without waiting for a drive to fail.

The same client, signature and retries as a real event. The payload says nothing about the fleet. Exits non-zero if the receiver did not answer with a 2xx.

## `loadbearer-fleet service`

Run as a service.

### `loadbearer-fleet service run`

The entry point the Windows service controller calls. Not meant to be run by hand — use `serve` for that.

| Option | What it does |
| --- | --- |
| `--allow-remote` | Passed through from `service install`, which records it in the service's own command line so the refusal is agreed to once at install time rather than on every start. |

### `loadbearer-fleet service install`

Register the Windows service. Needs an elevated prompt.

| Option | What it does |
| --- | --- |
| `--account <DOMAIN\USER>` | The account to run as. Omitted means LocalSystem, which reaches a network share as the machine account. |
| `--password <PASSWORD>` | Password for --account. Prompted for by the service controller if omitted for an account that needs one. |
| `--allow-remote` | Record the non-loopback agreement in the installed service's command line, so `service run` carries it. Same meaning, and the same warning, as `serve --allow-remote`. |

### `loadbearer-fleet service uninstall`

Remove the Windows service. Leaves the index and the config alone.

### `loadbearer-fleet service preflight`

Check everything a service needs before installing one.

The hardened unit will not start unless the account and the directories it names already exist, and systemd reports those as `217/USER` and `226/NAMESPACE` — codes that say nothing about the cause. This checks them while you can still read the answer.

| Option | What it does |
| --- | --- |
| `--user <USER>` | The user the unit will run as. Must match `service unit --user`. Defaults to `loadbearer-fleet`. |

### `loadbearer-fleet service unit`

Print a systemd unit for this configuration.

| Option | What it does |
| --- | --- |
| `--user <USER>` | The user to run as. Defaults to `loadbearer-fleet`. |

## The configuration file

Everything above can also be set on the command line; the file exists because a
service has no command line anyone reads, and because the sign-in settings are
too many to be flags.

`loadbearer-fleet init-config` writes the file below. It is the reference as
well as the starting point — this section embeds its output verbatim, so the
comments here are the ones the binary itself emits.

```toml
# loadbearer-fleet configuration.
#
# Start it with:  loadbearer-fleet serve --config loadbearer-fleet.toml
# Check the identity provider settings without waiting for a user to try:
#                 loadbearer-fleet check-auth --config loadbearer-fleet.toml

[server]
# The address to listen on. Leave this on loopback and put a reverse proxy in
# front of it for TLS; the dashboard does not terminate TLS itself.
bind = "127.0.0.1:8787"

# The URL your users actually type. Behind a proxy this is the proxy's URL, not
# the bind address: the sign-in redirect is built from it, and https here is
# what lets the session cookie be marked Secure.
public_url = "https://PUT-THE-HOSTNAME-USERS-REACH-THIS-ON-HERE"

# The folder your deployment tool drops loadbearer result files into.
collection_dir = 'PUT-THE-PATH-TO-YOUR-RESULTS-SHARE-HERE'

# Derived data: delete it and it rebuilds from the folder above. If an upgrade
# ever changes its internal shape, the old file is renamed rather than dropped -
# see "Upgrading" in the README, because what that costs you depends on whether
# your collector keeps a file per run.
index = "fleet-index.db"

# Optional. Where acknowledgements, snoozes and suppressions of findings are
# kept. Unset, it sits beside the index, named after it: fleet-index.db keeps
# its state in fleet-index.state.db.
#
# Unlike the index this is NOT derived and NOT safe to delete: it is what
# people have recorded about the findings, and nothing in the collection
# folder can bring it back. `backup` copies it beside the index snapshot; back
# it up with whatever backs up this server. A version this release does not
# understand is refused at startup rather than set aside or recreated.
#
# state = 'PUT-THE-PATH-FOR-THE-STATE-FILE-HERE'

# Optional. Keeps a gzipped copy of every result document this indexes, named
# by its SHA-256, at about 8 KB per run.
#
# Worth setting when your collector overwrites one file per machine, because
# then the collection folder holds only the latest result and the index is the
# only record of everything earlier. With this set, that record is in files
# again: the index goes back to being disposable, backups see immutable files,
# and moving to another server is a copy rather than a migration. Leave it
# unset if your collector already writes a file per run - it would only be
# storing a second copy of what you already keep.
#
# archive_dir = 'PUT-THE-PATH-FOR-THE-DOCUMENT-ARCHIVE-HERE'

# Optional, and off unless set: where results submitted through the dashboard
# are written. Without it nobody can upload, whatever their role says.
#
# It must sit *inside* collection_dir, and is refused at load if it does not.
# An uploaded result has to become an ordinary file in the folder that gets
# scanned - anywhere else and it exists only in the index, so the rebuild this
# documentation calls safe would quietly destroy it. Files are named by the
# SHA-256 of their contents, never by anything the uploader sent.
#
# Uploading also needs a grant with role = "contributor" or "admin", and the
# service account needs write access to this directory.
#
# upload_dir = 'PUT-THE-PATH-FOR-UPLOADED-RESULTS-HERE'

# The most results one credential may submit per minute. Zero is no limit.
#
# A safety valve rather than a defence: it stops a script retrying on a timer
# somebody misread, or a leaked token filling the disk 40 KB at a time. Counted
# per person or per token, never per address - behind a reverse proxy every
# request arrives from the proxy, so an address is either everybody or whatever
# the caller claims.
#
# Idle time banks up to a minute's worth, so a rollout for two thousand
# machines at nine o'clock gets the first minute's worth at once and the rest
# at the sustained rate, each refusal saying when to come back. Retrying is
# safe: ingest is idempotent by content, so a document that did land is
# answered as already indexed rather than stored twice.
upload_limit_per_minute = 120

# How often to re-read the collection folder by itself. This is what makes it a
# service rather than a command: a dashboard that only refreshes when somebody
# happens to click is out of date exactly when nobody is looking at it. Zero
# switches the timer off and leaves rescanning to the button. Raise it if the
# share is large - every scan re-reads and re-hashes every document, which is
# what makes indexing idempotent by content.
scan_interval_minutes = 15

[auth]
# "oidc" for single sign-on, "none" for an unauthenticated dashboard — which is
# refused on anything but a loopback bind.
mode = "oidc"

# Entra ID: https://login.microsoftonline.com/<tenant-id>/v2.0
# The tenant ID is the Directory (tenant) ID on the app registration overview.
#
# It must be your tenant's own ID. The /common/, /organizations/ and
# /consumers/ endpoints cannot be used: they advertise their issuer as a
# template ("{tenantid}"), which never matches the URL it was fetched from, so
# the token's issuer can't be validated. This is checked at startup.
issuer = "https://login.microsoftonline.com/PUT-YOUR-TENANT-ID-HERE/v2.0"

# The Application (client) ID of the app registration.
client_id = "PUT-YOUR-APPLICATION-CLIENT-ID-HERE"

# Leave empty. The authorization code flow with PKCE needs no secret, and a
# secret in a config file on a management server is a secret in every backup of
# that server. Register the app as a public client with the redirect URI
# <public_url>/auth/callback and the "Web" platform.
client_secret = ""

# Which token claim carries group membership. On Entra, configure the app
# registration's Token configuration to emit the "groups" claim (Security
# groups, or Groups assigned to the application) — group claims are a token
# setting, not a scope. If you project app roles instead, set this to "roles"
# and put the role values in the grants below.
groups_claim = "groups"

# How long a session lasts before signing in again.
session_hours = 8

# Scopes beyond "openid profile email". Entra needs none of these for group
# claims - those come from the token configuration on the app registration
# rather than from a scope - so leave it empty unless your provider says
# otherwise.
#
# A self-hosted provider usually does need one. Authelia emits `groups` only
# when the groups scope is asked for:  extra_scopes = ["groups"]
extra_scopes = []

# Extra certificate authorities to trust when contacting the provider, as a PEM
# file. Only needed where the provider's certificate is signed by a CA that is
# not publicly trusted - a self-hosted one behind an internal CA, usually.
#
# This trusts a built-in root set and does not read the machine's trust store,
# so installing the CA on the server has no effect and this is the only way to
# add it. Added to the built-in roots, not instead of them. The [notify]
# webhook below trusts it too, for a receiver behind the same internal CA.
#
# ca_bundle = 'PUT-THE-PATH-TO-YOUR-CA-BUNDLE-HERE'

[log]
# "text" for a console, "json" for a log collector.
format = "text"
level = "info"

# Where to write the log, rotated daily with the date appended. Required to run
# as a service: a service has no console, so without this there is no way to
# find out why it did not start.
file = 'PUT-THE-PATH-FOR-THE-LOG-FILE-HERE'

[metrics]
# Serves Prometheus metrics on /metrics. Fleet-wide counts only - no machine,
# hostname or cohort ever appears in a label, because a metrics store is
# usually less protected than this service is.
enabled = false

# Required as "Authorization: Bearer <token>" when set. Leave empty only if the
# port is reachable from this host alone.
token = ""

[notify]
# Off unless webhook_url is set, and then one JSON POST to that URL when a scan
# finds a new critical finding, and a digest if you ask for one. Nothing else
# leaves this host. Generic on purpose: no Teams or Slack card format - point
# it at whatever relays to those. The payload is in the README.
#
# It carries hostnames, machine keys and the text of findings, for the whole
# fleet regardless of anybody's scope, so it must be https. http is accepted
# only for a receiver on this host (localhost or a loopback address).
#
# webhook_url = "https://PUT-THE-URL-OF-YOUR-WEBHOOK-RECEIVER-HERE"

# Optional. Signs every request, so the receiver can tell it came from here and
# when: X-Loadbearer-Signature-V2: sha256=<hex> is the HMAC-SHA256, with this
# as the key, of "<timestamp>.<body>", where the timestamp is the decimal Unix
# seconds in X-Loadbearer-Timestamp. Verify it, and reject a timestamp more
# than a few minutes old, so a captured request cannot be replayed. The older
# X-Loadbearer-Signature (the HMAC of the body alone) is still sent for
# receivers that predate this. A secret: treat this file as you would any
# other that holds one. Generate something long and random rather than
# choosing it.
secret = ""

# Send as soon as a scan finds a critical finding that was not critical before
# and that nobody has acknowledged, snoozed or suppressed.
critical = true

# A summary of the fleet: "off", "daily", or "weekly" (Mondays), at digest_at.
# digest_at is HH:MM in UTC, not the server's local time. If the server is not
# running at that minute the digest is skipped, not sent late.
digest = "off"
digest_at = "08:00"

[thresholds]
# The lines the findings are drawn against. Every one is optional: unset, it
# keeps the default shown here, so a file that leaves this section alone judges
# the fleet exactly as the README describes. Changing one re-judges the past as
# well as the present - the history is reconstructed with today's lines - and
# a finding a change makes go away counts as resolved, so an acknowledgement or
# snooze of it is spent.
#
# The cohort comparison - a machine against every identical machine measured
# the same way. Fleet-wide only: an override below cannot set these four.
# min_cohort = 4                # machines a cohort needs to be compared against; at least 3
# cohort_z = 3.5                # modified z-score at which a member is an outlier
# cohort_min_shortfall = 0.10   # a shortfall smaller than this is never named
# mad_floor_frac = 0.03         # the spread is floored at this fraction of the median
#
# One machine against a line. These can also be set for some machines below.
# regression_frac = 0.15        # a drop against its own earlier runs that is a regression
# stale_days = 90               # after this, a result is history rather than inventory
# battery_health_pct = 70       # capacity, % of design, below which the battery is worn
# unstable_cpu_subtests = 2     # low-confidence CPU subtests at which a run is too shaky to read
# drive_wear_pct = 80           # rated endurance used, %, at which a drive is worn
# drive_spare_pct = 20          # spare blocks left, %, below which a drive is worn
# disk_free_pct = 10            # free space on the fullest volume, %, below which it is nearly full
# disk_free_critical_pct = 5    # ... and below which that is critical; not above disk_free_pct
# firmware_behind_days = 90     # how far behind the newest firmware on its model before it is named
# firmware_old_years = 4        # firmware older than this when measured is named anyway
# replace_age_years = 5         # from this age a machine is old, for the lifecycle verdict

# Different lines for some machines. A rule picks machines by tags - every one
# given must be on the machine, as on a grant - and by system_model and
# cpu_model, exactly as the machine reports them (the Groups view lists them).
# Everything given must match, and a rule must give at least one of them.
#
# For each threshold, a machine takes the value from the first rule in this
# file that picks it and sets that threshold; otherwise the value above;
# otherwise the default. First match wins, threshold by threshold, so a later
# rule still supplies what an earlier one leaves alone. Each machine's page
# names the rules that changed how it was judged.
#
# [[thresholds.overrides]]
# name = "lab machines"         # optional: what the machine page shows
# tags = { site = "lab" }
# stale_days = 365              # measured once a year, on purpose
#
# [[thresholds.overrides]]
# name = "kiosks"
# system_model = "PUT-THE-SYSTEM-MODEL-OF-YOUR-KIOSKS-HERE"
# disk_free_pct = 5             # a small fixed image, mostly full by design
# disk_free_critical_pct = 2

# Who gets in, and over how much of the estate.
#
# `group` is matched exactly against whatever the provider puts in the claim,
# and that differs by provider:
#
#   Entra ID                       the group's object ID. Display names there
#                                  are renameable and not unique, and the token
#                                  carries object IDs anyway.
#   Authelia / Keycloak /          the group name, as written in the user
#   Authentik                      directory.
#
# Guessing wrong is the usual reason a sign-in succeeds and lands no role. If
# it happens, read the refusal: it counts the groups it decoded, so "0 group(s)"
# means the claim never reached the ID token and any other number means the
# claim is fine and these values do not match it.
#
# The most privileged matching grant wins. Scopes are the union of the matching
# grants at that role, so somebody in two site groups sees both sites.

[[auth.grants]]
group = "PUT-THE-GROUP-YOUR-FLEET-ADMINS-ARE-IN-HERE"
role = "admin"    # read the dashboard, trigger a rescan, suppress findings

[[auth.grants]]
group = "PUT-THE-GROUP-YOUR-FLEET-VIEWERS-ARE-IN-HERE"
role = "viewer"   # read the dashboard

# The three roles nest: a contributor does everything a viewer does and may
# also submit results and acknowledge or snooze findings on the machines in
# its scope; an admin does everything a contributor does and may also trigger
# a rescan and create or remove suppression rules.
#
# [[auth.grants]]
# group = "PUT-THE-GROUP-THAT-MAY-SUBMIT-RESULTS-HERE"
# role = "contributor"

# A team that should only see its own site. Tags come from loadbearer's --tag,
# so this only means anything if your deployment tool sets them.
#
# [[auth.grants]]
# group = "PUT-THE-OBJECT-ID-OF-THE-GLASGOW-DESKTOP-TEAM-HERE"
# role = "viewer"
# tags = { site = "glasgow" }

# Machines that submit their own results, with no person and no share.
#
# A token is a bearer credential: whatever runs loadbearer sends it as
# "Authorization: Bearer <token>" to POST /api/upload. It may write and may not
# read - it is accepted on that endpoint and nowhere else - so a credential
# sitting in a deployment script cannot be used to enumerate the estate.
#
# Generate one, do not invent one:
#
#   loadbearer-fleet token new --name site-glasgow --tag site=glasgow
#
# prints the secret once, for the machines, and an entry for this file that
# holds only its SHA-256. The server never needs the secret itself, so this
# file, and every backup of it, leaks nothing anyone could submit with.
# A plain `token = "..."` still works, but anything shorter than 32 characters
# is refused at startup.
#
# Needs upload_dir set above: tokens with nowhere to put a result are refused
# at startup rather than at the first submission. To revoke, delete the entry
# and restart. The name is what appears against everything it submitted, so it
# is what you go looking for afterwards.
#
# [[ingest.tokens]]
# name = "deployment-tool"
# token_sha256 = "PUT-THE-DIGEST-FROM-TOKEN-NEW-HERE"
#
# Optional, and it means what the same key means on a grant: this token may
# only submit results carrying these tags, and loadbearer has to be run with
# the matching --tag. Absent means the whole fleet.
#
# tags = { site = "glasgow" }
#
# Optional. Submissions a minute for this token, in place of
# upload_limit_per_minute above. One token per site is one bucket for every
# machine at that site, so raise it to roughly the number that finish in the
# same minute, or spread them with loadbearer's --jitter.
#
# limit_per_minute = 600
#
# Optional. The last day, UTC, the token is accepted. Afterwards a submission
# is refused as expired, so rotation happens because it was scheduled.
#
# expires = 2027-06-30
```

### Notes on the file

- **A placeholder is refused, not ignored.** Every value that must be filled in
  carries `PUT-`, and loading a file that still contains one fails naming the
  field. The path settings are checked before the `auth.mode = "none"`
  shortcut, because sign-in is the last thing anyone configures and an
  unedited `log.file` would otherwise create a directory with that name and log
  into it contentedly.
- **`auth.mode = "none"` makes everyone who can reach the port an
  administrator.** That is why a non-loopback bind is refused without sign-in
  and an https `public_url`, and why the dashboard header says "Local access"
  rather than implying somebody signed in.
- **`[log] file` is required to run as a service** and `service install`
  refuses without it: a service has no console, so with no log file there is no
  way at all to find out why it did not start. The log rotates daily, with the
  date appended to the name.
- **`client_secret` is normally empty.** The intended shape is a public client
  with PKCE, which needs no secret — and a secret in a configuration file on a
  management server is a secret in a backup.
- **Unknown keys are rejected.** A typo in a key name fails at load rather than
  being silently ignored, which is the failure mode where a setting you think
  you configured was never read.

