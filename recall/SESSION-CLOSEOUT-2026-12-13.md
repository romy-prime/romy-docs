# Romy Session Closeout — 2026-12-13

**Date:** 2026-12-13 (00:08 EST)  
**Host:** `ZN2` — Gentoo Linux, AMD Ryzen 9 9950X (16c/32t: **CCD0** = `0-7,16-23` L3#0, **CCD1** = `8-15,24-31` L3#1), 60 GiB RAM, NVIDIA RTX 4060 8 GB CUDA + AMD Radeon iGPU Vulkan  
**Repositories:**
- `/home/h3x/src/romy` → **`6e99203`** (`origin/main` + `workbench/feature/connector-api-foundation`)
- `/home/h3x/src/romycore` → **`3f1d229`** (`origin/main`)
- `/home/h3x/src/romy-docs` → updated with this closeout (`origin/main`)
- `/home/h3x/src/romycore-dub-studio` → local standalone checkpoint (13/13 tests passing, paused cleanly while Romy-Face coding workspace & model orchestration were built)

---

## 1. Shipped & Verified This Session (`e728b12` → `6e99203`)

1. **Chat-First `💻 Code & Canvas` Workspace in Romy-Face + Native VS Code Extension (`0c499b1`):**
   - Full-width browser design & coding chat locked cleanly inside `100vh` (no outer scroll) with collapsible on-demand drawers (**`📁 Project & Git`** on left, **`📄 Shared Canvas`** synced live with Monaco & VS Code on right, **`$_ Cmd`** toggle in header).
   - Path-jailed workspace manager, Git/GitHub operations, `workspace_approve_risky` approval cards (`internal/coder/`), and user-space **`romy-code-agent`** (`cmd/romy-code-agent/`, port `127.0.0.1:8097` for `h3x` file writes + SSH/GitHub push/pull).
   - Native VS Code / VSCodium extension (`extensions/romy-vscode/romy-vscode-0.1.0.vsix`) synced live to Romy-Core Canvas, chat, model selector, and approval queue.
   - Wired Romy's built-in **`text.proofread` / `GRMR-V3`** typo cleanup flow automatically into `CoderChat` + added **`✨ Polish`** prompt-clarifier button (with `↩` undo) right above `Send` in both Romy-Face and VS Code (`POST /api/v1/coder/rewrite-prompt`).
2. **WireGuard `Connections` Tab One-Click Connect / Reconnect (`0c499b1`):**
   - Added `connect-all.req` and `connect-romy-wgN.req` handling to `romy-provision wg-sync` (`internal/provision/wireguard.go`), `POST /api/v1/network/wireguard/connect`, and **`⚡ Connect All` / `⚡ Connect` / `↻ Reconnect`** buttons in Romy-Face's **Connections** tab (eliminating the need to delete/re-add `.conf` files).
3. **Romy Manager `Models & Tools` Resizable Vertical Splitter & New Model Tiers (`3bfc3a4`):**
   - Replaced fixed `170px` Ollama Library table height with a collapsible vertical `QSplitter` in `manager/src/catalog_page.cpp`.
   - Added `rnj-1`, `deepcoder`, `devstral`, and `qwen3-coder` classification into `internal/app/coder.go`.
4. **Gentoo Live Ebuild `sci-ml/romy-9999` Updated (`3f1d229` in `romycore`):**
   - Builds and installs `romy-code-agent` alongside `romy-core`, `romyctl`, `romy-live-dub`, `romy-store-migrate`, and `romy-provision`; `Manifest` refreshed.
5. **Fixed Two Major Romy-Core Inference Bugs + Added Reusable Coding Benchmark Suite (`58e65d5`, `6e99203`):**
   - **Ollama `message.thinking` fallback + optional `think` flag** (`internal/connectors/translations.go`, `stream_adapters.go`, `chat_test.go`): reasoning models (`qwen3`, `deepcoder`, `deepseek-r1`, `gemma4`, `qwen3.8`) no longer fail with `HTTP 502: chat response message content is required`.
   - **Raised heavy CPU chat timeouts to 6–7 minutes** (`adapters.go`, `server.go`, `httpapi/coder.go`) so 24B–32B CPU models finish multi-file code cleanly without cutting off at `120s`.
   - Added `tools/bench-coder/bench_coder_stack.py` (executed Python unit tests + tool discipline + 3-strategy Orchestration Shootout) and `tools/bench-coder/bank_to_kb.py`.
   - **Banked Pre-CCD1-Pin Baseline into `romy-know`**: Topic **`romy-self-knowledge`** (`Romy Self-Knowledge & ZN2 Benchmarks`), Document ID **`kdoc-cd9f6aef69a97f0d`**.

---

## 2. Empirical Benchmark Results on ZN2 (Pre-CCD1-Pin Baseline)

### Orchestration Shootout (6-Test Dependency Graph Planner)
- **Strategy A — Direct Raw NL → Best 8 GB CUDA (`mathstral:latest`):** `1/6` in `11.0s`
- **Strategy B — Direct Raw NL → Best Heavy CPU (`devstral:latest`):** `4/6` in `249.0s`
- **Strategy C — Romy Multi-Pipe (`✨ Polish` → CUDA Spec Checklist → Heavy CPU `devstral`):** **`6/6` (100% first try!) in `141.0s`** — **108 seconds faster AND +33% higher accuracy** than running raw `devstral` alone.

### Top Models vs. Cull Candidates
- **Keep (Top Heavy CPU Coders):**
  - `#1` `devstral:latest` — **93/100** (`6/6`, `4/5`, `25/25`, `130.2s`)
  - `#2` `devstral-small-2:latest` — **93/100** (`6/6`, `4/5`, `25/25`, `161.6s`, vision + 384k ctx)
  - `#3` `qwen3.8:latest` — **93/100** (`6/6`, `4/5`, `25/25`, `300.6s`, vision + tools)
  - `#4` `qwen2.5-coder:32b` — **86/100** (`5/6`, `4/5`, `25/25`, `166.8s`)
  - `#5` `qwen2.5:14b` — **79/100** (`5/6`, `3/5`, `25/25`, `48.5s`)
- **Keep (Fast 8 GB CUDA Helpers):**
  - `mathstral:latest` — **59/100** (`20.2s`, proven CUDA Spec Planner)
  - `gemma4:latest` — **53/100** (`4/5` Bug Fix in `10.8s`, `25/25` tools)
  - `GRMR-V3` (`text.proofread`) & `nomic-embed-text`
- **Cull Candidates (~40+ GiB):**
  - `rnj-1:latest` (0/100 — Ollama `GGML_ASSERT(hparams.is_swa_any())` crash), `deepcoder:latest` (25/100, 448s CoT stall), `deepseek-v2:latest` (52/100), `deepseek-r1:latest` (46/100), `deepseek-coder:latest` (34/100), `dolphincoder:latest` (45/100), `codellama:latest`, and optionally `qwen3:latest` / `qwen2.5-coder:7b`.

---

## 3. Immediate Next Steps on Resume (Post-Reboot)

1. **Verify CCD1 Pin (`AllowedCPUs=8-15,24-31`, `Nice=-5`) & Run Post-Pin Comparison Benchmark:**
   - Re-run `python3 /home/h3x/src/romy/tools/bench-coder/bench_coder_stack.py` against the culled winning lineup (`devstral`, `devstral-small-2`, `qwen3.8`, `qwen2.5-coder:32b`, `qwen2.5:14b`, `mathstral`, `gemma4`) and bank via `bank_to_kb.py --label "Post-CCD1-Pin"`.
   - Compare CCD1-pinned timings + desktop smoothness directly against `kdoc-cd9f6aef69a97f0d`; revert `/etc/systemd/system/romy.service.d/ccd1-pin.conf` if there is any unacceptable performance loss.
2. **Romy Manager UX Overhaul (Owner Feedback from Culling Session):**
   - `Advanced → Models & Jobs → Installed models` currently feels clunky and lacks search/filtering, forcing one-by-one hunting across repeated backend rows.
   - Fix: Add instant search/filter bar, deduplicate shared-store models (show store + consumer pipes cleanly instead of repeating every model 3×), add multi-select bulk remove, and streamline overall Romy Manager integration so it feels cohesive and lightweight without engulfing every page.
3. **Wire Proven 3-Stage Multi-Pipe Orchestration + `KB Focus` RAG Recall into `💻 Code & Canvas` & VS Code:**
   - Add an optional **Multi-Pipe Architect Mode** in `CoderChat` (`✨ Polish` → CUDA Spec Checklist → Heavy CPU Coder → Executed Test Self-Heal Gate).
   - Wire `KB Focus` (`romy-know`) RAG recall directly into `CoderChat` + VS Code so Coach and coding models share all Knowledge Bases (including `romy-self-knowledge` and upcoming powerhouse Docs Knowledge Bases), plus `romy-learn` self-learning topic creation.
4. **Standalone Dubbing Studio (`/home/h3x/src/romycore-dub-studio`):**
   - Return to refining actor/lip-sync/sign passes once the Romy Manager cleanup & coding stack are dialed in.
