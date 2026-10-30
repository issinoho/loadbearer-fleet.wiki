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
| `GET` | `/` | anyone who can reach the port | The dashboard. HTML, with the CSS, JS and icon served from the same binary. |
| `GET` | `/api/health` | anyone | `ok`, as `text/plain`. No index read, no authentication — for a load balancer or a container probe. |
| `GET` | `/api/me` | viewer | Who the caller is, their role and their tag scopes. `401` when not signed in, which is how the dashboard knows to send you to the login page. |
| `GET` | `/api/snapshot` | viewer | The whole projected fleet: summary, machines, cohorts, findings, thresholds. |
| `GET` | `/api/machine/{key}` | viewer | One machine's drilldown — score history, components, findings in full, every subtest of its latest run. `404` if the key is not in the caller's view. |
| `GET` | `/api/compare` | viewer | Two to four runs head to head. `?runs=4,2` by run id, or `?keys=a,b` for the latest run of each. See [below](#comparing-runs). |
| `POST` | `/api/upload` | **contributor**, or an ingest token | Submit one result document. The only endpoint a token is accepted on. See [below](#submitting-a-result). |
| `POST` | `/api/rescan` | **admin** | Re-reads the collection folder and returns what the scan found. `403` for a viewer. |
| `GET` | `/metrics` | bearer token | Prometheus exposition. Off unless `[metrics] enabled = true`. See [Metrics](Metrics). |
| `GET` | `/auth/login` | anyone | Starts the OIDC redirect. `?next=` is honoured only if it stays on this site. |
| `GET` | `/auth/callback` | the provider | Completes sign-in and sets the session cookie. |
| `POST` | `/auth/logout` | anyone | Drops the session. A `POST` so a link someone is tricked into following cannot sign them out. |

With `auth.mode = "none"` every caller is an administrator, which is why that
mode is refused on anything but a loopback bind.

## Filtering

`/api/snapshot` and `/api/machine/{key}` take the same query parameters as the
dashboard's filter row, because the dashboard is just calling this:

| Parameter | Example | Means |
| --- | --- | --- |
| `since_days` | `since_days=30` | Only machines measured within this many days. |
| `tags` | `tags=site=glasgow,ring=canary` | Only machines carrying all of these `--tag` labels. |
| `cohort` | `cohort=<cohort id>` | Only members of one hardware-and-configuration group. |
| `q` | `q=thinkpad` | Substring match on hostname, serial, asset tag, CPU model, and any tag **value**. Not tag keys — searching `site` should not return every machine that has one. |
| `flag` | `flag=stale` | Only machines carrying that [finding code](Findings). |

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
  "may_rescan": true
}
```

`authenticated: false` with `role: admin` is the honest description of
`auth.mode = "none"`: nobody signed in, and everybody is an administrator.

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

**Five things have to be true**, checked in this order — cheapest and least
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
| It parses, and it is in scope | A document that is not a `loadbearer.result/1` is refused in the parser's own words, before a byte of it is written. `400`, or `403` for a scope |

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
```
