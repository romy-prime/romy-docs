# Session closeout — 2026-12-10

This is the durable resume note for the 2026-12-10 development session on ZN2.
The controlling owner directives remain in [PROJECT-DIRECTIVES.md](PROJECT-DIRECTIVES.md)
(synced with owner-approved §3 item 13 granting routine implementation autonomy
within documented architecture and boundaries).

## Verified repository heads at closeout

| Repository | Branch | HEAD | Synced with origin |
|---|---|---|---|
| `romy-prime/romy` (`~/src/romy`) | `main` | `bbe57a518f4f3ca3abb394f141a37b08d84cfe02` | Yes |
| `romy-prime/-romy-workbench` (`~/src/romy-workbench`) | `feature/connector-api-foundation` | `bbe57a518f4f3ca3abb394f141a37b08d84cfe02` | Yes |
| `romy-prime/romycore` (`~/src/romycore`) | `main` | `6c9fdbd93d72b157d1b0c2aff3fae1c2b6722ce8` | Yes |
| `romy-prime/romy-docs` (`~/src/romy-docs`) | `main` | `048ecad90430ac8e2ed13f837910fb47dd48718e` (before this closeout commit) | Yes |

All 16 historical `~/src/romy-dev*` directories and the stale `~/src/romy-connector-api-foundation`
worktree were audited and cleaned up. `~/src/` now holds the clean 4-repo workspace.

## Work completed & validated

### 1. Connector health, passive local observation, selectable pipelines & Romy-Face (`0e10626`)
- Added Core-owned in-memory connector runtime observations (`internal/connectors/observations.go`),
  optional `HealthCheckAdapter`, `POST /api/v1/connectors/{id}/health`, and `romyctl connectors health <id>`
  strictly for enabled **Romy-managed** runtimes (`409 Conflict` + zero outbound requests for external registrations).
- Added strictly passive local observation (`GET /api/v1/connectors/discover`, inspecting `/proc/net/tcp*`
  and `PATH` binaries with zero HTTP probes to non-owned ports), surfaced in Qt 6 `romy-manager`.
- Added selectable Romy pipelines (`GET /api/v1/pipelines`, `POST /api/v1/pipelines/execute`) with
  suitability scoring across Romy-managed connectors.
- Added modular, TypeScript-ready (`// @ts-check` + `web/tsconfig.json`) **Romy-Face** browser UI
  under `web/`, embedded in `romy-core` via Go `embed.FS` at `/` strictly as a read/execute client
  (zero admin/config mutations; all administration remains in Qt 6 `romy-manager`).
- Added `sci-ml/romy/romy-9999.ebuild` and `sci-ml/romy-meta/romy-meta-9999.ebuild` with thick
  `BLAKE2B`+`SHA512` Manifests in `romycore`; verified `emerge` install and `romy.service` live on ZN2.

### 2. Live SSE streaming & Stop cancellation (`6349cbb`)
- Added connector-neutral streaming contract (`internal/connectors/streaming.go`) and native streaming
  adapters for Ollama NDJSON (`/api/chat`, `/api/generate`) and llama.cpp OpenAI-compatible SSE
  (`/v1/chat/completions`, `/v1/completions`).
- Exposed managed-only SSE endpoints: `POST /api/v1/pipelines/execute/stream`,
  `POST /api/v1/connectors/{id}/inference/generate/stream`, and
  `POST /api/v1/connectors/{id}/inference/chat/stream`.
- Wired live token streaming and **Stop** (`AbortController`) into **Romy-Face** Studio.
- **Live ZN2 validation PASS:** `curl -N -X POST http://127.0.0.1:8092/api/v1/pipelines/execute/stream`
  streamed `selected`, token-by-token `delta`, and final `done` with usage (`29+32=61`) via
  `romy.service` → `ollama-local` (`codellama:latest`).

### 3. Managed `llama.cpp` runtime supervision, GGUF support & Gentoo ebuild (`b02b9aa`, `romycore` `6c9fdbd`)
- Extended Core's runtime supervisor (`internal/runtimes/manager.go`) to supervise managed `llama-server`
  processes alongside Ollama (loopback-only, zero-probe port occupancy check, `LLAMA_` env allowlist,
  authoritative `--host`/`--port` + `LLAMA_ARG_HOST`/`LLAMA_ARG_PORT` binding, `-m`/`--models-dir`
  preflight, and `GET /health` polling through HTTP `503` loading states up to `60s`).
- Added pure-Go GGUF v2/v3 binary header parser and bounded read-only store scanner
  (`internal/storage/gguf.go`) and exposed `GET /api/v1/settings/model-storage/gguf` + `romyctl models gguf`.
