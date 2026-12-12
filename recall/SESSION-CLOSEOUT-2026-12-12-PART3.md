# Romy Session Closeout — 2026-12-12 (Part 3)

**Date:** 2026-12-12 (04:53 EST)  
**Host:** `ZN2` (Gentoo Linux, AMD Ryzen 9 9950X 16c/32t, 64 GiB RAM, NVIDIA RTX 4060 8 GiB CUDA + AMD Radeon iGPU Vulkan)  
**Repository:** `/home/h3x/src/romy` (`main` at **`f46e252`**, cleanly pushed to **both** `origin/main` and `workbench/feature/connector-api-foundation`)

---

## Summary of Everything Shipped (`e32cbcc` → `f46e252`)

1. **Seamless Continuous fMP4 Buffered Cinema Playback & Sidebar Footer Navigation (`0e5fbc8`)**
   - Upgraded Buffered Cinema playback to continuous fMP4 `MediaSource` streaming with fullscreen lock and quiet collapsible synced film script logs.
   - Moved **☍ Connections** and **⚙ Settings & Jobs** into the permanent sidebar footer navigation.

2. **Vintage Video Restoration Studio — Engine, Romy-Core API & Romy-Face UI (`3523d7d`)**
   - **CUDA FP16 + NVENC Restoration Engine (`tools/restore-video/romy_restore.py` & embedded `internal/restore/romy_restore.py`):**
     - **Forensic Probe & Pre-Clean:** Auto-detects interlacing (`idet` → `bwdif`), B&W monochrome footage (`hue=s=0` kills VHS rainbow chroma noise), corrupted VCD/NTSC SAR headers (`352×240` → square-pixel `1440×1080` 4:3), and removes MPEG-1/Cinepak macroblocks & VHS snow before neural upscaling.
     - **Tuned Cel-Cartoon vs Live-Action Auto-Classifier:** Uses 3×3 median pre-denoising (`cv2.medianBlur`) + cel saturation & B&W ink-contrast thresholds so MPEG-1 ringing no longer misclassifies cartoons as `live` (verified 6/6 on `/home/h3x/src/incoming/`).
     - **Neural Super-Resolution + Async Pipeline:** `spandrel` CUDA FP16 (`RealESRGAN_x4plus_anime_6B` for cel cartoons at **12.6–28.5 fps** on RTX 4060, `RealESRGAN_x4plus` for live-action) with `cudnn.benchmark`, tiled VRAM safety, and an async encoder writer queue overlapping GPU inference with FFmpeg Lanczos/CAS/organic film grain/EBU R128 tape-hiss audio mastering + `h264_nvenc`/`hevc_nvenc`.
     - **100% Frame-Exact `--compare`:** Uses exact frame selection (`select=eq(n,IDX)`) with matching `-ss` on both streams for zero GOP drift between BEFORE and AFTER, plus `--progress-json` structured stdout events.
   - **Romy-Core Native Integration (`internal/restore/manager.go`, `internal/app/restore.go`, `internal/httpapi/restore.go`):**
     - Self-contained binary (`//go:embed romy_restore.py`), auto-discovers `/opt/comfyui/venv/bin/python` or installs a managed `restore-venv` + Real-ESRGAN weights, mirrors job progress into `s.Jobs`, and exposes `/api/v1/restore/{status,install,jobs,upload,jobs/{id},jobs/{id}/cancel,jobs/{id}/files/{index}/video,jobs/{id}/files/{index}/compare.jpg}` (supports up to 4 GiB browser uploads, server file/folder batches, Range-seekable MP4 streaming, and comparison JPEGs).
   - **Romy-Face `🎞 Video Restore` Tab (`web/index.html`, `web/src/api.js`, `web/src/app.js`, `web/styles.css`):**
     - Browser file upload OR server file/folder batch path, profile/resolution/aspect/codec/grain/CRF/VHS-crop controls, **⚡ Quick Preview** vs **🎞 Restore Full Video / Folder**, clickable frame-exact Before/After comparisons, inline HTML5 1080p `<video>` playback, and **⬇ Download MP4**.

3. **Navigation Allowlist Fix (`4603280`)**
   - Added `"connections"` to `.nav-btn` and `"restore"` to `.ws-tab` allowlists in `bindEvents()` (`web/src/app.js`) so both **☍ Connections** and **🎞 Video Restore** switch views cleanly.

