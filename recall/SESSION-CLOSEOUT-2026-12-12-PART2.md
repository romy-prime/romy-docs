# Romy Session Closeout — 2026-12-12 (Part 2)

**Date:** 2026-12-12 (03:45 EST)  
**Host:** `ZN2` (Gentoo Linux, AMD Ryzen 9 9950X 16c/32t, 64 GiB RAM, NVIDIA RTX 4060 8 GiB CUDA + AMD Radeon iGPU Vulkan)  
**Repository:** `/home/h3x/src/romy` (`main` at **`e32cbcc`**, cleanly pushed to **both** `origin/main` and `workbench/feature/connector-api-foundation`)

---

## Summary of Everything Shipped (`a61290f` → `e32cbcc`)

1. **Pro Cinema Audio Separation, Multiband Mastering DSP & Zero-Shot Actor Cloning (`acc1689`, `3a75703`, `c90484e`)**
   - Added **BS-RoFormer Cinema HQ** (12.98 SDR) + optional **De-Reverb** pass, **Multiband Broadcast Speech-Pocket Ducking** + **Acoustic Room-Match EQ**, **Acoustic Voice Twin** (register + timbre Kokoro blend), and **Qwen3-TTS-12Hz-0.6B-Base** zero-shot cross-lingual actor voice cloning.
   - Unified CUDA PyTorch / `audio-separator[gpu]` / `qwen-tts` / BS-RoFormer pip resolution and fixed `LD_LIBRARY_PATH` NCCL collision.
   - Verified live on ZN2 (`SKAM FRANCE S6 - Épisode 1`, 71+ segments dubbed with `model_bs_roformer_ep_317_sdr_12.9755.ckpt` + `qwen3-tts-clone` + `qwen2.5:3b`).

2. **Vocal Ghost Gate, Whisper Hallucination Filters, Session Language Lock & Bridge Hardening (`e32cbcc`)**
   - **Original-Vocal Mid-Band Ghost Gate (`internal/speech/worker.py`):** Wired `orig_vocals_16k` into `overlay_voice_onto_instrumental` for both active-dialogue and silent-dialogue chunks so untranscribed foreign mumbles/overlaps are suppressed while music bass and high SFX stay crisp.
   - **Whisper Hallucination & Gibberish Guards (`internal/speech/worker.py`, `internal/speech/cinema.go`):**
     - Added `condition_on_previous_text=False`, `no_speech_threshold=0.58`, `log_prob_threshold=-0.85`, `compression_ratio_threshold=2.2`, `is_gibberish_transcript()`, and `is_hallucinated_segment()` (filters phantom `"you"` / intro-music diacritic gibberish before LLM polish & TTS).
     - Added automatic **Session Language Lock** in `cinema.go` once confirmed by real dialogue (`lang_prob >= 0.72` across 2 chunks or `>= 0.88` on a substantial line), preventing intro/outro music from flipping Whisper to random languages like `nn`.
   - **API & PipeWire Bridge (`internal/httpapi/speech.go`, `cmd/romy-live-dub/main.go`):**
     - Exposed `separator_mode`, `voice_clone_mode`, `cinema_dsp`, `iso_sync`, and `preserve_length` on `/api/v1/speech/dub`.
     - Raised `romy-live-dub` client timeout to `95s` (prevents cold-model load timeouts) and restarted `romy-audio-bridge.service` with the freshly rebuilt `build/romy-live-dub`.

