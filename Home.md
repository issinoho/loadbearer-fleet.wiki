# loadbearer-fleet

A fleet dashboard over collected [loadbearer](https://github.com/issinoho/loadbearer)
results: point it at the folder your deployment tool drops `.json` result files
into, and it indexes them and reports across the estate.

**Start with the [README](https://github.com/issinoho/loadbearer-fleet#readme)** —
installing it, getting a first result on screen, how the analysis works,
sign-in, running it as a service, backup and removal. It is written to be read
start to finish.

This wiki is for the material that is looked *up*.

| Page | What it holds |
| --- | --- |
| [Command line and configuration](Command-Line-and-Configuration) | Every command, every option, every configuration key. **Generated** from the definitions in the binary by `loadbearer-fleet reference`, so it cannot describe a flag that does not exist. |
| [Findings](Findings) | All fourteen rules the red-flag engine has — code, severity, what fires it, what it is asking you to do — and every threshold with its default. |
| [HTTP API](HTTP-API) | Every endpoint, who may call it, the filter parameters, and how authorization is applied. The dashboard uses nothing else. |
| [Metrics](Metrics) | The full Prometheus surface, the three worth paging on, and why alerting on *absence* matters as much as on age. |
| [Troubleshooting](Troubleshooting) | Symptom first. Mostly refusals rather than faults — the tool declining to do something quietly wrong. |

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
