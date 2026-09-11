# Authelia

**Run end to end against Authelia 4.39.25**, behind Nginx Proxy Manager, with
file-based users — discovery, the authorization request, the code exchange, the
ID token, a group claim read out of it, a role, and mail over SMTP. Everything
below is what actually worked, not a reconstruction. Where a version older than
4.39 differs, it is called out.

The general contract is in
[Adding an identity provider](Adding-an-Identity-Provider). If you are here to
give somebody an account, skip to [Adding a user](#adding-a-user) — but read
[Mail](#mail-so-that-people-can-enrol-themselves) first if you have not set it
up, because without it you are the delivery mechanism for their enrolment link.

## Authelia's side

In `configuration.yml`:

```yaml
identity_providers:
  oidc:
    jwks:
      - key: {{ secret "/secrets/oidc.key" | mindent 10 "|" | msquote }}
    claims_policies:
      fleet:
        id_token:
          - 'groups'
          - 'name'
          - 'preferred_username'
          - 'email'
    clients:
      - client_id: 'loadbearer-fleet'
        client_name: 'loadbearer-fleet'
        public: true
        require_pkce: true
        pkce_challenge_method: 'S256'
        token_endpoint_auth_method: 'none'
        authorization_policy: 'two_factor'
        claims_policy: 'fleet'
        consent_mode: 'pre-configured'
        pre_configured_consent_duration: '1M'
        redirect_uris:
          - 'https://fleet.example.com/auth/callback'
        scopes: ['openid', 'profile', 'email', 'groups']
```

Five of those lines decide whether this works, or works pleasantly:

- **`claims_policies` with those four claims in the `id_token`.** Authelia sends
  them to userinfo only by default, and this never calls userinfo. Leave
  `groups` out and you sign in successfully and match no grant; leave the other
  three out and it works but labels you with your UUID subject. **No equivalent
  exists before 4.39**; on an older version, upgrading is the fix.
- **`consent_mode: 'pre-configured'`.** Authelia's default is to ask on every
  single sign-in. Nothing here sends `prompt=consent` — the screen is the
  provider's choice, and this is the field that changes it. `implicit` skips it
  altogether, which is defensible when the same team runs both ends. You are
  still asked **once** in `pre-configured` mode: the decision is recorded on
  first use, for the duration, and is revocable from Authelia's own settings.

  The duration is Authelia's own notation — `1M` is a month, `1w` a week —
  and **a spelled-out value like `'1 month'` does not parse.** It fails as a
  YAML error rather than as a bad value, which sends you looking for a
  syntax mistake you did not make.
- **`token_endpoint_auth_method: 'none'`.** The code exchange arrives with no
  client secret. Get this wrong and it fails *after* the user has
  authenticated, which is a confusing place to land.
- **All four scopes.** `openid profile email` are always requested; Authelia
  rejects a request asking for a scope the client does not list.
- **`jwks`** replaced `issuer_private_key` in 4.38. The template filters shown
  are what 4.39.25 accepts, and need `X_AUTHELIA_CONFIG_FILTERS=template` in
  the environment — without it the line is treated as a literal and the key
  never loads.

Leave the signing algorithm alone; the RS256 default is what this expects.

Users come from `users_database.yml`, and Authelia puts **group names** in the
claim:

```yaml
users:
  iain:
    disabled: false
    displayname: 'Iain Smith'
    password: '$argon2id$v=19$m=65536,t=3,p=4$...'
    email: 'iain@example.com'
    groups:
      - 'fleet-admins'
```

Generate the hash with `authelia crypto hash generate argon2`, and copy only
from `$argon2id` onwards — the `Digest: ` prefix is not part of the value, and
including it makes every password wrong. Put it in **single** quotes so the
shell and YAML leave the `$` signs alone.

**The login name is the YAML key**, not the email. Typing the address gets
`user not found` unless you enable `authentication_backend.file.search.email`.

Validate before restarting — that command knows your version's schema:

```bash
docker compose run --rm authelia authelia validate-config --config /config/configuration.yml
docker compose restart authelia
```

**`restart`, not `up -d`.** Compose recreates a container when the *compose
file* changes, and the configuration is a bind-mounted file it knows nothing
about — so `up -d` reports everything up to date and leaves Authelia running
the config it read at startup. Every symptom you were trying to fix is still
there, and nothing tells you why.
`docker inspect -f '{{.State.StartedAt}}' authelia` is the one-line check that
your edit is actually in effect.

**And when it does report an error, the line number is not a line in your
file.** The `jwks` template expands the whole PEM key inline, so everything
below it shifts down by the length of the key — a 75-line file reporting an
error at line 110 is pointing about 35 lines higher than it seems to. Subtract
the key.

## This side

```toml
[auth]
mode = "oidc"
issuer = "https://auth.example.com"     # bare origin, no trailing slash
client_id = "loadbearer-fleet"
client_secret = ""
groups_claim = "groups"
extra_scopes = ["groups"]               # Authelia emits groups only when asked

[[auth.grants]]
group = "fleet-admins"                  # the *name* from users_database.yml
role = "admin"
```

No `ca_bundle` if the provider has a publicly-trusted certificate — a public
hostname with Let's Encrypt needs nothing here.

## Prove it

```bash
loadbearer-fleet --config /etc/loadbearer-fleet/fleet.toml check-auth
```

```
  ok    discovery          https://auth.example.com
  ok    issuer             advertised as https://auth.example.com
  ok    client type        public — PKCE, no secret
  ok    redirect URI       https://fleet.example.com/auth/callback
  ok    scopes             openid profile email groups
  ok    ID token signing   RS256 offered
  ok    authorization      client registered, redirect URI matched, scopes and PKCE accepted
  ok    grants             1 configured
  ok    CA trust           built-in roots only, not the machine's trust store
```

Then sign in. If you are refused, the count tells you which side: `0 group(s)`
means `claims_policies` did not take; any other number means it did and
`fleet-admins` does not match `users_database.yml`.

If you get in but the banner names you with a UUID, the policy is carrying
`groups` and not the other three. The sign-in log line says as much.

## The proxy, which is where two whole evenings go

Both of these present as *this tool's* problem and are not.

**Authelia derives its issuer from the request it received.** Forward
`X-Forwarded-Proto: http` and it refuses to serve discovery at all —
`invalid X-Forwarded-Proto header value 'http'` in its log — which arrives here
as a failed discovery. So the proxy must pass the original `Host` and force
SSL. Turning "Force SSL" off on that proxy host breaks sign-in.

**Do not put this dashboard behind Authelia's forward-auth.** It is an OIDC
*client*, not a protected app; an `auth_request` in front of it would intercept
its own `/auth/callback`. Authelia protects nothing here — it issues tokens.
Two proxy hosts, and only the Authelia one has auth on it.

If Authelia and the proxy are separate Docker stacks they are on separate
networks, and `expose:` publishes nothing beyond its own — which is a 502 from
the proxy, not a fleet problem. Join the proxy's network as external, and
forward to the **container name**, not `localhost`.

## Mail, so that people can enrol themselves

`authorization_policy: 'two_factor'` needs a registered TOTP device, and
Authelia delivers the enrolment link — and every password reset — by email.
Until mail works you are the delivery mechanism for both, reading links out of
a file inside the container and sending them on. That is fine for proving the
chain and unworkable for a second user.

**Set mail up before you add anyone.** The configuration below is what runs on
4.39.25 against SMTP2GO.

### First, prove the credentials without Authelia

`disable_startup_check: false` means Authelia dials the mail server at boot and
**refuses to start if it cannot get through** — so a wrong password takes
sign-in down rather than merely failing to send. Test from the host that will
be doing the sending, not from your laptop:

```bash
curl --url 'smtp://mail.smtp2go.com:2525' --ssl-reqd \
  --mail-from 'auth@example.com' --mail-rcpt 'you@example.com' \
  --user 'SMTP-USERNAME:SMTP-PASSWORD' -T - <<'EOF'
From: Authelia <auth@example.com>
To: You <you@example.com>
Subject: SMTP test

If this arrives, the credentials and the sender verification are both good.
EOF
```

That proves three things at once: the credentials, the sender domain being
verified at the provider, and the port not being blocked outbound. On SMTP2GO
the credential is an **SMTP user** created in the dashboard, not your account
login, and the sender domain has to be verified before anything will send.

And take a copy first, so a failed boot is one command to undo:

```bash
sudo cp config/configuration.yml config/configuration.yml.pre-smtp
```

### Then the notifier

`notifier` takes **exactly one** backend, so this replaces `filesystem:`
entirely rather than joining it:

```yaml
notifier:
  disable_startup_check: false
  smtp:
    address: 'submission://mail.smtp2go.com:2525'
    sender: 'Authelia <auth@example.com>'
    identifier: 'auth.example.com'
    username: 'SMTP-USERNAME'
    password: {{ secret "/secrets/smtp_password" | msquote }}
```

- **`address:` is the 4.38+ form.** Older documentation shows `host:` and
  `port:`; this version wants the URL, and the scheme decides the TLS:
  `submission://` is STARTTLS (what `--ssl-reqd` proved above),
  `submissions://` is implicit TLS on 465, `smtp://` is neither.
- **The password goes in a file**, beside the other secrets, never on a command
  line where it lands in shell history:

  ```bash
  read -rsp 'SMTP password: ' PW && printf '%s' "$PW" | sudo tee secrets/smtp_password >/dev/null; unset PW
  sudo chown --reference=secrets/oidc.key secrets/smtp_password
  sudo chmod --reference=secrets/oidc.key secrets/smtp_password
  ```

  `read -rsp` does not echo, and `printf '%s'` leaves no trailing newline in
  the secret.

### How to tell the check actually ran

```bash
docker compose restart authelia
docker compose logs --tail 12 authelia
```

There is no line that says "mail is configured". What says it is **the gap**:

```
13:37:40  Storage schema is already up to date
13:37:45  Startup complete
```

Five seconds between those two is Authelia dialling the mail server. Before the
notifier was configured they landed in the same second. If it cannot connect
you get an error and no `Startup complete` at all — and then:

```bash
sudo cp config/configuration.yml.pre-smtp config/configuration.yml
docker compose restart authelia
```

**Mail does not give you emailed sign-in codes.** Authelia has no email second
factor: the second factor stays TOTP, and mail carries enrolment links and
password resets. That is the part that matters — it is what lets somebody who
is not you start using the dashboard.

### Without mail, for a first run

`notifier: filesystem` writes what it would have sent to a file:

```yaml
notifier:
  filesystem:
    filename: '/config/notification.txt'
```

```bash
docker compose exec authelia cat /config/notification.txt
```

It stays empty until Authelia actually sends something — so submit your
password first, and the link appears when it asks for the second factor you do
not have yet. Good for proving the OIDC chain on your own account; replace it
before anyone else needs an account.

## Adding a user

Six steps, two of which are conditional. All of it is on the Authelia side
except step 3.

**1. Hash the password.**

```bash
docker compose run --rm authelia authelia crypto hash generate argon2
```

It prompts, then prints `Digest: $argon2id$v=19$...`. **Copy from `$argon2id`
onwards** — the `Digest: ` prefix is not part of the value, and including it
makes every password wrong.

**2. Add them to `users_database.yml`.**

```yaml
users:
  jbloggs:
    disabled: false
    displayname: 'Joe Bloggs'
    password: '$argon2id$v=19$m=65536,t=3,p=4$...'
    email: 'joe.bloggs@example.com'
    groups:
      - 'fleet-viewers'
```

Single quotes around the hash so the shell and YAML leave the `$` signs alone.
**The login name is the YAML key** — `jbloggs`, not the email address, unless
`authentication_backend.file.search.email` is on.

**3. Only if that group is new to the dashboard**, add a grant in
`/etc/loadbearer-fleet/fleet.toml`:

```toml
[[auth.grants]]
group = "fleet-viewers"
role = "viewer"
```

`group` is matched **exactly** against the claim, so it has to be the same
string as in `users_database.yml`. A group that already has a grant needs
nothing here. `viewer` reads everything and cannot trigger a rescan; add
`tags = { site = "glasgow" }` to scope them to part of the estate.

**4. Restart whatever read the file.**

```bash
docker compose restart authelia          # always — the file backend reads at startup
sudo systemctl restart loadbearer-fleet  # only if you changed fleet.toml
```

Set `authentication_backend.file.watch: true` once and the first of those goes
away for every future user.

**5. Tell them their username.** They visit the dashboard, and on the sign-in
page use **Reset password?** to set their own. Their first sign-in then walks
them through enrolling a TOTP device. Nothing for you to fetch or forward —
which is what the mail configuration above buys.

**6. Check it landed.**

```bash
loadbearer-fleet --config /etc/loadbearer-fleet/fleet.toml check-auth | grep grants
```

If they sign in and are refused, the message counts the groups it decoded:
**`0 group(s)`** means the claims policy is not carrying `groups`; any other
number means it is, and the name does not match your grant.

**The most privileged matching grant wins**, so adding a viewer grant does not
demote an existing admin — taking them out of the admin group does.
