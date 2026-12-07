# Finance bot (`finance-bot`)

The YS finance Telegram bot (expense tracking, `#category <sum> note`). Source and CI:
[`YevheniiStepaniuk/finance-bot`](https://github.com/YevheniiStepaniuk/finance-bot), app
`apps/finance`. This page covers how it runs here, the one-time move from the Mac, updates,
rollbacks and troubleshooting.

## How it runs

One service in the `apps` stack:

| Service       | Image                                       | Networks            | Exposure |
|---------------|---------------------------------------------|---------------------|----------|
| `finance-bot` | `ghcr.io/yevheniistepaniuk/ys-finance-bot`  | `proxy`, `internal` | none, it polls Telegram |

- **Long polling, no webhook.** Nothing comes in, so there are no Traefik labels. It sits on `proxy`
  only for egress to `api.telegram.org`, because `internal` has no internet.
- **Data.** Shared `postgres`, database `finance`, and shared `redis`, db `2` (WordLearning uses
  `1`). `pg-backup` dumps every database, so `finance` is in the nightly backup whenever the
  `backup` profile is on.
- **Startup.** The image's entrypoint runs `alembic upgrade head`, then starts polling. If Postgres
  isn't ready it exits, and `restart: unless-stopped` retries. Migrations only move forward.
- **Single poller.** Two processes polling one token get `409 Conflict` from Telegram. The bot's
  Redis lock only guards instances that share one Redis, so a second copy anywhere else (the
  owner's Mac) must not run with the same token.
- **Read-only rootfs** with a tmpfs `/tmp`, a 256M memory limit, `no-new-privileges`.

## Settings

### `/opt/ys-infra/.env` (optional, both have defaults)

| Variable              | Default   | What it does |
|-----------------------|-----------|--------------|
| `FINANCE_TAG`         | `main`    | Image tag: `main` (newest build) or `sha-<7 chars>` (one fixed commit). |
| `FINANCE_POSTGRES_DB` | `finance` | Database name on the shared Postgres. |

### `/opt/ys-infra/.env.finance` (secret)

```text
BOT_TOKEN=<token from @BotFather>
```

Only the token. `DATABASE_URL`, `REDIS_URL` and `BOT_TIMEZONE` (`Europe/Kyiv`) are set by the
compose file. Other bot settings (`LOG_LEVEL`, `SCHEDULER_HOUR`, `PLAN_MODIFIER_PERCENT`) can be
added here if ever needed. CI never touches this file (`.env.*` is gitignored).

## First deploy: moving from the Mac

The bot and its history move from the owner's Mac to the VPS in one sitting. Telegram holds unread
messages for 24 hours and the bot handles them when it starts, so nothing sent during the move is
lost as long as you finish within a few hours.

Prerequisites: Tailscale on, `ssh deploy@ys-vps` works, the `data` and `edge` stacks are up, and
`deploy` is logged in to GHCR (`docs/wordlearning.md`, step 3). Mac commands run from the
finance-bot repo root with its local stack up (`docker compose up -d postgres`).

**0. Check backups.** On the VPS:

```bash
grep ^COMPOSE_PROFILES= /opt/ys-infra/.env
```

If the value has no `backup`, there is no nightly backup, and the dump file from step 4 is your
only copy. Turning backups on is separate work (`docs/backups.md`) and doesn't block this.

**1. Publish the image.** Push finance-bot `master` while `INFRA_DEPLOY_TOKEN` is **not set** in
that repo. Its **Build & Deploy** run should go green. The deploy job only prints
"INFRA_DEPLOY_TOKEN is not set", and `ghcr.io/yevheniistepaniuk/ys-finance-bot:main` now exists.

**2. Prepare the VPS** (as `deploy`):

```bash
docker exec postgres sh -c 'createdb -U "$POSTGRES_USER" finance'
```

Paste the token when the next command waits for input. Nothing is echoed, and nothing lands in
your shell history:

```bash
cd /opt/ys-infra && umask 077 && read -rs T && printf 'BOT_TOKEN=%s\n' "$T" > .env.finance && unset T
```

```bash
docker pull ghcr.io/yevheniistepaniuk/ys-finance-bot:main
```

**3. Stop the Mac bot.** From here, messages wait at Telegram.

```bash
docker compose stop bot
```

**4. Dump and restore** only the finance tables (receipts stay on the Mac):

```bash
F=~/finance-$(date +%F).sql
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner --no-acl --exclude-table="receipt*" --exclude-table=alembic_version_receipts' > "$F" &&
ssh deploy@ys-vps 'docker exec -i postgres sh -c "psql -1 -q -v ON_ERROR_STOP=1 -U \"\$POSTGRES_USER\" -d finance"' < "$F" && echo RESTORED
```

Keep `$F`: it's the pre-move snapshot. The restore runs as one transaction (`-1`), so if it fails
nothing is left behind. Fix the cause and run the same command again.

**5. Verify.** Both commands print one line, and the two lines must be **identical**: six row
counts, the newest expense time, and the schema version `0004`. If they differ, stop and don't go
on to step 6.

```bash
CHECK="select (select count(*) from expenses),(select count(*) from plans),(select count(*) from plan_items),(select count(*) from user_names),(select count(*) from recurring_expenses),(select count(*) from recurring_runs),(select extract(epoch from max(sent_at))::bigint from expenses),(select version_num from alembic_version);"
echo "$CHECK" | docker compose exec -T postgres sh -c 'psql -At -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
echo "$CHECK" | ssh deploy@ys-vps 'docker exec -i postgres sh -c "psql -At -U \"\$POSTGRES_USER\" -d finance"'
```

**6. Only now merge the ys-bedrock PR that adds `finance-bot`.** CI deploys the `apps` stack and
the bot starts. The order matters: the bot logs this month's recurring expenses (rent, utilities)
on start unless `recurring_runs` says they're done. Starting it before step 5 passes would post them
a second time.

**7. Smoke test.** On the VPS:

```bash
docker logs finance-bot 2>&1 | grep -E "Run polling|Conflict"
```

You should see `Run polling` and no `Conflict`. In Telegram, send `/summarymonth`. It should show
this month's history and the plan. Then log `1` in a category from this month's plan (for example
`#продукти 1`), and reply `/delete` to it. While a plan is active, a category outside the plan is
rejected by design, so don't test with a made-up one.

**8. Retire the Mac bot for good.** Delete the stopped container, because it still carries the
token in its environment. Docker Desktop's Start button or `docker compose start bot` would revive
it as a second poller:

```bash
docker compose rm -f bot
```

Then delete the `TELEGRAM_BOT_TOKEN=` line from the finance-bot repo's root `.env`. Without a
token, `./run.sh` refuses to start, and a newly created compose bot fails before it polls. The
local `finance` tables stay as a frozen copy.

**9. Turn on automatic deploys.** Create a fine-grained token at
<https://github.com/settings/personal-access-tokens/new>:

- **Resource owner:** `YevheniiStepaniuk`
- **Repository access:** only `ys-bedrock`
- **Repository permissions → Actions:** Read and write
- An expiry date, with a reminder in your calendar

Then:

```bash
gh secret set INFRA_DEPLOY_TOKEN -R YevheniiStepaniuk/finance-bot
```

**Backing out before step 6:** run `docker compose start bot` on the Mac. Nothing on the VPS is live
yet. To drop the copy, run `docker exec postgres sh -c 'dropdb -U "$POSTGRES_USER" finance'`.

## Updates

Every push to finance-bot `master` that touches `apps/finance/**` runs the tests, publishes
`:main` and `:sha-<7>`, and starts **Deploy infra** for `apps`. The CI run waits for it and fails
if the deploy fails. To deploy by hand:

```bash
gh workflow run deploy-infra.yml -R YevheniiStepaniuk/ys-bedrock -f stacks=apps
```

A change with a migration applies it on start, and nothing backs up first. Take a backup before
such a push: `docker exec pg-backup backup.sh`.

## Roll back

Pin a known-good build. Add the line if it isn't there yet:

```bash
grep -q ^FINANCE_TAG= /opt/ys-infra/.env && sed -i 's/^FINANCE_TAG=.*/FINANCE_TAG=sha-<7 chars>/' /opt/ys-infra/.env || echo 'FINANCE_TAG=sha-<7 chars>' >> /opt/ys-infra/.env
```

Then deploy by hand (above). While it's pinned, pushes deploy nothing new. Put `FINANCE_TAG=main`
back once a fix is on `master`. Migrations aren't undone: going back past one means restoring a
backup (`docs/backups.md`).

## Change the token

Edit `/opt/ys-infra/.env.finance`, then:

```bash
cd /opt/ys-infra && docker compose -f docker-compose.apps.yml up -d --force-recreate finance-bot
```

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| Logs show `Conflict: terminated by other getUpdates request` | A second bot polls the same token, usually the Mac. Run `docker compose stop bot` there, then do step 8. |
| Restart loop, `database "finance" does not exist` | Step 2's `createdb` was skipped. |
| Deploy: `pull access denied` / `unauthorized` | `deploy` isn't logged in to GHCR, or the token expired (`docs/wordlearning.md`, step 3). |
| Restart loop, a validation error about `bot_token` | `.env.finance` is missing or empty (step 2), or the container wasn't recreated after you wrote it. |
| finance-bot CI deploy job: `HTTP 401` | `INFRA_DEPLOY_TOKEN` expired. Create a new one (step 9). |
| finance-bot CI run shows "cancelled" while a WordLearning deploy runs | Both share the `vps` concurrency group, and the newer run went ahead and deployed both. Re-run it, or ignore it. |
| Recurring expenses posted twice this month | The bot started before `recurring_runs` was restored. Delete the duplicates by replying `/delete` to each duplicate post. |
