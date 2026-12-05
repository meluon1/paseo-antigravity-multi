# Paseo Antigravity Multi

A **[Paseo](https://paseo.sh)** plugin (`paseo-antigravity-multi`) that adds **isolated multi-account support**, **official CLI OAuth management**, and **per-account `agy usage --json` quota reporting** for Google's official Antigravity CLI (`agy acp`), built on top of a hardened ACP transport and lifecycle layer.

> **Important — Paseo Only:** This plugin is built exclusively for **[Paseo](https://paseo.sh)** (`>=0.18.0`) using `@getpaseo/plugin`. It is **not** a plugin for T3 Code, Orca, or other agent clients.
>
> **Fork Attribution:** This repository is forked from and extends [`robbin/paseo-antigravity`](https://github.com/robbin/paseo-antigravity) (*Better Paseo Antigravity*). All core ACP transport, watchdog, cancellation, process-group cleanup, and byte-aware history replay work originates from that upstream project.

## What This Fork Adds

On top of upstream `robbin/paseo-antigravity`, **Paseo Antigravity Multi** adds:

- **Multi-account `GEMINI_HOME` isolation**
  - Register multiple independent Antigravity accounts directly in Paseo (**Settings → Plugins → Paseo Antigravity Multi**), each exposed as its own provider (`paseo-antigravity-multi-<id>`).
  - Each account uses an isolated profile directory (`~/.paseo/paseo-antigravity-multi/profiles/<id>`) passed via `agy acp --gemini-dir` with file-based token storage (`AGY_CLI_FORCE_FILE_TOKEN_STORAGE=1`, `AGY_ACP_FORCE_FILE_STORAGE=1`) — **never modifying your OS Keychain or real `$HOME`**.
  - Keeps your default host `agy` login untouched as the base provider (`paseo-antigravity-multi`).
- **In-app official OAuth sign-in flow**
  - Drives the official `agy acp --login` process inside each account's isolated directory, validates Google's official OAuth URL, and completes sign-in using the authorization code without any third-party OAuth proxy or token extraction.
- **Automatic sharing of global rules, skills, and MCP config**
  - Symlinks global user configuration (`GEMINI.md`, `AGENTS.md`, `config/skills.json`, `config/mcp_config.json`, `config/skills`, `antigravity-cli/skills`) from `~/.gemini` into each isolated profile while keeping OAuth tokens and conversation histories strictly isolated.
- **Per-account quota reporting via `agy usage --json`**
  - Queries each account's quota through the official `agy usage --json` subcommand inside an ephemeral isolated `HOME` (so accounts never cross-contaminate quota readings).
  - Built-in **60-second cooldown**, **in-flight request deduplication**, and **persisted disk cache fallback** on transient CLI errors.
  - Supports automatic display in Paseo's Usage view as well as manual single-account or sequential refresh-all triggers in plugin settings.
- **Paseo `>=0.18.0` compatibility**
  - Updated plugin manifest and SDK integration for Paseo `0.18.0+` / `0.19.x`.

## Reliability Improvements Inherited from Upstream

From [`robbin/paseo-antigravity`](https://github.com/robbin/paseo-antigravity):

- **Progress visibility without premature kills** — Emits a single timeline warning notice after ~30 seconds without progress, distinguishes active foreground tools and pending approvals from genuine stalls, and closes stuck processes after 15 minutes of silence without silently resending prompts.
- **Reliable cancellation and process-group cleanup** — Enforces a 5-second fallback deadline on `session/cancel`, performs time-bounded graceful ACP close followed by detached POSIX process-group cleanup (`SIGTERM` → `SIGKILL`), and handles `ESRCH` / `EPERM` races safely.
- **Cancel race and stale tool-call protection** — Ignores idle cancel requests, keeps `session/load` history replay out of live tool-call tracking, and retires tools only on explicit terminal events.
- **Preserved root-cause error messages** — Records underlying transport/watchdog failures and replaces generic SDK errors with concrete diagnostics without leaking authorization URLs.
- **Byte-aware history replay for large sessions** — Waits for complete UTF-8 frames and a 200ms quiet boundary before completing `session/load`.
- **Host sleep/wake resilience & EOF/EPIPE safety** — Handles system suspend clock jumps, trailing newline-free frames on EOF, and consumer backpressure.

## Requirements

- **Client**: **[Paseo](https://paseo.sh) `>=0.18.0`** (desktop, web, mobile, or CLI connected to a Paseo daemon)
- **OS**: macOS or Linux (Windows is not currently supported due to POSIX process-group signaling)
- **Antigravity CLI**: Official `agy` CLI (`>=1.5.0`; `>=1.5.24` recommended for the `agy usage --json` subcommand) installed on the Paseo daemon host

## Installation

Enable plugins on your Paseo daemon (**Settings → Plugins → Enable plugins**), then install from GitHub:

### Via Paseo App (Settings)

1. Open Paseo and go to **Settings → Plugins → Plugin source**.
2. Paste the repository URL or Git shorthand:
   - `https://github.com/meluon1/paseo-antigravity-multi`
   - or `git:meluon1/paseo-antigravity-multi`
3. Click **Install plugin**.

### Via Paseo CLI

```bash
paseo plugin install git:meluon1/paseo-antigravity-multi
```

To update later:

```bash
paseo plugin update paseo-antigravity-multi
```

## Usage

### 1. Default Account

Create a new agent in Paseo and select **Paseo Antigravity Multi** (`paseo-antigravity-multi`) to use your host's existing `agy` login.

### 2. Adding Isolated Accounts

1. Open **Settings → Plugins → Paseo Antigravity Multi** in Paseo.
2. Add a new account with a display label and slug ID (e.g. `work`), which creates provider `paseo-antigravity-multi-work`.
3. Click **官方登录 (Sign in)**, complete Google's official OAuth flow in your browser, and paste the authorization code or callback URL.
4. Reload the plugin (`paseo plugin reload paseo-antigravity-multi` or via the Plugins settings screen) so Paseo registers the new provider in the provider picker.
5. Select **Paseo Antigravity Multi (Work)** when creating new agents or configuring Paseo Agent Profiles.

## Known Boundaries

- Runs only the unmodified official `agy` CLI (`agy acp`, `agy acp --login`, `agy usage --json`); does not build a custom OAuth proxy, siphon tokens, or call undocumented internal Google APIs.
- Does not read private Antigravity SQLite databases, inboxes, or raw transcripts.
- Never automatically resends prompts after a stall, disconnect, or cancellation.
- Existing sessions created with Paseo's built-in Antigravity provider are not automatically migrated.
- Account eligibility, subscription quotas, and rate limits remain governed by Google Antigravity's terms and backend policies.

## Development

```bash
pnpm install
pnpm typecheck
pnpm test
```

To run the live integration test against your local signed-in `agy` CLI:

```bash
pnpm test:live --confirm-live
```

## Credits & License

- **Upstream Fork Source**: [`robbin/paseo-antigravity`](https://github.com/robbin/paseo-antigravity) (*Better Paseo Antigravity*)
- **License**: Portions derived from Paseo's ACP provider and usage patterns remain under the Apache License 2.0 (see [LICENSE-Paseo](./LICENSE-Paseo)).
