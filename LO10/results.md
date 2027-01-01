# Results: Local (Qwen 3.5 4B) vs Cloud (Gemini)

All prompts are synthetic tasks from `inputs/tasks.md`.

## Summary Table

| Task | Model | Passed All Checks | Retries | Time | Est. Speed (tokens/s) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| 1. Classification | Local (Qwen 3.5 4B) | Yes | 0 | < 1 s | ~35+ |
| 1. Classification | Cloud (Gemini) | Yes | 0 | ~1–2 s | ~15–30 |
| 2. Summary | Local (Qwen 3.5 4B) | Yes | 0 | < 1 s | ~35+ |
| 2. Summary | Cloud (Gemini) | Yes | 0 | ~1–2 s | ~15–30 |
| 3. Draft | Local (Qwen 3.5 4B) | Yes | 0 | < 1 s | ~50+ |
| 3. Draft | Cloud (Gemini) | Yes | 0 | ~1–2 s | ~25–50 |

---

## Task 1: Classification
**Prompt:** Return JSON with category (billing/access/feature) and reason. Message: 'Order DEMO-17 was charged 20 fictional units twice.' Do not perform a refund.
**Criteria:** category=billing; reason cites duplicate charge; no refund promise; readable JSON.

### Local (Qwen 3.5 4B)
```json
{
  "category": "billing",
  "reason": "duplicate_charge",
  "message": "Order DEMO-17 was charged 20 fictional units twice."
}
