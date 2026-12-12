<p align="center"><img src="assets/banner.svg" alt="DocQA: answers from your own documents, with citations" width="100%"></p>

Ask a question about long policies or manuals and get an answer that names the file and page, so you can check it.

> This repository is a showcase. The source code is private; I'm happy to walk through it on a call.

## Features

- Reads PDF, DOCX, HTML, TXT and Markdown
- Cites the file and page behind each answer
- Designed to say "not found" rather than guess
- Shows the closest passages if the language model is unreachable
- Private accounts: each user sees only their own documents and chats

## How it works

```mermaid
flowchart TD
  A[Upload documents] --> B[Split by heading, keep page numbers]
  B --> C[Ask a question]
  C --> D[Search by keywords and by meaning]
  D --> E[Answer with file and page]
```

## Results

20 questions over 5 fictional sample documents, drafted by AI and reviewed by me.

| Search mode | Right page first | Right page in top 3 |
|---|---|---|
| Keyword only | 16/20 | 18/20 |
| Hybrid | 17/20 | 20/20 |
| Hybrid + reranker | 17/20 | 20/20 |

This is a small test of search only, not of answer correctness.

## Built with

TypeScript, Node.js, Express, SQLite, BM25, `bge-small` embeddings, Groq and Vitest (35 tests).

## Limitations

No password reset or backups yet, no OCR for scanned pages, English only, and follow-up questions are searched without earlier context.

---

© 2026 Adeena Ramzan. All rights reserved.
