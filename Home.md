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
| [Findings](Findings) | All twenty-four rules the red-flag engine has — code, severity, what fires it, what it is asking you to do — every threshold with its default and how to set a different line for some machines, how a finding is acknowledged, snoozed or suppressed, and what the findings lead to. |
| [HTTP API](HTTP-API) | Every endpoint, who may call it, the filter parameters, and how authorization is applied. The dashboard uses nothing else. |
| [Metrics](Metrics) | The full Prometheus surface, the three worth paging on, which counts include findings somebody has acknowledged, and why alerting on *absence* matters as much as on age. |
| [Notifications](Notifications) | The webhook: what is sent for a new critical finding and in a digest, how to check the signature, when nothing is sent, and what a failed delivery looks like. |
| [Troubleshooting](Troubleshooting) | Symptom first. Mostly refusals rather than faults — the tool declining to do something quietly wrong. |

## The dashboard

`serve` shows seven tabs and a page per machine. The README describes each at
length; this is where they are, and where the lookup material for each lives.

| Tab | Shows | Reference |
| --- | --- | --- |
| **Overview** | How many machines need attention, what changed over a week, four weeks or thirteen, the findings queues, and the estate week by week. **Print report** opens it as a document for the browser's Print or Save as PDF, at `#/report`. | [`/api/changes`, `/api/timeline`](HTTP-API#groups-history-and-the-components-tab) |
| **Cohorts** | Each machine against the median of identical machines. | [Why the comparison is to peers first](Findings#why-the-comparison-is-to-peers-first) |
| **Groups** | The estate by site, system model, CPU, OS or any tag, judged against identical machines rather than raw score. | [`/api/groups`](HTTP-API#get-apigroups) |
| **Components** | How one measure is spread across the estate, and every machine against every graded component. A cell marked weak is the `component_weak` finding. | [`/api/distribution`, `/api/heatmap`](HTTP-API#get-apidistribution) |
| **Lifecycle** | Replace, repair, investigate, watch or keep, with the reasons. | [What the findings lead to](Findings#what-the-findings-lead-to) |
| **Machines** | A sortable table, and a drilldown per machine. | [`/api/machine/{key}`](HTTP-API#endpoints) |
| **Compare** | Two to four runs head to head. | [Comparing runs](HTTP-API#comparing-runs) |

**0.12.0 additions.** The filter row has a **Security** select: Secure Boot off
or on, legacy BIOS boot, no TPM exposed, TPM present, TPM 1.2, and, on Linux,
no dm-crypt detected under `/` or root on dm-crypt. It is offered only when a
machine in view has a run that asked for `--collect security`, or when a link
sets it. Each option matches only machines whose latest run **read** that fact,
so a machine that was not asked is on neither side of it, and an empty result
says so. It is `posture=` in the address and [the API](HTTP-API#filtering).

**0.14.0.** The Security select gains three options, for Windows machines whose
run was elevated: System volume not encrypted, Partly encrypted, and BitLocker
protection off. System volume encrypted now takes in a BitLocker volume too. On a
machine's page the Security line reads, for example, `system volume encrypted
(BitLocker, XTS-AES 256, protection on)`, `system volume not encrypted` or
`system volume partly encrypted (…)`; a Windows run that asked for security but
was not elevated, or predates loadbearer 1.11.0, still says `disk encryption not
read on Windows`.

On a machine's page, **Security** and **Uptime** are shown only when that run
asked for them, and each says "not reported" for what could not be read.
**Uptime** is as of the run, not a live count, and reads "last restarted" on
Windows and "booted" elsewhere. **Memory** gives the slots filled and the
modules, with a table below when there are more than two kinds; **OS** adds
edition, version and build the OS text does not already say. **Measured** adds
`took` for how long the run took, and `elevated` or `not elevated` where the run
asked for elevation. **Last attempt** appears only when a skipped run is newer
than the latest result. A machine whose run did not ask shows none of the
asked-for lines, and one quiet line says which `--collect` adds them if another
machine in view did.

The Overview gains a **Tried, never measured** card, only when a machine has
told the server a run was skipped and has no result yet. It lists up to twenty
by hostname (or key), newest first, each with when and why it was skipped, and
says how many there are if more. It is not a finding, and the printed report
leaves it out.

A finding can be acknowledged, snoozed or suppressed from the dashboard by
people with the right role: [what each does](Findings#acknowledge-snooze-suppress).
**Download CSV** on the Machines tab and on the findings queue saves what is on
screen, and the same files come from [`/api/machines.csv` and
`/api/findings.csv`](HTTP-API#csv). **Views**, in the header, gives the view on
screen a name; the list is kept in the browser and nothing about it reaches the
server. Every view is a link, so the address is the view.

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

## Three things that explain most of the design

**The collection folder is the source of truth; the index is derived.** Delete
the index and it rebuilds. The one qualification is your collector: the index
keeps a row per *run*, so if each machine overwrites a single file, the index
ends up holding history the folder no longer has — which is why a format change
renames the index rather than dropping it, why `archive_dir` exists, and why
the collected copy is worth naming per run.

**What people say about findings is the one other thing that is not derived.**
Acknowledgements, snoozes and suppressions are kept in a **state file** beside
the index, not in it, because nothing in the collection folder could bring them
back. It has to be backed up; `backup` copies it. See
[Findings](Findings#acknowledge-snooze-suppress) and
[Deploying as a service](Deploying-as-a-Service#the-state-file).

**Data quality is a first-class input.** loadbearer records when a run should
not be read at face value — a thermally limited machine, a measurement taken on
battery, a `--target-dir` that turned out to be a RAM disk. Ranking an estate
while ignoring those produces confident nonsense, so they are indexed alongside
the numbers and surfaced in their own queue.
