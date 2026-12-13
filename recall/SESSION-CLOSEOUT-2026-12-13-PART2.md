# Romy Session Closeout — 2026-12-13 (Part 2)

**Date:** 2026-12-13 (17:23 EST)  
**Host:** `ZN2` — Gentoo Linux, AMD Ryzen 9 9950X (16c/32t: **CCD0** = `0-7,16-23` L3#0 desktop-isolated, **CCD1** = `8-15` physical cores pinned for `romy.service`), 60 GiB DDR5, NVIDIA RTX 4060 8 GB CUDA + AMD Radeon 2-CU iGPU Vulkan (2.0 GiB UMA / 30.1 GiB GTT)  
**Repositories:**
- `/home/h3x/src/romy` → **`e18aade`** (clean tree, synced to both `origin/main` and `workbench/feature/connector-api-foundation`)
- `/home/h3x/src/romycore` → **`3f1d229`** (`origin/main`, live `sci-ml/romy-9999.ebuild`)
- `/home/h3x/src/romy-docs` → updated with this closeout (`origin/main`)
- `/home/h3x/src/romycore-dub-studio` → local standalone checkpoint (13/13 tests passing; queued next after Architect Mode retest)

---

## 1. Completed & Verified Live on ZN2

### A. CCD1 Pin Tuning, 3-Round Benchmarks & OS Kernel Tuning
- **Systemd CCD1 Pin (`/etc/systemd/system/romy.service.d/ccd1-pin.conf`):**
  - Evolved from `AllowedCPUs=8-15,24-31` (with SMT) → **`AllowedCPUs=8-15`, `Nice=-5`** (CCD1 physical cores only, zero SMT AVX-512 contention, CCD0 + L3#0 100% isolated for desktop/audio/gaming).
  - All 3 benchmark rounds banked into `romy-know` topic **`romy-self-knowledge`**:
    - Pre-pin baseline (`0-31`): `kdoc-cd9f6aef69a97f0d`
    - Post-pin with SMT (`8-15,24-31`): `kdoc-b78ff09c78142c88`
    - Post-pin physical CCD1 (`8-15`, clean VRAM): `kdoc-e33643928c850ebb` (`devstral:latest` 93/100 in `135.8s`, `devstral-small-2` 93/100 in `193.1s` [-42.4% vs SMT], `qwen2.5-coder:32b` 86/100 in `186.2s` [-19.5%], `qwen2.5:14b` 79/100 in `49.7s`).
- **ZN2 Core OS & Storage Tuning (live & persistent):**
  - `/etc/sysctl.d/99-romy-ai.conf`: `vm.swappiness=1`, `vm.vfs_cache_pressure=50`, `vm.page-cluster=0`, `vm.dirty_background_bytes=268435456`, `vm.dirty_bytes=1073741824`, `vm.min_free_kbytes=262144`, `vm.max_map_count=1048576`, `vm.compaction_proactiveness=5` (drained HDD swap `/dev/sda2` from `1.5 GiB` → `0B`).
  - `/etc/systemd/system/nvidia-persist.service`: enabled & active (`nvidia-smi -pm 1`).
  - `/home/ai_ssd/models`, `providers`, `ollama/models/blobs`: `chattr +C` (NoCoW + no compression on Btrfs NVMe, keeping `compress=zstd:3` on Knowledge Base/contexts).

### B. Romy Manager UX Overhaul + Warm Personality (`4e5888d`, `be2abc7`, `cfdb152`)
- 2-tab `Models & Jobs` (`Installed Models` + `Download Jobs`), instant multi-token search + pipe filter, shared-store deduplication (`Group shared stores`), numeric Size sorting, persistent cross-filter checkboxes + sequential bulk remove, compact `Pull Model…` dialog, and Coach Review multi-select bulk trim. Verified live (reclaimed `14.0 GiB` across `rnj-1:latest`, `qwen3:latest`, `qwen2.5-coder:7b`).
- Unified sleek 6px collapsible `QSplitter`s across all stacked Romy Manager pages (`home_page`, `pipelines_page`, `memory_page`, `imports_page`, `catalog_page`, `runtime_page`, `main_window`).
- Updated Romy's user-facing system prompts (`chat.general`, `code.assist`, `Romy Code`, `Coach`) for a warm, inviting, grounded, personable tone without interrupting technical work.

### C. Fail-Closed WireGuard Pool Enforcement Across All of `romy-core` (`a11dacf`)
- Added `internal/webacquire/wg_pool_proxy.go` (+ unit tests): dynamic fail-closed `WGPoolRouter` + embedded loopback-only HTTP/HTTPS `CONNECT` forward proxy (`127.0.0.1:<ephemeral>`, live verified on ZN2 across all 6 routes `romy-wg0..romy-wg5`).
- Loopback & private LAN (`127.0.0.1`, RFC1918) stay direct; all external IPs & domain names resolve DNS strictly inside the WireGuard tunnel and fail closed if all tunnels drop.
- Wired every Go outbound HTTP client (`SearchCatalog`, Ollama manifest lookup, HuggingFace/GitHub model downloads, Web Crawler default route, Speech/Lip-Sync ONNX downloads, Cinema posters, Real-ESRGAN downloads) and every child process (`RuntimeManager` Ollama pulls/ComfyUI, `git clone`, `pip install`, `yt-dlp` `--proxy` + env, remote `ffmpeg`, Python workers) through the WG pool proxy.

### D. Streaming `CoderChat`, `⏹ Stop`, Full-Width UI & Affinity-Aware `num_thread` (`396b2a2` → `11b1721`)
- Added Multi-Pipe Architect Mode + `KB Focus` RAG recall + `save_knowledge` tool + `romy-learn` topic creation (`396b2a2`), fixed `[object HTMLDivElement]` Markdown rendering (`eb70dc2`), added live SSE `POST /api/v1/coder/chat/stream` with zero wall-clock cutoff and red **`⏹ Stop`** button (`957b716`), and removed narrow `960px`/`980px` side margins in Chat and Code & Canvas (`b6f8e9f`).
- Fixed 2× `llama-server` thread oversubscription (`11b1721`): `internal/connectors/native/affinity_threads.go` reads `/proc/self/status` `Cpus_allowed_list` + sysfs topology to inject `options.num_thread = 8` on CCD1 `8-15`. Verified live on ZN2: `llama-server` jumped from **493% CPU (16 threads thrashing on 8 cores)** to **766% / 800% CPU (`-t 8`, 96% core saturation)**.

### E. Confirmed-Scope Connectors, LoRA/Speculative Support & Hardware-Adaptive Routing (`2f18085`)
- **Confirmed-Scope Connectors (`docs/ai-ecosystem-api-scope.md` I5 & I6):** Added embedded profiles `vllm.json` & `sglang.json`, native adapters (`openai_server_adapters.go`), and managed process supervision (`internal/runtimes/manager.go`) strictly following `docs/connector-api-foundation.md` ownership boundaries.
- **`llama.cpp` Speculative Decoding & Runtime Multi-LoRA Hot-Swap:** Added `-md`/`--model-draft` & `--lora`/`--lora-scaled` validation in `runtimes/manager.go`, `LlamaCPP.ListLoRAs`/`ApplyLoRAs` (`llamacpp_lora.go`), ownership-enforced service methods, and `GET/POST /api/v1/connectors/{id}/loras`.
- **Universal Hardware-Adaptive Pipe Routing (Works on 6 GB–24 GB+ / iGPU / CPU-Only):**
  - `computePipeBonus()` & `pickPromptHelperTarget()` route `≤ 3B` helpers to Vulkan iGPU first (measured **10–23 tok/s**, 0 MB dGPU VRAM, 0% CPU), keep 7B–14B on CUDA when VRAM ≥ 5 GiB, and only promote 24B–32B onto CUDA when detected GPU VRAM ≥ 20 GiB.
  - Enforced true CPU pipe isolation (`CUDA_VISIBLE_DEVICES="-1"` / `ROCR_VISIBLE_DEVICES="-1"` in `wizard.go` + `runtimes/manager.go`, plus `options.num_gpu: 0` on CPU-tagged Ollama requests in `317f2da`).

---

## 2. Empirical 3-Pipe Speed Measurements on ZN2 (4k ctx, `-t 8`, 64 tokens)

| Pipe | Model | GPU Offload | Prefill | Decode | Wall | Best Role |
|---|---|---:|---:|---:|---:|---|
| **iGPU Vulkan (`:11435`)** | `llama3.2:1b` (1.2G) | 100% (1.4G) | 108.0 t/s | **22.62 t/s** | 5.7s | Polish / Auto-Clean / Router / Embeddings |
| **iGPU Vulkan (`:11435`)** | `qwen2.5:3b` (1.8G) | 100% (2.0G) | 49.6 t/s | **10.15 t/s** | 9.6s | Lightweight helpers (0 MB dGPU, 0% CPU) |
| **iGPU Vulkan (`:11435`)** | `mathstral:latest` (3.8G) | 100% (4.4G) | 21.0 t/s | 6.20 t/s | 15.8s | Compute-starved on 2 CUs |
| **iGPU Vulkan (`:11435`)** | `qwen2.5:14b` (8.4G) | 100% (8.8G) | 11.0 t/s | 2.16 t/s | 44.3s | Too slow on 2-CU iGPU |
| **CUDA 8G (`:11434`)** | `gemma4:latest` (6.1G) | 100% | 629.7 t/s | **124.35 t/s** | 3.4s | Fast Blueprint / Audit / Vision / Chat |
| **CUDA 8G (`:11434`)** | `mathstral:latest` (3.8G) | 100% (4.1G) | 1663.3 t/s | **58.29 t/s** | 2.5s | Fast Math / Reasoning |
| **CUDA 8G (`:11434`)** | `qwen2.5:14b` (8.4G hyb) | 71.2% (6.4G) | 344.9 t/s | **15.48 t/s** | 7.0s | Fast hybrid 14B |
| **CUDA 8G (`:11434`)** | `devstral:latest` (13.3G hyb) | 44.6% (6.2G) | 393.0 t/s | **6.20 t/s** | 16.7s | +59% faster than pure CPU (when CUDA free) |
| **CPU (`:11436`, pure CPU)** | `devstral:latest` (13.3G) | 0% | 240.7 t/s | **3.91 t/s** | 38.2s *(128t)* | Clean zero-VRAM heavy pipe |

---

## 3. Latest Commits Implemented & Unit-Tested (`317f2da`, `e18aade` — Pending `emerge` Tomorrow)

1. **Colored-Dot Live Task Checklist + Hold-Until-Persisted Output UI (`317f2da`):**
   - `web/src/coder.js` + `web/styles.css`: live activity card with 🔵 pulsing blue (running + live elapsed clock & tok/s), 🟢 green (pass), 🟠 orange (audit issue / self-heal / inconclusive / paused), 🔴 red (fail) dots, 1-line synopsis per stage, optional **`👁 Peek live`** drawer, and **`⏹ Stop`** button. Holds final Markdown/code rendering until persisted to disk (`done`), then displays the single clean audited answer cleanly.
2. **Architect Mode `gemma4` `think=false` + Anti-Rubber-Stamp `R1..Rn` Audit Fix (`317f2da`, `e18aade`):**
   - Promoted `gemma4` → `qwen2.5:14b` → `qwen2.5-coder` → `qwen3` → `llama3.1` ahead of math-only `mathstral`.
   - Caught live smoking gun on `gemma4:latest`: with default `think=true`, `gemma4` burned its entire 700-token audit budget inside `message.thinking` (`content_len=0`), causing `parseAuditDefects("")` to falsely report green `PASS`! Verified directly on `:11434`: `think=false` cut latency `4.47s → 2.23s` and moved 100% of output (`1133 chars`) into `message.content`.
   - Fixed in `e18aade`: passes `Think: false` on `architect_polish`, `architect_spec`, and `architect_audit`; hardens `parseAuditDefects()` to strip Markdown bolding, block rubber-stamp `PASS` whenever any `R1..Rn` line says `MISSING`/`BUG`, and mark empty/unstructured audit responses 🟠 `inconclusive` (never fake green `PASS`).
   - All Go tests (`go test -count=1 ./...`) and `node --check web/src/coder.js` pass.

---

## 4. Exact Resume Steps for Tomorrow

1. **Install `e18aade` and restart Romy Core:**
   ```bash
   sudo emerge -1 sci-ml/romy && sudo systemctl restart romy.service
   ```
2. **Re-run the Gentoo Portage CLI A/B Benchmark (Architect Mode ON vs. 30/100 Solo Baseline):**
   - Hard-refresh Romy-Face (`Ctrl+Shift+R`), click **Clear**, tick **🏗️ Architect Mode**, and run the exact Gentoo Portage CLI utility prompt (`package.use`, `accept_keywords`, `mask`, `unmask`, `package.env`).
   - Verify live:
     - Stage 1 Polish runs on `llama3.2:1b` [Vulkan iGPU].
     - Stage 2 Blueprint (`gemma4:latest` [CUDA] with `think=false`) finishes in ~5–10s.
     - Stage 3 Heavy Coder (`devstral:latest` [CPU], `num_gpu=0`, `-t 8`) synthesizes with zero VRAM theft.
     - Stage 4 `R1..Rn` Audit (`gemma4:latest` [CUDA], `think=false`) catches any missing requirements or bugs and triggers **Stage 4b Self-Heal** (🟠 → 🟢), displaying the final audited answer cleanly once persisted to disk.
   - *(Optional bonus experiment if desired: compare `qwen3-coder:latest` [30.5B MoE] or `qwen2.5-coder:32b` on Stage 3 vs. `devstral:latest` on the same Gentoo prompt!)*
3. **Next Roadmap Item (#4):** Resume standalone **Dubbing Studio (`/home/h3x/src/romycore-dub-studio`)** actor/lip-sync/sign passes once the Architect Mode retest passes our quality bar.
