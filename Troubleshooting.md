# Troubleshooting

Symptom first, since that is what you have. Most of these are refusals rather
than faults — the tool declining to do something quietly wrong — and the
message says which.

## Getting it running

### `Could not find a part of the path`

```powershell
loadbearer-fleet init-config > C:\ProgramData\loadbearer-fleet\fleet.toml
# OpenError: Could not find a part of the path
```

The folder doesn't exist, and `>` will not create one. Make it first:

```powershell
New-Item -ItemType Directory -Force C:\ProgramData\loadbearer-fleet | Out-Null
$cfg = "C:\ProgramData\loadbearer-fleet\fleet.toml"
loadbearer-fleet init-config | Set-Content -Encoding utf8 $cfg
```

No elevation needed for that — `C:\ProgramData` lets users create subfolders.
`service install` later does need an elevated prompt.

### `stream did not contain valid UTF-8`

```
Error: reading config from C:\ProgramData\loadbearer-fleet\fleet.toml
Caused by: stream did not contain valid UTF-8
```

The config was written as UTF-16. **Windows PowerShell 5.1 redirects as
UTF-16**, and it is still what `powershell.exe` runs on a Windows Server box.
Rewrite it with `Set-Content -Encoding utf8`, which works on both 5.1 and
PowerShell 7 — a byte-order mark is fine, the parser accepts one. `>` is safe
only in `pwsh`.

### `still has the starter placeholder in it`

```
Error: server.collection_dir still has the starter placeholder in it
       ("PUT-THE-PATH-TO-YOUR-RESULTS-SHARE-HERE"). Fill it in — left as it is,
       it fails much later and somewhere else, with an error that says nothing
       about this file.
```

Working as intended: an unedited value is refused rather than used. The path
settings are checked before the `auth.mode = "none"` shortcut, so this fires
even with sign-in off — which is deliberate, because sign-in is the last thing
anyone configures and an unedited `log.file` would otherwise create a directory
with that name and log into it contentedly.

### `refusing to listen on 0.0.0.0:8787`

Two different refusals with two different fixes:

- **`with auth.mode = "none"`** — anyone who could reach the port would get the
  hostname and firmware serial of every machine in the estate. Configure
  `[auth]`, or bind to `127.0.0.1` and tunnel to it.
- **`with server.public_url = "http://..."`** — the session cookie would cross
  the network in the clear. Put a TLS-terminating proxy in front and set
  `public_url` to its https address.

`--allow-remote` overrides either, and the refusal text says so. It logs a
warning on every start, on purpose.

### `refusing to listen ... with [metrics] enabled and no token`

Fleet-wide counts are not hostnames, but "how many machines this organisation
has and how many are failing" is still not for anyone who can reach the port.
Set `metrics.token`, bind to loopback, or `--allow-remote`.

### The state file is refused

Two refusals, both at startup, both deliberate. The state file holds what people
have acknowledged, snoozed and suppressed, and nothing can rebuild it, so unlike
the index it is never set aside and recreated.

- **`the state file at <path> is version N, and this build understands version
  M`.** The release that wrote it is newer or older than this one. Run the
  release that wrote it, or restore the copy that `backup` took (it is written
  beside the index snapshot, with `.state` before the extension). Starting empty
  would quietly un-acknowledge every finding in the estate.
- **`<path> is not a loadbearer-fleet state file`.** `[server] state` names
  something else — the index, or another program's database. It has to name a
  file of its own, and it is refused rather than written into. Pointing it at the
  index is also refused at configuration load.

