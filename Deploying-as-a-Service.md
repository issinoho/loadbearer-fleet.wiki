# Deploying as a service

An ordered runbook. Every step ends in a command that tells you whether it
worked, because the alternative is finding out from systemd — which reports
these as `217/USER` and `226/NAMESPACE`, codes that say nothing about the
cause.

**`service preflight` checks the whole list for you.** Run it whenever you are
unsure where you are; it names what is missing and how to fix it, and exits
non-zero, so it can gate a deploy script rather than needing careful reading.

This is the Linux/systemd path. For Windows, see
[On Windows](#on-windows) at the end.

## 1. The binary

```bash
sudo install -m 755 ./loadbearer-fleet /usr/local/bin/loadbearer-fleet
loadbearer-fleet --version
```

**Do this first.** `ExecStart` in the generated unit is *whichever binary
printed it*, so generating the unit from an unpacked tarball in your home
directory bakes that path in — and the unit's `ProtectHome=yes` then makes it
invisible to the service. The unit looks perfectly correct and the service
cannot execute itself.

## 2. The account

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin loadbearer-fleet
id loadbearer-fleet
```

The unit's `User=` defaults to this name. Without the account systemd fails at
`217/USER`. Use `--user <other>` on `service unit` and `service preflight`
together if you would rather it ran as an existing account.

## 3. The directories

```bash
sudo mkdir -p /etc/loadbearer-fleet /var/lib/loadbearer-fleet /var/log/loadbearer-fleet
sudo chown loadbearer-fleet: /var/lib/loadbearer-fleet /var/log/loadbearer-fleet
```

`ReadWritePaths` in the unit cannot create a directory, and a missing one fails
the whole unit at `226/NAMESPACE`. **Nothing under `/home`, `/root` or
`/run/user`** — `ProtectHome=yes` makes those invisible rather than merely
unreadable, so a path there fails as though it had never been created.
`service unit` refuses to print a unit for such a config rather than letting
you discover that.

The **state file** — what people have acknowledged, snoozed and suppressed —
needs no directory of its own: by default it sits beside the index, as
`fleet-index.state.db` next to `fleet-index.db`, in
`/var/lib/loadbearer-fleet`. See [The state file](#the-state-file).

**If you want people to submit results through the dashboard**, add one more —
and it goes inside the collection folder, which is where the configuration
insists it lives:

```bash
sudo mkdir -p /srv/loadbearer/collection/uploaded
sudo chown loadbearer-fleet: /srv/loadbearer/collection/uploaded
```

Note the ownership: the collection folder itself only has to be *readable* by
the service, but this one is written to. It is also the one directory whose
absence fails late — not at startup, but the first time somebody uploads — so
`service preflight` checks it too.

## 4. The configuration

```bash
loadbearer-fleet init-config | sudo tee /etc/loadbearer-fleet/fleet.toml > /dev/null
sudo nano /etc/loadbearer-fleet/fleet.toml
```

`sudo` does not help a redirect — the shell opens the file before `sudo` runs —
hence `tee`.

The minimum that has to change:

```toml
[server]
bind = "0.0.0.0:8787"
public_url = "https://fleet.example.com"
collection_dir = '/srv/loadbearer/collection'
index = '/var/lib/loadbearer-fleet/fleet-index.db'
archive_dir = '/var/lib/loadbearer-fleet/archive'

# Only if you want results submitted through the dashboard. It has to sit
# inside collection_dir, and the server refuses to start if it does not.
upload_dir = '/srv/loadbearer/collection/uploaded'

[log]
file = '/var/log/loadbearer-fleet/fleet.log'
```

`[log] file` is not optional here: a service has no console, so without it
there is no way to find out why it did not start, and both `service unit` and
`service install` refuse without one.

A non-loopback `bind` is accepted only with sign-in configured and an https
`public_url` — or an explicit `--allow-remote`. See
[Adding an identity provider](Adding-an-Identity-Provider).

## 5. Check before installing anything

```bash
loadbearer-fleet --config /etc/loadbearer-fleet/fleet.toml service preflight
```

Every line `ok`, and it exits 0:

```
  ok    config             /etc/loadbearer-fleet/fleet.toml
  ok    log file           /var/log/loadbearer-fleet/fleet.log
  ok    binary             /usr/local/bin/loadbearer-fleet
  ok    service account    loadbearer-fleet exists (uid 998, gid 998)
  ok    writable dir       /var/lib/loadbearer-fleet
  ok    writable dir       /var/lib/loadbearer-fleet/archive
  ok    writable dir       /var/log/loadbearer-fleet
  ok    collection folder  /srv/loadbearer/collection
  ok    bind               0.0.0.0:8787
```

Anything `FAIL` carries its own fix. The two that catch people are a
`service account` that does not exist and a `writable dir` that does not —
steps 2 and 3.

## 6. The unit

```bash
sudo loadbearer-fleet --config /etc/loadbearer-fleet/fleet.toml service unit \
  > /tmp/loadbearer-fleet.service \
  && sudo install -m 644 /tmp/loadbearer-fleet.service \
       /etc/systemd/system/loadbearer-fleet.service

sudo systemctl daemon-reload
sudo systemctl enable --now loadbearer-fleet
systemctl status loadbearer-fleet --no-pager
```

**Not `| sudo tee`, and this is worth the extra line.** `tee` truncates its
target before the command on the left has produced anything, so a
`service unit` that *refuses* — a missing `[log] file`, a config path it will
not accept — leaves a **zero-length** unit file behind. systemd reads a
zero-length unit as *masked*, so the next `systemctl start` answers
`Unit loadbearer-fleet.service is masked` and whatever unit was there is gone.
The `&&` means a refusal leaves the installed unit untouched. If it has already
happened, `sudo rm` the empty file and `daemon-reload` to unmask.

Two lines worth reading before enabling:

- **`ExecStart=`** should say `/usr/local/bin/loadbearer-fleet`. If it points
  into a home directory, go back to step 1.
- **`ReadWritePaths=`** should name every directory it writes — the index's,
  the state file's (usually the same directory), the log's, *and* the archive's.
  Everything else is read-only under
  `ProtectSystem=strict`, so a directory missing from that line fails at
  runtime while the service and the dashboard look healthy.

## 7. Confirm it is serving

```bash
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8787/api/health
sudo tail -f /var/log/loadbearer-fleet/fleet.log.$(date -u +%F)
```

The log rotates daily with the date appended, so it is `fleet.log.2026-09-11`
rather than `fleet.log`. The first line of every run names the build, which is
what lets a line from six weeks ago be attributed to the binary that wrote it.

## Moving a by-hand setup into place

Most people meet this runbook *after* running it by hand for a while — an
unpacked tarball in a home directory, a config beside it, and a `serve` command
in a terminal. Almost nothing about that survives becoming a service, because
`ProtectHome=yes` makes a home directory invisible rather than merely
unreadable. Four things move, in this order:

```bash
pgrep -af loadbearer-fleet          # find the by-hand copy and stop it
kill <pid>                          # or the port stays busy, and preflight says so
```

**The binary**, per step 1 — and it matters that this happens before the unit
is generated, because `ExecStart` is whichever binary printed it.

**The config**, out of your home directory:

```bash
sudo install -m 640 -o root -g loadbearer-fleet \
  ~/loadbearer-fleet-*/fleet.toml /etc/loadbearer-fleet/fleet.toml
```

`640 root:loadbearer-fleet` because the service reads it as that account and
nobody else needs to. Then **make every path in it absolute.** A relative
`index = 'fleet-index.db'` resolves *beside the config file*, so it silently
becomes `/etc/loadbearer-fleet/fleet-index.db` and the service needs write
access to its own config directory — don't grant that, set the path:

```toml
[server]
index = '/var/lib/loadbearer-fleet/fleet-index.db'
archive_dir = '/var/lib/loadbearer-fleet/archive'
collection_dir = '/srv/loadbearer/collection'

[log]
file = '/var/log/loadbearer-fleet/fleet.log'
```

**The index**, which is worth carrying rather than rebuilding:

```bash
sudo install -m 640 -o loadbearer-fleet -g loadbearer-fleet \
  ~/loadbearer-fleet-*/fleet-index.db /var/lib/loadbearer-fleet/fleet-index.db
```

**The state file**, if there is one, which cannot be rebuilt and so is not
optional. It is `fleet-index.state.db` beside the index unless `[server] state`
says otherwise. It is created, empty, the first time a release that has one
starts `serve`; until then there is nothing to move.

```bash
sudo install -m 640 -o loadbearer-fleet -g loadbearer-fleet \
  ~/loadbearer-fleet-*/fleet-index.state.db /var/lib/loadbearer-fleet/fleet-index.state.db
```

It is derived data, but only as far as the collection folder still holds every
run. If your collector writes one file per machine — `hostname.json`, over and
over — then the index is the *only* record of anything earlier, and rebuilding
from the folder throws that history away.

**The collection folder**, if it is somewhere the service is about to use for
its own data. Keeping results in `/var/lib/loadbearer-fleet` works, but that
directory is where the index and the archive go, and an `archive/` inside a
scanned folder is confusing to read later. Give the results their own place:

```bash
sudo mkdir -p /srv/loadbearer/collection
sudo mv /var/lib/loadbearer-fleet/*.json /srv/loadbearer/collection/
```

Then whatever writes those files needs its destination updated —
`crontab -l` and `systemctl list-timers` will find it if it is scheduled.
Nothing here ever deletes from a collection folder, and neither should you
until the index has seen what is in it.

Finish with `service preflight`, then step 6.

## The state file

**0.10.0.** What people acknowledge, snooze and suppress is kept in a **state
file**, not in the index. Everything else this service holds can be rebuilt from
the collection folder; a finding somebody has marked as in hand cannot, because
nothing in a result document says so. That is why it is a file of its own.

| | |
| --- | --- |
| Where | Beside the index, named after it: `fleet-index.db` keeps its state in `fleet-index.state.db`. `[server] state` sets it explicitly. |
| Derived? | **No.** Deleting the index is safe; deleting this loses every acknowledgement, snooze and suppression rule, and who made each. |
| Back it up | **Yes**, with whatever backs up the server. It is kilobytes. |
| `backup` | `loadbearer-fleet backup <file>` copies it beside the index snapshot, with `.state` before the extension — `fleet-2026-09-10.db` and `fleet-2026-09-10.state.db` — and says how many acknowledgements, snoozes and rules it holds. It refuses to overwrite either file. |
| Restore | Stop the service, put the snapshot where `index` points and the `.state` copy where `state` points, delete any `-wal` and `-shm` beside the index, start. |
| `forget` | Also clears that machine's acknowledgements and snoozes, and its own suppression rules. It removes the machine's run status record too, and finds a machine that was only ever skipped. |
| Created | Empty, when `serve` first starts. `report` and `backup` only read it. |
| Version | A release that cannot read the version it finds **refuses to start** and says so, rather than begin empty and quietly un-acknowledge every finding. Run the release that wrote it, or restore the copy `backup` took before the upgrade. |
| Writable | By the service account. `service preflight` checks its directory, and the generated unit lists it in `ReadWritePaths`. |

`[server] state` and `[server] index` may not be the same file, and pointing
`state` at anything that is not a state file is refused.

## Upgrading

**Take a `backup` before upgrading**, and keep the state file in whatever backs
up the server: it is the one file here that cannot be regenerated. If the new
release refuses what it finds, the copy is there. Drive, BIOS and volume details
for runs already indexed fill in on `scan --reindex`. So do the OS release, memory layout, run, uptime and security details added in 0.12.0, and the BitLocker cipher and protection added in 0.14.0; the index gains its new columns and tables when it is opened, with no format change, and the run status records of 0.12.0 are read into their own table on the first scan.

```bash
sudo systemctl stop loadbearer-fleet
sudo install -m 755 ./loadbearer-fleet /usr/local/bin/loadbearer-fleet
sudo loadbearer-fleet --config /etc/loadbearer-fleet/fleet.toml service unit \
  > /tmp/loadbearer-fleet.service \
  && sudo install -m 644 /tmp/loadbearer-fleet.service \
       /etc/systemd/system/loadbearer-fleet.service
sudo systemctl daemon-reload && sudo systemctl start loadbearer-fleet
```

**Regenerate the unit, not just the binary.** An installed unit keeps whatever
`ReadWritePaths` it was written with, and that line is generated from the
config as it stood at the time — so **any directory you add to the config
later needs the unit regenerating**, or it stays read-only under
`ProtectSystem=strict` while the service and the dashboard look perfectly
healthy. It is how the missing `archive_dir` in releases before 0.4.1 survived
an upgrade, and it is the trap waiting for anyone who adds `upload_dir` to a
running deployment: nothing fails until the first person tries to submit a
result.

The order matters when both change at once — **install the binary, edit the
config, then generate the unit**, because the unit is whichever binary printed
it reading whatever the config says at that moment.

### With the upgrade script

**From 0.8.1.** [`scripts/upgrade.sh`](https://github.com/issinoho/loadbearer-fleet/blob/main/scripts/upgrade.sh)
does all of the above, in that order. It is a standalone download, not part
of the archive, so it upgrades an install of any version — first used for
0.8.0 → 0.8.1 on a live systemd deployment:

```bash
curl -fsSLO https://raw.githubusercontent.com/issinoho/loadbearer-fleet/main/scripts/upgrade.sh
chmod +x upgrade.sh
sudo ./upgrade.sh          # the latest release
sudo ./upgrade.sh 0.14.0   # or a given one
```

It downloads the Linux archive and checks it against the release's
`SHA256SUMS`, runs the new binary once, then stops the service, installs the
binary, regenerates the unit from the config, installs that only if it
differs (with a `daemon-reload`), starts the service and checks it is still
up three seconds later. If it isn't, the script prints the last 30 lines of
the journal and exits non-zero.

**It refuses before stopping anything** if the checksum fails or the new
binary won't run, so a bad download leaves the running service alone. It does
nothing if that version is already installed — so it is not the way to pick up
a config change on its own; regenerate the unit by hand for that, as above.
If the unit can't be regenerated it says so and keeps the installed one.

`BIN`, `CONFIG` and `SERVICE` override `/usr/local/bin/loadbearer-fleet`,
`/etc/loadbearer-fleet/fleet.toml` and `loadbearer-fleet`:

```bash
sudo CONFIG=/opt/fleet/fleet.toml ./upgrade.sh
```

## Behind a reverse proxy

This does not terminate TLS. Put a proxy in front, forward to `bind`, and set
`public_url` to the proxy's https address.

**Do not put it behind a forward-auth middleware** if you are using OIDC
sign-in. It is an identity-provider *client*, not a protected app, and an
`auth_request` in front of it intercepts its own `/auth/callback`.

## On Windows

```powershell
New-Item -ItemType Directory -Force C:\ProgramData\loadbearer-fleet | Out-Null
$cfg = "C:\ProgramData\loadbearer-fleet\fleet.toml"
.\loadbearer-fleet.exe init-config | Set-Content -Encoding utf8 $cfg
# fill it in, then from an elevated prompt:
.\loadbearer-fleet.exe --config $cfg service preflight
.\loadbearer-fleet.exe --config $cfg service install
sc.exe start loadbearer-fleet
```

`Set-Content -Encoding utf8` rather than `>`, because **Windows PowerShell 5.1
redirects as UTF-16** and the config is read as UTF-8 — `>` there gets you
`stream did not contain valid UTF-8`. PowerShell 7 redirects as UTF-8 and `>`
is fine; `Set-Content -Encoding utf8` works on both.

The service account is the Windows one: `--account DOMAIN\user`, or omit it for
LocalSystem, which reaches a network share as the **machine** account — so the
share's permissions have to grant the device, not you.
