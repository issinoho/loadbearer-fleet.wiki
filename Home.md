# loadbearer-fleet

A fleet dashboard over collected [loadbearer](https://github.com/issinoho/loadbearer)
results: point it at the folder your deployment tool drops `.json` result files
into, and it indexes them and reports across the estate.

The [README](https://github.com/issinoho/loadbearer-fleet#readme) is the place
to start — installing it, getting a first result in front of you, how the
analysis works, sign-in, running it as a service, backup and removal. This wiki
is for the material that is looked up rather than read.

| Page | What it holds |
| --- | --- |
| [Command line and configuration](Command-Line-and-Configuration) | Every command, every option, every configuration key. **Generated** from the definitions in the binary by `loadbearer-fleet reference`, so it cannot describe a flag that does not exist. |

For deploying loadbearer itself across an estate and collecting the results
this reads — including why the collected copy wants a timestamp in its name —
see [Fleet Deployment](https://github.com/issinoho/loadbearer/wiki/Fleet-Deployment)
in loadbearer's wiki.
