# L10 - Local Model vs Cloud Comparison

## Hardware
- **OS:** Windows
- **RAM:** 32 GB
- **GPU / VRAM:** NVIDIA GeForce RTX 3070 Ti (8 GB dedicated VRAM) + integrated Intel UHD

## Chosen Model
- **Tool:** LM Studio (localhost only)
- **Model ID:** `qwen3.5-4b`
- **Format / Quantization:** GGUF, `Q4_K_M`
- **Download / File size:** 3.38 GB
- **Context length:** 72704
- **License:** Apache 2.0 

## Speed & Memory
- **Generation time:** < 1 s per prompt (all three tasks finished in under a second)
- **Generation speed (estimated):** ~30–50+ tokens/s (each answer generated ~30–50 tokens in < 1 s on RTX 3070 Ti 8 GB VRAM)
- **Note:** Exact `tokens/s` line from LM Studio stats was not captured as a separate screenshot; wall-clock time (`< 1 s`) is recorded from the runs.

## Why This Model Fits
A 3–9B instruct model at Q4 was required. My initial download (`Qwen 3.8 27B`) was too large for 8 GB VRAM (~16–18 GB weights), so it spilled into slower system RAM. Switching to **`qwen3.5-4b` (`Q4_K_M`, 3.38 GB)** fits comfortably inside the 8 GB VRAM of the RTX 3070 Ti, leaving enough margin for the context window (72704), runtime overhead, and Windows OS.

## Conclusion
For standard structured tasks (JSON classification, strict 3-bullet summaries, and short policy-compliant drafts), the local 4B model matched Gemini on correctness (3/3 passed with 0 retries) and answered in under 1 s per prompt on the RTX 3070 Ti. Using synthetic data on localhost keeps everything private with zero API cost per request.
