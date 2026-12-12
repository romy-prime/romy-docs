# Romy Session Closeout — 2026-12-12

**Date:** 2026-12-12 (01:40 EST)  
**Host:** `ZN2` (Gentoo Linux, AMD Ryzen 9 9950X 16c/32t, 64 GiB RAM, NVIDIA RTX 4060 8 GiB CUDA + AMD Radeon iGPU Vulkan, PipeWire 1.6.12, `/home/ai_ssd` + `/home/ai_hdd`, 4 GiB `/run/romycore/working-memory` tmpfs)  
**Repository:** `/home/h3x/src/romy` (`main` at **`a61290f`**, cleanly pushed to **both** `origin/main` and `workbench/feature/connector-api-foundation`)

---

## Summary of Everything Shipped This Session (`51f147d` → `a61290f`)

1. **Coach Routing, Typo Repair, CUDA VRAM-Fit Scoring & Live Markdown Streaming (`51f147d`)**
   - Guarded against false `text.proofread` misrouting on typo-filled questions (`opinout` → `pinout`, `getnoo-kernel` → `gentoo-kernel`).
   - Added VRAM-fit CUDA scoring so `llama3.1:8b` on RTX 4060 CUDA beats slow 26 GiB Vulkan models (`dolphin-mixtral`), and cached Coach/grammar models no longer mark CUDA busy.
   - Bumped `chunker_version = "4"` for numbered section heading chunking + Gentoo `/etc/portage/package.use` recall, and added throttled live Markdown streaming in Romy-Face.

2. **Dedicated Grammar, Typo & Punctuation Specialist (`292cd68`)**
   - Pulled `hf.co/qingy2024/GRMR-V3-Q1.7B-GGUF:Q4_K_M` (1.10 GiB) into ZN2 Ollama, benchmarked live (~89–158 ms on CUDA), assigned to `text.proofread` on `ollama-local`, and wired as an automatic Stage-1 prompt cleaner in `internal/app/orchestrator.go` (kept off `chat.general`/`code.assist`).

3. **Fail-Closed Live WebBridge Over 6-Route WireGuard Pool (`31ab4e6`, `33417eb`)**
   - Pure-Go stdlib WebBridge routed strictly through `wg-pool:auto` (`romy-wg0`..`romy-wg5`, in-tunnel DNS `10.252.0.1`): live World Clock, Open-Meteo Weather, DuckDuckGo + Wikipedia Search, and polite URL fetch injected into Chat as `<romy_web_context>` with `🌐 Web` topbar selector.
   - Added KB relevance cutoff, strict word-boundary matching for short tokens (`≤4` chars so `"USA"` no longer hits `"USART"`/`"usable"`), multi-turn WebBridge follow-up carry-over & temporal enrichment (`today`/`tomorrow`/`on tv`).

4. **Foreign-Language KB Auto-Translation + WireGuard Research & Translation Browser (`33417eb`, `1abc85a`)**
   - Automatic + on-demand (`🌐 EN` / `POST /api/v1/knowledge/documents/{id}/translate`) foreign-language KB 2nd pass (`internal/intake/translate.go`).
   - Built **`🔍 Research Browser`** sub-tab inside `◈ Knowledge Bases` (`internal/webacquire/browser.go`, `POST /api/v1/web/browser/open`): browses & auto-translates foreign pages over the WireGuard pool into your OS language (Translated / Original / Side-by-Side views), includes clickable 🟢/🟡/🔴 robots.txt/bot-gate absorbability dot that jumps straight to Absorb from Web, and synced KB existing-topic dropdown + free-text combobox.

5. **Live Audio Translator, Vocal-Scrubbed Multi-Voice Dubber, PipeWire Bridge & Voice Creator Studio (`33417eb`, `1abc85a`, `e129b57`, `12a76c1`, `91527a3`, `86b043a`)**
   - **Managed Speech Engine (`internal/speech/`):** `faster-whisper` (CUDA INT8 with `nvidia-cublas-cu12`/`nvidia-cudnn-cu12` auto `LD_LIBRARY_PATH` + CPU INT8 fallback), `Kokoro-82M` ONNX multi-voice synthesis with automatic pitch/timbre speaker change detection, and `audio-separator` (`UVR-MDX-NET-Inst_HQ_3.onnx` on `onnxruntime-gpu`) vocal scrubbing that strips original foreign voices while keeping background music & SFX intact + `.SRT` export.
   - **Natural Spoken English Dialogue Polish (`86b043a`):** Transcribes in the native language first (`task="transcribe"`) and translates each line through Romy's warm CUDA Coach (`qwen2.5:3b` on `:11434`, ~120–180 ms) into natural, idiomatic spoken movie English (shows subtle italic `Original: ...` line underneath).
   - **Balanced Mix + One-Click PipeWire Audio Bridge Daemon (`91527a3`):** Calibrated dubbed voice RMS to original dialogue RMS with live sliders (`voice_gain=0.78×`, `bg_gain=1.25×`, `duck_gain=82%`) so background SFX (phone rings, music) stay loud and natural. Built `cmd/romy-live-dub` `--serve 127.0.0.1:8096` daemon and enabled user systemd service `~/.config/systemd/user/romy-audio-bridge.service` (proxies via `/api/v1/speech/pipewire/{status,start,stop}`).
   - **`🎛 Voice Creator Studio` (`91527a3`):** 3-voice Kokoro style tensor blending, `-4..+4` semitone `ffmpeg` pitch shift, speed tuning, instant preview, persistent custom voice library, and **Seed Audio Clip Pitch Matcher**.

