# Fresh AI

The AI marker files students download on Fresh. Each subject has its own AI. They run on the student's own device and nothing they write is sent anywhere.

## What is in here

- `biology/`: Biology's AI, version 1. Made by fine-tuning cross-encoder/nli-deberta-v3-base to check one mark-scheme point at a time.
- `chemistry/`, `computer-science/`, `coordinated-science/`: version 1 of each subject's AI. Made the same way.
- `business/`: version 1 of a Business AI, made the same way. Not used by the live site; see below.
## Business loads from Hugging Face instead

The files in `business/` are not used. Business's marker is a Qwen 3 0.6B GGUF served from [SemiLunarz/0264-marker-v5-gguf](https://huggingface.co/SemiLunarz/0264-marker-v5-gguf) on Hugging Face, because Hugging Face serves the roughly 640 MB of model files faster than GitHub does. The page that loads it is `subjects/business/js/views/ai-marker.js` in the Fresh repo.

## How they are loaded

Each folder holds the model split into parts, plus a `parts.json` that lists those files with their SHA-256. The page fetches `parts.json`, checks each part against its hash, then loads them. The pages that use these files are in the Fresh repo, under `subjects/own-ai/`.

