# Romy Session Closeout — 2026-12-11 (Part 3)

**Date:** 2026-12-11 (late evening)  
**Host:** `ZN2` (Gentoo Linux, AMD Ryzen 9 9950X, 64 GiB RAM, NVIDIA RTX 4060 8 GiB CUDA + AMD Radeon iGPU Vulkan, `/home/ai_ssd` + `/home/ai_hdd`, 4 GiB `/run/romycore/working-memory` tmpfs)  
**Repository:** `/home/h3x/src/romy` (`main` pushed to `origin/main` and `workbench/feature/connector-api-foundation`)

---

## Summary of Major Milestones Shipped Today (Part 2 → Part 3)

1. **5-Layer Memory, Context & Knowledge Engine + Hardware-Gated Catalog & Coach Review (`96fb3b7`, `810494f`, `473f8e4`)**
   - `romy-think` (active recall), `romy-learn` (idle consolidation + curation queue), `romy-know` (immutable versioned SQLite FTS5 Topic Knowledge Bases), modality-preserving visual memory (WebP + original).
   - Pre-download hardware gating on Ollama Library search, Download Cancel support, Coach Model Store Review & Trim Advisor (`POST /api/v1/advisor/review`), Manager `PATCH` fix & extended timeouts.

2. **Retrieval Quality v2 & Coach Benchmark Promotion (`3618e92`, `2bd5618`)**
   - Live ZN2 benchmark proved **`qwen2.5:3b`** (`22/23`, `517ms`, `1.80 GiB` on CUDA) is the best Coach model; promoted as default recommended Coach in Core and live on ZN2.

3. **Romy-Face Control Center Refresh, Polite Web Absorption & Encrypted Credential Vault (`73a5511`, `8dc53c6`, `7f8ed3b`, `2794679`, `d1a1bb8`, `2ac3e3e`, `8492a5a`, `630df27`, `7de87cd`)**
   - **Top Utilities Bar** across Romy-Face: **`✦ Chat`** | **`◈ Knowledge Bases`** | **`☍ Connections`** + synced **KB Focus** dropdown + sidebar **Conversations** filter.
   - **Encrypted Credential Vault (`internal/credentials`)**: AES-256-GCM (`0600`) at rest, zero secrets in `.conf`/logs/GET APIs.
   - **Strict Split-Tunnel-Always Host WireGuard Pool (`internal/webacquire`, `internal/provision`)**:
     - Pure-Go stdlib (zero external Go deps for clean Gentoo Portage `emerge`).
     - In-tunnel pure-Go `net.Resolver` DNS (never touches `/etc/resolv.conf`).
     - Isolated routing tables `51820+N` + `ip -4/-6 rule add from <wg_ip> lookup 51820+N` so ZN2 workstation stays **100% off hide.me** (`is_default_route: false`, default route stays `192.168.68.1 dev p4p1`).
     - Multi-file Drag-and-Drop hide.me `.conf` batch staging + `romy-provision wg-sync` + `romy-wg-sync.path` / `romy-wg-sync.service` systemd auto-activation (tears down old interfaces before overwriting).
     - Live on ZN2: **`auto-sync: ON`** with **6 active split-tunnel hide.me routes** (`romy-wg0`..`romy-wg5`: Toronto, Salt Lake, Montreal, Chicago, Atlanta, Amsterdam) + round-robin fail-closed `wg-pool:auto`.
   - **Polite Variable-Paced Web Absorption (`internal/webacquire/crawler.go`)**:
     - Honors `robots.txt` + `Crawl-delay`, honest UA (`RomyKnowledgeBot/1.0`), strict per-host concurrency = 1, randomized jittered delays, transparent per-URL audit log, clean Anubis/CAPTCHA gate detection (never bypassed), floating toasts & inline feedback.
     - Verified live on ZN2: absorbed all **17 pages of the official Python Tutorial** into `python` KB across all 6 WireGuard routes in 50s (`0` skipped).
   - **Knowledge Base Sub-Nav Bar (`#kb-subnav`)**:
     - `📚 Topics & Documents` | `🌐 Absorb from Web` | `✎ Drop Files / Add Note` (balanced full-width layouts, zero pill overflow).

