# Session closeout — 2026-12-11 (pre-reboot checkpoint)

This is the durable resume note for the 2026-12-10/11 development session on ZN2,
saved right before a host reboot so work resumes at the exact `emerge` & UI test step.
The controlling owner directives remain in [PROJECT-DIRECTIVES.md](PROJECT-DIRECTIVES.md).

## Verified repository heads at closeout

| Repository | Branch | HEAD | Synced with origin |
|---|---|---|---|
| `romy-prime/romy` (`~/src/romy`) | `main` | `f0a51bd0ba129d10fb49ccc2a6ff0e920c9f5ca4` | Yes |
| `romy-prime/-romy-workbench` (`~/src/romy-workbench`) | `feature/connector-api-foundation` | `f0a51bd0ba129d10fb49ccc2a6ff0e920c9f5ca4` | Yes |
| `romy-prime/romycore` (`~/src/romycore`) | `main` | `3d1dc7f` | Yes |
| `romy-prime/romy-docs` (`~/src/romy-docs`) | `main` | `d9f4eb1` (before this closeout commit) | Pending push (or see commit below) |

## Work completed & validated

### 1. `sci-ml/romy-llama-cpp-9999` live 3-tier ZN2 validation
- Confirmed `/usr/bin/llama-server` (`1.1.1-dev`, build 13186, commit `d3178706c`) installed cleanly with
  isolated backends under `/usr/lib64/llama.cpp/`: `libggml-cpu.so`, `libggml-cuda.so`, `libggml-hip.so`,
  and `libggml-vulkan.so`.
- `llama-server --list-devices` verified all devices: `CUDA0` (RTX 4060, 7856 MiB), `ROCm0` (Ryzen 9 9950X iGPU),
  `Vulkan0` (RTX 4060), and `Vulkan1` (Ryzen 9 9950X iGPU).
- Added `h3x` to `video`, `render`, and `portage` groups on ZN2 (takes effect after this reboot).
- **Live SSE streaming PASS across all 3 compute tiers under `romy.service` (`romycore`, UID 996):**
  - `llama-cuda` (`:8080`, `CUDA0` RTX 4060): **PASS**
  - `llama-igpu` (`:8081`, `Vulkan1` Ryzen 9 9950X iGPU): **PASS**
  - `llama-cpu` (`:8082`, Zen 5 AVX-512 CPU, `-ngl 0 --device none`): **PASS**
