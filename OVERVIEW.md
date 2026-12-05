# Paseo Antigravity Multi

Paseo Antigravity Multi is a **Paseo-only** (`>=0.18.0`) plugin forked from [`robbin/paseo-antigravity`](https://github.com/robbin/paseo-antigravity). It runs the installed official `agy acp` CLI inside Paseo with multi-account `GEMINI_HOME` isolation, in-app official OAuth sign-in, per-account `agy usage --json` quota reporting, progress notices, bounded cancellation, process-group cleanup, and byte-aware history replay.

## How it works

Select **Paseo Antigravity Multi** for your host's default `agy` sign-in, or add isolated accounts under **Settings → Plugins → Paseo Antigravity Multi** (registered as `paseo-antigravity-multi-<id>`). Each isolated account runs `agy acp --gemini-dir <profileDir>` with file-based token storage so OS Keychain entries and real `$HOME` remain untouched, while symlinking global `GEMINI.md`, skills, and `mcp_config.json` from `~/.gemini`.

Existing sessions created with the built-in Antigravity provider are not migrated. Models, thinking options, slash commands, skills, tool approvals, and session resume continue to use the Paseo ACP SDK. Full access mode is available as an opt-in option and is not enabled by default.

During active turns, the plugin inserts one warning notice after ~30 seconds without progress, keeps long-running foreground tools and pending approvals alive, enforces bounded cancellation (5-second fallback deadline), cleans up detached process groups on shutdown, and preserves complete UTF-8 frames during `session/load` history replay. Prompts are never resent automatically.

## Setup and requirements

Requires macOS or Linux, Paseo `>=0.18.0`, and the official `agy` CLI (`>=1.5.0`, `>=1.5.24` recommended for `agy usage --json`) installed on the daemon host.

Provider status checks verify the `agy` CLI version and perform an ACP handshake within a shared ~95-second cold-start budget without exposing authorization URLs. Usage quotas are queried via `agy usage --json` (using an ephemeral isolated `HOME` for isolated accounts) with a 60-second cooldown, in-flight deduplication, and disk cache fallback.

## Privacy and boundaries

Prompts, tool outputs, and usage queries are sent to Google's Antigravity backend exclusively through the unmodified local official `agy` CLI. The plugin does not run an external OAuth proxy, extract tokens for third-party inference endpoints, or call undocumented Google APIs. It does not read private native session SQLite databases or transcripts. Account eligibility, rate limits, and network failures cannot be bypassed by the plugin.
