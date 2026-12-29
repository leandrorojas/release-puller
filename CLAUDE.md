# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

`release-puller` is a one-shot CLI that checks GitHub repos for a new latest release and, if found, clones/fetches the repo locally and checks out that tag. Scheduling (cron, systemd, etc.) is **intentionally out of scope** — don't add a loop, daemon, or scheduler.

## Commands

```bash
# Install the test tools (the app itself has no dependencies)
uv sync

# Run
uv run src/rp.py                          # default config: src/config.toml (next to rp.py)
uv run src/rp.py --config path/to/config.toml

# Tests (pytest; pythonpath=src is set in pyproject.toml)
uv run pytest
uv run pytest tests/test_rp.py::test_git_error_exits_nonzero_with_git_stderr
```

There is no linter or formatter configured. Python >= 3.12 (uses `tomllib`, `X | None` syntax).

## Architecture

Everything lives in `src/rp.py` (stdlib only). Flow per invocation (`main()` → `run()` → `sync_one()` per repo):

1. Load TOML config (`--config`, default is `config.toml` beside `rp.py`, i.e. `src/config.toml`, not the repo root). An unreadable file, bad TOML, bad UTF-8 or an empty `repos` list is a config error: exit 1.
2. For each `[[repos]]` entry: `GET /repos/{owner}/{repo}/releases/latest` via `urllib.request`. A 404 is ambiguous, so it is followed by `GET /repos/{owner}/{repo}`: if the repo exists, it has no releases (skip, success); if not, it is a failure (a typo in the slug, or no token access).
3. Compare to the local checkout's tag from `git describe --tags --exact-match`. Match → skip.
4. Otherwise `git clone` (if `local_path` is missing) or `git fetch --tags`, then `git checkout <tag>` (detached HEAD). Clone URL is built from `protocol` (`https` default, or `ssh`).
5. If both `telegram_bot_token` and `telegram_chat_id` are set, send a Telegram notification.
6. `sync_one()` returns False on a handled failure. `run()` also wraps each call in a catch-all, so an unexpected exception (git missing from PATH, a bad type in a repo entry) fails only that repo. `run()` returns the failed labels, and `main()` exits 1 if there are any.
7. When `healthchecks_uuid` is set, `main()` pings `/start` and then, from its `finally` block, success or `/fail`. Everything printed during the run is teed into a buffer (`_Tee`), and that buffer becomes the ping body.

Design invariants:
- **No state file**: the git checkout on disk is the only source of truth for "current version".
- **Per-repo failure isolation, but failures are counted**: API and git errors are printed to stderr, recorded, and the loop moves on to the next repo. A failed Telegram notification is only a warning, because the sync itself succeeded. The exit code is the job's only outcome signal for cron and monitoring. "Up to date" and "no releases" must stay successes, because they are the normal case on almost every run.
- **Monitoring never affects the outcome**: `ping_healthchecks` swallows every exception (and is a no-op without a UUID), so a healthchecks outage cannot crash the run or change the exit code.
- Git operations shell out to `git` via `subprocess`. There is no git library.

## Configuration

See `config.example.toml`. Top-level keys: `github_token` (falls back to the `GITHUB_TOKEN` env var; avoids the 60 req/hr unauthenticated limit), `telegram_bot_token`, `telegram_chat_id`, `healthchecks_uuid` and `healthchecks_base_url` (fall back to `HEALTHCHECKS_UUID` and `HEALTHCHECKS_BASE_URL`; the env vars are the only source when the config itself fails to load), `healthchecks_max_body`, `telegram_base_url`. A missing address or limit keeps the default in `rp.py`, so a host whose config predates a key behaves as before. Each `[[repos]]` entry has `github = "owner/repo"`, `local_path` (`~` expanded), and optional `protocol`.

A real `config.toml` holds secrets and is gitignored.

## Notes

- release-puller pulls its own releases, and in production it also deploys other repos (for example `calendar-merge`). In every repo it manages, only the GitHub Release marked latest ships. A bare tag, a draft or a prerelease never does. If the latest mark moves to an older Release (by deleting the newest, turning it into a draft or prerelease, or marking an older one latest), the next run rolls the host back and reports it as a new release, with no error.
- When releasing this repo, bump `version` in `pyproject.toml` and run `uv lock` in the PR first.
- **Ship changes only by publishing a Release, never by changing a managed checkout on the host.** A branch checkout or a local commit is undone by the next run (with a false "new release synced" alert, if Telegram is set up) or left in place unnoticed. Uncommitted edits survive, so the host runs unreleased code while reporting up to date, until a release that touches those files fails on every run.
- To verify under cron conditions, run it with an empty environment. An interactive shell's PATH can hide problems. Example: `env -i HOME=$HOME PATH=/usr/bin:/bin /bin/sh -c 'cd <repo> && <abs path to uv> run python3 src/rp.py'`.
- Keep `README.md` in sync when changing config keys or CLI flags. The README documents both.

## Decisions

- **Telegram goes through stdlib `urllib`, not a library.** The alternative was keeping pyfangs and getting its `Bot.close()` call fixed. Rejected: a private SSH dependency for one POST, and `Bot.close()` can return 429, the likely cause of the "Flood control exceeded" alert on a sync that had worked (unconfirmed). Consequence: no retry and no flood-control handling.
- **A failed Telegram notification is a warning, not a failure.** The sync itself worked. Consequence: a permanently broken notifier (revoked token, wrong chat ID) still gives a green run, and a missed notification is never retried because the next run sees the tag as current.
- **`healthchecks_base_url` gets no scheme check, unlike `telegram_base_url`.** A scheme-less or `file://` address makes the ping warning print the check UUID. Accepted: it only reaches the local cron.log, and the UUID already sits in `config.toml` on the same host. Don't raise it as a review finding.

## Removed on purpose

- **pyfangs**: replaced by `urllib` in `notify()`, see Decisions. Don't bring it back for Telegram.