- **ZN2 hardware note:** `ROCm0` on the 2-CU `gfx1036` iGPU loaded the model (`GET /health` ready) but produced NaN
  logits on forward pass (`llama-sampler.cpp:1218: Assertion 'found' failed`). `Vulkan1` on the same iGPU ran
  cleanly (matching ZN2's `:11435` Ollama Vulkan slot).
- Note: `llama-cuda`, `llama-igpu`, and `llama-cpu` are registered with `auto_start: false` (so after reboot
  only the 3 auto-start Ollama slots start automatically unless started via `romyctl runtime start` or Manager).

### 2. Manage-only import workflow, verifiable ownership ledger & backend compute/pipeline tags (`46c181b`)
- Added persistent ownership ledger & mechanical verification (`internal/ownership/ledger.go`, `verify.go`,
  `internal/app/ownership.go`, `ownership-ledger.json` in Core state dir).
- Implemented Manage-only local model import (`POST /api/v1/manage/imports/preview`, `POST /api/v1/manage/imports`,
  `POST /api/v1/manage/imports/{id}/remove-source`, `POST/DELETE /api/v1/manage/imports/decline`), keeping
  Romy-Face strictly free of import/cleanup actions (`TestRomyFaceNeverExposesManageImportOrCleanupActions`).
- Added additive Core-computed compute & pipeline display tags (`internal/app/backend_tags.go`: e.g.
  `[CUDA · Chat/Code/Text]`, `[Vulkan · Chat/Code/Text]`, `[CPU · Chat/Code/Text]`, `[CUDA · Image]`) and
  expanded `execution_target` to accept `cuda`, `rocm`, `vulkan`.
- **Live ZN2 validation PASS (`sci-ml/romy-9999` emerged at `46c181b`):**
  - Attested all 3 managed Ollama slots (`ollama-local`, `ollama-legacy-11435`, `ollama-legacy-11436`), leaving
    external `ollama-test-11437` untouched (`unowned`).
  - Staged `qwen2.5-0.5b-instruct-q4_k_m.gguf` (468.6 MiB) in `/srv/aistor/import-test/`, ran read-only preview
    (GGUF v3, 291 tensors, `qwen2`, `Q4_K_M`, ctx 32768), ran approved copy+SHA-256+format verification into
    `/srv/models/providers/llama.cpp/models/` (`imp-8abf85df32df33a2626916fe` → `verified_retained`,
    `own-22ae077b455470915d8ec1f6`), and live-verified separate post-verification removal of the staged original
    (`verified_source_removed`, `romyctl ownership verify` → `Verified: 5, Failed: 0, Legacy unattested: 0`).

### 3. Romy-Face Studio UX, SQLite chat sessions & `romy-manager` desktop icon (`afcb3eb`, `romycore` `3d1dc7f`)
- Tuned `chat.general` / non-code text pipeline scoring to prefer general chat models over code-specialized models.
- Added SQLite-backed saved chat sessions in Core (`internal/sessions/store.go`, `internal/httpapi/sessions.go`,
  `sessions.db` via system `libsqlite3`, WAL mode).
- Added safe DOM-only Markdown rendering with syntax-highlighted fenced code blocks + Copy buttons
  (`web/src/markdown.js`) and Saved Sessions list in **Romy-Face** Studio.
- Added `romy-manager.svg` icon, `romy-manager.qrc`, and `romy-manager.desktop` (`desktop-file-validate` = 0 hints).
- Updated `romycore/sci-ml/romy/romy-9999.ebuild` (`3d1dc7f`, `pkgcheck scan` = 0 findings) with `dev-db/sqlite:3`
  in `RDEPEND` and `xdg` desktop/icon cache updates.

### 4. Core Hardware-Fit / Coach Advisor, Gated Sources Catalog & Full `romy-manager` UI Rewrite (`f0a51bd`)
- Enriched Linux hardware discovery (`internal/hardware/vram.go`) with read-only GPU VRAM total/free detection
  (`nvidia-smi` + AMD DRM sysfs).
- Registered `coach.advise` capability (`internal/capabilities/registry.go`) and implemented `internal/advisor/`:
  - Universal hardware profiling (`CUDA`, `ROCm`, `Vulkan`, `iGPU`, and first-class `CPU-only`) + safe context-window
    estimation (`2k`–`32k`) from weights + KV-cache headroom.
  - Hardware-gated Sources Catalog (`GET /api/v1/advisor/catalog`) across Coach, Chat, Code, Image/ComfyUI,
    Embeddings, Speech, and Runtimes/Tools: compatible items are `selectable: true`; incompatible items remain
    visible with `selectable: false` and explicit plain-English hardware/runtime reasons.
  - Live workload-aware Coach routing (`POST /api/v1/advisor/recommend`) and Installed Model × Pipeline possibility
    matrix (`GET /api/v1/advisor/matrix`) strictly over Romy-managed pipes (zero external probing).
- Rewrote Qt 6 `romy-manager` (`manager/src/main_window.*`, `home_page.*`, `pipelines_page.*`, `catalog_page.*`)
  with a modern dark-slate theme matching Romy-Face, left sidebar navigation (`Home & Coach`, `Pipelines &
  Possibilities`, `Sources & Catalog`, `Imports & Ownership`, `Storage`, `Advanced`), **Open Romy-Face ↗** button,
  and collapsible Core connection drawer.
- **Automated validation PASS:** `go test -count=1 -race ./...` (all 22 packages), `go vet ./...`, OpenAPI YAML
  parse (63 paths), `node --check web/src/*.js`, Qt 6 `manager/` Ninja build (19/19) + `ctest` (1/1).
- **Live ZN2 emerge/UI test of `f0a51bd`: PENDING (exact resume point below).**

## Exact resume steps after reboot

1. **Sync `romycore` overlay and emerge `sci-ml/romy` (`f0a51bd`) on ZN2:**
   ```sh
   sudo emerge --sync romycore
   sudo emerge -1av sci-ml/romy
   sudo systemctl daemon-reload
   sudo systemctl restart romy.service
   ```
2. **Verify new Core advisor endpoints & GPU group membership for `h3x`:**
   ```sh
   groups
   llama-server --list-devices
   curl -s http://127.0.0.1:8092/api/v1/advisor/setup | head -c 400
   ```
3. **Live UI smoke-test on ZN2:**
   - Launch **Romy Manager** from the desktop application menu (confirm icon + menu entry work) or run `romy-manager`.
   - Verify **Home & Coach** (detected hardware pipes, starter Coach picker, live workloads, **Ask Coach**),
     **Pipelines & Possibilities**, and **Sources & Catalog** (confirm incompatible items like 70B / FLUX.1-dev are
     visible but greyed out and unselectable with clear reasons).
   - Open **Romy-Face** (`http://127.0.0.1:8092/`) and verify Markdown/code copy + SQLite Saved Sessions.
4. **Next planned work (Phase 4):**
   - Context-window sizing controls (`--ctx-size` / `num_ctx`) with Coach memory-fit guidance.
   - Independent Knowledge Library service + `romy-know` / `romy-think` client integration.
   - Any polish/feedback spotted while testing the rewritten `romy-manager` UI.

## Resume instruction
Re-read `PROJECT-DIRECTIVES.md` and this closeout note, confirm current `git rev-parse --short HEAD` across
`~/src/{romy,romy-workbench,romycore,romy-docs}`, and resume at step 1 above. Antigravity conversation ID for
this session: `839211b3-a2df-4355-8e2b-f9966df0de37`.
