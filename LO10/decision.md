# Decision Card

- **Real task:** Drafting and classifying internal support tickets containing order references and billing issues.
- **Chosen option:** **Laptop (Local via LM Studio)** for low-volume / sensitive tickets.
- **Alternative:** **Cloud API (Gemini)** if volume grows significantly or tasks require stronger reasoning across long documents.

## Summary of Choice
- **Model tested:** Qwen 3.5 4B (`Q4_K_M`, GGUF) on NVIDIA RTX 3070 Ti (8 GB VRAM) / 32 GB RAM
- **Comparison:** Both local and cloud passed 3/3 tasks with 0 retries. Local finished each prompt in `< 1 s` (est. ~30–50+ tok/s).

## Why
1. **Data boundary:** Local inference keeps all customer and order data on localhost without sending it to third-party cloud servers.
2. **Volume:** For personal or small-team volume (dozens of tickets per day), a local RTX 3070 Ti (8 GB VRAM) handles prompts in under 1 s with zero queue.
3. **Cost per accepted task:** Practically $0 API cost on existing hardware (only minimal electricity), compared to per-token cloud API billing or paying for an idle Runpod Pod / Serverless endpoint.
