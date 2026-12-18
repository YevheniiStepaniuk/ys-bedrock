# FPL deadline notifier (`fpl-notifier`)

Telegram reminders before every Fantasy Premier League deadline and Draft PL waiver window, with
a line of banter written from the mini-league's live state. Source and CI:
[`YevheniiStepaniuk/fpl-deadline-notifier`](https://github.com/YevheniiStepaniuk/fpl-deadline-notifier).
This page covers how it runs here, the one-time move from the Mac, updates, rollbacks and
troubleshooting.

## How it runs

One service in the `apps` stack:

| Service        | Image                                                | Networks | Exposure |
|----------------|------------------------------------------------------|----------|----------|
| `fpl-notifier` | `ghcr.io/yevheniistepaniuk/fpl-deadline-notifier`    | `proxy`  | none, it polls Telegram |

- **Long polling, no webhook.** Nothing comes in, so there are no Traefik labels. It sits on
  `proxy` only for egress — `api.telegram.org`, the two Premier League APIs and `openrouter.ai` —
  because `internal` has no internet.
- **No database.** Unlike `finance-bot` it never touches Postgres or Redis, so it does not join
  `internal`. Its whole memory is one JSON file on the `fpl-notifier-state` volume: which alerts
  have been sent, the last-good deadline cache, which chats were greeted, and the banter cycle.
- **Not in the nightly backup.** `pg-backup` dumps databases, not file volumes. Losing this volume
  re-sends whatever alert is still inside its window and re-greets the chat — annoying, not
  harmful, so it is left out on purpose.
- **Four messages a gameweek**, a day and two hours before each of the two deadlines, plus
  `/nextdeadline` on demand. A moment that has already passed is retired silently, never sent
  late, so a deploy during a quiet hour costs nothing.
- **Single poller.** Two processes polling one token get `409 Conflict` from Telegram. There is no
  shared lock, so a second copy anywhere else (the owner's Mac) must not run with the same token.
- **Read-only rootfs**, a 128M memory limit, `no-new-privileges`. The image runs as uid 10001 and
  writes only to `/data`.

## Settings

### `/opt/ys-infra/.env` (optional)

| Variable  | Default | What it does |
|-----------|---------|--------------|
| `FPL_TAG` | `main`  | Image tag: `main` (newest build) or `sha-<7 chars>` (one fixed commit). |

### `/opt/ys-infra/.env.fpl` (secret)

```text
TELEGRAM_BOT_TOKEN=<token from @BotFather>
TELEGRAM_CHAT_ID=<the group chat id>
OPENROUTER_API_KEY=<key>                      # omit and the built-in banter lines are used
NOTIFIER_BANTER_MODEL=deepseek/deepseek-v4-pro-0813
NOTIFIER_FPL_LEAGUE_ID=<id from the league URL>
NOTIFIER_DRAFT_LEAGUE_ID=<id from the league URL>
NOTIFIER_ROSTER=@handle:Manager Name:Club,...
NOTIFIER_BANTER_ALIASES=@handle=Manager Name,...
```

All of it lives here rather than in `docker-compose.apps.yml` because **this repository is
public** and the roster carries real names and handles. Only `NOTIFIER_TZ` (`Europe/Kyiv`) is set
in the compose file. Everything except the first two is optional: with no key or no league id the
notifier falls back to its twenty built-in banter lines, and with no roster to the six that need
no names. `.env.*` is gitignored, and CI never touches this file.

## First deploy: moving from the Mac

The notifier's repository ships `notifier/deploy/cutover.sh`, which does the whole move in order
and refuses to skip a step. Run it from that repository's root on the Mac:

```bash
notifier/deploy/cutover.sh --check   # preflight: ssh, the keys it will copy, the local container
notifier/deploy/cutover.sh
```

It writes `.env.fpl` here from the Mac's own `.env`, pulls the image, stops the Mac container,
copies the state file into the `fpl-notifier-state` volume, waits while you merge the PR that adds
the service, then shows the logs to check. Order matters for two reasons: two pollers on one token
is a `409`, and a missing state file means the first tick re-sends every alert still inside its
window.

Prerequisites: Tailscale on, `ssh deploy@ys-vps` works, the `edge` stack is up, `deploy` is logged
in to GHCR (`docs/wordlearning.md`, step 3) — though the image is public, so a pull needs no login.

Set `VPS=` or `INFRA_DIR=` in the environment if either differs from `deploy@ys-vps` and
`/opt/ys-infra`.

**Backing out before the merge:** `docker start fpl-notifier` on the Mac. Nothing here is live yet.

## Updates

Every push to the notifier's `master` that touches `notifier/**`, `tests/**` or `pyproject.toml`
runs the tests, publishes `:main` and `:sha-<7>`, and starts **Deploy infra** for `apps`. The CI
run waits for it and fails if the deploy fails. To deploy by hand:

```bash
gh workflow run deploy-infra.yml -R YevheniiStepaniuk/ys-bedrock -f stacks=apps
```

There are no migrations and no database, so an update is just a new image and a restart. The state
file is read on start and survives.

## Roll back

Pin a known-good build. Add the line if it isn't there yet:

```bash
grep -q ^FPL_TAG= /opt/ys-infra/.env && sed -i 's/^FPL_TAG=.*/FPL_TAG=sha-<7 chars>/' /opt/ys-infra/.env || echo 'FPL_TAG=sha-<7 chars>' >> /opt/ys-infra/.env
```

Then deploy by hand (above). While it's pinned, pushes deploy nothing new. Put `FPL_TAG=main` back
once a fix is on `master`. Nothing to undo in any database.

## Change the token, a league id or the roster

Edit `/opt/ys-infra/.env.fpl`, then:

```bash
cd /opt/ys-infra && docker compose -f docker-compose.apps.yml up -d --force-recreate fpl-notifier
```

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| Logs show `Conflict: terminated by other getUpdates request` | A second copy polls the same token, usually the Mac. `docker rm -f fpl-notifier` there — a *stopped* container still holds the token and Docker Desktop's Start button revives it. |
| Alerts arrive with the built-in lines, never an AI one | No `OPENROUTER_API_KEY` or no league id in `.env.fpl`, so `ai_banter_ready` is false. It is silent by design. Check with `docker exec fpl-notifier python -c "from notifier.config import load_config; print(load_config().ai_banter_ready)"`. |
| A burst of alerts right after the move | The state file never arrived (step 4 of the cutover). Harmless but noisy; it settles after one tick. |
| Restart loop, `TELEGRAM_BOT_TOKEN is not set` | `.env.fpl` is missing or empty, or the container wasn't recreated after you wrote it. |
| Nothing sends and the logs are quiet | Check the chat id: a bot cannot open a conversation, so the chat must have messaged it once. A permanent `400 chat not found` is logged once and then given up on. |
| Deploy: `pull access denied` / `unauthorized` | `deploy` isn't logged in to GHCR, or the token expired (`docs/wordlearning.md`, step 3). |
| Notifier CI deploy job: `HTTP 401` | `INFRA_DEPLOY_TOKEN` expired. Create a new fine-grained token (Actions: Read and write on `ys-bedrock`) and `gh secret set INFRA_DEPLOY_TOKEN -R YevheniiStepaniuk/fpl-deadline-notifier`. |
