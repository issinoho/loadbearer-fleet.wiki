# Uploading from loadbearer

loadbearer 1.8.0 and later can post their own result to this server when a run
finishes: `run --upload`. It is for an estate where machines cannot reach a
share, or where nothing collects a file back — Intune, a GPO startup script.
It needs loadbearer-fleet 0.9.0 or later for `token new`; the endpoint itself
is the same [`POST /api/upload`](HTTP-API#submitting-a-result) a script can
call.

Four steps: make a token, put the secret on the machines, run with `--upload`,
check it arrived.

## 1. Make a token, on the server

```
loadbearer-fleet token new --name site-glasgow --tag site=glasgow --limit-per-minute 600
```

It needs no config and writes nothing. It prints the secret once, for the
machines, and an entry for the server's config that holds only the secret's
SHA-256:

```
The secret, for the machines that submit with it. It is shown once and kept nowhere:

    lbf_c_NxPLExM7X9yEBDbpknLJ4qgm-ONrkNFZrXPBePpK8
...
[[ingest.tokens]]
name = "site-glasgow"
token_sha256 = "57be38ae4ddc27a134479998a1c22ccc381130b5667144ca82030ea925a95bb5"
limit_per_minute = 600

[ingest.tokens.tags]
site = "glasgow"
```

Paste the entry into `fleet.toml` — which needs `[server] upload_dir` set —
and restart the server. Tokens are read at startup.

| Option | Why |
| --- | --- |
| `--name` | What the log and `uploaded_by` show against everything it submits, and what you revoke it by. |
| `--tag site=glasgow` | The token only accepts results carrying this tag, so a leaked Glasgow token cannot write Edinburgh. One token per site is the intended shape. |
| `--limit-per-minute 600` | Every machine at the site shares this token's bucket. Give it roughly the number that finish in the same minute, or spread them with loadbearer's `--jitter`. |
| `--expires 2027-06-30` | Optional. The last day it is accepted, so rotation happens because it was scheduled. |

## 2. Put the secret on each machine

In a file only administrators can read. Anyone who can read it can submit as
that site.

**Windows** (PowerShell, elevated):

```powershell
New-Item -ItemType Directory -Force "$env:ProgramData\loadbearer" | Out-Null
Set-Content "$env:ProgramData\loadbearer\fleet-token" "lbf_c_NxPL...PpK8" -NoNewline
icacls "$env:ProgramData\loadbearer\fleet-token" /inheritance:r /grant:r SYSTEM:R Administrators:R
```

**Linux:**

```bash
sudo install -m 600 /dev/null /etc/loadbearer/fleet-token
echo -n 'lbf_c_NxPL...PpK8' | sudo tee /etc/loadbearer/fleet-token >/dev/null
```

**Why a file, and never the command line or the URL:** a command line shows
up in process listings, EDR telemetry and the deployment tool's step history;
a URL is written down by every proxy and access log it passes. loadbearer has
no `--upload-token` switch for that reason, and refuses an `--upload` URL
carrying a user, a password or a query string.

## 3. Run with `--upload`

**Windows, Command Prompt** — a PDQ Command step or a `.cmd` script:

```
loadbearer.exe run --no-gpu --plain --duration short ^
  --output "%ProgramData%\loadbearer\%COMPUTERNAME%.json" ^
  --tag site=glasgow ^
  --upload https://fleet.example.com/api/upload ^
  --upload-token-file "%ProgramData%\loadbearer\fleet-token"
```

**Windows, PowerShell** — a PDQ PowerShell step, an Intune script, or a
prompt. `%VAR%` and `^` are Command Prompt syntax; PowerShell spells them
`$env:VAR` and a backtick, and wants `.\` to run something from the current
folder:

```powershell
.\loadbearer.exe run --no-gpu --plain --duration short `
  --output "$env:ProgramData\loadbearer\$env:COMPUTERNAME.json" `
  --tag site=glasgow `
  --upload https://fleet.example.com/api/upload `
  --upload-token-file "$env:ProgramData\loadbearer\fleet-token"
```

**Linux:**

```bash
sudo loadbearer run --no-gpu --plain --duration short \
  --output /var/lib/loadbearer/$(hostname).json \
  --tag site=glasgow \
  --upload https://fleet.example.com/api/upload \
  --upload-token-file /etc/loadbearer/fleet-token
```

The end of the output:

```
result written to C:\ProgramData\loadbearer\PC-01.json
uploading result to https://fleet.example.com/api/upload …
result uploaded to https://fleet.example.com/api/upload (added)
```

Run it again with nothing changed and the last line says `(already indexed)`.
That is a success, not a duplicate: ingest is idempotent by content.

**Keep `--output`.** The upload is posted after the file is written, as the
same bytes, so a failed upload loses nothing — and a result that reaches the
server both ways, uploaded and collected from a share, is stored once.

**The `--tag` has to match the token's tags**, or the server refuses the
result. Untagged results are refused by a scoped token too.

### Other ways to give it the token

An environment variable, for testing or CI:

```powershell
$env:LOADBEARER_UPLOAD_TOKEN = Get-Content "$env:ProgramData\loadbearer\fleet-token" -Raw
.\loadbearer.exe run --duration short --tag site=glasgow --upload https://fleet.example.com/api/upload
```

Or a config file, so the deployment step is just `run --config …`. It holds a
path to the token, never the token, so the file can be copied around safely:

```toml
[tags]
site = "glasgow"

[upload]
url = "https://fleet.example.com/api/upload"
token_file = "C:/ProgramData/loadbearer/fleet-token"
```

```
loadbearer.exe run --config C:\ProgramData\loadbearer\loadbearer.toml --duration short
```

`--upload-token-file` wins over `[upload] token_file`, which wins over
`LOADBEARER_UPLOAD_TOKEN`.

## 4. When it doesn't arrive

**Exit `4` means the benchmark finished but the result did not reach the
server.** The `--output` file is still on disk. It wins over `--fail-under`'s
`3`, so a deployment tool can alert on it on its own.

| Situation | What it prints | Exit |
| --- | --- | --- |
| Wrong or revoked token | `the server refused the upload token: that ingest token is not one this server knows. Check the token file…` | 4 |
| Token past its `expires` | `…that ingest token expired after 2027-06-30; ask for a new one…` | 4 |
| Missing or wrong `--tag` | `the server refused this result: this result is not tagged as one you may submit…` | 4 |
| Server unreachable | `could not reach …: … If this machine reaches the web through a proxy, set HTTPS_PROXY…` | 4 |
| Server too busy | Waits out its `Retry-After`, up to two minutes, then gives up. | 4 |
| No token given at all | `--upload needs a token: pass --upload-token-file FILE, set LOADBEARER_UPLOAD_TOKEN…` — before the benchmark runs. | 1 |
| A key in the URL (`…/api/upload?key=…`) | Refused before the benchmark runs. | 1 |

**Skipped runs.** From 0.12.0 the same endpoint also takes the short record a loadbearer release after 1.8.1 posts when a scheduled run is skipped, on battery or busy. A server older than 0.12.0 answers that `400`, so upgrade the server before the machines. What the server does with it is in [Run status records](HTTP-API#run-status-records).

On the server side, `loadbearer_fleet_ingest_tokens_refused_total{reason}`
counts unknown and expired tokens, and the log says so at most once a minute
— see [Metrics](Metrics).

**What loadbearer will and won't do with the connection:**

- https only, except to loopback. Certificates are checked against the
  operating system's trust store, so a corporate root CA works.
- Redirects are not followed — the token goes to the URL you named and
  nowhere else. A redirect is reported, with where it wanted to go.
- A proxy is used if `HTTPS_PROXY` is set. The Windows system proxy is not
  read.
- A server error or an unreachable server is retried twice, at 2 and 8
  seconds. A refused token is not retried.

## Checking the server without a benchmark

Post a result file you already have:

```bash
curl -sS https://fleet.example.com/api/upload \
  -H "Authorization: Bearer $(cat /etc/loadbearer/fleet-token)" \
  -H 'Content-Type: application/json' \
  --data-binary @PC-01.json
```

```json
{ "outcome": "added", "machine_key": "SN-WIN-0001", "hostname": "PC-01" }
```

Or `"already indexed"` if the server has it. A `401` here is the token; a
`403` is the tags; see [the full list](HTTP-API#submitting-a-result).
