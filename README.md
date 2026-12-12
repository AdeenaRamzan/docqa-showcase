# DocQA: answers from your own documents

Ask a question about long policies or manuals and get an answer that names the file and page, so you can check it.

> This repository is a showcase. The source code is private; I'm happy to walk through it on a call.

## The problem

Finding one detail in a long document takes time, and a general chatbot may answer from guesswork.

## What it does

- Reads PDF, DOCX, HTML, TXT and Markdown files
- Cites the file and page behind each answer
- Is designed to say it couldn't find the answer rather than guess
- Shows the closest passages if the language model can't be reached
- Keeps each account's documents and conversations private

## How it works

```mermaid
flowchart LR
  A[Documents] --> B[Split by heading, keep page]
  B --> C[(SQLite)]
  Q[Question] --> D[Keyword search: BM25]
  Q --> E[Meaning search: embeddings]
  C --> D
  C --> E
  D --> F[Merge rankings]
  E --> F
  F --> G[Language model answers with citations]
```

An optional reranker can reorder the results before answering.

## Results

20 questions over 5 fictional sample documents (30 chunks). The questions were drafted by AI and reviewed by me.

| Search mode | Right page first | Right page in top 3 |
|---|---|---|
| Keyword only | 16/20 | 18/20 |
| Hybrid | 17/20 | 20/20 |
| Hybrid + reranker | 17/20 | 20/20 |

This is a small test of search only, not of answer correctness. The reranker did not improve on hybrid search here.

## Built with

TypeScript, Node.js, Express, SQLite, BM25, `bge-small` embeddings, Groq, Vitest (35 automated tests).

## Limitations

A working project, not yet a finished product: no password reset or backups, no OCR for scanned pages, English only, and follow-up questions are searched without earlier context.

© 2026 Adeena Ramzan. All rights reserved.
