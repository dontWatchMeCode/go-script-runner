# Go Script Runner

Runs every script in a folder on a cron schedule, appends the output to `scripts.log`, and posts the result to a Discord webhook.

## Install

```sh
git clone https://github.com/dontWatchMeCode/go-script-runner
cd go-script-runner
make build
```

`make build-docker` builds the binary in a Go container instead. Then copy the example environment file and fill in the values:

```sh
cp .env.example .env
```

```sh
DISCORD_WEBHOOK_URL="https://discord.com/api/web..."
CRON_SCHEDULE="*/5 * * * *"
```

Webhooks are created in the Discord channel settings under `Integrations` > `Webhooks`. Any file in `scripts/` is executed; files starting with `_` are skipped, so they can hold shared helpers.

## Run

```sh
./main        # start the cron schedule
./main -run   # run every script once
./main -test  # send a Discord webhook test
```

## Docs

- [Running as a systemd user service](docs/systemd.md)
