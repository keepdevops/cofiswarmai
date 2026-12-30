# Cofiswarm Matrix (`@keepdevops/matrix`)

Local-first multi-agent LLM workbench: a React UI talks to a C++ proxy/coordinator that dispatches prompts across specialised coding agents on local inference servers (llama.cpp, MLX, vLLM), with optional Python orchestration modes and pgvector RAG.

## What it does

This repository is the **Matrix** stack branded in the UI as **Cofiswarm**:

| Layer | Role | Default port |
|---|---|---|
| React UI (`src/`) | Configure agents, pick orchestration mode, broadcast prompts, view responses/metrics | `3000` |
| C++ `proxy` | Front door for `/api/*`; configures/launches workers; forwards to the coordinator | `3002` |
| C++ `coordinator` | Owns flat / pipeline / cascade / router modes and agent dispatch | `8000` |
| Python orchestrate sidecar | Serves map_reduce / speculative / critic_debate / tree_of_thought | `3003` |
| RAG ingest + pgvector | Optional codebase retrieval injected into prompts | `8001` / `5433` |

The UI (`public/index.html` titles it “Cofiswarm — Local Multi-Agent LLM Workbench”) defaults to the **Brewlate** layout and can switch among classic, dashboard, terminal, minimal, and sidebar layouts (`src/layouts/registry.js`).

**Agents (source of truth: `config/agents/`):** architect, database, debugger, foreman, frontend, mlx-scout, optimizer, programmer, reviewer, scout, security, synthesis, tester — **13** specialised roles. Larger/smaller presets also ship as `swarm-config-16gb.json`, `swarm-config-32gb.json`, and `swarm-config-8agents-text-image.json`.

**Orchestration modes (`src/utils/modeManifestData.js`):**

- C++ coordinator: `flat`, `pipeline`, `cascade`, `router`
- Python sidecar: `map_reduce`, `speculative`, `critic_debate`, `tree_of_thought`

Inference is selected per agent via `engine` (`llama`, `mlx`, …). The React app calls the proxy at `http://localhost:3002/api` by default (`REACT_APP_API_BASE`).

## How it fits in Cofiswarm

**[Part of Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).**

Cofiswarm is a larger local multi-agent / desktop product family. This repo is the Matrix control-plane and UI module: npm package `@keepdevops/matrix` (v2.1.0), CLI entry `matrix`, and `brewctl` for bringing the stack up and down. Author: **Bret Kuhne, Coficube LLC**.

The GitHub remote for this clone is `keepdevops/cofiswarmai`. `package.json` still lists `repository.url` as `keepdevops/cofiswarm` (used by the npm postinstall binary download).

## Requirements

- **Node.js ≥ 18**, **npm ≥ 9** (verified here with Node 24 / npm 10)
- **Python ≥ 3.10** for `brewctl`, RAG, and the Python mode sidecar (`environment.yml` targets conda env `mlx-env` with pydantic, structlog, asyncpg, aiohttp, and optional MLX packages)
- **macOS Apple Silicon** to run the `coordinator` / `proxy` binaries committed in this tree (they are **Mach-O arm64**; they do not execute on Linux x86_64)
- For real inference: `llama-server` (llama.cpp), and/or `mlx_lm` on Apple Silicon, and/or a vLLM / Docker Model Runner setup
- For RAG: Docker (pgvector via `docker/pgvector/docker-compose.yml`)
- Optional: conda/mamba to create `mlx-env` from `environment.yml`

## Install / build