- Extended `romyctl runtime register` (`--model`, `--models-dir`, `--ctx-size`, `--gpu-layers`, `--arg`)
  and Qt 6 `romy-manager` (`RuntimePage` **Register managed runtime…** with GGUF picker).
- **Live ZN2 validation PASS:** Re-emerged `sci-ml/romy-9999` at `b02b9aa`; `romy.service` running as
  `romycore` (UID 996) supervising all 3 managed Ollama slots (`11434`, `11435`, `11436`), leaving
  `ollama-test-11437` untouched; `romyctl models gguf` resolved `/srv/models/providers/llama.cpp/models`.
- Packaged `sci-ml/romy-llama-cpp-9999.ebuild` in `romycore` (`6c9fdbd`, `pkgcheck scan` = 0 findings)
  with `-DGGML_BACKEND_DL=ON` and isolated `/usr/lib64/llama.cpp` + `/usr/include/llama.cpp` so CUDA,
  ROCm (`gfx1036`), Vulkan, and Zen 5 CPU coexist cleanly with zero collision against `sci-ml/ggml` / `sci-ml/romy-ggml`.

### 4. ComfyUI connector, managed supervision, `media.image.generate` pipeline & Studio image UI (`bbe57a5`)
- Added versioned `media.generate` v1 schema (`internal/connectors/media.go`), declarative
  `comfyui` connector profile (`internal/connectors/profiles/comfyui.json`), and native ComfyUI adapter
  (`GET /system_stats`, `GET /object_info/CheckpointLoaderSimple`, `POST /prompt`, `/history/{id}` polling,
  `GET /view` image retrieval, `POST /interrupt` on cancel, and SSE progress streaming).
- Added managed ComfyUI runtime supervision (`--listen`/`--port` binding, `COMFYUI_`/`PYTORCH_`/`TORCH_`/`HSA_`
  env allowlist, `/system_stats` readiness poll) and Qt 6 Manager registration support.
- Activated `media.image.generate` pipeline (sync + SSE), exposed `POST /api/v1/connectors/{id}/media/generate`
  (managed-only, `409 Conflict` + zero outbound requests for external registrations), and added Studio
  image parameters + inline image gallery with Download buttons in **Romy-Face**.
- **Automated validation PASS:** `go test -count=1 -race ./...` (all 19 packages), `go vet ./...`,
  `go build ./cmd/romy`, `node --check web/src/*.js`, `api/openapi.yaml` YAML parse, and Qt 6 `manager/`
  Ninja build + `ctest` (1/1).

## ZN2 host operational notes
- Owner uses `app-portage/setpkg` wrappers (`setpkguse`, `setpkgkw`, `setpkgenv`) from a root shell
  for Portage configuration (e.g., `setpkgkw sci-ml/romy-llama-cpp '**'`,
  `setpkguse sci-ml/romy-llama-cpp cuda vulkan rocm openmp -opencl`).
- ZN2 hardware targets all 3 compute tiers: Zen 5 CPU (AVX-512), AMD iGPU (`gfx1036`, Vulkan/ROCm), and NVIDIA CUDA.

## In-progress / exact next steps on resume
1. **Confirm `sci-ml/romy-llama-cpp-9999` emerge finished** on ZN2 (`llama-server --version`), and check
   whether any upstream `llama.cpp` master build flag needed adjustment.
2. **Re-emerge `sci-ml/romy` on ZN2** to install the ComfyUI increment (`bbe57a5`):
   ```sh
   emerge -1av sci-ml/romy
   systemctl restart romy.service
   ```
3. **Live smoke-test managed `llama-server`** (once a `.gguf` model is placed in `/srv/models/providers/llama.cpp/models`)
   and/or managed **ComfyUI** through Core, `romy-manager`, and **Romy-Face** (`http://127.0.0.1:8092/`).
4. **Next feature tracks (choose on resume):**
   - **Romy-Face Studio UX & persistence:** Markdown + syntax-highlighted code blocks with copy buttons,
     Core-backed saved chat sessions (SQLite), and `chat.general` model preference tuning.
   - **Romy-Manager managed-import workflow & verifiable ownership establishment:** passive discovery →
     explicit user-approved import (decline / import-and-keep / import-and-remove after verified copy)
     into Romy-owned stores.
   - **ComfyUI packaging / workflow templates** (e.g., Flux/SDXL workflow presets or Gentoo packaging).

## Resume instruction
Re-read `PROJECT-DIRECTIVES.md` and this closeout note, verify current `git rev-parse --short HEAD`
across `~/src/{romy,romy-workbench,romycore,romy-docs}`, check the result of the `sci-ml/romy-llama-cpp`
emerge on ZN2, and continue from step 1 above. Antigravity conversation ID for this session:
`bea0a706-1ca3-4f3f-a310-735a75c530a6`.
