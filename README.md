# Support Inbox Automation

Automated workflow to classify customer support messages for **Pehla Kadam** (English and Hinglish), draft policy-compliant replies, and calculate API processing cost.

## Files

- `01_model_benchmarking.ipynb` — Benchmarks Gemini (`gemini-3.5-flash-lite`), Groq (`qwen/qwen3.8-27b`), and Sarvam (`sarvam-105b`) on intent classification and reply drafting.
- `02_workflow_optimization.ipynb` — Tests edge cases and compares latency, reliability, and cost across the three providers to choose the model setup.
- `03_final_automation.ipynb` — Classifies all 200 messages using `qwen/qwen3.8-27b` via Groq, drafts 10 replies, exports `submission.csv` (with an optional Google Sheet export), and calculates cost per 1,000 messages.
- `support_messages_200.csv` — Input dataset of 200 customer support messages (`M001`–`M200`).
- `reply_policy.txt` — Support policy defining the 8 intents and 7 reply rules (under 60 words, Hinglish matching, no emojis).
- `submission.csv` — Final output with predicted intents for all 200 messages and 10 drafted replies.
- `cost_explanation.txt` — Cost breakdown and projection per 1,000 messages.

## How to Run

1. Open the notebooks in **Google Colab** (CPU runtime).
2. Get your API keys and add them to **Colab Secrets**:
   - `GEMINI_API_KEY`: [Google AI Studio](https://aistudio.google.com/apikey)
   - `GROQ_API_KEY`: [Groq Console](https://console.groq.com/keys)
   - `SARVAM_API_KEY`: [Sarvam AI](https://indus.sarvam.ai/)
   - *(Notebooks 1 and 2 use all three keys; Notebook 3 only requires `GROQ_API_KEY`.)*
3. Run the notebooks in order (`01` → `02` → `03`), uploading `support_messages_200.csv`, `reply_policy.txt`, and the exported ZIP from the previous notebook when prompted.
