# Maintainer Context

This file is the durable handoff memory for future edits to `OpenClawHAOSAddon-Rust`.
Read it before changing UI, runtime, release flow, or the HAOS integration layer.

## First-read handoff

- Read `docs/AI_HANDOFF.md` first for the current production-vs-Rust-rewrite
  distinction and the 2026-05-20 HAOS repair summary.
- Use `docs/AI_MAINTENANCE_CHECKLIST.md` as the action checklist before editing,
  pushing, touching HAOS, or packaging docs.
- Read `docs/HAOS_MAINTENANCE_RUNBOOK.md` before touching HAOS release,
  store, cron, OAuth, or disk-cleanup tasks.
- Read `docs/RELEASE_2026-05-20.md` for the exact production upgrade record.

## Project intent

- This repository rewrites the Home Assistant add-on layer in Rust.
- Upstream `openclaw` and `mcporter` are intentionally not rewritten.
- The add-on should feel native inside HAOS while staying close to official OpenClaw behavior.
- The current installed production add-on is `sunboss/openclaw-ha-addon`; do not
  assume changes in this Rust rewrite repo affect that installation.

## Versioning

- Add-on version format must be `YYYY.MM.DD.N`.
- Every pushed fix increments `N`.
- When reporting a push, always include:
  - version number
  - commit hash
  - what validation ran and whether it passed

## OpenClaw upstream version lookup

- Before upgrading bundled OpenClaw, check the official release source first:
  - `https://github.com/openclaw/openclaw/releases`
  - `https://github.com/openclaw/openclaw/releases/latest`
- Treat the GitHub release marked `Latest` as the authoritative latest stable release for this add-on.
- Use npm only as a package availability cross-check:
  - `https://www.npmjs.com/package/openclaw`
  - `https://registry.npmjs.org/openclaw/latest`
- Do not rely on third-party release aggregators or package mirrors as the primary source; they can lag behind GitHub or mix stable/beta channels.
- For the 2026-05-17 upgrade, the official latest release was:
  - `https://github.com/openclaw/openclaw/releases/tag/v2026.5.12`
- For the 2026-05-19 upgrade, the official latest release was:
  - `https://github.com/openclaw/openclaw/releases/tag/v2026.5.18`
- For the 2026-06-25 upgrade, the official latest release was:
  - `https://github.com/openclaw/openclaw/releases/tag/v2026.6.10`
- For the 2026-08-07 upgrade, the official latest release was:
  - `https://github.com/openclaw/openclaw/releases/tag/v2026.7.1-2`
- For the 2026-08-31 upgrade, the official latest release was:
  - `https://github.com/openclaw/openclaw/releases/tag/v2026.8.1`
- For the 2026-08-31 upgrade migration notes, use the official guide:
  - `https://docs.openclaw.ai/releases/2026.8.1`
  - `https://docs.openclaw.ai/plugins/sdk-migration`

## Home Assistant compatibility lookup

- Check current platform versions from the official sources before HAOS release work:
  - `https://www.home-assistant.io/changelogs/`
  - `https://version.home-assistant.io/stable.json`
  - `https://github.com/home-assistant/operating-system/releases/latest`
  - `https://github.com/home-assistant/supervisor/releases/latest`
- On 2026-08-31, the checked stable versions were Home Assistant Core `2026.8.3`,
  Supervisor `2026.08.0`, and Home Assistant OS `18.2`.
- This add-on targets `amd64` and `aarch64`, uses the standard subdirectory add-on
  layout, HA ingress, `host_network`, and a multi-arch GHCR manifest. These remain
  compatible with the checked HAOS release; verify the manifest after every push.

## Current runtime architecture

- Home Assistant repository layout:
  - root `repository.yaml`
  - add-on implementation under `openclaw_assistant_rust/`
  - do not put a live `config.yaml` at repository root; Supervisor should scan the subdirectory add-on layout
- `crates/addon-supervisor`
  - bootstraps config
  - writes runtime env
  - launches and supervises local services
- `crates/ingressd`
  - HA ingress
  - external HTTPS gateway proxy
  - local health/readiness endpoints
- `crates/haos-ui`
  - Hermes-style single-page HAOS shell
  - keeps only the Gateway open path, maintenance Shell, token display, device approval, and a small status block
- `crates/oc-config`
  - JSON helpers for `openclaw.json`

## Important behavioral decisions

- The managed OpenClaw process is the foreground `openclaw gateway run` process.
- For HAOS LAN browser access, keep the official secure-context requirement in mind:
  - remote Control UI over plain `http://<lan-ip>:18789` is rejected because device identity requires HTTPS or localhost secure context
  - in this add-on, external dashboard access should remain `https://<host>:18789`
  - keeping an internal loopback gateway port is acceptable when it is required to preserve remote HTTPS access
- Startup self-heal should run `openclaw doctor --fix`, but only automatically on first install.
  - After the first successful run, do not force `doctor --fix` on every startup.
  - This keeps migrations safe without turning normal boot into a heavy repair path.
- `OpenClaw runtime` must be based on the real gateway PID written under:
  - `/run/openclaw-rs/openclaw-gateway.pid`
  - fallback `/run/openclaw-rs/openclaw-node.pid`

## Probe semantics