4. **Universal "Vivid" Multi-Format Knowledge Intake, Archive Bundles & Vision Model 2nd Pass (`c6f9f42`, `9b6ee8d`, `341eef1`, `65c2e04`, `fff633a`, `9b0eecc`)**
   - **Supported Formats (`internal/intake`):**
     - **Reduced cleanly to Markdown:** `.md`, `.txt`, `.html`, `.docx`, `.doc` (`libreoffice`), `.odt`, `.rtf`, `.rst`, `.epub`, `.mobi`, `.azw3` (`pandoc`/`mutool`/pure-Go ZIP fallback), source code (`.c`, `.cpp`, `.h`, `.ino`, `.go`, `.py`, `.rs`, `.kicad_sch`, `.scad`, `.ebuild`, etc.).
     - **Preserved Vivid + Previews + Vision 2nd Pass:** Images (`.png`, `.jpg`, `.webp`, `.gif`, `.svg`, etc.), PDFs (`.pdf`: `pdftotext` + `pdfimages`/`pdftoppm` figures), and **3D `.stl` meshes** (pure-Go Binary/ASCII STL parser + 512×512 shaded 3D isometric PNG→WebP renderer!).
     - **Safe Archive Bundles (`internal/intake/archive.go`):** `.zip`, `.tar`, `.tar.gz`/`.tgz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`, `.7z` with zip-slip/symlink safety, junk filtering (`__MACOSX`, `~$*`, `.~lock.*`, `.git`, binary blobs), and **Tier 0 priority sorting** (datasheets, schematics, manuals, PDFs, STLs, READMEs unpacked BEFORE `FWLib`/`CMSIS`/`CORE` SDK boilerplate, cap 300 files).
   - **Vision Model 2nd Pass (`internal/app/intake.go`):**
     - Strictly prefers RTX 4060 CUDA (`:11434`) over AMD iGPU (`:11435`), serializes jobs cleanly via `visionMu`, downscales huge schematic PNGs to `1280×1280>` JPEG, and appends `## Visual Context (Vision 2nd Pass)` as immutable `v2` in `romy-know`.
   - **Chat Routing & Verbatim KB Table Recall Upgrade (`9b0eecc`):**
     - Vision-only models (`granite3.2-vision`, `llava`, etc.) deprioritized (`-45`) for plain text chat; tiny `<=3b` / assigned `coachModel` deprioritized (`-18` / `-12`) in favor of capable `7b`–`32b` chat models (`llama3.1:8b`, `gemma3n`, `qwen2.5:32b`).
     - **`chunker_version = "3"`**: collapses `pdftotext -layout` 40-space padding into compact `" | "` table separators, raises chunks to `1600` chars & excerpts to `1400` chars, boosts `_EN` over `_CN`, adds 1-edit fuzzy typo repair on domain synonyms (`"opinout"` → `"pinout"`), enforces per-document diversity, and preserves verbatim `TierKnowledge` tables in `<romy_context>` without letting the 3B enricher summarize away pin tables.

---

## Live State on ZN2
- **WireGuard Auto-Sync:** `romy-wg-sync.path` is installed and enabled in `/etc/systemd/system/`; `romy-wg0`..`romy-wg5` (6 split-tunnel hide.me routes) are UP; ZN2 workstation default route untouched (`192.168.68.1 dev p4p1`).
- **Live Knowledge Bases:** `self` (ROMY hardware specs), `python` (17 absorbed tutorial pages), `gentoo` (Gentoo AMD64 Handbook Markdown clips — source copies also at `/home/h3x/src/incoming`), `general` (ESP32-S3, Orange Pi Zero 2W, CH344 schematics + MSP3526 3.5" SPI display bundle with Vision 2nd-pass enriched `v2` docs).
- **Clean Repo:** All commits through `9b0eecc` pushed to both `origin/main` and `workbench/feature/connector-api-foundation`; `build/` remains untracked.

---

## Next Steps When Returning
1. **Re-emerge/restart `romy` on ZN2** to pick up `fff633a` + `9b0eecc` (`romy-know` will automatically re-chunk all existing docs to `chunker_version = 3` on startup!).
2. **Test the MSP3526 pinout & Gentoo USE-flag questions in ✦ Chat:**
   - Ask `"MSP3526 can you give me the pinout"` — verify Coach now routes to a strong chat model (`llama3.1:8b` / `gemma3n` / `qwen2.5:32b`, NOT `qwen2.5:3b` or `granite3.2-vision`), and returns the full intact 14-pin MSP3526 wiring table!
   - Check Gentoo handbook retrieval from `gentoo` KB (source Markdown files also accessible at `/home/h3x/src/incoming`) and tighten Coach typo normalization (`getnoo-kernel` → `gentoo-kernel`, not `noo-kernel`) + per-package `/etc/portage/package.use/` retrieval.
3. **Romy-Face Chat UX Polish:**
   - Throttled live Markdown rendering (~150ms interval) during SSE streaming so responses format cleanly as tokens arrive instead of clumping as raw text until completion.
   - Verify CUDA vs Vulkan latency (RTX 4060 CUDA should answer in a few seconds once `9b0eecc` avoids slow Vulkan fallback).
4. **Video Generation & Long-Form Character/Scene Consistency (User Roadmap):**
   - **Feasible on ZN2** (RTX 4060 8 GiB VRAM + 64 GiB RAM + ComfyUI + `ffmpeg`).
   - **Recommended Local Video Models for 8 GiB VRAM + 64 GiB RAM:**
     - **LTX-Video 0.9.x (2B FP8/BF16):** Fast 5-second clips (~20–45s on RTX 4060), great for keyframe/image-to-video iteration.
     - **Wan 2.1 I2V/T2V (1.3B native or 14B Q4_K_M GGUF with ComfyUI block-swap offload to 64 GiB RAM):** High quality + First/Last Frame conditioning.
     - **FramePack (HunyuanVideo-based):** Designed specifically for 6–8 GiB VRAM and **30–60s continuous video** without OOM.
   - **Long-Form Consistency Pipeline (No Character/Scene Drift):**
     1. Store a **Canonical Character & Scene Reference Sheet** (turnaround/face/outfit/environment) in Romy's vivid visual memory (`romy-know`).
     2. Coach breaks the script into sequential shot beats.
     3. Each clip runs **Image-to-Video seeded from the previous clip's last frame** (motion continuity) **+ reference-image/IP-Adapter/PuLID identity anchoring** to the canonical sheet (prevents drift across 10+ clips).
     4. `ffmpeg` stitches clips + transitions + optional TTS/audio into a single long-form video.
5. **Other Roadmap Items (`LOOK` inspiration):**
   - **Romy-Face Visual/Media Gallery & Document Viewer modal** (inspect full Markdown + `v1`/`v2` Vision pass + inline vivid PDF/STL/image previews).
   - **Web Search / Research Workflow** routed through the 6-route split-tunnel WireGuard pool (`wg-pool:auto`), reviving the research workflow from `~/src/LOOK/`.
