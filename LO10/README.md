# L10 - Local Model vs Cloud Comparison

## Hardware
- **OS:** Windows
- **RAM:** 32 GB
- **GPU / VRAM:** NVIDIA GeForce RTX 3070 Ti (8 GB dedicated VRAM) + integrated Intel UHD
- **Free disk space:** [укажи свободное место на диске C:]

## Chosen Model
- **Tool:** LM Studio (classic, localhost only)
- **Model ID:** Qwen 3.5 4B Instruct (укажи точный ID из карточки модели в LM Studio)
- **Format / Quantization:** GGUF, `Q4_K_M`
- **Download size:** ~2.5–3.0 GB (укажи точный размер с карточки модели)
- **Context length:** [укажи значение из карточки модели, например 32768 или 8192]
- **License:** [укажи лицензию с карточки модели, например Apache 2.0]
- **Memory used when loaded:** [укажи реальное потребление VRAM/RAM после загрузки]

## Speed & Memory
- **Generation time:** < 1 s per prompt (all three tasks finished in under a second)
- **Generation speed (estimated):** ~35–50+ tokens/s (each answer generated ~30–50 tokens in < 1 s on RTX 3070 Ti 8 GB VRAM)
- **Note:** Exact `tokens/s` line from LM Studio stats was not captured as a separate screenshot; wall-clock time (`< 1 s`) is recorded from the runs.

## Why This Model Fits
A 3–9B instruct model at Q4 was required. My initial download (`Qwen 3.8 27B`) was too large for 8 GB VRAM (~16–18 GB weights), so it spilled into slower system RAM. Switching to **Qwen 3.5 4B (`Q4_K_M`)** fits comfortably inside the 8 GB VRAM of the RTX 3070 Ti, leaving enough margin for the context window, runtime overhead, and Windows OS.

## Conclusion
For standard structured tasks (JSON classification, strict 3-bullet summaries, and short policy-compliant drafts), the local 4B model matched Gemini on correctness (3/3 passed with 0 retries) and answered in under 1 s per prompt on the RTX 3070 Ti. Using synthetic data on localhost keeps everything private with zero API cost per request.
