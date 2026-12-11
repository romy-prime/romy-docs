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

---

## Late-night continuation closeout — 2026-12-11 (02:24 EST)

Antigravity conversation ID for this continuation: `4bbe3f6d-8b62-4079-824f-e7857ae9d8d8`.

### Verified repository heads at closeout

| Repository | Branch | HEAD | Synced with origin |
|---|---|---|---|
| `romy-prime/romy` (`~/src/romy`) | `main` | `63c0ed09d618c8276d1d49c06137b22b3c5c0e93` | Yes |
| `romy-prime/-romy-workbench` (`~/src/romy-workbench`) | `feature/connector-api-foundation` | `63c0ed09d618c8276d1d49c06137b22b3c5c0e93` | Yes |
| `romy-prime/romycore` (`~/src/romycore`) | `main` | `3d1dc7f71cd7d9db04f1f9e51c482722b987f68f` | Yes |
| `romy-prime/romy-docs` (`~/src/romy-docs`) | `main` | Updated in this closeout commit | Yes |

### Completed & validated in this continuation

1. **Live ZN2 post-reboot verification of `f0a51bd` (PASS):**
   - Emerged `sci-ml/romy` (`f0a51bd`) with `romy-manager.desktop` and `romy-manager.svg` installed.
   - Verified `h3x` groups (`wheel video render portage romy`), `llama-server --list-devices` (`CUDA0`, `ROCm0`, `Vulkan0`, `Vulkan1`), and live Core endpoints (`/api/v1/advisor/setup`, `/catalog`, `/matrix`, `/recommend`, `/api/v1/sessions`).
2. **Unified single-root storage & 4-step Coach Setup Wizard (`46861ce`, `93684d4`, `63c0ed0`):**
   - **Owner UX clarification implemented:** Users should not manually assign a Coach model or wire compute pipes; instead a step-by-step Coach Setup Wizard lets the user pick **one top-level storage root** (e.g., on a dedicated fast SSD off the OS root disk) so `<root>/models/` (shared `flock-directory-v1`-locked store across all pipes), `<root>/contexts/`, `<root>/comfyui/`, `<root>/runtimes/`, and `<root>/workspace/` live together, and clearly separates **Your Choices** from **Handled Automatically**.
   - Added Core endpoints `POST /api/v1/advisor/setup/preview` (read-only, with pre-flight storage writability checks) and `POST /api/v1/advisor/setup/apply` (`approved: true`, automatic Coach assignment including post-pull auto-assign via `InstallModelAndAssign`, and re-pointing existing managed Ollama pipes' `OLLAMA_MODELS` when changing to a new unified root).
   - Fixed wizard duplicate-pipe detection (`ComputeBackendDisplayTags` matching for legacy `execution_target: "unverified"` slots, plus `OLLAMA_VULKAN=1` and `OLLAMA_LLM_LIBRARY=cpu*` recognition).
   - Built 4-step Qt 6 `SetupWizardDialog` (`manager/src/setup_wizard.*`), streamlined `HomePage`, and fixed Qt `&&` mnemonic escaping across `manager/src/`.
   - **Automated validation PASS (`63c0ed0`):** `go test -count=1 -race ./...` (all 22 packages), `go vet ./...`, OpenAPI YAML parse (65 paths), `git diff --check`, and Qt 6 `manager/` Ninja build + `ctest` (1/1).

### Live ZN2 host state at closeout (important for tomorrow)

- The owner cleared/retired `/srv/models` and mounted two fresh dedicated AI drives under `/home`:
  - `/home/ai_ssd` (`/dev/nvme0n1p1`, `btrfs`, `compress=zstd:3,ssd,discard=async`)
  - `/home/ai_hdd` (`/dev/sda3`, `xfs`)
- `63c0ed0` has **not** yet been emerged on ZN2; ZN2 currently still has the `93684d4` binary and old `/usr/lib/systemd/system/romy.service` (which had hardcoded `ReadWritePaths=/etc/romycore /srv/models /srv/kb /srv/aistor` and `ProtectHome=true`).
- Consequently, `romy.service` is currently stopped/crash-looping (`status=226/NAMESPACE` on missing `/srv/models`), and `/etc/systemd/system/romy.service.d/storage.conf` still contains the partial test drop-in from `02:11`.

### First priority to resolve tomorrow (owner directive — reproducibility & portability)

- **Do NOT rely on per-machine hardcoded paths or manual systemd drop-ins (`ReadWritePaths=/home/ai_ssd ...`)!**
- The owner rightly pointed out that Romy is meant to be **reproducible and usable on other machines**: a user choosing *any* valid storage folder in the Setup Wizard (whether under `/home/...`, `/mnt/...`, `/srv/...`, or XDG home) must not hit `ProtectHome=true` / `ProtectSystem=strict` `ReadWritePaths=` failures or have to hand-edit systemd drop-ins per machine.
- **Start tomorrow by resolving the portable `romy.service` / runtime-mode storage-access architecture first** (e.g., removing machine-specific `/srv/*` paths from `romy.service` completely, deciding the right systemd/user-service permission model so user-selected storage roots work out-of-the-box on any Gentoo/Linux machine without manual drop-in edits, and also addressing any remaining "backwards to one root path" UX feedback from the owner), then emerge and live-validate the wizard end-to-end on ZN2.