6. **Stage 1: 🎬 Buffered Cinema Dubber — Time-Shifted Synced Video+Audio (`a61290f`)**
   - **Mouth-Timed Isochronous Dubbing (`internal/speech/worker.py`, `manager.go`):** Tells the CUDA LLM the exact actor speaking duration (`~2.4s`, ~6–7 words), applies subtle pitch-preserving `ffmpeg atempo` (`0.88×–1.25×`), and locks output WAV sample count to exact input chunk duration (`preserve_length=true`) for **zero cumulative A/V drift**.
   - **Unified 3-Source Engine (`internal/speech/cinema.go`, `cinema_test.go`):**
     1. **Web / YouTube / Live Stream URLs** (`yt-dlp` H.264 1080p or direct `.mp4`/`.mkv`/`.m3u8` → incremental `ffmpeg` chunks, lossless `-c:v copy` with `libx264` fallback).
     2. **Local Video Files** (direct server path with `SIGSTOP`/`SIGCONT` lookahead backpressure OR browser upload up to 4 GiB).
     3. **Live Browser Window / Tab Capture** (`getDisplayMedia` + automatic PipeWire Monitor audio pairing on Firefox/Linux → `POST /api/v1/speech/cinema/{id}/ingest`).
   - **Romy-Face `🎬 Buffered Cinema` Sub-Tab (`web/index.html`, `web/src/api.js`, `web/src/app.js`):** Configurable Buffer Lead-In (`12–45s`) & Chunk Size (`8–15s`), live buffer progress bar with auto-play, seamless double-buffered A/B `<video>` player, live synced subtitle overlay, clickable segment timeline strip, **⬇ Download Full Dubbed MP4**, and **📋 Copy MPV URL** (`playlist.m3u`).

---

## Live State on ZN2 (Ready for Reboot)

- **Git Status (`/home/h3x/src/romy`):** Clean at **`a61290f`**; pushed to both `origin/main` and `workbench/feature/connector-api-foundation`. Untracked `build/` holds freshly built `build/romy` and `build/romy-live-dub`.
- **User Systemd Service (auto-starts on login after reboot):**
  - `~/.config/systemd/user/romy-audio-bridge.service` → `/home/h3x/src/romy/build/romy-live-dub --serve 127.0.0.1:8096 --core http://127.0.0.1:8092` (already rebuilt with `polish_dialogue` support).
- **System Services:**
  - `romy-core` (`/usr/bin/romy-core`, user `romycore`, `http://127.0.0.1:8092`) — **re-emerge & restart after reboot** to activate `86b043a` (Natural Spoken English LLM Polish) and `a61290f` (Buffered Cinema Dubber).
  - `romy-wg-sync.path` enabled (`romy-wg0`..`romy-wg5` split-tunnel WireGuard pool).
- **Managed Speech Runtime & Host Media Tools:**
  - Python venv: `/home/ai_ssd/runtimes/speech-venv` (CUDA 12 libs, `faster-whisper`, `kokoro-onnx`, `audio-separator`, `onnxruntime-gpu`).
  - Speech models & cinema cache: `/home/ai_ssd/models/speech` (`cinema-cache/` auto-cleaned on stop/shutdown).
  - Host tools verified present: `ffmpeg` 8.1.4, `ffprobe`, `yt-dlp`, `mpv`, `pw-record`, `gst-launch-1.0`.

---

## Right Where We Left Off — Immediate Next Steps After Reboot

1. **Re-emerge & restart `romy-core`** on ZN2 to pick up `86b043a` + `a61290f`, and hard-refresh Romy-Face (`Ctrl+Shift+R`).
2. **Verify `romy-audio-bridge.service` came up cleanly on login:**
   - `systemctl --user status romy-audio-bridge.service` (or check the **🔊 PipeWire Desktop Audio Interceptor** pill in **🎙 Live Dub**).
3. **Test the two brand-new features live:**
   - **Natural Spoken English (LLM Polish)** in **🔊 PipeWire & File Dubber** (confirm foreign lines translate into natural movie dialogue with italic `Original:` lines underneath).
   - **🎬 Buffered Cinema** with a YouTube/web URL, a local video file path/upload, and/or **📺 Capture Window / Tab into Buffer** — check buffer lead-in smoothness, A/V sync lock, mouth-timed phrasing, and background SFX balance.
4. **Next Upgrade Ready to Build — Stage 2 Neural Lip-Sync (Optional Mouth Video Editing):**
   - Plugs directly into `dubAndMuxCinemaChunk` in `/home/h3x/src/romy/internal/speech/cinema.go` right before the MP4 mux step:
     - **Active Speaker Detection** (only edits the face currently talking, leaving listeners & voiceovers untouched).
     - **Choice of Lip-Sync Engine on RTX 4060 (8 GiB):**
       - **Wav2Lip-GAN** (~35–60 fps, ~1.2 GiB VRAM — faster than real-time).
       - **MuseTalk 1.5** (~20–30 fps, ~3.5 GiB VRAM — sharp 256×256 mouth inpainting; automatically offload Kokoro/LLM to the 16-core 9950X or AMD iGPU Vulkan to leave 6+ GiB VRAM free for MuseTalk).
5. **Carried-Forward Roadmap Items:**
   - **Video Generation & Long-Form Character/Scene Consistency** (LTX-Video / Wan 2.1 / FramePack + canonical character/scene sheets in `romy-know`).
   - **Romy-Face Visual/Media Gallery & Document Viewer modal** (inspect full Markdown + `v1`/`v2` Vision pass + vivid PDF/STL/image previews).
