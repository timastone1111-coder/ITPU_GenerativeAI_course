# Homework 03: LLM API & Prompt Engineering in Google Colab

## 1. Track Chosen
- **Track A:** Email / Work Note → Structured JSON (Step 1.3)

## 2. Input Used
> Subject: Urgent Warehouse Delivery  
> Hi team, we just received 25 boxes of safety gloves and 10 electric drills for Site B. Please add these to the Excel inventory list today. Total invoice value is $850.

*(All personal/private data removed.)*

## 3. Token Receipt & Output
- **Model:** `gemini-3.5-flash-lite`
- **Input tokens:** [15]
- **Output tokens:** [21]
- **Thinking tokens:** [0]
- **Finish reason:** `STOP`
- **Latency:** [2.28] s

## 4. Key Takeaways
- **Structured Output (`response_schema`):** Passing a strict Pydantic schema forced the model to return valid JSON instead of polite text like `"Sure! Here is the JSON"`, so it can be parsed safely by code.
- **API Key Hygiene:** Keeping `GEMINI_API_KEY` inside Colab Secrets ensures it is never saved in `.ipynb`, `result.json`, or committed to Git.
- **10/90 Rule in Practice:** The API call itself is only a few lines of Python; the real reliability comes from schemas, caps/retries, XML boundaries, and verifying outputs in code.
