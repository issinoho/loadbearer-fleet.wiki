# Adding an identity provider

What this needs from any OIDC provider, and how to prove each piece without
waiting for somebody to try signing in.

**`check-auth` does the proving.** It contacts the provider, sends the same
authorization request a real sign-in sends, and reads the answer — so it
settles in one command what otherwise takes several rounds of `curl`. It exits
non-zero on failure, so it can gate a deploy.

```bash
loadbearer-fleet --config /etc/loadbearer-fleet/fleet.toml check-auth
```

Per-provider specifics: **[Authelia](Identity-Provider-Authelia)**,
[Entra ID](#entra-id), [Keycloak and Authentik](#keycloak-and-authentik).

## The contract

| | |
| --- | --- |
| Discovery | `{issuer}/.well-known/openid-configuration`, and **redirects are not followed** — following one from a discovery URL would make this an SSRF primitive |
| Issuer | the document's `issuer` must equal what you configured, exactly |
| Flow | authorization code with **PKCE `S256`** |
| Client | **public** — no secret. `client_secret` exists for providers that insist, but the intended shape is a public client |
| Redirect URI | `{public_url}/auth/callback`, matched byte for byte |
| Scopes | `openid profile email`, plus anything in `extra_scopes` |
| Roles | from a claim in the **ID token** |
| Names | `name`, `preferred_username` or `email`, also from the ID token — a session with none of them is labelled with its subject |
| Certificate | verified against a **built-in** root set, not the machine's trust store |

Two of those are the ones that cost people time.

### Claims must be in the ID token

**This reads the ID token and never calls the userinfo endpoint.** A claim that
only appears at userinfo is invisible here. For `groups` that means you sign in
successfully and match no grant; for `name`, `preferred_username` and `email`
it means the banner labels you with your subject, which on most providers is a
UUID. The sign-in log line says which happened.

On **Entra** that means a token-configuration change and no scope. On a
**self-hosted** provider it usually means the opposite — a scope to request the
claim, plus a setting deciding which claims go in the ID token rather than only
at userinfo.

`check-auth` cannot see this, and says so. The sign-in itself tells you: the
refusal **counts the groups it decoded**, so

- **`0 group(s)`** — the claim never arrived. A provider-side setting.
- **`2 group(s)`** — it arrived and your `[[auth.grants]]` values do not match
  what is in it.

### An internal CA has to be pointed at

The HTTP client trusts a built-in root set and does **not** read the machine's
trust store, so installing your CA on the server changes nothing:

```toml
[auth]
ca_bundle = '/etc/loadbearer-fleet/internal-ca.pem'
```

Added to the built-in roots rather than replacing them, so moving the provider
to a publicly-trusted certificate later needs no change here. A publicly-trusted
certificate needs no setting at all. There is no option to skip verification.

## Roles and scopes

```toml
[[auth.grants]]
group = "fleet-admins"          # matched exactly against the claim
role = "admin"                  # everything below, and suppress findings, and trigger a rescan

[[auth.grants]]
group = "fleet-contributors"
role = "contributor"            # read, submit results, acknowledge and snooze findings

[[auth.grants]]
group = "glasgow-desktop-team"
role = "viewer"                 # read only
tags = { site = "glasgow" }     # and only machines tagged this way
```

**The three roles nest**: a `contributor` does everything a `viewer` does and
may also submit results through the dashboard or the API, and acknowledge or
snooze a finding on a machine in their scope; an `admin` does everything a
contributor does and may also suppress a finding — for one machine, a set of
tags or the whole fleet — and trigger a rescan. **0.13.0.** An `admin` whose grant
has `tags` may suppress only inside that scope: for a machine in it, or a set of
tags that includes the scope's own, never fleet-wide. Submitting results does nothing
unless `[server] upload_dir` is set — see
[Submitting a result](HTTP-API#submitting-a-result) — but acknowledging and
snoozing need no setting. `GET /api/me` says which of these the caller may do:
`may_upload`, `may_triage`, `may_suppress` and `may_rescan`. What each does is
in [Findings](Findings#acknowledge-snooze-suppress).

`group` is matched **exactly** against whatever the provider puts in the claim,
and that differs: **Entra emits group object IDs**; **Authelia, Keycloak and
Authentik emit group names**. Getting it wrong is the usual cause of a sign-in
that succeeds and lands no role.

The most privileged matching grant wins, and scopes are the union of the
matching grants at that role — so somebody in two site groups sees both sites.
A grant with no `tags` means the whole fleet and swallows the rest.

**Somebody who authenticates but matches no grant is refused**, not shown an
empty dashboard. Authenticating is not being authorized.

## Reading a failed check

`check-auth` names the stage, so the fix is local to it.

| What it says | What to change |
| --- | --- |
| `FAIL discovery` | `auth.issuer` — the bare origin, no trailing slash, no `/.well-known`. Or the host cannot reach the provider. Or a private CA needs `ca_bundle` |
| `FAIL issuer` | the proxy in front of the provider is not passing the original `Host` and `X-Forwarded-Proto: https`, so the provider advertises an issuer nobody asked for |
| `FAIL scopes` | the provider does not offer one of them — usually `groups` needs enabling |
| `FAIL authorization ... invalid_client` | `auth.client_id`, or the client is not registered for the authorization code flow as a public client |
| `FAIL authorization ... invalid_request` | the redirect URI is not registered *exactly* as the report printed it |
| `FAIL authorization ... invalid_scope` | the **client** is not allowed a scope the provider does offer. Add it to the client, or drop it from `extra_scopes` |
| `FAIL grants` | none configured, so nobody could sign in |

That `invalid_scope` row is the distinction worth knowing: the `scopes` check
asks what the *provider* offers, and the authorization probe asks what this
*client* is allowed. They fail differently and mean different things.

## Signing out, and the consent screen

Two behaviours that get reported as faults here and are the provider's to
decide.

**Sign out ends this dashboard's session only.** It lands on
`/auth/signed-out`, which says so. Signing the user out of the provider as well
would sign them out of everything else that uses it, so this does not do that —
which means signing back in may not ask for a password. The session itself is
genuinely gone: it is held server-side and keyed by the hash of the cookie, so
every copy of that cookie is dead, whichever browser holds it.

**A consent screen on every sign-in is a client setting.** Nothing here sends
`prompt=consent`, and the scope list does not change between sign-ins. Entra
records consent once per user by default; Authelia asks every time until the
client says
[otherwise](Identity-Provider-Authelia); Keycloak has *Consent required* per
client.

## Entra ID

Register an app, note the **Directory (tenant) ID** and the **Application
(client) ID**, and add `{public_url}/auth/callback` as a **Web** redirect URI.
Leave it a public client — no secret needed.

```toml
[auth]
mode = "oidc"
issuer = "https://login.microsoftonline.com/<tenant-id>/v2.0"
client_id = "<application-id>"
groups_claim = "groups"
```

Two Entra-specific points:

- **Emit `groups` from Token configuration**, not as a scope — so
  `extra_scopes` stays empty.
- **A multi-tenant issuer is refused at load time.** `/common/`,
  `/organizations/` and `/consumers/` advertise a templated `{tenantid}`
  issuer that can never match the URL it was fetched from. Use your own
  tenant's.

Grants take group **object IDs**.

## Keycloak and Authentik

Both follow the contract above, and both need what every self-hosted provider
needs: the `groups` scope requested via `extra_scopes`, and a mapper putting
the claim in the **ID token** rather than only at userinfo. In Keycloak that is
a group-membership mapper with *Add to ID token* switched on.

Not tested here, so treat the specifics as a starting point and let
`check-auth` arbitrate. [Authelia](Identity-Provider-Authelia) *has* been run
end to end, and is the closest worked example.
