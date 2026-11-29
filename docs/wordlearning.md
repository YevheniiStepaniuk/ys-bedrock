# WordLearning (`words-app.stepaniuk.me`)

End-to-end guide: how the app runs here, the first deploy, updates, and what to do when it breaks.

## How it runs

Two services in the `apps` stack, on one origin:

| Service     | Image                                           | Networks                     | Traefik routes                                       |
|-------------|-------------------------------------------------|------------------------------|------------------------------------------------------|
| `words-api` | `ghcr.io/yevheniistepaniuk/wordlearningapp-api` | `proxy`, `internal`, `words` | `https://words-app.stepaniuk.me/api*` and `/health`  |
| `words-web` | `ghcr.io/yevheniistepaniuk/wordlearningapp-web` | `proxy`, `words`             | every other path on `https://words-app.stepaniuk.me` |

- **TLS** comes from Traefik (Let's Encrypt, like every other router). The web image is Caddy plus
  the built PWA. It runs with `DOMAIN=":80"`, so it serves plain HTTP inside Docker and never asks
  for a certificate.
- **`/api` and `/health` go straight to the API and skip the web image's Caddy.** Caddy would
  replace `X-Forwarded-For` with Traefik's address, and the API's per-IP auth-failure limit would
  then count every client as one. Traefik drops any `X-Forwarded-*` headers a client sends and sets
  the real address. The API runs with `TRUST_PROXY=true`.
- **Sign-in.** On the web, people sign in with **Continue with Google**. A Google account the app
  doesn't know gets a new account of its own on first sign-in. After that, anyone can add passkeys.
  The desktop app keeps using `API_TOKEN` and acts as the Owner. Google sends the browser back to
  `https://words-app.stepaniuk.me/api/v1/auth/google/callback`, which Traefik routes to the API. The
  API builds that URL from `WEB_ORIGIN`, and it always sets its cookies `Secure`, so nothing depends
  on proxy headers.
- **Headers.** The API router uses `secure-headers@file`. The web router adds none, because the web
  image already sends HSTS, `nosniff`, `Referrer-Policy: same-origin`, the CSP and the cache headers
  the installed PWA relies on.
- **Data.** The API uses the shared `postgres` (database `wordlearning`) and the shared `redis`
  (db `1`). It sits on `proxy` as well as `internal` because it calls OpenRouter and Google, and
  `internal` has no internet. `pg-backup` dumps every database, so `wordlearning` is in the nightly
  backup with no extra setup.
- **Secrets.** App secrets live in `/opt/ys-infra/.env.wordlearning` on the server, separate from
  the infra `.env`, so the API never sees the infra secrets. Only the shared Postgres and Redis
  credentials come from `.env`. CI never touches either file (`.env.*` is gitignored), and deploys
  never overwrite them.
- **Images.** The WordLearning repo's CI publishes all three images on every push to `main` that
  passes its checks: `:main` (always the newest) and `:sha-<7 chars>` (one fixed commit). Pushing a
  `vX.Y.Z` tag publishes `:vX.Y.Z` and `:latest`. `WORDS_TAG` picks the tag for both images, so the
  API and the web app always come from the same build.
- The Telegram bot from the WordLearning repo isn't deployed here.

## Settings

### `/opt/ys-infra/.env` (optional, all have defaults)

These aren't in `.env.example`. Add them only to change a default.

| Variable            | Default                  | What it does                                                         |
|---------------------|--------------------------|----------------------------------------------------------------------|
| `WORDS_TAG`         | `latest`                 | Image tag for both images: `main`, `sha-abc1234` or `v0.2.0`.        |
| `WORDS_DOMAIN`      | `words-app.stepaniuk.me` | Host for both routers and the API's `WEB_ORIGIN`. Changing it breaks existing passkeys and needs a new redirect URI in Google. |
| `WORDS_POSTGRES_DB` | `wordlearning`           | Database name on the shared Postgres.                                |

`latest` only moves when you push a release tag. Until you have one, set `WORDS_TAG=main`.

### `/opt/ys-infra/.env.wordlearning` (app secrets)

```text
OPENROUTER_API_KEY=sk-or-...
API_TOKEN=<64 hex chars>
GOOGLE_CLIENT_ID=123-abc.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-...
OWNER_EMAIL=you@gmail.com
```

| Variable               | Required | What it does |
|------------------------|----------|--------------|
| `OPENROUTER_API_KEY`   | yes      | The API won't start without it. |
| `API_TOKEN`            | yes      | At least 32 characters. The desktop app sends it and acts as the Owner. |
| `GOOGLE_CLIENT_ID`     | set both or neither | Turns on **Continue with Google**. If only one is set, the API won't start. If neither is set, web sign-in offers passkeys only, and nobody has a passkey yet. |
| `GOOGLE_CLIENT_SECRET` | set both or neither | Same as above. |
| `OWNER_EMAIL`          | strongly advised | Your Google address. Its first sign-in takes over the Owner account, the one the desktop app and `API_TOKEN` use. |

Any other variable from the WordLearning repo's `.env.example` also works here, for example
`LOG_LEVEL` or `AI_AUDIT_RETENTION_DAYS`. The exceptions are the ones the compose file sets itself:
`DATABASE_URL`, `REDIS_URL`, `PORT`, `TRUST_PROXY` and `WEB_ORIGIN`. Leave out `WEB_PASSWORD_HASH`:
it's retired, and the API only logs a warning about it.

## First deploy

Prerequisites: the VPS is bootstrapped and the `data` and `edge` stacks are up (README sections
1–3). Run the VPS commands as `deploy` (`ssh deploy@<VPS_IP>`).

Do steps 1–7 **before** you merge the change that adds these services. Merging deploys the `apps`
stack at once. If anything below is missing, the API fails its healthcheck and the apps deploy
rolls back. `hello` and the other stacks keep running.

### 1. DNS

Add `words-app.stepaniuk.me  A  <VPS_IP>`, then check it from your Mac:

```bash
dig +short words-app.stepaniuk.me
```

Traefik requests the certificate on the first request after the router appears. Let's Encrypt can
only issue it once DNS resolves.

### 2. Images

The images are published when the WordLearning repo's CI passes on `main`. Check under
GitHub → your profile → **Packages**: there should be `wordlearningapp-api`, `-web` and `-bot`.

### 3. Let the VPS pull from GHCR

New GHCR packages are private. Pick one:

- **Log in on the VPS (keeps them private).** Create a **classic** token at
  <https://github.com/settings/tokens/new> with only `read:packages` and an expiry date.
  Fine-grained tokens (`github_pat_…`) and your GitHub password don't work with GHCR: both fail with
  `denied: denied`. As `deploy`, which is the user the deploy workflow runs as, enter the token
  without leaving it in shell history:

  ```bash
   read -rs GHCR_TOKEN && echo "$GHCR_TOKEN" | docker login ghcr.io -u yevheniistepaniuk --password-stdin && unset GHCR_TOKEN
  ```

  Expect `Login Succeeded`. Docker stores the token in `~deploy/.docker/config.json`. Put a reminder
  in your calendar for its expiry date.
- **Or make the three packages public.** Open each package → **Package settings** →
  **Change visibility** → Public. The images hold only app code, but anyone could pull them.

Check:

```bash
docker pull ghcr.io/yevheniistepaniuk/wordlearningapp-api:main
```

### 4. Google OAuth client

In the [Google Cloud console](https://console.cloud.google.com/):

1. Create a project (for example "Words"), or pick an existing one.
2. **APIs & Services → OAuth consent screen**:
   - User type **External**, app name "Words", and your email as support and developer contact.
   - Scopes: keep the defaults (`openid`, `email`, `profile`). They need no verification.
   - Leave the app in **Testing**. Add each person who may sign in under **Test users** (up to 100),
      yourself first. Google refuses everyone else. Every account spends your OpenRouter money,
      so this list is the spending limit: don't press **Publish app**.
3. **Credentials → Create credentials → OAuth client ID**:
   - Type **Web application**.
   - Under **Authorised redirect URIs**, add exactly:
     `https://words-app.stepaniuk.me/api/v1/auth/google/callback`
   - Leave **Authorised JavaScript origins** empty: the page never talks to Google itself.
4. Copy the client ID and the client secret for step 6.

### 5. Database (once)

```bash
docker exec postgres sh -c 'createdb -U "$POSTGRES_USER" wordlearning'
```

The API creates its tables (runs its migrations) when it starts.

### 6. Secrets file

On the VPS, fill in your values and run this. `API_TOKEN` is generated for you:

```bash
cd /opt/ys-infra && umask 077 && cat > .env.wordlearning <<EOF
OPENROUTER_API_KEY=sk-or-...
API_TOKEN=$(openssl rand -hex 32)
GOOGLE_CLIENT_ID=...apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-...
OWNER_EMAIL=you@gmail.com
EOF
```

`umask 077` makes the file readable by `deploy` only. Save `API_TOKEN` in your password manager,
because the desktop app needs it:

```bash
grep ^API_TOKEN= /opt/ys-infra/.env.wordlearning
```

### 7. Image tag

```bash
echo 'WORDS_TAG=main' >> /opt/ys-infra/.env
```

`main` always deploys the newest build. To pin one build, use `sha-<7 chars>` (the commit on `main`).
After the first release, `vX.Y.Z` works too.

### 8. Deploy

Merge the infra PR that adds the services. CI deploys the `apps` stack. If the services are already
on `main`, run **Deploy infra** by hand instead:

```bash
gh workflow run deploy-infra.yml -R YevheniiStepaniuk/ys-bedrock -f stacks=apps
```

On the VPS:

```bash
docker compose -f /opt/ys-infra/docker-compose.apps.yml ps
```

`words-api` and `words-web` should both be `healthy`.

### 9. Verify

From your Mac (not the VPS):

```bash
curl https://words-app.stepaniuk.me/health
```

You should get `{"status":"ok","db":"ok","redis":"ok","version":"..."}`. Next, check that a deep
link reaches the app and an unknown API path reaches the API:

```bash
curl -sI https://words-app.stepaniuk.me/dictionary/x | grep -iE '^(HTTP|cache-control|content-security-policy)'
```

```bash
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' https://words-app.stepaniuk.me/api/v1/nope
```

The first prints `HTTP/2 200`, `cache-control: no-cache` and the CSP. The second prints
`401 application/json; charset=utf-8`.

Check that the API sees real client IPs. Make one request with a wrong token:

```bash
curl -s -o /dev/null -H 'Authorization: Bearer wrong' https://words-app.stepaniuk.me/api/v1/me
```

Then on the VPS:

```bash
docker logs words-api 2>&1 | grep 'auth failed' | tail -n 1
```

The `ip` should be your public IP, not a `172.x` Docker address.

### 10. First sign-in: you first

1. Open `https://words-app.stepaniuk.me` and press **Continue with Google**. Use the
   `OWNER_EMAIL` account. That first sign-in takes over the Owner account.
2. Within 10 minutes, open **Settings → Account → Add a passkey**. Adding a passkey needs a recent
   sign-in. Later, Settings asks you to confirm with Google or an existing passkey.
3. Only then let others sign in: add them as test users in Google (step 4.2).

If you signed in before `OWNER_EMAIL` was set, or with a typo in it, you got a new empty account.
Fix `OWNER_EMAIL`, recreate the API (see [Change a secret](#change-a-secret)), and sign in again.
Your Google account then moves to the Owner, and the empty account is left unused.

### 11. Desktop app and phone

- **Desktop app:** on first launch, or under **Settings → Connection**, enter
  `https://words-app.stepaniuk.me` and the `API_TOKEN`.
- **iPhone:** open the site in Safari → **Share → Add to Home Screen**. Open **Words** and sign in
  inside the installed app, because it has its own cookies. Add a passkey there too.
- **Android:** open it in Chrome → menu → **Install app**.

## Updates

Back up before an update that changes the database. Migrations run on every API start, and an older
image doesn't undo them. See `docs/backups.md`. To take a backup now:

```bash
docker exec pg-backup backup.sh
```

1. A new build is published when CI passes on `main` in the WordLearning repo (or when you push a
   release tag).
2. If you pin a tag, set the new `WORDS_TAG` in `/opt/ys-infra/.env`. With `main`, skip this.
3. Pull it and restart:

   ```bash
   gh workflow run deploy-infra.yml -R YevheniiStepaniuk/ys-bedrock -f stacks=apps
   ```

   Pushing images doesn't trigger a deploy on its own.

Installed phones pick up the new web build on their own the next time the app opens.

**Roll back:** put the previous `WORDS_TAG` back (an `sha-…` or `v…` tag; `main` can't go back), then
run the same workflow. If the newer build ran a migration the older API doesn't expect, restore the
backup.

## Change a secret

Compose reads `env_file` only when it creates a container. After you edit `.env.wordlearning`
(rotate `API_TOKEN`, a new Google secret, fix `OWNER_EMAIL`), recreate the API:

```bash
cd /opt/ys-infra && docker compose -f docker-compose.apps.yml up -d --force-recreate words-api
```

A new `API_TOKEN` must also go into the desktop app: **Settings → Connection → Replace**.

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `docker login`: `denied: denied` | Wrong token type. Use a classic token with `read:packages` (step 3). |
| Deploy: `pull access denied` / `unauthorized` | The VPS isn't logged in to GHCR as `deploy`, or the token expired (step 3). |
| `words-api` restarts, deploy rolls back | `docker logs words-api`. Common causes: missing `.env.wordlearning`, an empty `OPENROUTER_API_KEY`, `API_TOKEN` too short, only one of the Google values set, or the `wordlearning` database doesn't exist (step 5). |
| Google: `Error 400: redirect_uri_mismatch` | The redirect URI in Google Cloud isn't exactly `https://words-app.stepaniuk.me/api/v1/auth/google/callback`. |
| Google: "Access blocked" | That account isn't a test user (step 4.2). |
| Sign in shows no Google button | `GOOGLE_CLIENT_ID`/`SECRET` aren't set, or the API wasn't recreated after you set them. |
| Signed in to an empty dictionary | `OWNER_EMAIL` was missing or wrong at your first sign-in (step 10). |
| Browser certificate error just after deploy | Let's Encrypt hasn't issued yet, or DNS doesn't resolve. `docker logs traefik 2>&1 \| grep -i acme`. |
| A deep link returns JSON instead of the app | That path starts with `/api` or `/health`. Everything else goes to `words-web`. |
