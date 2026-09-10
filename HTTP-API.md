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
