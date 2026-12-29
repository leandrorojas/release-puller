# release-puller

Polls GitHub releases and pulls the latest version when a new one is detected.

## Install

No dependencies beyond Python 3.12+ and `git`. `uv sync` installs the test tools.

## Usage

```bash
python3 src/rp.py
```

By default, it looks for `config.toml` in the same directory as `rp.py`. Override with `--config`:

```bash
python3 src/rp.py --config /path/to/config.toml
```

## Tests

```bash
uv run pytest
```

## Configuration

Create a TOML config file (see `config.example.toml`):

```toml
# Optional: GitHub personal access token (avoids 60 req/hr rate limit)
# github_token = "ghp_..."

# Optional: Telegram notifications on new releases
# telegram_bot_token = "123456:ABC..."
# telegram_chat_id = "987654321"

# Optional: healthchecks.io check UUID
# healthchecks_uuid = "your-check-uuid"
# healthchecks_base_url = "https://healthchecks.example.com/ping"  # self-hosted
# healthchecks_max_body = 100000

[[repos]]
github = "owner/repo"
local_path = "/home/user/projects/repo"
# protocol = "ssh"  # default: "https"
```

- `github_token` — also accepted via the `GITHUB_TOKEN` environment variable
- `protocol` — `"https"` (default) or `"ssh"` per repo. SSH uses your SSH key; HTTPS uses the token.
- `telegram_bot_token` / `telegram_chat_id` — when both are set, a Telegram message is sent after each new release is synced. Get a token from [@BotFather](https://t.me/BotFather).
- `healthchecks_uuid` — also accepted via the `HEALTHCHECKS_UUID` environment variable. Create the check in the healthchecks.io dashboard first.
- `healthchecks_base_url` — ping address of a self-hosted Healthchecks server, ending in `/ping`. Also accepted via the `HEALTHCHECKS_BASE_URL` environment variable, which is the only source when the config itself can't be loaded. Default: `https://hc-ping.com`.
- `healthchecks_max_body` — largest ping body in bytes; longer output keeps its tail. Default: `100000` (healthchecks.io's limit). Set it to the server's `PING_BODY_LIMIT` when self-hosting.
- `telegram_base_url` — Telegram Bot API address. Default: `https://api.telegram.org`.

## How It Works

On each invocation:

1. Loads the TOML config
2. For each configured repo, queries the GitHub API for the latest release tag
3. If the repo is already cloned and checked out at that tag — skips (already up to date)
4. If it's a new tag — clones the repo (or fetches if it already exists) and checks out the tag
5. If Telegram is configured, sends a notification: `[owner/repo] new release synced: v1.2.3`

One failing repo doesn't stop the others.

## Exit status and monitoring

The process exits `1` if the config can't be loaded or if **any** repo failed, and `0` otherwise. The reason is printed to stderr, followed by a `failed: owner/repo, ...` summary line.

| Outcome | Result |
|---|---|
| Up to date / new release synced | success |
| Repo exists but has no releases | success |
| GitHub API error (rate limit, network, auth, repo not found) | failure |
| git clone/fetch/checkout error | failure |
| Telegram notification failed | success, with a warning on stderr |
| No repos configured | failure |

If `healthchecks_uuid` is set, rp.py pings `<healthchecks_base_url>/<uuid>/start` when it starts. At the end it pings `/<uuid>` on success or `/<uuid>/fail` on failure, with the run's output as the body. If a ping fails, rp.py prints a warning and carries on. The exit code stays the same.

A failed Telegram notification doesn't fail the run: the sync itself worked. The warning is in the success ping's body and in the log.

There is no built-in scheduler. Use cron, systemd timers, or similar to run periodically.
