<p align="center"><img src="assets/banner.svg" alt="DocQA: answers from your own documents, with citations" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/tests-35-1f6f5c" alt="35 tests">
</p>

> This repository is a showcase. The source code is private; I'm happy to walk through it on a call.

## 🎯 The problem

| 😩 Without DocQA | ✅ With DocQA |
|---|---|
| Scroll through long policies and manuals for one detail | Ask in plain English |
| A general chatbot may answer from guesswork | Answers come from your files |
| Hard to check where an answer came from | File and page are cited |

## ✨ Features

| | |
|---|---|
| 📄 **Five file types** | PDF, DOCX, HTML, TXT, Markdown |
| 🔎 **Three search modes** | Keyword, hybrid, hybrid with reranking |
| 📌 **Citations** | File and page for each answer |
| 🛑 **Refusal** | Designed to say "not found" rather than guess |
| 🛟 **Fallback** | Shows closest passages if the language model is unreachable |
| 🔐 **Private accounts** | Each user sees only their own documents and chats |

## 🏗️ Architecture

```mermaid
flowchart LR
  subgraph Ingest["📥 Upload"]
    A[Document] --> B[Split by heading<br/>keep page number] --> C[Create embeddings]
  end
  C --> DB[(SQLite<br/>per user)]
  subgraph Ask["💬 Question"]
    Q[Question] --> K[Keyword search<br/>BM25]
    Q --> E[Meaning search<br/>embeddings]
    K --> F[Rank fusion]
    E --> F
    F --> R[Optional reranker]
  end
  DB --> K
  DB --> E
  R --> L[Language model<br/>Groq]
  L --> OUT([Answer + file and page])
```

## 🔄 What happens when you ask

```mermaid
sequenceDiagram
  actor U as User
  participant App as DocQA
  participant S as Search
  participant M as Language model
  U->>App: Ask a question
  App->>S: Search this user's documents
  S-->>App: Best passages with pages
  alt Nothing relevant
    App-->>U: "I could not find this"
  else Model available
    App->>M: Question + passages
    M-->>App: Answer with citations
    App-->>U: Answer + file and page
  else Model unreachable
    App-->>U: Closest passages, labelled
  end
```

## 📊 Results

Right page in the top 3, out of 20 questions:

```mermaid
xychart-beta
  x-axis ["Keyword", "Hybrid", "Hybrid + rerank"]
  y-axis "Questions" 0 --> 20
  bar [18, 20, 20]
```

| Search mode | Right page first | Right page in top 3 |
|---|---|---|
| Keyword only | 16/20 | 18/20 |
| Hybrid | 17/20 | 20/20 |
| Hybrid + reranker | 17/20 | 20/20 |

20 questions over 5 fictional sample documents (30 chunks), drafted by AI and reviewed by me. This is a small test of search only, not of answer correctness. The reranker did not improve on hybrid search here.

## 🛡️ Security

- Passwords hashed with scrypt
- HttpOnly session cookies
- Rate limits on sign-in, upload and chat

## 🚧 Limitations

A working project, not yet a finished product: no password reset or backups, no OCR for scanned pages, English only, and follow-up questions are searched without earlier context.

---

© 2026 Adeena Ramzan. All rights reserved.
