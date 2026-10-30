# loadbearer-fleet

A fleet dashboard over collected [loadbearer](https://github.com/issinoho/loadbearer)
results: point it at the folder your deployment tool drops `.json` result files
into, and it indexes them and reports across the estate.

**Start with the [README](https://github.com/issinoho/loadbearer-fleet#readme)** —
installing it, getting a first result on screen, how the analysis works,
sign-in, running it as a service, backup and removal. It is written to be read
start to finish.

This wiki is for the material that is looked *up*.

**Deploying it?** Three runbooks, all ordered, all with a command at the end of
each step rather than a paragraph of caveats:

| Runbook | |
| --- | --- |
| [Deploying as a service](Deploying-as-a-Service) | Binary, account, directories, config, unit — in the order systemd needs them. `service preflight` checks the lot. |
| [Adding an identity provider](Adding-an-Identity-Provider) | What any OIDC provider has to offer, and how `check-auth` proves each piece without a browser. Then [Authelia](Identity-Provider-Authelia), which has been run end to end. |
| [Uploading from loadbearer](Uploading-from-loadbearer) | Machines posting their own results with `run --upload`: a token from `token new`, the secret in a file, the run command, and what each failure looks like. |

| Page | What it holds |
| --- | --- |
| [Command line and configuration](Command-Line-and-Configuration) | Every command, every option, every configuration key. **Generated** from the definitions in the binary by `loadbearer-fleet reference`, so it cannot describe a flag that does not exist. |
| [Findings](Findings) | All fourteen rules the red-flag engine has — code, severity, what fires it, what it is asking you to do — and every threshold with its default. |
| [HTTP API](HTTP-API) | Every endpoint, who may call it, the filter parameters, and how authorization is applied. The dashboard uses nothing else. |
| [Metrics](Metrics) | The full Prometheus surface, the three worth paging on, and why alerting on *absence* matters as much as on age. |
| [Troubleshooting](Troubleshooting) | Symptom first. Mostly refusals rather than faults — the tool declining to do something quietly wrong. |

## What sits in front of this

This reads a folder. Filling that folder is a separate job, done by whatever
already manages your estate, and the shape of it differs by tool:

```
  deployment tool          the machine                the folder            this
  runs loadbearer   ->   writes --output    ->    one file per run    ->   index -> dashboard
                          (local, fixed)            (source of truth)      (derived)
                                     \______ something has to move it ______/
```

**That middle arrow is not free**, and it is where estates differ.
`loadbearer` spawns no process and, unless told to upload, makes no network
call — it writes a file locally and stops — so the copy is somebody else's
step:

| Tool | How the file gets to the folder |
| --- | --- |
| **PDQ** | A **Pull File** step after the run. The worked example in loadbearer's wiki is this shape. |
| **Intune** | No equivalent step exists — a script or Win32 app runs on the device and nothing collects a file back. **The script does the copy itself**, which makes the run context and the share's permissions the thing to get right: as SYSTEM it reaches a share as the *machine* account. [Written up here](https://github.com/issinoho/loadbearer/wiki/Fleet-Deployment#intune-and-anything-else-with-no-pull-file-step), and marked untested. |
| **Ansible / Salt / Puppet** | A fetch task after the run, which is the PDQ shape by another name. |
| **GPO startup script** | Same as Intune: the script writes the destination. |

Whichever it is, this end does not change — machines are identified from what
is *inside* each document, so filenames carry no meaning and the transport is
yours to choose.

**When that arrow does not exist**, the file can come the other way. A person
with the `contributor` role uploads through the dashboard; a machine with
nobody at it posts to `POST /api/upload` with an
[ingest token](HTTP-API#ingest-tokens) — loadbearer 1.8.0 does that itself
with `run --upload`, [step by step here](Uploading-from-loadbearer). Either way
it becomes an ordinary file
in the collection folder — the configuration insists on that, because an
upload stored anywhere else would exist only in the index, which this project
tells you is safe to delete. Off until `[server] upload_dir` is set.

## Elsewhere

- **[Fleet Deployment](https://github.com/issinoho/loadbearer/wiki/Fleet-Deployment)**
  in loadbearer's wiki — running loadbearer unattended across an estate and
  collecting the results this reads, including why the collected copy wants a
  timestamp in its name and why the local one must not.
- **[SECURITY.md](https://github.com/issinoho/loadbearer-fleet/blob/main/SECURITY.md)** —
  the threat model, what is and isn't covered by tests, and the by-design
  behaviour worth knowing before you report it.
- **[CONTRIBUTING.md](https://github.com/issinoho/loadbearer-fleet/blob/main/CONTRIBUTING.md)** —
  the four checks, the project layout, and the decisions that are decisions
  rather than accidents.

## Two things that explain most of the design

**The collection folder is the source of truth; the index is derived.** Delete
the index and it rebuilds. The one qualification is your collector: the index
keeps a row per *run*, so if each machine overwrites a single file, the index
ends up holding history the folder no longer has — which is why a format change
renames the index rather than dropping it, why `archive_dir` exists, and why
the collected copy is worth naming per run.

**Data quality is a first-class input.** loadbearer records when a run should
not be read at face value — a thermally limited machine, a measurement taken on
battery, a `--target-dir` that turned out to be a RAM disk. Ranking an estate
while ignoring those produces confident nonsense, so they are indexed alongside
the numbers and surfaced in their own queue.