Commands below were run in this environment. Results that failed are called out honestly under [Status / limitations](#status--limitations).

### Node dependencies (UI)

```bash
MATRIX_SKIP_POSTINSTALL=1 npm install
```

`MATRIX_SKIP_POSTINSTALL=1` skips downloading platform binaries from the GitHub Release named in `package.json` (see limitations). `postinstall` still applies the `react-scripts` patch via `patch-package`.

### Production UI bundle

```bash
npm run build
```

Produces a CRA build under `build/` (verified: compiled successfully).

### Regenerating `swarm-config.json`

Per-agent JSON under `config/agents/` plus `config/coordinator.json` are assembled by:

```bash
MATRIX_MODEL_DIR=/path/to/models python3 scripts/build_swarm_config.py
```

Verified: writes `swarm-config.json` (13 agents) and copies to `public/swarm-config.json`. Agent model paths use `${MATRIX_MODEL_DIR}/...` and must expand cleanly.

### Python control-plane deps

`brewctl` imports `structlog`, `pydantic`, `asyncpg`, and related packages listed in `environment.yml`. On a plain system Python:

```bash
pip3 install structlog pydantic prometheus_client asyncpg aiohttp pyyaml numpy
# or: conda env update -n mlx-env -f environment.yml && conda activate mlx-env
```

### Not working from this tree

```bash
npm run build:bin    # → scripts/build_cpp_binaries.sh missing
npm run stage:dist   # → scripts/stage-dist.sh missing
```

There is **no C++ source** (`cpp_core/`) in this repository. Root `./coordinator` and `./proxy` are prebuilt macOS arm64 binaries only.

## Usage

### React UI only (verified)

With dependencies installed:

```bash
npm start
# → http://localhost:3000  (HTTP 200 verified)
```

The UI expects a live proxy on `:3002` for swarm APIs; without it, configure/broadcast stays offline but the shell still loads.

### brewctl (verified where noted)

```bash
python3 scripts/brewctl --help
python3 scripts/brewctl check          # lists running llama-server processes (0 here)
python3 scripts/brewctl rag health     # needs pgvector on 127.0.0.1:5433
```

Intended full-stack flow on a machine that can execute the binaries:

```bash
python3 scripts/brewctl launch        # starts ./coordinator, ./proxy, orch sidecar, npm start
# or
python3 scripts/brewctl up            # also starts pgvector + RAG ingest (:8001)
# UI → CONFIGURE → LAUNCH SWARM → BROADCAST
python3 scripts/brewctl shutdown
# python3 scripts/brewctl down [--full]
```

On this Linux x86_64 host, `brewctl launch` fails with `Exec format error` on `./coordinator` (Mach-O arm64). `brewctl shutdown` also assumes macOS `launchctl` in places.

Thin wrappers under `scripts/cofiswarm-*.sh` activate conda and call `brewctl up` / `down`.

### npm `matrix` CLI

```bash
node bin/matrix.mjs --help
```

Requires `dist/bin/proxy` and `dist/bin/coordinator` (normally filled by postinstall from a GitHub Release). Without them the CLI exits before printing help. When binaries are present it starts coordinator (`MATRIX_COORDINATOR_PORT`, default 8000), proxy (`MATRIX_PROXY_PORT`, default 3002), and a static UI server (`MATRIX_UI_PORT`, default 3000), staging config under `~/.matrix/run/`.

### Standalone swarm-config editor

```bash
bash scripts/open-swarmconfig-editor.sh
# opens tools/swarmconfig-editor.html in the system browser
```

### Tests

```bash
CI=true npm test -- --watchAll=false
```

Verified recently: **1139 passed**, **3 failed** (Brewlate launch-button copy assertions and related UI tests). Treat the suite as mostly green, not fully clean.

## Configuration

| Item | Where |
|---|---|
| Per-agent prompts / models / engines | `config/agents/<name>.json` |
| Coordinator defaults / RAG / UI port | `config/coordinator.json` |
| Assembled runtime config | `swarm-config.json` (also preset variants at repo root / `public/`) |
| Env model root | `MATRIX_MODEL_DIR` (Darwin default hint `/Users/Shared/llama/models`) |
| Proxy / coordinator / UI ports | `MATRIX_PROXY_PORT`, `MATRIX_COORDINATOR_PORT`, `MATRIX_UI_PORT` (and CLI `--port` / `--coordinator-port` / `--ui-port`) |
| Active config for `matrix` CLI | `--config`, `--profile` (`default` \| `16gb` \| `32gb` \| `8agents`), `./matrix.config.json`, `~/.matrix/config.json`, or bundled `dist/config/default.json` |
| API base (UI) | `REACT_APP_API_BASE` (default `http://localhost:3002/api`) |
| RAG DSN | `RAG_DSN` (default `postgresql://matrix:matrix@127.0.0.1:5433/matrix_rag`) |
| Skip binary download | `MATRIX_SKIP_POSTINSTALL=1` |

pgvector compose file: `docker/pgvector/docker-compose.yml` (user/db `matrix` / `matrix_rag`, host port **5433**).

## Status / limitations

Be aware of what this tree actually contains today:

1. **No C++ sources** — `coordinator` / `proxy` are opaque macOS arm64 Mach-O binaries. `scripts/build_cpp_binaries.sh`, `scripts/stage-dist.sh`, `scripts/matrix-env.sh`, and several paths referenced by `production/` / older docs are **missing**.
2. **Linux cannot run the committed binaries** — `Exec format error` on x86_64 Linux. npm postinstall is supposed to fetch `matrix-<platform>-<arch>.tar.gz` from `keepdevops/cofiswarm` releases; that repository URL may not match this clone (`cofiswarmai`), so packaged installs can break.
3. **`backends/` is an ABC only** — `backends/base.py` defines `InferenceBackend`; there are no concrete llama/mlx/vLLM Python adapters in-tree. Runtime inference is driven by the C++ proxy/coordinator (and Python modes reuse OpenAI-compatible HTTP via the MLX coordinator helpers).
4. **Default agent count is 13**, not “16+” (marketing copy in `public/index.html` / older docs). The 32 GB preset has a larger roster including roles not present under `config/agents/`.
5. **Eight modes in the UI**, four in the C++ binary; Python modes need the orchestrate sidecar on `:3003`.
6. **Committed `swarm-config.json` uses absolute `/Users/Shared/llama/...` model paths** in places; regenerated configs from `config/agents/` prefer `${MATRIX_MODEL_DIR}`.
7. **`brewctl` / RAG need Python deps and Docker**; `rag health` fails until pgvector is up. `brewctl shutdown` uses `launchctl` (macOS).
8. **`matrix --help` does not print** until `dist/bin/{proxy,coordinator}` exist (binary check runs before flag parsing).
9. **Jest**: a few Brewlate tests currently fail; the majority pass.
10. **Production install** (`production/install.sh`) depends on missing `scripts/build_coordinator.sh`.

## License

**AGPL-3.0-only** — see [`LICENSE`](LICENSE) and [`COPYRIGHT`](COPYRIGHT).

Copyright (c) 2026 Bret Kuhne / Coficube. For commercial licensing options that do not require AGPL obligations, contact Coficube.
