<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/kree-lockup-white-transparent.svg">
    <img src="assets/brand/kree-lockup-black-transparent.svg" alt="Kree" width="340">
  </picture>
</p>

<p align="center">
  Work on a codebase from a native Windows desktop. Open a project, give the agent a task, and follow the work as it happens.
</p>

<p align="center">
  <a href="https://github.com/Khubaib7-del/Kree/releases/latest/download/PrimeAgentDesktop-Setup-x64.exe">Download for Windows (v1.3.11)</a> ·
  <a href="https://github.com/Khubaib7-del/Kree/releases/latest/download/PrimeAgentDesktop-windows-x64.zip">Portable zip</a> ·
  <a href="https://github.com/Khubaib7-del/Kree/releases/latest">All releases &amp; checksums</a> ·
  <a href="docs/README.md">Documentation</a> ·
  <a href="docs/roadmap.md">Roadmap</a>
</p>

Kree began as Prime Agent Desktop. The current `v1.3.11` desktop client is written in Rust with [GPUI](https://github.com/zed-industries/zed/tree/6ceb6fee8738274589b59139df27efc191ec2231/crates/gpui) and connects to the [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) CLI over the [Agent Client Protocol](https://agentclientprotocol.com) (ACP) on stdio. Everything the window displays about a run comes from ACP events; the app does not invent agent activity.

> **Identity transition notice:** This repository has been renamed from `Prime-Agent-Desktop` to `Kree`. Existing `v1.3.11` release downloads, the executable (`prime-agent-desktop.exe`), local app-data paths, and in-app window chrome still carry the `Prime Agent Desktop` name while visible desktop branding and installer packaging transition in upcoming releases.

## Preview

![Current Windows desktop client showing a replayed session with the Subagents tab open](docs/screenshots/main-window.png)

| Composer with attachments | Model and effort picker | Settings › Providers |
| --- | --- | --- |
| ![Attachment strip with file-type icons](docs/screenshots/composer-attachments.png) | ![Model list grouped by provider and effort row](docs/screenshots/model-picker.png) | ![Providers settings page](docs/screenshots/settings.png) |

*Captured from Windows CI (`v1.2.0` UI baseline, showing the historical Prime Agent Desktop chrome prior to the upcoming Kree desktop branding and shell refresh).*

## Installation

**Supported platforms:** Windows 10 and Windows 11 (x64). macOS and Linux are not yet supported.

Download the latest release (`v1.3.11`):

- **Installer (recommended):** [`PrimeAgentDesktop-Setup-x64.exe`](https://github.com/Khubaib7-del/Kree/releases/latest/download/PrimeAgentDesktop-Setup-x64.exe) — per-user install (no admin prompt), Start-menu shortcut, uninstall from **Settings › Apps**.
- **Portable:** [`PrimeAgentDesktop-windows-x64.zip`](https://github.com/Khubaib7-del/Kree/releases/latest/download/PrimeAgentDesktop-windows-x64.zip) — unzip anywhere and run `prime-agent-desktop.exe`.
- **Checksums:** [`SHA256SUMS.txt`](https://github.com/Khubaib7-del/Kree/releases/latest/download/SHA256SUMS.txt) on the [latest release page](https://github.com/Khubaib7-del/Kree/releases/latest).

Verify a downloaded file in PowerShell:

```powershell
Get-FileHash .\PrimeAgentDesktop-Setup-x64.exe -Algorithm SHA256
# Compare with the matching line in SHA256SUMS.txt
```

**Bundled runtime:** Both downloads bundle `prime-agent` (`v0.10.8`, Prime Intellect's official Windows build, MIT) and [`uv`](https://github.com/astral-sh/uv) (`v0.13.12`, MIT OR Apache-2.0), so no separate engine install is required. The first session needs internet access once while Prime Agent sets up its Python kernel.

**Windows SmartScreen:** Release binaries are not code-signed yet, so Windows may display *"Windows protected your PC"*. Choose **More info → Run anyway** after verifying the SHA-256 checksum.

**In-app updates:** From `v1.2.0` onward, the app checks GitHub Releases every six hours (with conditional `If-None-Match` caching backed by `%LOCALAPPDATA%\Prime Agent Desktop\update-cache.json`), verifies downloaded installers against `SHA256SUMS.txt`, and relaunches via Inno Setup after your click. The `v1.3.11` binary currently reaches the repository through GitHub's rename redirect until the updater endpoint transitions. See [docs/updates.md](docs/updates.md).

## Quickstart

1. Open **Settings › Providers** (`Ctrl+,`) and add a provider API key. Keys are stored in Windows Credential Manager.
2. Open a local folder or repository (`Ctrl+O`).
3. Start with a read-only prompt:
   > Find where the app restores a conversation and show the files involved.
4. Follow the live tool trail in the transcript, open the right pane (`Ctrl+Alt+B`) to inspect **Review**, **Subagents**, **Context**, or **Files**, and inspect any proposed diffs before keeping or reverting changes.

## What works today (`v1.3.11`)

- **Session reliability & recovery (`v1.3.8`–`v1.3.11`):**
  - Project-grouped sidebar with thread actions (rename, pin, mark unread, archive, delete, reveal in File Explorer, copy session ID / directory / Markdown transcript).
  - Atomic draft and caret recovery per conversation, turn-relative reading position and inspector state restoration, and deferred GPUI scroll measurement.
  - Run-identity event binding (`AcpEnvelope` / `RunState`) isolating late events across project switches, retries, and reconnects, with graceful reconnection indicators and `Continue in new session`.
- **Composer & controls:**
  - Auto-growing multiline input with mid-turn steering, queueing, command palette (`Ctrl+K`), and centralized keyboard shortcut documentation in Settings.
  - `@` file and folder mentions (`.gitignore`-aware via `git ls-files`, capped at 50,000 entries), image/file attachment strip, table paste cards, and large-text chips.
  - Mode (`Code`, `Plan`, `Architect`, `Debug`, `Ask`) and Permission (`Ask`, `Auto-edit`, `Read-only`, `Full auto`) controls, plus a grouped model and effort picker driven by what Prime Agent advertises.
- **Inspectable execution & Shadow-Git checkpoints:**
  - Incremental streaming Markdown, expandable tool calls and command drawers, opaque thought payload filtering, and a right-edge turn navigation rail.
  - Private per-turn Shadow-Git checkpoints (works in non-Git folders without modifying `.git`) powering the **Review** tab with `Working tree` / `Turn changes` diffs, per-file and per-hunk revert, and conflict-checked Undo/Redo.
  - Live **Subagents** tab driven solely by ACP frames, plus a **Context** inspector showing token and cost updates when the engine supplies them.
- **Local App MCP tool bus & diagnostics:**
  - First-party loopback HTTP `pad-core::app_mcp` server (`plan_*`, `ask_user`, `settings_*`, `workspace_info`, jailed `fs_*` / `artifact_read`), 64 KB redacted stderr ring, and **Settings › Connection › Check tools / Repair kernel**.
- **Providers & appearance:**
  - SubQ, Prime Inference, OpenAI, Anthropic, OpenRouter, and custom OpenAI-compatible endpoints, with live connection tests and searchable `/models` catalogs. See [docs/providers.md](docs/providers.md).
  - Dark, Light, and System themes, plus **Reduce motion** (honoring Windows' *"Show animations"* setting).

## Current limitations & planned work

- **Platform & signing:** Windows 10/11 (x64) only; executables and installers are currently unsigned.
- **Engine capability boundary:** Some features depend on what the bundled Prime Agent CLI (`v0.10.8`) emits over ACP. For example, upstream `session/request_permission` prompts and subagent-internal tool traces are not yet emitted by the CLI; see [docs/subagents.md](docs/subagents.md) and [docs/backend-spec.md](docs/backend-spec.md).
- **In-app branding & packaging transition:** The desktop window title, icon, installer metadata, local data folder, and updater URL still use `Prime Agent Desktop` in `v1.3.11` and will transition in dedicated follow-up changes.
- **Not yet built:** Interactive embedded terminal, built-in browser workspace, local project search index, PDF/Office/media evidence viewers, persistent multi-agent project threads, permission-based Windows computer use, and Settings pages currently labelled *"Coming soon"* (`Voice`, `Personalization`, `Browser`, `Plugins`, `Skills`, `MCP`, `Agents`, `Hooks`, `Usage`, `Account`). See [docs/roadmap.md](docs/roadmap.md).

## Security, control & privacy

- **Credential storage:** Provider API keys are stored only in Windows Credential Manager (`keyring` with `windows-native`) and are never written to `providers.json`.
- **Local state:** Saved sessions, `app.json`, checkpoints, and the update cache stay under `%LOCALAPPDATA%\Prime Agent Desktop\`.
- **Data destination:** Prompts and attached files are sent only to the model provider you configure.
- **Verified updates:** Automatic update checks use allowlisted HTTPS GitHub hosts only, reject releases missing `SHA256SUMS.txt`, verify the SHA-256 hash before launching the installer, and sanitize diagnostic output (no raw `curl` stderr).
- **Reporting vulnerabilities:** Do not post sensitive security reports, secrets, or exploit details in public issues. Check the repository's [Security tab](https://github.com/Khubaib7-del/Kree/security) or contact the maintainer privately before disclosing a vulnerability. (Private Vulnerability Reporting is not yet enabled on the repository.)

## Architecture & project layout

The desktop client spawns the `prime-agent` CLI and communicates over JSON-RPC / ACP on stdio. It resolves the engine in this order (first match wins):

1. `PRIME_AGENT_PATH` environment variable (explicit development override).
2. `prime-agent.exe` beside `prime-agent-desktop.exe`.
3. Bundled `prime-agent\prime-agent.exe` beside `prime-agent-desktop.exe`.
4. Separate install at `%USERPROFILE%\.local\share\prime-agent\prime-agent.exe`.
5. `prime-agent.exe` on `PATH`.

When no `uv` is found on `PATH`, the bundled `uv\` directory is prepended to Prime Agent's `PATH`. Without an engine, the window still opens and explains how to configure one.

```text
src/
  main.rs, shell.rs         window setup, key bindings, main workspace shell
  conversation.rs, stream.rs, markdown.rs, syntax.rs
                            transcript model, chunk coalescing, incremental rendering
  input.rs, strip.rs, effort.rs, popover.rs, menu.rs, glide.rs, motion.rs
                            composer, attachments, controls, menus, and animation
  settings.rs, providers.rs, provider_test.rs, prefs.rs, update.rs
                            settings pages, provider catalog, preferences, updater
  session.rs, threads.rs, palette.rs, pane_tabs.rs
                            persistence, sidebar actions, palette, right-pane tabs
  assets.rs, brands.rs, splash.rs, flight.rs, theme.rs, caption.rs, glass.rs
                            embedded icons/marks, theme tokens, window chrome
crates/
  pad-core/                 GPUI-free backend: ACP client, app_mcp, checkpoints,
                            draft/viewport stores, doctor, secrets, workspace
  pad-fake-engine/          test-only fake ACP engine for offline CI & integration tests
  prime-ui/                 GPUI component library
  prime-ui-core/            UI-free component models and text buffer
  prime-ui-tokens/          design tokens, color roles, and motion definitions
assets/
  brand/                    Kree public identity assets & historical Prime Agent mark
  brands/                   third-party provider/tool logos (see assets/brands/README.md)
  icons/                    Hugeicons stroke-rounded icons (MIT)
  chrome/                   window caption glyphs and grain texture
docs/                       user guides, backend spec, roadmap, delivery plan, screenshots
packaging/                  bundle script (package.ps1), Inno Setup script, NOTICE.txt
scripts/                    CI screenshot capture and ACP smoke test scripts
tests/fixtures/             ACP replay streams, sample attachments, /models fixtures
```

### Replaying a recorded ACP stream

Set `PRIME_DESKTOP_REPLAY=<file.jsonl>` to launch without Prime Agent and feed recorded or composed ACP JSON-RPC frames through the same reducer path used for live runs (labelled `Replay ·` in the UI, read-only, never saved).

## Building from source

**Prerequisites:** Windows 10 or 11 (x64), Git, Visual Studio C++ Build Tools (MSVC and the Windows SDK), and Rust `1.99` (pinned in [rust-toolchain.toml](rust-toolchain.toml); `rustup` selects it automatically). GPUI is pinned to Zed commit `6ceb6fee`, so the first build downloads and compiles a large dependency tree.

```powershell
git clone https://github.com/Khubaib7-del/Kree.git
cd Kree
cargo run --locked
```

Run the offline backend and full test suites:

```powershell
cargo build --locked -p pad-fake-engine
cargo test --locked -p pad-core -p pad-fake-engine
cargo test --locked
```

CI (`.github/workflows/windows.yml`) runs on every push and pull request on `windows-latest`: debug build, automated UI screenshots across themes and states, fake-engine and full workspace tests, release build (required so GPUI precompiles DirectX shaders), engine packaging (`packaging/package.ps1`), and ACP `initialize` smoke testing (`scripts/acp-smoke.ps1`). Tagged releases (`v*`) are built and published by `.github/workflows/release.yml` when the tag matches `Cargo.toml`.

## Roadmap & contributing

See [docs/roadmap.md](docs/roadmap.md) for current priorities and [docs/README.md](docs/README.md) for the full documentation index. Contributor workflow, failure matrices, and scoped delivery boundaries live in:

- [docs/plan/pr-plan.md](docs/plan/pr-plan.md) — pull request queue and next implementation contract
- [docs/plan/delivery.md](docs/plan/delivery.md) — delivery phases and exit criteria
- [docs/plan/verification.md](docs/plan/verification.md) — local checks, failure matrix, and handoff format

Before opening a pull request, run the checks above and ensure `git diff --check` passes.

## Lineage, attribution & license

Kree is released under the [MIT License](LICENSE), © 2026 Khubaib Nazeer. This covers the application and the crates under `crates/`.

Kree evolved from Prime Agent Desktop and is an independent project. It is not affiliated with or endorsed by Prime Intellect. Third-party components retain their respective licenses:

- **Prime Agent (`v0.10.8`)** — MIT License, © Prime Intellect Ltd. Bundled in release downloads (`prime-agent\`) with `LICENSE` and `THIRD-PARTY-NOTICES.txt`. The Prime Agent name and historical butterfly mark in `assets/brand/prime-*.svg` belong to [Prime Intellect](https://github.com/PrimeIntellect-ai/prime-agent) and are retained solely for attribution and compatibility during the branding transition.
- **uv (`v0.13.12`)** — MIT OR Apache-2.0, © Astral Software Inc. Bundled in release downloads (`uv\`) with license files. Source: [astral-sh/uv](https://github.com/astral-sh/uv).
- **GPUI** — Apache-2.0, from [zed-industries/zed](https://github.com/zed-industries/zed).
- **Hugeicons** — MIT License, free stroke-rounded icon set ([assets/icons/LICENSE.hugeicons](assets/icons/LICENSE.hugeicons)).
- **Third-party logos** — Official provider and tool marks in `assets/brands/` belong to their respective owners; see [assets/brands/README.md](assets/brands/README.md).
- **Distribution notices** — Full bundled notice text lives in [packaging/NOTICE.txt](packaging/NOTICE.txt).
