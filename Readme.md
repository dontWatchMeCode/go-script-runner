# Go Script Runner

Runs Bash scripts from `scripts/` on a cron schedule, logs output to `scripts.log`, and posts results to a Discord webhook.

## Install

Requires Go 1.20 or later and `make` to build, and Bash to run scripts.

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
DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/..."
CRON_SCHEDULE="*/5 * * * *"
```

Create the webhook under `Integrations` > `Webhooks` in the Discord channel settings.

Put a Bash script directly in `scripts/` before running the program. It uses `bash -e` and skips names starting with `_`, including the bundled `_example.sh`.

## Run

```sh
./main        # start the cron schedule
./main -run   # run every script once
./main -test  # send a Discord webhook test
```

## Docs

- [Running as a systemd user service](docs/systemd.md)

## License

MIT, see [LICENSE](LICENSE).
