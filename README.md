<div align="center">

# discord-bot

**Monorepo of Discord bots · HTTP Interactions · Python 3.14 + uv**

This repo **is** a monorepo of Discord bots, one bot per folder, sharing a minimal library (`discord_core`). It **is not** a Gateway (WebSocket) bot framework, and it does not ship a deployment: the bots run locally today.

[![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)](.python-version)
[![uv](https://img.shields.io/badge/uv-workspace-DE5FE9?logo=uv&logoColor=white)](uv.lock)
<br/>
[![Data](https://img.shields.io/badge/data-Discord_user_IDs-critical)](#security--data-handling)

</div>

---

## Table of contents

- [Overview](#overview)
- [Architecture](#architecture)
- [External integrations](#external-integrations)
- [Adding a bot](#adding-a-bot)
- [Build & local development](#build--local-development)
- [Agent Skills (`Skills/`)](#agent-skills-skills)
- [Testing](#testing)
- [Code quality](#code-quality)
- [CI/CD](#cicd)
- [Deployment & rollback](#deployment--rollback)
- [Observability](#observability)
- [Configuration](#configuration)
- [Security & data handling](#security--data-handling)
- [Operations & runbooks](#operations--runbooks)
- [Repository layout](#repository-layout)
- [Contributing & conventions](#contributing--conventions)
- [Glossary](#glossary)
- [Ownership & support](#ownership--support)

---

## Overview

Monorepo of Discord bots built with **Python 3.14 + uv**, one bot per folder, built on the official API's **HTTP Interactions** model (FastAPI endpoint with Ed25519 verification) and a minimal shared library (`discord_core`).

All code and technical documentation are in **English**; see [AGENTS.md](AGENTS.md).

Each bot is a **separate application** in the Developer Portal with its own Application ID and token. Inventory and status live in [bots/README.md](bots/README.md).

| Module | Role | Status |
|---|---|---|
| **Heimdal** — [bots/heimdal/](bots/heimdal/README.md) | Onboarding: rules button → `member`; organizer / speaker / Startups / Enterprises only after staff Approve in `#staff`; cosmetic `/roles`; `/introduce` | Base implemented, not deployed |
| **Odin** — [bots/odin/](bots/odin/README.md) | Moderation: `/warn`, `/timeout`, `/purge` with confirmation, "Report message", "View history", and a JSONL log | Base implemented, not deployed |
| `_template` — [bots/_template/](bots/_template/README.md) | Template for new bots (`/ping`) | — |
| `discord_core` — [_shared/discord_core/](_shared/discord_core/README.md) | Shared library: security, models, response builders, command sync, router, HTTP client, app factory, settings, logging, i18n, CLI | Used by every bot |
| `Skills/` — [Agent Skills](#agent-skills-skills) | Portable agent skills: `discord-docs` and `admin-helper` | Installed per IDE |

| | |
|---|---|
| **Language / build** | Python `==3.14.*`, uv workspace with one `uv.lock`, `hatchling` build backend per package |
| **Storage** | None; the bots are stateless. Odin appends a JSONL audit log under `bots/odin/reports/` |
| **Runtime** | FastAPI + uvicorn HTTP endpoint per bot; local development only, no deployment yet |
| **Owner** | Carlos Casanova ([LICENSE](LICENSE)) |

---

## Architecture

Discord delivers each interaction as a signed HTTP `POST` to the bot, and the bot answers in the same request or through the REST API.

```mermaid
flowchart LR
    Member(["Member / staff<br/>Discord client"])
    Dev(["Developer<br/>repo root"])
    Hook{{"Interaction webhook<br/>POST /interactions"}}
    Tunnel["Dev tunnel<br/>cloudflared / ngrok"]
    Bot["Bot app<br/>heimdal · odin"]
    Core[["discord_core<br/>shared library"]]
    Api["Discord REST API<br/>v10"]
    Logs[("logs/<br/>JSON lines")]
    Reports[("reports/<br/>JSONL audit log")]

    Member --> Hook
    Hook -->|"public HTTPS URL"| Tunnel
    Tunnel -->|"Ed25519 signature"| Bot
    Dev -->|"serve · sync-commands · smoke"| Bot
    Bot --> Core
    Core -->|"Authorization: Bot token"| Api
    Bot -->|"writes"| Logs
    Bot -->|"Odin records"| Reports
```

A member or staff user runs a command or clicks a component in Discord. Discord posts the interaction to the public URL, which in development is a `cloudflared` or `ngrok` tunnel to the local server. `discord_core` verifies the Ed25519 signature, answers `PING`, validates the payload and dispatches it to the bot's handler through the router. The handler returns a callback payload within 3 s, or is deferred and edits the original response later. Outbound calls (roles, timeouts, messages, command sync) go through the shared `httpx` client with the bot token. Each bot writes JSON logs to its `logs/` folder; Odin also appends moderation records to `reports/`.

HTTP versus Gateway, the request lifecycle and the library design are in [docs/architecture.md](docs/architecture.md).

---

## External integrations

| Integration | Upstream | Direction | Purpose | Auth |
|---|---|---|---|---|
| Interactions endpoint | Discord | ← in | Commands, components, modals and autocomplete | Ed25519 signature checked with `DISCORD_PUBLIC_KEY` |
| REST API v10 | Discord | → out | Command sync, role grants, timeouts, messages, follow-ups | `DISCORD_BOT_TOKEN` |
| Developer Portal | Discord | → out | Create the application, keys, install link and endpoint URL (manual) | Discord account login |
| Official docs mirror | `docs.discord.com` | → out | `fetch_discord_docs.py` mirrors pages into `docs/discord/` | — |
| Dev tunnel | `cloudflared` or `ngrok` | ← in | Public HTTPS URL to the local server | — |

- **Retries:** the HTTP client retries `429` responses honoring `retry_after` and raises `DiscordAPIError` on other failures.
- **Endpoint validation:** Discord sends invalid signatures on purpose when the endpoint is saved and periodically afterwards. Never bypass `verify_signature`.
- **Optional dependency:** `discord.py` is declared as the `gateway` extra of each bot; no bot uses the Gateway today.

---

## Adding a bot

> [!IMPORTANT]
> One bot ↔ one Application ID ↔ one token. Never share tokens between bots.

1. **Scaffold** the bot from `bots/_template` with `new-bot.sh`. The name must match `[a-z][a-z0-9_]*`.
2. **Create the application** by following [docs/developer-portal.md](docs/developer-portal.md).
3. **Fill the bot README** sections: Purpose, Commands, Permissions, Variables, Decisions, Pending.
4. **Add a row** to [bots/README.md](bots/README.md).

Create a new bot with `bash _shared/scripts/new-bot.sh thor "Events bot"`.

```bash
bash _shared/scripts/new-bot.sh thor "Events bot"   # copy the template, register it in the workspace, run uv sync
cp bots/thor/.env.example bots/thor/.env            # fill from the Developer Portal
bash bots/thor/scripts/smoke-test.sh                # offline endpoint self-test of the new bot
```

The script edits the root `pyproject.toml` (dependencies, sources, `testpaths`) and updates `uv.lock`. Details: [_shared/scripts/GUIDE.md](_shared/scripts/GUIDE.md).

---

## Build & local development

> [!NOTE]
> Requirements: `uv`, Python 3.14 (see `.python-version`), and `cloudflared` or `ngrok` for the tunnel. Each bot needs its own application in the Developer Portal. Run every command from the repo root.

```bash
uv sync                                          # install the whole workspace
./Skills/install_skills.sh --auto                # skill → IDE discovery paths
uv run ruff check . && uv run pytest -q          # quality checks
cp bots/heimdal/.env.example bots/heimdal/.env   # fill from the Developer Portal
bash bots/heimdal/scripts/smoke-test.sh          # offline endpoint self-test
bash bots/heimdal/scripts/sync-commands.sh       # commands → DISCORD_DEV_GUILD_ID (not prod)
bash bots/heimdal/scripts/run-dev.sh             # http://127.0.0.1:8000/interactions
bash _shared/scripts/dev-tunnel.sh 8000          # public URL → Portal › Interactions Endpoint URL
```

> [!WARNING]
> `sync-commands.sh` targets the test server by default. Production needs `--guild`. A global sync replaces the whole command set, so the CLI refuses it without `--yes`, and it still needs explicit approval.

### Run locally

The same commands work for Odin; its `.env.example` uses port 8001. Every bot exposes the shared CLI described in [bots/README.md](bots/README.md).

```bash
uv run heimdal serve --reload            # interactions HTTP server (what run-dev.sh wraps)
uv run heimdal sync-commands --dry-run   # show the command diff without registering
uv run heimdal list-commands             # declared command payloads as JSON
uv run heimdal smoke                     # offline endpoint self-test with a throwaway key pair
```

### Build logic

- The root `pyproject.toml` is a virtual workspace (`package = false`) that lists every member, so `uv sync` installs everything.
- `bots/_template` is excluded from the workspace and from ruff's default paths.
- `uv sync` may need `UV_LINK_MODE=copy` on filesystems without hardlinks.
- `uvicorn --reload` reloads Python, not `.env`; restart the bot after changing variables.
- There is no Dockerfile and no container image yet.

---

## Agent Skills (`Skills/`)

Repo-local [Agent Skills](https://agentskills.io). Each subdirectory with a `SKILL.md` file is one skill. Source of truth is `Skills/`; IDE folders (`.cursor/skills/`, `.github/skills/`, `.opencode/skills/`, `.claude/skills/`, `.agents/skills/`) are install targets and gitignored.

| Skill | Purpose |
|---|---|
| [discord-docs](Skills/discord-docs/) | Official Discord Developers docs: local mirror `docs/discord/` + fetch script |
| [admin-helper](Skills/admin-helper/) | Guild admin via REST: member reports, create/edit/delete channels (`/discord.admin`) |

Human overview: [`Skills/discord-docs/README.md`](Skills/discord-docs/README.md), [`Skills/admin-helper/README.md`](Skills/admin-helper/README.md). Agent instructions live in each skill's `SKILL.md`.

### Install into your IDE

From the repo root:

```bash
./Skills/install_skills.sh   # interactive wizard
```

Interactive wizard: sync missing skills, quick install (detected IDE, project, symlink), custom install (scope / IDE / symlink-or-copy), or uninstall.

Non-interactive:

```bash
./Skills/install_skills.sh --auto                      # all skills
./Skills/install_skills.sh --sync                      # only new/missing (reuse prior IDE prefs)
./Skills/install_skills.sh --auto --skill discord-docs # one skill
./Skills/install_skills.sh --skills                    # list discoverable skills
./Skills/install_skills.sh --uninstall --all           # remove all repo skills
```

Skills are **auto-discovered** from `Skills/*/SKILL.md` (no allowlist). After adding a new skill folder, run `--sync` (or `--auto`) so IDE paths pick it up.

After install, reload your IDE. OpenCode command wrappers use `discord.*` names (`/discord.docs`, `/discord.admin`). Command definitions stay with each skill at `Skills/<name>/commands/opencode/`. Per-skill install state is stored in `Skills/<name>/.install-manifest` (gitignored).

---

## Testing

> [!IMPORTANT]
> Tests never touch the network: the Discord API is mocked with `httpx.MockTransport`.

```bash
uv run pytest -q                           # all suites listed in testpaths
uv run pytest bots/odin                    # one bot
uv run pytest _shared/discord_core         # shared library
uv run pytest Skills/admin-helper/tests -q # admin-helper skill
bash bots/heimdal/scripts/smoke-test.sh    # offline: PING → PONG, unsigned → 401, unknown command → ephemeral
```

- `testpaths` covers `_shared/discord_core/tests`, `bots/heimdal/tests`, `bots/odin/tests` and `Skills/admin-helper/tests`.
- pytest runs with `asyncio_mode = "auto"`; each bot keeps its fixtures in `tests/conftest.py`.
- Every bot has `test_every_declared_command_has_a_handler`.
- Nothing runs in CI, because there is no CI. The local gate is ruff + pytest + smoke.

---

## Code quality

| Tool | Role |
|---|---|
| `ruff` 0.16.6 | Linter and formatter: rules `I N D UP B`, google docstrings, line length 100; tests skip `D` |
| `pytest` 9.1.1 + `pytest-asyncio` 1.4.0 | Test runner |
| `bash -n <script>` | Syntax check for shell scripts before commit |

The full local gate is `uv run ruff check . && uv run ruff format --check . && uv run pytest -q`, plus each bot's smoke test.

There is no type checker and there are no pre-commit hooks. `bots/_template` is outside ruff's default paths; lint it explicitly.

---

## CI/CD

There is no CI/CD. The repository has no `.github/workflows` and does not use GitHub Actions; see [docs/github-hardening.md](docs/github-hardening.md).

The planned workflow (ruff, pytest and smoke on push) is tracked in [tareas/ci.md](tareas/ci.md).

---

## Deployment & rollback

Neither bot is deployed. They run on a developer machine behind a temporary tunnel.

| Unit | URL / path | Status |
|---|---|---|
| `heimdal` | `http://127.0.0.1:8000/interactions` (local) | Base implemented, not deployed |
| `odin` | `http://127.0.0.1:8001/interactions` (local) | Base implemented, not deployed |

- **Target:** containers behind an HTTPS reverse proxy with a stable URL and `GET /healthz` probes. Task: [tareas/deployment.md](tareas/deployment.md).
- **Persistent state:** `reports/` (Odin audit log) and `logs/`; both need a volume once deployed.
- **Manual step:** the Interactions Endpoint URL is saved by hand in the Developer Portal.
- **Rollback:** no rollback procedure exists, because nothing is deployed.

> [!NOTE]
> Discord re-validates the endpoint periodically and removes the URL if the check fails. `dev-tunnel.sh` URLs change on restart, so they are for development only.

---

## Observability

| Signal | Where |
|---|---|
| Structured logs | stdout: console renderer on a TTY, JSON otherwise |
| Log file | `bots/<bot>/logs/<bot>.log`, rotating JSON lines, gitignored |
| Health check | `GET /healthz` on each bot |
| Moderation audit log | `bots/odin/reports/moderation-<guild_id>.jsonl` |
| Member reports | `reports/admin-helper/`, written by the `admin-helper` skill |

There are no metrics, dashboards or alerts.

---

## Configuration

Each bot reads `.env` in its own folder, or the process environment, through `pydantic-settings`. Copy the bot's `.env.example` and fill it from the Developer Portal ([docs/developer-portal.md](docs/developer-portal.md)).

| Variable | Example / default | Notes |
|---|---|---|
| `DISCORD_APP_ID` | `<application-id>` | Application ID of the bot |
| `DISCORD_PUBLIC_KEY` | `<public-key-hex>` | Verifies inbound signatures |
| `DISCORD_BOT_TOKEN` | `<token>` | Bot token; never commit it |
| `DISCORD_DEV_GUILD_ID` | `<guild-id>` | Test server; default target of `sync-commands` |
| `DISCORD_PROD_GUILD_ID` | `<guild-id>` | Production server, same token; only used with `--guild` |
| `HOST` | `127.0.0.1` | Bind address |
| `PORT` | `8000` (Heimdal), `8001` (Odin) | HTTP port |
| `LOG_LEVEL` | `INFO` | Log level |
| `DEFAULT_LOCALE` | `en-US` | Fallback locale |
| `HEIMDAL_*` | — | Role ids, channels and allowlists: [bots/heimdal/README.md](bots/heimdal/README.md#variables) |
| `ODIN_*` | — | Mod channel, reports directory, history limit: [bots/odin/README.md](bots/odin/README.md#variables) |
| `DISCORD_GUILD_ID` | `<guild-id>` | Optional default guild for the `admin-helper` CLI only |

There are no CI secrets or variables, and no feature flags.

---

## Security & data handling

> [!WARNING]
> `reports/` and `logs/` can contain Discord user IDs and guild metadata. They are gitignored; never commit them.

- **Secrets:** never commit `.env` files, tokens, or real keys. `.env.example` holds placeholders only.
- **Request verification:** every inbound request is checked with Ed25519; a failed check returns 401.
- **Destructive operations:** purge, ban, global command sync that deletes commands, Portal changes, and **admin-helper** channel create/edit/delete require **explicit user approval**. A `--yes` flag is not approval.
- **Role allowlist:** Heimdal only grants role ids from its env allowlists, never an id that arrived from the client. See [bots/heimdal/README.md](bots/heimdal/README.md#role-allowlist-security).
- **Intents:** privileged Gateway intents stay off for HTTP-only bots; Odin has no `MESSAGE_CONTENT` intent.
- **Retention:** delete report files older than 90 days; see [reports/README.md](reports/README.md).
- **GitHub security:** [Controls, rationale, verification and rollback](docs/github-hardening.md).
- **Vulnerability reports:** there is no `SECURITY.md` and no documented reporting channel.

---

## Operations & runbooks

| Doc | What it covers |
|---|---|
| **[AGENTS.md](AGENTS.md)** | Rules for LLM agents: uv/3.14, secrets, destructive operations, 3 s / deferred responses, and the docs skill |
| **[PLAN-IMPLEMENTACION.md](PLAN-IMPLEMENTACION.md)** | Implementation plan and phases |
| **[docs/architecture.md](docs/architecture.md)** | HTTP vs Gateway, `discord_core`, and deployment |
| **[docs/developer-portal.md](docs/developer-portal.md)** | Developer Portal checklist: app creation, keys, intents, install link, and endpoint |
| **[bots/README.md](bots/README.md)** | Bot inventory and status |
| **[_shared/discord_core/README.md](_shared/discord_core/README.md)** | Shared library modules |
| **[_shared/scripts/GUIDE.md](_shared/scripts/GUIDE.md)** | Script catalog |
| **[Skills/discord-docs/SKILL.md](Skills/discord-docs/SKILL.md)** | Official Discord documentation knowledge base (local mirror in `docs/discord/`) |
| **[Skills/admin-helper/SKILL.md](Skills/admin-helper/SKILL.md)** | Guild admin via REST: member reports and channel create/edit/delete |
| **[tareas/](tareas/README.md)** | Open work: deployment, CI, Gateway, AutoMod, and persistence |

<details><summary><b>Refresh the Discord docs mirror</b></summary>

`docs/discord/` is gitignored and regenerable. The script uses the standard library only.

```bash
python Skills/discord-docs/scripts/fetch_discord_docs.py           # curated set from the skill index
python Skills/discord-docs/scripts/fetch_discord_docs.py --all     # every official page
python Skills/discord-docs/scripts/fetch_discord_docs.py --check   # detect upstream changes
```

</details>

<details><summary><b>Rotate a token or public key</b></summary>

Rotation is a destructive change; confirm with the owner first. Update `.env`, restart the bot, and re-save the endpoint URL if the public key changed. Steps: [docs/developer-portal.md](docs/developer-portal.md#7-rotation).

</details>

<details><summary><b>Troubleshooting</b></summary>

| Issue | Cause | Fix |
|---|---|---|
| `uv sync` fails to link files | Filesystem without hardlinks | Run it with `UV_LINK_MODE=copy` |
| New variables are ignored | `uvicorn --reload` does not reload `.env` | Restart the bot process |
| The Portal rejects the endpoint URL | The server did not answer `PING` with `{"type":1}`, or did not return 401 to an invalid signature | Check the tunnel and run `smoke-test.sh`, which tests the same offline |
| `50013 Missing Permissions` | The bot's role sits below the role or member it acts on | Fix the role hierarchy in the server |
| A global command does not appear yet | Global propagation is cached | Sync to a guild; guild commands appear immediately |

</details>

---

## Repository layout

```text
discord-bot/
├── README.md                  # this file
├── AGENTS.md                  # LLM agent rules
├── PLAN-IMPLEMENTACION.md     # implementation plan
├── LICENSE                    # MIT
├── pyproject.toml / uv.lock   # uv workspace (virtual root listing all members)
├── .python-version            # 3.14
├── .gitignore                 # secrets, runtime output, docs mirror, skill install targets
├── .cursor/rules/             # Cursor always-on reminder (IDE install targets are gitignored)
├── Skills/
│   ├── install_skills.sh      # symlink/copy skills into Cursor, Copilot, OpenCode, Claude, Codex
│   ├── discord-docs/          # portable skill + official docs mirror script
│   └── admin-helper/          # guild admin CLI (members, channels, reports)
├── docs/                      # architecture.md · developer-portal.md · discord/ (mirror, gitignored)
├── _shared/
│   ├── discord_core/          # shared library (src/ + tests/)
│   └── scripts/               # new-bot.sh · dev-tunnel.sh · GUIDE.md
├── bots/
│   ├── _template/             # template
│   ├── heimdal/               # onboarding (member + staff-approved claimed roles)
│   └── odin/                  # moderation
├── reports/                   # local admin-helper outputs (gitignored)
└── tareas/                    # open-work board
```

Each bot contains: `src/<bot>/` · `i18n/` · `scripts/` · `tests/` · `docs/` · `logs/` · `reports/` · `README.md` · `.env.example`.

Gitignored: `.env` and `.env.*` (except `.env.example`), `**/logs/*`, `**/reports/*` (except `.gitkeep` and `README.md`), `docs/discord/`, `Skills/*/.install-manifest`, the IDE skill folders, `.opencode/commands/`, and Python / uv caches (`.venv/`, `__pycache__/`, `dist/`, `build/`).

---

## Contributing & conventions

This is the human summary of the agent rules. The complete rules are in **[AGENTS.md](AGENTS.md)**. There is no `CONTRIBUTING.md` and no pull request template.

1. **English-only.** Code, comments, tests, and technical docs are **English-only**; Discord text uses `en-US` with `es-ES` translations in `i18n/`.
2. **Toolchain.** **uv** + Python **3.14**, dependencies pinned with `==`, and one `uv.lock`.
3. **No secrets.** Never commit `.env` files, tokens, or real keys.
4. **Approval first.** Destructive operations (purge, ban, global command sync that deletes commands, Portal changes, and **admin-helper** channel create/edit/delete) require **explicit user approval**.
5. **Test server first.** Register commands to the test server first (`DISCORD_DEV_GUILD_ID`). Production is `DISCORD_PROD_GUILD_ID` in the same `.env` — pass `--guild`; it is never the implicit default. Global registration only when requested.
6. **Docs before API calls.** For API questions, use the `discord-docs` skill: local mirror first, then download, then web.

<details><summary><b>More rules</b></summary>

- Handlers answer within 3 s or are declared `defer=True`.
- Handlers return payloads from `discord_core.responses` and call Discord through `ctx.client`.
- Folder and package names are ASCII `snake_case`; CLI names are kebab-case.
- Logs go to the bot's `logs/`; script and audit outputs go to the bot's `reports/`.
- Public documentation stands alone: no private repositories or internal hosts.

</details>

---

## Glossary

| Term | Meaning |
|---|---|
| HTTP Interactions | Discord posts each interaction to a public HTTPS endpoint of the app |
| Gateway | Persistent WebSocket connection that also delivers events; mutually exclusive with the HTTP endpoint per app |
| Developer Portal | Discord site where applications, keys, intents and the endpoint URL are managed |
| Dev guild / prod guild | Test server and production server of the same bot (`DISCORD_DEV_GUILD_ID`, `DISCORD_PROD_GUILD_ID`) |
| Deferred response | The router acknowledges within 3 s, runs the handler later and edits the original message |
| Components v2 | Message layout flag (`IS_COMPONENTS_V2`) that excludes `content` and embeds |
| Agent Skill | Folder with a `SKILL.md` that an LLM agent loads as instructions |
| `tareas/` | Open-work board, one file per task |

---

## Ownership & support

- **Owner:** Carlos Casanova, copyright holder in [LICENSE](LICENSE). There is no `CODEOWNERS` file.
- **License:** MIT; see [LICENSE](LICENSE).
- **Open work:** [tareas/README.md](tareas/README.md).
- **Support:** no support channel is documented.