See [The state file](Deploying-as-a-Service#the-state-file).

### The Windows binary won't start at all

It is unsigned, and unlike loadbearer it never gets signed — CI cannot reach
the code-signing certificate. **Smart App Control**, on by default on clean
Windows 11 installs, blocks unsigned binaries outright with no hash exception.
Either run it on a machine without SAC, or `cargo install --git ...` from
source. SmartScreen is the milder version and takes *More info → Run anyway*,
or `Unblock-File`. For WDAC/AppLocker, add a **file-hash** rule — the exact
SHA-256 of the executable inside the archive is in the release's `SHA256SUMS`,
which is why it is listed separately from the archive's.

## Running as a service

### It installs but won't start, and there is nothing to read

That is what `service install` refuses to let happen:

```
set [log] file in <config> before installing: a service has no console, so
without a log file there is no way at all to find out why it did not start
```

If you got past that and it still won't start, the log is the first place to
look. It rotates daily with the date appended, so the file is
`fleet.log.2026-09-10` rather than `fleet.log`.

### `Unit loadbearer-fleet.service is masked`

A zero-length unit file, which systemd treats as masked. It is what
`service unit | sudo tee /etc/systemd/system/…` leaves behind when the generate
*fails*: `tee` truncates its target before the left-hand command has produced
anything, so a refusal — a missing `[log] file`, a config path it will not
accept — wipes the unit and replaces it with nothing.

```bash
ls -l /etc/systemd/system/loadbearer-fleet.service   # 0 bytes confirms it
sudo rm /etc/systemd/system/loadbearer-fleet.service
sudo systemctl daemon-reload
```

Then regenerate it with the pattern from
[Deploying as a service](Deploying-as-a-Service#6-the-unit), which writes a
temporary file first and only installs it on success. A genuine `systemctl mask`
looks the same from the error message but is a symlink to `/dev/null` rather
than an empty file, and `systemctl unmask` is the cure for that one.

### It starts by hand but not as a service

Almost always a path. **Windows starts a service in `System32` and systemd in
`/`**, so a relative path in the config resolves somewhere you did not intend
— which is why paths resolve *beside the config file*, and why installing with
a relative `--config` is refused.

The other candidate is the account. LocalSystem reaches a network share as the
**machine** account, so a share ACL granting your user access is not enough.
Either grant the machine account, or `service install --account DOMAIN\svc`.

### `Access is denied. (os error 5)` when upgrading

Windows locks a running executable. Stop it first:

```powershell
sc stop loadbearer-fleet
# replace loadbearer-fleet.exe
sc start loadbearer-fleet
```

## Signing in

### The banner shows a UUID instead of a name

The dashboard labels the session with the best human-readable claim the **ID
token** carried: `name`, then `preferred_username`, then `email`. A UUID means
none of the three arrived, and the sign-in log line says so:

```
WARN the ID token carried no name, preferred_username or email claim, so the
     dashboard can only label this session with the subject.
```

This reads the ID token and never calls userinfo, so a claim that only appears
at userinfo is invisible here. Add them at the provider — on Authelia that is a
claims policy, on Keycloak a mapper with *Add to ID token* set. The
[Authelia page](Identity-Provider-Authelia) has the exact block.

**Then two restarts, or it will look as though nothing happened.** The provider
has to re-read its own configuration — on Authelia in Docker that is
`docker compose restart authelia`, because `up -d` does not notice an edit to a
bind-mounted file — and the dashboard has to be restarted as well, since the
claims are read once, when the session is created. An existing session keeps
whatever it was given.

Nothing is broken in the meantime: the role and the scopes come from the group
claim, not from the name.

### Sign out appears to do nothing

If it puts you straight back on the dashboard, check where you landed. A
successful sign-out ends at **`/auth/signed-out`**, a page that says so.

Signing out ends *this dashboard's* session only — signing you out of the
identity provider as well would sign you out of everything else that uses it,
which is not this tool's decision to make. So the provider still has a session
of its own, and signing back in may not ask for a password. That is single
sign-on working, not the button failing.

To prove the session really ended, sign out and then request the API directly:

```bash
curl -s -o /dev/null -w '%{http_code}\n' --cookie "lbf_session=<the old value>" \
  https://fleet.example.com/api/snapshot
```

`401` is the answer you want. Sessions are held server-side and keyed by the
hash of the token, so ending one invalidates every copy of the cookie rather
than just the one in that browser.

Versions before 0.5.0 redirected to `/` instead, which needs a session — so the
browser was sent on to the provider, came straight back with a new one, and the
button genuinely did nothing.

### The consent screen appears every time

That is the provider's choice, not a request from here: this sends no
`prompt=consent`, and asks for the same three or four scopes every time.

On **Authelia**, a client's default consent mode is explicit, so it asks on
every sign-in. One field on the client settles it:

```yaml
      - client_id: 'loadbearer-fleet'
        consent_mode: 'implicit'
```

Reasonable for a dashboard where the same team runs both ends: a consent screen
between your own identity provider and your own tool is asking permission of
the person who configured both.

**The obvious alternative has a bug.** `pre-configured` with a
`pre_configured_consent_duration` is what you would reach for — asked once,
remembered for a month — but on **4.39.25** a subject's *first* authorization
fails with `error updating oauth2 consent session (authorized 'false') … no
rows affected`, which reaches the user as fleet's "Sign-in failed — Could not
save the consent session". Seen for three different subjects, once each; a
retry always works, but it is what every new person meets. `implicit` has no
consent session to save and cannot fail this way. The detail is on the
[Authelia page](Identity-Provider-Authelia).

If you do use `pre-configured`, the duration is Authelia's own notation, so
`1M` is a month and `1w` a week; **a spelled-out `'1 month'` does not parse**,
and it fails as a YAML error rather than as a bad value, which sends you
hunting for a syntax mistake you did not make.

**Then restart Authelia — `docker compose restart authelia`, not `up -d`.**
Compose recreates a container when the *compose file* changes, and the
configuration is a bind-mounted file it knows nothing about, so `up -d` reports
everything up to date and leaves the old config running.
`docker inspect -f '{{.State.StartedAt}}' authelia` says whether your edit is
actually in effect. **And restart the dashboard too**: the claims are read when
a session is created, so an existing session keeps whatever it was given.

## Submitting results

### There is no **Add results** button

It is hidden unless `/api/me` says the caller may upload, so it needs a grant
with `role = "contributor"` or `"admin"`. Two things people hit:

- **A role is resolved at sign-in and held in the session.** Adding the grant
  does nothing for anybody already signed in. Restarting fleet fixes it for
  everyone at once, because sessions are in memory.
- **The group string has to match the claim exactly** — object IDs on Entra,
  names on Authelia and Keycloak. `/api/me` in the browser shows what the
  caller actually resolved to, which settles it in one line.

The button appearing is not the same as uploading being switched on: the
server refuses regardless if `upload_dir` is unset. Hiding it is courtesy; the
refusal is the control.

### `this server has no [server] upload_dir configured`

Uploading is off until that setting exists, whatever anybody's role says. It
has to name a directory **inside** `collection_dir`, it has to exist, and it
has to be writable by the service account:

```bash
sudo mkdir -p /srv/loadbearer/collection/uploaded
sudo chown loadbearer-fleet: /srv/loadbearer/collection/uploaded
```

Then `service preflight`, which checks exactly that and says so by name.

### `Read-only file system (os error 30)` when somebody submits

The service starts, the dashboard works, and the first upload fails — which
means the directory is not in the unit's `ReadWritePaths`. That line is
generated from the config **at the moment the unit was written**, and an
installed unit keeps whatever it was written with, so adding `upload_dir` to a
running deployment needs the unit regenerating:

```bash
sudo loadbearer-fleet --config /etc/loadbearer-fleet/fleet.toml service unit \
  > /tmp/loadbearer-fleet.service \
  && sudo install -m 644 /tmp/loadbearer-fleet.service \
       /etc/systemd/system/loadbearer-fleet.service
sudo systemctl daemon-reload && sudo systemctl restart loadbearer-fleet
```

`grep ReadWritePaths /etc/systemd/system/loadbearer-fleet.service` should name
it. Everything else is read-only under `ProtectSystem=strict`, which is why
this fails late and looks healthy until it does.

### `this result is not tagged as one you may submit`

The submitter's grant carries `tags`, and the document does not match them. A
scoped contributor can only submit *tagged* results — an untagged document
matches no scope, because authority defined by a tag cannot be claimed by
something carrying none. Whoever runs loadbearer has to pass `--tag`.

An unscoped grant has no such requirement: an empty scope means the whole
fleet, here as everywhere else in this tool.

### `that ingest token is not one this server knows`

The token presented does not match any `[[ingest.tokens]]` entry. Worth
knowing: **a wrong token is fatal rather than a reason to fall back to a
cookie**, so this is also what a signed-in browser sees if it sends a stale
`Authorization` header. Whitespace and a trailing newline count — `$(cat
token)` in a shell is a common way to send one that looks right.

A `[metrics]` token is not an ingest token, and vice versa. They are separate
credentials on separate endpoints.

### `too many submissions from this credential`

A `429`, with a `Retry-After` in seconds. **Come back and send it again** —
ingest is idempotent by content, so a resend of something that did land is
answered `already indexed` rather than stored twice; a client that treats this
as fatal throws the result away for nothing.

The cap is `[server] upload_limit_per_minute`, 120 by default, counted per
credential. If a rollout legitimately needs more, raise it or set it to zero.
`loadbearer_fleet_uploads_rate_limited_total` in the metrics says how often it
is happening.

### It said `already indexed` and I expected `added`

That is the normal answer for a document this index has already read, and it is
what makes retrying safe. Ingest is idempotent **by content**: the same bytes
are the same run. A genuinely new run — even from the same machine a minute
later — has a different hash and lands as `added`.

A [run status record](HTTP-API#run-status-records) gets a different answer,
`recorded`, whether or not it replaced the one the server held. It never says
`already indexed` or `added`, and a client should treat `recorded` as success.

## Acknowledging findings

### There is no Acknowledge or Snooze button

It is shown only when `/api/me` says `may_triage`, which needs a grant with
`role = "contributor"` or `"admin"`. The two things that catch people are the
same as for [the Add results button](#there-is-no-add-results-button): a role is
resolved at sign-in and held in the session, so a new grant does nothing for
somebody already signed in, and the `group` string has to match the claim
exactly. Unlike uploading, acknowledging needs no `[server] upload_dir`.

The machine also has to be in the caller's scope. A machine outside it is a
`404` — the same answer as one that does not exist — rather than a `403`.

### There is no Suppress button, or I need to suppress by tag

Suppressing is for an `admin` only (`may_suppress` in `/api/me`), because a rule
by tag or across the fleet reaches past any one scope. The dashboard suppresses
for **This machine**, **Machines tagged…** or **Fleet-wide**; **0.13.0.** the
tag choice is there from that release, and before it a rule by tags was
API-only, through `POST /api/suppressions` with `tags`, as in
[HTTP API](HTTP-API#suppression-rules). An admin whose grant is limited to tags
does not see **Fleet-wide**, and cannot remove a rule that reaches past their
scope; that is by design, and only an unscoped admin can.

### A finding I acknowledged has come back

That is by design, and the log says why at the moment it happens
(`triage lapsed`). An acknowledgement or snooze ends when the finding is
resolved — so the same rule firing on the same machine months later is news
again — or when it gets *more severe* than it was when acknowledged; a snooze
also ends on its date, UTC. Only a **suppression** survives the finding getting
worse. See [Findings](Findings#acknowledge-snooze-suppress).

An acknowledgement of a finding that a [threshold change](Findings#different-lines-for-some-machines)
made go away is spent at the restart that read the change.

### The Overview says fewer than my alert does

The dashboard's critical and warning counts, and `machines_flagged` in
`/api/snapshot`, count **live** findings: those nobody has acknowledged, snoozed
or suppressed. `loadbearer_fleet_findings` and `loadbearer_fleet_machines_flagged`
in `/metrics` still count every finding. If an acknowledgement should silence the
alert, alert on `findings_live` or `machines_flagged_live`.
See [Metrics](Metrics#which-to-alert-on).

## Notifications

### Nothing reaches the webhook

Run `loadbearer-fleet notify test --config fleet.toml` first. It uses the same
client, signature and retries as a real event, prints what the receiver
answered, and exits non-zero unless that was a 2xx.

- **It refuses to start with `notify.webhook_url must be https`.** The payload
  carries hostnames and findings for the whole fleet. `http://` is accepted only
  for `localhost` or a loopback address.
- **`notifications_total{result="failed"}` is rising.** The receiver refused, or
  never answered, after three tries. Only a `5xx`, a `429` or no answer at all is
  retried; any other answer, a `4xx` included, ends it, and a redirect counts as
  a failure because redirects are not followed. The log line names the event, the
  status and the receiver's scheme, host and port — never its path or secret.
- **`result="dropped"` is rising.** Sixteen events were already waiting. The
  receiver has been down or slow for a while.
- **A receiver behind an internal CA.** Certificates are checked against the
  built-in root set, not the machine's trust store; add the CA with
  `[auth] ca_bundle`. There is no option to skip verification.

### A critical finding appeared and nothing was sent

Check the rules in [Notifications](Notifications#when-a-critical-notification-is-sent)
before suspecting the webhook. Nothing is sent for a finding that was already
critical before the scan, for one that has been acknowledged, snoozed or
suppressed, for one that became critical because a threshold was changed, or for
the first scan after an empty index. The digest is the backstop for those.

## The numbers

### The dashboard is empty right after an upgrade

If a release changed the index's internal shape, the old file is renamed to
`…superseded-v1-<when>.db` and a fresh one is rebuilt from the collection
folder. `serve` does that in its startup scan, so it is invisible — but a bare
`report` straight afterwards will show an empty fleet until you `scan`. Nothing
is lost; the old index is still on disk. What that costs you depends on whether
your collector kept a file per run — see
[Keep every run](https://github.com/issinoho/loadbearer/wiki/Fleet-Deployment#keep-every-run-not-just-the-latest).

**The state file is not treated that way.** It is not derived, so it is never
set aside and rebuilt: see [the state file](#the-state-file-is-refused) below.
Acknowledgements are kept for a machine that is missing from the index, so an
index that is empty until its first scan does not wipe them.

### A machine looks stale but its collector is running

From 0.12.0, loadbearer 1.9.0 or later tells the server when a scheduled run is skipped because the machine was on battery or busy. The machine's `stale` finding then says the collector is running and why the last attempt did not measure, and its page shows a *Last attempt* line. A machine that has only ever been skipped is listed as "tried, never measured" on the Overview. Nothing is wrong with the collector in either case; the machine was not in a state to be measured. See [Run status records](HTTP-API#run-status-records).

### Drives, disks and firmware are empty for machines I already had

Those details are read from each document when it is indexed, so runs indexed
before a release that records them have none until `scan --reindex`, which
re-reads every document and is safe to repeat. They also need loadbearer 1.6.0
or later on the machine, and the drive health counters need it run with admin or
root. The same goes for the OS release, memory layout and run details from 0.12.0. The uptime and security posture appear only where a run was made with `--collect uptime,elevation,security`; a machine that did not ask shows nothing of them.

### A Windows machine says "disk encryption not read on Windows"

**0.14.0.** The run asked for `--collect security` but could not read BitLocker.
Either it was not elevated, or it was made by a loadbearer older than 1.11.0,
which does not read BitLocker at all. From loadbearer 1.11.0 an elevated run
(an administrator's prompt, or a SYSTEM scheduled task) reads it. It is not
"not encrypted": a machine that could not be read is never counted as
unencrypted and never raises `disk_not_encrypted`.

### `no machines need attention` and you don't believe it

Check `scan_failures_total` and the log. A folder that cannot be read fails
loudly rather than reporting an empty folder, because an unreachable share and
a healthy estate would otherwise look identical:

```
Error: reading the collection folder \\fileserver\loadbearer — if this is a
       share, check it is reachable and that this account can read it
```

At startup that is reported and survived rather than fatal, so the dashboard
comes up and tells you.

### The folder is genuinely empty — nothing is arriving

A readable folder with no files in it is a **collection** problem, not a
problem here, and the log says `seen=0` rather than erroring. Work backwards
along the chain:

- **Did the run happen?** `loadbearer` has gates that decline to run and
  **exit 0** doing it — on battery, machine busy, measured recently. A
  deployment report full of successes is consistent with nothing having been
  benchmarked. Its diagnostic log says which gate declined.
- **Did the run produce a file?** A declined run writes none, so any copy step
  guarded on nothing will either fail or silently copy an old file.
- **Did the copy happen, and as whom?** This is the usual answer, and it
  depends on the tool. PDQ and Ansible have a collect step; **Intune does not**
  — a script there has to write the destination itself, and as SYSTEM it
  reaches a share as the *machine* account, so a share ACL you tested
  interactively can fail for every device. See
  [What sits in front of this](Home) and loadbearer's
  [Intune notes](https://github.com/issinoho/loadbearer/wiki/Fleet-Deployment#intune-and-anything-else-with-no-pull-file-step).
- **Are the files named something this reads?** `scan` only picks up `.json`
  and `.json.gz`. A collector writing `.json.tmp`, or leaving a partial file
  under another extension, contributes nothing and says nothing.

`scan_files_seen` in [Metrics](Metrics) is the number to watch: it counts what
was *found*, so seen=0 separates "nothing arrived" from "what arrived was
rejected".

### Nothing has a peer group

A cohort needs `min_cohort` (4) machines with the same **CPU and the same
measurement configuration**. `build_isa`, `--duration`, `--profile` and the
baseline are all part of the key, because each changes the number without
anything changing about the machine.

So four identical laptops measured with different `--duration` values are four
cohorts of one. **Standardise on one `--duration` across the estate** —
`normal` is the sensible fleet default. `configurations` in
[Metrics](Metrics) is the count to watch: more than one means part of the
estate cannot be compared with the rest.

### A machine I deleted is still on the dashboard

Deleting the result file is not enough. **A scan only ever adds**, so the run
stays indexed until something removes it:

```
loadbearer-fleet forget PC-01 --dry-run
loadbearer-fleet forget PC-01
```

That is the point of `forget`, and it also removes the machine's archived
documents, and clears its acknowledgements and snoozes and any suppression rule
that names it. It removes the machine's [run status
record](HTTP-API#run-status-records) too, and a machine that was only ever
skipped can be forgotten by hostname or key like any other. The
`status-<hash>.json` file in `upload_dir` is not deleted, and `forget` lists it
as still present, since the next scan would read it again. If the hostname matches more than one machine — hostnames get
reissued — it refuses and lists them, and you pass the machine key from the
drilldown instead.

### A machine is missing for one user but not another

Tag scoping, applied in the data layer. A machine outside a caller's scope is
indistinguishable from one that does not exist, so the drilldown returns `404`
rather than `403`. Check their group membership against `[[auth.grants]]`, and
`GET /api/me` to see the scopes their session actually resolved to.

### Scans are getting slow

Every scan re-reads and re-hashes every document — that is what makes indexing
idempotent by content, and it means the **total file count** sets the cost.
Options, in order of how much they help:

- Keep the collection share to a recent window. A run already indexed stays
  indexed after its file is deleted, so a retention policy is safe.
- Set `archive_dir`, which keeps the long tail gzipped at about a fifth of the
  size.
- Raise `scan_interval_minutes`, or set it to `0` and rescan from the button.

## Reporting something

`loadbearer-fleet --version` gives the commit as well as the version — the
whole line, please, since the version number alone is the same for every commit
between two releases. If it is about a number rather than a crash, the
**result document** is the single most useful attachment: it is what the
analysis actually reads, and identifiers can be replaced.

[Open an issue](https://github.com/issinoho/loadbearer-fleet/issues/new/choose),
or for anything security-related use
[private reporting](https://github.com/issinoho/loadbearer-fleet/security/advisories/new)
rather than a public issue.
