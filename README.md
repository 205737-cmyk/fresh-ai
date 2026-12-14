# Fresh AI

The AI marker files students download on [Fresh](https://gisfresh.me). Each subject has its own AI. They run on the student's own device and nothing they write is sent anywhere.

- `biology/`: Biology's AI, version 1. Made by fine-tuning cross-encoder/nli-deberta-v3-base (Apache 2.0) to check one mark-scheme point at a time.
- `business/`: Business's AI, version 1, for 2-, 4- and 6-mark Paper 1 answers. Made the same way.
- `chemistry/`, `computer-science/`, `coordinated-science/`: version 1 of each subject's AI. Made the same way.

`parts.json` in each folder lists its files with their SHA-256. The pages that use them are in the Fresh repo, `subjects/own-ai/`.
