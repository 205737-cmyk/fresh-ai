# Fresh AI

The AI marker files students download on [Fresh](https://gisfresh.me). Each subject has its own AI. They run on the student's own device and nothing they write is sent anywhere.

## What is in here

- `biology/`: Biology's AI, version 1. Made by fine-tuning cross-encoder/nli-deberta-v3-base (Apache 2.0) to check one mark-scheme point at a time.
- `chemistry/`, `computer-science/`, `coordinated-science/`: version 1 of each subject's AI. Made the same way.

## Business

`business/` holds version 1 of a Business AI, for 2-, 4- and 6-mark Paper 1 answers, made the same way. The live site does not use it.

Business's marker is a Qwen 3 0.6B GGUF served from [SemiLunarz/0264-marker-v5-gguf](https://huggingface.co/SemiLunarz/0264-marker-v5-gguf) on Hugging Face, because Hugging Face serves the roughly 640 MB of model files faster than GitHub does. The page that loads it is `subjects/business/js/views/ai-marker.js` in the Fresh repo.

If Business ever moves back onto the files here, this section should be deleted.

## How they are loaded

Each folder holds the model split into parts, plus a `parts.json` that lists those files with their SHA-256. The page fetches `parts.json`, checks each part against its hash, then loads them. The pages that use these files are in the Fresh repo, under `subjects/own-ai/`.