3. **Stage 2: 👄 Neural Lip-Sync Engine — Active Speaker Detection + Wav2Lip-GAN / MuseTalk 1.5 (`e32cbcc`)**
   - **Embedded Lip-Sync Engine (`internal/speech/lipsync.py`, wired via `worker.py` + `manager.go` + `cinema.go`):**
     - **Clean Speech-Bus Driving:** `worker.py` (`return_speech_bus=true`) exports the isolated 16 kHz mono dubbed English actor speech bus (`speech_wav_base64`) so music, explosions, and SFX never cause false lip movement.
     - **Active Speaker Detection (ASD):** OpenCV **YuNet** 5-point landmark detector (`face_detection_yunet_2023mar.onnx`, Haar fallback) + hard scene-cut detection + IoU face tracking + mouth-vs-head motion ratio. Edits **only** the actively speaking actor inside dialogue windows; skips silent listeners and off-screen voiceovers automatically.
     - **Dual Neural Backends + RTX 4060 8 GiB VRAM Choreography:**
       - **Wav2Lip-GAN ONNX (`wav2lip_gan.onnx`, ~145 MB):** Pure-NumPy Wav2Lip mel extractor, ONNX Runtime CUDA EP (~1.1 GiB VRAM, 35–60 fps) with CPU fallback.
       - **MuseTalk 1.5 Cinema HD (`TMElyralab/MuseTalk` `musetalkV15/unet.pth` + `sd-vae-ft-mse` + `whisper-tiny`):** 256×256 FP16 latent-space mouth inpainting; automatically releases `qwen_tts` / `separator` CUDA memory before inference and unloads MuseTalk cleanly afterward so 8 GiB VRAM never OOMs.
     - **Cinema Compositing:** Soft Gaussian-feathered lower-face elliptical mask (eyes/nose/hair 100% untouched) + LAB-space border color-grade matching.
   - **One-Click Installer & Romy-Face UI (`internal/app/speech.go`, `internal/httpapi/server.go`, `web/index.html`, `web/src/api.js`, `web/src/app.js`):**
     - Added `POST /api/v1/speech/install-lipsync` (`engine: "wav2lip_gan" | "musetalk"`), capability probes (`has_opencv`, `has_wav2lip`, `has_musetalk`), **Stage 2 Neural Lip-Sync** selector, **Active Speaker Detection** toggle, status pill, `👄 Install Wav2Lip-GAN` / `🎬 + MuseTalk 1.5 HD` buttons, 5th processing step badge (`5. Lip-Sync`), and `👄` badges on lip-synced timeline segments.

---

## Verification Completed
- `python3 -m py_compile internal/speech/worker.py internal/speech/lipsync.py` + unit tests for gibberish/phantom filters, ghost-gate length preservation, clean speech-bus export, Wav2Lip mel spectrogram/slicing, scene-cut detection, IoU, and graceful uninstalled fallback: **PASS**.
- `node --check web/src/api.js web/src/app.js`: **PASS**.
- Full Go test suite (`go test ./...`): **PASS**.
- Fresh binaries built at `/home/h3x/src/romy/build/romy` and `/home/h3x/src/romy/build/romy-live-dub`; user service `romy-audio-bridge.service` restarted cleanly.

---

## Immediate Next Steps on ZN2
1. **Re-emerge / install & restart `romy.service`** to activate `e32cbcc` in `/usr/bin/romy-core`, then hard-refresh Romy-Face (`Ctrl+Shift+R`).
2. **Install Stage 2 Neural Lip-Sync weights** from Romy-Face (`◈ Live Dub` → `🎬 Buffered Cinema`):
   - Click **`👄 Install Wav2Lip-GAN`** (~145 MB, fast ~40 fps) and optionally **`🎬 + MuseTalk 1.5 HD`** (~3.4 GB, 256×256 cinema quality).
3. **Test Live:** Run a foreign YouTube/file scene with **BS-RoFormer + Neural Actor Clone + Wav2Lip-GAN / MuseTalk 1.5 + Active Speaker Detection** and verify clean intro silence (zero gibberish), zero foreign ghost bleed, and tight lip-sync on active speakers only.
4. **Next Roadmap Items:**
   - **Video Generation & Long-Form Character/Scene Consistency** (LTX-Video / Wan 2.1 / FramePack + canonical character/scene sheets in `romy-know`).
   - **Romy-Face Visual/Media Gallery & Document Viewer modal** (full Markdown + Vision pass + PDF/STL/image previews).