4. **Unified Jobs Control Center in `⚙ Settings & Jobs` (`f46e252`)**
   - Consolidated all background job queues (**🎞 Video Restore**, **🌐 Web Absorb**, **👁 Vision Intake**, **🎬 Live Cinema**, and **⚙ Core**) into one deduplicated, live-polling **Unified Jobs Control Center** at the top of **⚙ Settings & Jobs**.
   - Added category filter pills (`All`, `Active`, `Restore`, `Web`, `Vision`, `Cinema`, `Core`) with live counts, animated progress bars (`%`, FPS/ETA, pages/segments), real **⏹ Stop / Cancel** wired to each subsystem's cancel endpoint (`POST /api/v1/jobs/{id}/cancel`, `/api/v1/restore/jobs/{id}/cancel`, `/api/v1/knowledge/web/jobs/{id}/cancel`, `/api/v1/speech/cinema/{id}/stop`), **✕ Clear**, **↗ Open** deep-links back to each studio, expandable Web Absorb audit logs & Restore MP4/Before-After links, and an accurate global active-job count on the sidebar badge.
   - Streamlined `◈ Knowledge Bases` and `🎞 Video Restore` tabs to drop duplicate queue lists in favor of compact status banners + **`⚙ Manage in Settings & Jobs →`** buttons (keeping `🎞 Video Restore`'s dedicated Before/After & 1080p output viewer intact).

---

## Verification Completed
- `node --check web/src/api.js web/src/app.js`: **PASS**.
- `python3 -m py_compile tools/restore-video/romy_restore.py internal/restore/romy_restore.py`: **PASS**.
- Full Go test suite (`go test ./...`, including `internal/restore/manager_test.go`, `internal/httpapi/restore_test.go`, `TestWebUI`): **PASS**.
- Fresh binary built at `/home/h3x/src/romy/build/romy`.
- Cleanly pushed **`f46e252`** to both `origin/main` and `workbench/feature/connector-api-foundation`.

---

## State of `/home/h3x/src/incoming/` Vintage Cartoon Batch Restoration (04:53 EST)

Output folder: `/home/h3x/src/incoming/restored/` (previews also saved in `/home/h3x/src/incoming/restored-preview/`).

- **Completed:**
  1. `Banned Cartoons - Nip The Nips_restored.mp4` (895 MB) + `_compare.jpg`
  2. `Banned Cartoons - Porky Pig Blooper_restored.mp4` (8.3 MB) + `_compare.jpg`
- **In Progress at Closeout** (running in background if ZN2/session stays open; otherwise resume tomorrow):
  3. `Banned Cartoons - South Park.mpg` (was at ~33% @ 28.5 fps)
- **Queued After South Park:**
  4. `Banned Cartoons - Tex Avery - Uncle Tom's Cabana 1947.mpg`
  5. `Banned Cartoons ~ Betty Boop ~ Oh How I Hate to Get Up in the Morning 1930.mpg`
  6. `Bugs Bunny - 1953 - Southern Fried Rabbit.mpg`

---

## Immediate Next Steps Tomorrow
1. **Re-emerge / install & restart `romy-core`** on ZN2 to activate **`f46e252`**, then hard-refresh Romy-Face (`Ctrl+Shift+R`).
2. **Test the new UI views live:**
   - Click **🎞 Video Restore** (top workspace switcher), **☍ Connections**, and **⚙ Settings & Jobs** (Unified Jobs Control Center with filters, live progress, and cancel controls).
3. **Check `/home/h3x/src/incoming/restored/`:**
   - Review the restored 1080p MP4s & `_compare.jpg` comparisons.
   - If the overnight batch was interrupted by closing the session, run the remaining unfinished clips via the new **🎞 Video Restore** UI (or CLI `romy_restore.py` with `--compare`).
4. **Carried-Forward Roadmap Items:**
   - **Test Stage 2 Neural Lip-Sync** live in **🎬 Buffered Cinema** (Wav2Lip-GAN / MuseTalk 1.5 + Active Speaker Detection).
   - **Video Generation & Long-Form Character/Scene Consistency** (LTX-Video / Wan 2.1 / FramePack + canonical character/scene sheets in `romy-know`).
   - **Romy-Face Visual/Media Gallery & Document Viewer modal** (full Markdown + Vision pass + PDF/STL/image previews).