- `GET /healthz`
  - liveness only
  - confirms the local ingress path is alive
  - must stay lightweight and unauthenticated
- `GET /readyz`
  - readiness probe for the managed gateway path
  - checks supervisor-managed PID presence first
  - in local mode it also requires `127.0.0.1:$GATEWAY_INTERNAL_PORT` to accept connections
  - the home page and gateway-facing proxy readiness should prefer this endpoint
- `GET /health`
  - JSON wrapper around the same lightweight readiness result
  - do not turn this back into a heavy `openclaw health --json` startup probe
- Keep probe semantics close to official OpenClaw docs:
  - lightweight `healthz` / `readyz` for startup and routing
  - deeper CLI health only when the user explicitly asks for diagnostics

## Config and state boundaries

- Keep moving toward the official `config path / state dir` mental model.
- Current working boundary in this add-on:
  - OpenClaw config file:
    - `/config/.openclaw/openclaw.json`
  - MCPorter config file:
    - `/config/.mcporter/mcporter.json`
    - prefer writing the official persisted config shape directly:
      - `mcpServers.<name>.baseUrl`
      - `mcpServers.<name>.headers`
    - do not rely on startup-time `mcporter config add` flag syntax unless upstream explicitly requires it
  - OpenClaw persistent state root:
    - `/config/.openclaw`
  - Workspace:
    - `/config/.openclaw/workspace`
  - Runtime-only pid files:
    - `/run/openclaw-rs`
  - Shared public runtime files:
    - `/run/openclaw-rs/public`
  - Runtime compile cache:
    - `/var/tmp/openclaw-compile-cache`
  - Certificates:
    - `/config/certs`

## Native Gateway status

- Native Gateway and HA panel are separate paths.
  - If the HA panel loads, that does not automatically mean native Gateway works.
- The most important native Gateway fixes already in place are:
  - preserve forwarded headers
  - allow the correct control UI origins
  - open the native dashboard with `#token=...`
  - keep remote browser access on HTTPS

## Known noisy logs

- `actiond`
  - no longer part of the runtime architecture
  - if it appears in logs or docs again, treat that as regression drift
- `Health check failed: Error: gateway timeout after 10000ms` during startup doctor
  - not a primary add-on failure
  - doctor can race early startup while browser/acpx sidecars are still warming up
- `Gateway port: Port 18790 is already in use` in doctor output
  - expected in the current HTTPS-preserving architecture
- `Memory search is enabled, but no embedding provider is ready`
  - not an error unless the user explicitly wants Memory Search
- optional plugin dependency warnings
  - often upstream plugin noise, not a primary add-on failure

## UI direction

- The UI should feel coordinated with Home Assistant and stay close to the thin Hermes shell model.
- Prefer a light, calm, utility-first page instead of a heavy console or multi-page dashboard.
- Use Chinese for user-facing UI copy.
- Command labels can be Chinese, but executed commands stay in English.
- User-facing copy should explain what to do, not internal architecture rationale.
- The single page must keep:
  - 打开网关
  - 维护 Shell
  - Gateway 状态
  - Gateway Token 显示
  - 待批准设备列表与最新授权确认

## Current page structure

- Single page only
  - Gateway open action
  - Shell open action
  - small Gateway runtime status block
  - token reveal/copy
  - device list / approve-latest actions

## Pending recurring cleanup themes

- Prefer one clear source of truth per behavior.
- Do not keep compatibility layers once the single-page shell no longer links to them.
- Do not add new local control panels when the upstream Gateway or Shell already provides the real surface.

- Group command actions in a way that feels close to official helper flows:
  - `Native entrypoints`
    - `openclaw tui`
    - native Gateway
    - `openclaw onboard`
  - `Health / Status`
    - `curl .../healthz`
    - `curl .../readyz`
    - `openclaw status --deep`
    - `openclaw health --json`
  - `Maintenance`
    - doctor
    - doctor --fix
    - security audit
    - memory status
  - `Logs`
    - `openclaw logs --follow`
    - gateway log tail
- Version check button
  - should report the bundled local OpenClaw runtime
  - expected command: `openclaw --version`
- Device pairing / approval should stay with native Control UI or upstream TUI flows.
- Do not rebuild a separate HA-only pairing control surface.

## Shell boundary

- The add-on no longer ships its own embedded terminal.
- Commands and logs pages should stay as guidance/reference pages, not become another pseudo-shell.
- If users need a shell, guide them to Home Assistant `Terminal & SSH`, SSH, or another host-local shell.
- Keep the command examples aligned with official upstream flows:
  - `openclaw tui`
  - `openclaw onboard`
  - `openclaw doctor`
  - `openclaw status --deep`

## Workflow note

- Temporary preview HTML files should not stay in the repo root.
- Keep handoff memory in this document instead of relying on conversation history.
- Keep a push-ready operation log in `docs/OPERATION_LOG.md`.
  - Before every push, append a new entry with:
    - date/time
    - user request / conversation intent
    - files changed
    - commands/checks run
    - version + commit hash if already created
    - push target / result
    - next handoff note for the next AI
  - This log is the durable bridge for future AI handoff and external tool calls.
  - Do not rely on chat history being available later.
- Keep documentation archives under `docs/archives/` when the user asks for a
  packaged handoff. Do not include secrets in archives.
