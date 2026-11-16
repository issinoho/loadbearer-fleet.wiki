# Notifications

One JSON `POST` to a URL you choose, when a scan finds a new critical finding,
and if you like a daily or weekly digest. **0.10.0.** The README has the
reasoning ([Notifications](https://github.com/issinoho/loadbearer-fleet#notifications));
this is the page for what is sent, what to check on the receiving end, and what
a failure looks like.

It is **off unless `[notify] webhook_url` is set**, and while it is off the
process makes no outbound connection beyond the sign-in's own. It is also
generic on purpose: there is no Teams card, Slack block or email, only one
documented payload for whatever you point it at. Every payload carries a `text`
field, a line or two of plain text for a receiver that only wants that.

```toml
[notify]
webhook_url = "https://hooks.example.com/loadbearer/T0123"
secret = "a long random string the receiver also holds"
critical = true          # the default
digest = "weekly"        # "off" (the default), "daily", or "weekly" (Mondays)
digest_at = "08:00"      # HH:MM, in UTC; "08:00" if left out
```

Every key is in [Command line and configuration](Command-Line-and-Configuration).
Check the wiring when you deploy it, not when a drive fails:

```
loadbearer-fleet notify test --config fleet.toml
```

That sends a `test` event, prints what the receiver answered, and exits non-zero
unless it was a 2xx. Its payload says nothing about the fleet.

`webhook_url` must be **https**. The payload carries hostnames and the text of
findings for the whole fleet, and the rule that stops the dashboard putting the
estate on the wire in the clear applies here too. `http://` is accepted only for
`localhost` or a loopback address; anything else is refused at startup, naming
the setting.

## What is sent

Every request is a `POST` with `Content-Type: application/json` and
`User-Agent: loadbearer-fleet/<version>`. **0.13.0.** Each also carries
`X-Loadbearer-Timestamp`, the time it was sent in decimal Unix seconds, signed
or not. Four fields come first in every payload:

| Field | |
| --- | --- |
| `event` | `findings.critical`, `digest` or `test`. |
| `sent_at` | RFC 3339, UTC. |
| `server` | Your `[server] public_url`. |
| `text` | A line or two a human can read as it is. |

A list of findings is capped at **50**, and `more` counts the rest. Each
finding has `machine_key`, `hostname`, `code`, `severity`, `headline`, `detail`
(the full explanation) and `url`, which is the machine's page on the dashboard.

### `findings.critical`

The findings that are newly critical and not quieted, all of them from one scan
in one request. Abridged:

```json
{
  "event": "findings.critical",
  "sent_at": "2026-11-12T09:15:02Z",
  "server": "https://fleet.example.com",
  "text": "loadbearer-fleet: new critical finding on PC-0142: Only 3.0% free on D:\\",
  "findings": [
    {
      "machine_key": "uuid:4c4c4544-0042-3510-8051-b4c04f4e3432",
      "hostname": "PC-0142",
      "code": "disk_nearly_full",
      "severity": "critical",
      "headline": "Only 3.0% free on D:\\",
      "detail": "An SSD slows down as it fills …",
      "url": "https://fleet.example.com/#/machine/uuid%3A4c4c4544-0042-3510-8051-b4c04f4e3432"
    }
  ],
  "more": 0
}
```

With more than one, `text` is two lines: `3 new critical findings on 2 machines`,
then the first of them and how many more.

### `digest`

The fleet as an unscoped Overview shows it: live findings by severity, quieted
ones counted by how, machines needing attention out of machines in the index,
and every live critical finding listed (`findings`, capped as above). Abridged:

```json
{
  "event": "digest",
  "sent_at": "2026-11-16T08:00:00Z",
  "server": "https://fleet.example.com",
  "text": "loadbearer-fleet weekly digest: 2 critical, 31 warning across 27 of 412 machines; 9 quieted\nSince 2026-11-09: 6 new, 4 resolved, 1 worse",
  "summary": {
    "period": "weekly",
    "machines": 412,
    "machines_flagged": 27,
    "live": { "critical": 2, "warning": 31, "info": 140 },
    "quieted": { "acknowledged": 5, "snoozed": 1, "suppressed": 3 },
    "changes": {
      "since": "2026-11-09",
      "new_findings": { "critical": 1, "warning": 3, "info": 2 },
      "new_machine_findings": { "critical": 0, "warning": 1, "info": 3 },
      "resolved": { "critical": 0, "warning": 4, "info": 0 },
      "worsened": 1,
      "eased": 0,
      "machines_added": 2
    }
  },
  "findings": [ { "machine_key": "…", "hostname": "PC-0142", "code": "disk_nearly_full", "…": "…" } ],
  "more": 0
}
```

`changes` is `null` on a daily digest, which has no comparison because the
history is held a week at a time, and on a weekly one when no machine had been
measured a week before. It is judged by the rules alone, as the dashboard's
"What changed" is: triage plays no part in it. `new_machine_findings` are those
carried by machines measured for the first time in the week, counted apart so
they do not read as the fleet getting worse.

### `test`

```json
{
  "event": "test",
  "sent_at": "2026-11-12T09:20:41Z",
  "server": "https://fleet.example.com",
  "text": "loadbearer-fleet: test notification from https://fleet.example.com. If you can read this, the webhook works."
}
```

**What it reveals.** Hostnames, machine keys and the full text of findings for
the **whole fleet**. The payload is built unscoped, whatever any one person's
sign-in scope allows them to see, so the receiver, and everyone who can read
what it relays, sees across every site. Point it somewhere you would let see the
dashboard as an administrator.

## When a critical notification is sent

After every scan — the timer, the **Rescan** button, the startup scan, a change
by another process — the **live critical** findings are compared with the
findings that were critical before that scan. Live means what it means on the
Overview: nobody has [acknowledged, snoozed or suppressed](Findings#acknowledge-snooze-suppress)
it. Anything critical and live now that was not critical before is sent. A
finding is "the same finding" if it is the same rule on the same machine.

Comparing against what was *critical* before, rather than what was *live*
before, is what keeps triage out of it:

- A **suppressed** or **acknowledged** critical finding is not live, so it is
  never sent.
- A **snooze running out**, or an acknowledgement being **cleared**, makes a
  finding live again without making it new, so it is not sent. Nor is anything
  else done to triage: acknowledging, snoozing and suppressing never send
  anything.
- A **warning that becomes critical** is new as a critical, and is sent — even
  if the warning had been acknowledged, because an acknowledgement lapses when
  its finding gets worse.
- A machine measured for the first time with a critical finding is sent.
- A **warning** is never sent, so `secure_boot_off` (0.12.0), `disk_not_encrypted` and `disk_protection_off` (0.14.0) never reach the webhook. The digest counts them among the warnings and does not name the machine. A machine that has only ever been skipped, ["tried, never measured"](HTTP-API#run-status-records), is no finding and in neither.
- A finding a [threshold](Findings#different-lines-for-some-machines) change
  makes critical is **not** sent as news: the first scan after a restart is
  already judged by the new lines. It is in the next digest.

**The first scan sends nothing.** When the fleet before the scan was empty — a
new install, or an index rebuilt from the folder after an upgrade — every
critical finding in the estate would be new, so that scan is taken as the
baseline and the log says so. The baseline at startup is the index as it stood,
so the startup scan does report what arrived in the folder while the server was
down.

What was sent is not recorded; the comparison is held in memory. A restart starts
again from the index. What that can miss is a critical finding that was already
in the index when the server started, put there by a `scan` run from a terminal
while it was down. The digest is the backstop for that, and for anything a
receiver failed to take.

**The digest goes at `digest_at`, in UTC**, every day or on Mondays. **If the
server is not running at that minute, that digest is skipped, not sent late** —
and so is one whose timer wakes more than five minutes after its slot, as on a
host resumed from sleep.

## Checking a signature

**0.13.0.** With `secret` set, every request carries

```
X-Loadbearer-Signature-V2: sha256=<64 lowercase hex characters>
```

the HMAC-SHA256, keyed with the secret, of the timestamp **exactly as
`X-Loadbearer-Timestamp` gives it**, a literal `.`, and the **exact bytes of the
body**: `<timestamp>.<body>`. The receiver recomputes it over the body as
received — before parsing it, since re-serialised JSON is not the same bytes —
compares in constant time, and **rejects a timestamp more than a few minutes
from its own clock**. The check on the age is what stops a captured request
being replayed for ever; the signature is what stops the timestamp being
changed. In Node:

```js
const crypto = require('crypto');
const TOLERANCE_SECONDS = 300;
function fromLoadbearer(rawBody, headers, secret) {
  const stamp = headers['x-loadbearer-timestamp'];
  const header = headers['x-loadbearer-signature-v2'];
  if (typeof stamp !== 'string' || !/^\d+$/.test(stamp)) return false;
  if (Math.abs(Date.now() / 1000 - Number(stamp)) > TOLERANCE_SECONDS) return false;
  const want = 'sha256=' + crypto.createHmac('sha256', secret)
    .update(stamp + '.').update(rawBody).digest('hex');
  return typeof header === 'string' && header.length === want.length
    && crypto.timingSafeEqual(Buffer.from(header), Buffer.from(want));
}
```

A retry is stamped and signed afresh, so each try is checked against the time it
was sent, not the first try's.

```
X-Loadbearer-Signature: sha256=<64 lowercase hex characters>
```

the HMAC-SHA256 of the body alone, is unchanged and still sent beside it, so
receivers on 0.10.0 to 0.12.0 keep verifying. It proves who sent a request, not
when, so it cannot refuse a replay; move to V2 when you can. Without a secret
neither signature is sent (the timestamp still is), and the receiver has only
the URL's own secrecy to go on. Both `secret` and `webhook_url` are worth treating as
credentials, since many receivers put their token in the URL; neither is logged
or printed.

## Delivery, and what a failure looks like

- **Never on the scan path.** A scan hands the event to a queue and carries on;
  a task of its own sends it. A receiver that is slow, down or refusing neither
  delays a scan nor fails one.
- **One at a time, in order, up to three tries** each, with a 10-second timeout
  per try and a wait between them of 2 seconds, then 4. A try is repeated when
  there was no answer — no connection, a timeout — or the answer was a `5xx` or
  a `429`. Any other answer, including any other `4xx`, ends it. `Retry-After`
  is not read.
- **Redirects are not followed.** The receiver configured is the only one; a
  `3xx` is a failure.
- **The queue holds 16.** If it is full, because the receiver has been failing
  for a while, the new event is dropped, logged and counted. The digest is the
  backstop.
- **Certificates** are checked against the same built-in root set the sign-in
  uses, not the machine's trust store. `[auth] ca_bundle` is trusted here too, for
  a receiver behind an internal CA. There is no option to skip verification.
- **The log** records each outcome with the event, the status and the receiver's
  scheme, host and port — never its path or query string, which is where a
  webhook URL usually keeps its own token, and never the secret.

[Metrics](Metrics) counts the same outcomes in `notifications_total{event,result}`:
`event` is `findings.critical` or `digest`; `result` is `sent`, `failed` (refused,
or no answer, after three tries) or `dropped` (never sent, because too many were
already waiting). A `failed` that rises means alerts are not reaching anybody,
which is worth an alert of its own through some other route. A `test` event is
sent from the command line by a process with no metrics, so it is not counted.
