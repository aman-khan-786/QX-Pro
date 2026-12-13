<p align="center">
  <img src="banner.png" alt="QX Pro" width="100%">
</p>

<h1 align="center">QX Pro</h1>

<p align="center">
  <b>Shrink big AI models on your phone. Fully offline.</b><br>
  The on-device GGUF quantizer for Android — no PC, no internet, no account.
</p>

<p align="center">
  <a href="https://github.com/aman-khan-786/QX-Pro/releases/latest"><img alt="Download APK" src="https://img.shields.io/badge/Download-APK%20v1.2.3-FF1E7A?style=for-the-badge"></a>
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8.0%2B-3B82F6?style=for-the-badge">
  <img alt="Offline" src="https://img.shields.io/badge/100%25-Offline-00D5E8?style=for-the-badge">
  <img alt="Size" src="https://img.shields.io/badge/APK-3.4%20MB-7B3FF2?style=for-the-badge">
</p>

---

## What is QX Pro?

Large AI models are usually quantized on a PC with `llama-quantize`. QX Pro does the same job **directly on your Android phone**.

Pick a GGUF model, choose a quality preset, and QX Pro streams the file through a native C++ engine and writes a much smaller model — without loading the whole model into RAM, and without sending anything to a server.

## Real results (OnePlus Nord 6)

| Model | Original | QX Pro output | Time |
|---|---|---|---|
| SmolLM2-135M | 258 MB | **101 MB** | 2 sec |
| Qwen2.5-1.5B | 2.88 GB | **940 MB** | 38 sec |
| Qwen2.5-3B | 5.75 GB | **1.80 GB** | 1 min 26 sec |
| Qwen2.5-7B | 14.2 GB | **4.36 GB** | 2 min 55 sec |

That is about **69% smaller**, with the same recipe llama.cpp uses (Q4_K_M with Q6_K on sensitive layers).

## Features

- **15 quality presets** — Q8_0, Q6_K, Q5_K_M, Q5_K_S, Q4_K_M (recommended), Q4_K_S, Q5_1, Q5_0, Q4_1, Q4_0, Q3_K_L, Q3_K_M, Q3_K_S, Q2_K and F16
- **Exact output size before you start** — no guessing, no wasted storage
- **Live screen** — watch your model convert file-to-file with live speed, ETA, phone heat and load
- **Batch queue** — add up to 12 models, they convert one after another
- **Crash-safe resume** — if the job stops, it continues from where it left off
- **Thermal rest** — phone gets hot, the job rests and continues by itself. Never a full stop
- **Per-phone optimization** — automatically tuned for your chip and RAM, from budget phones to flagships
- **imatrix support** — use an importance matrix for better quality at the same size
- **Tensor explorer** — inspect every tensor inside your model
- **Verify after finish** — structure and data sanity check on every output
- **Auto-save** to `Download/QX Pro`, with a one-tap option to delete the original
- **100% offline** — no internet permission at all. Your models never leave your phone

## Download

Get the latest APK from the [Releases](https://github.com/aman-khan-786/QX-Pro/releases/latest) page.

- Android 8.0 or newer
- 64-bit ARM phone (arm64-v8a)
- APK size: 3.4 MB

## How to use

1. Download a GGUF model in F16, BF16 or F32 format (for example from Hugging Face)
2. Open QX Pro and pick the model
3. Choose a preset — **Q4_K_M** is the best balance of size and quality
4. Check the exact output size, then tap Start
5. The smaller model is saved in `Download/QX Pro` — load it in your favourite local chat app

## Honest limits

- Single-file GGUF only (split models are not supported yet)
- No IQ presets in this version
- Re-quantizing an already quantized model loses quality — always start from the original
- Very large outputs still need enough phone RAM to *run* in a chat app

## Community

- Telegram channel: [Android Dev Z](https://t.me/Android_Dev_Z)
- Code on the Go: [CodeOnTheGoOfficial](https://t.me/CodeOnTheGoOfficial)

## Credits

Quantization kernels are derived from [ggml](https://github.com/ggml-org/llama.cpp) (MIT License), the engine behind llama.cpp.

---

<p align="center">Made on a phone, for phones. 📱</p>
