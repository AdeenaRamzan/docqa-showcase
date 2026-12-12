<p align="center"><img src="assets/hero.svg" alt="DocQA: answers from your documents, with the file and page" width="100%"></p>

<p align="center"><b>Stop scrolling through long policies and manuals.</b><br>Ask in plain English and check the answer on the page it came from.</p>

<p align="center"><sub>Showcase repository. The source code is private; I'm happy to walk through it on a call.</sub></p>

<br>

<p align="center"><img src="assets/stats.svg" alt="20 of 20 right page in top 3 on a small test, 45 automated tests, 5 file formats, 3 search modes" width="100%"></p>

## See it in action

<p align="center"><img src="assets/app-screenshot.png" alt="DocQA answering a question about an e-bike manual, citing the file and page" width="100%"></p>
<p align="center"><sub>Real screenshot with a fictional sample manual.</sub></p>

<p align="center"><img src="assets/demo.svg" alt="Animated illustration: a question about an error code gets an answer citing the manual and page" width="100%"></p>

## Why it helps

<p align="center"><img src="assets/compare.svg" alt="Without DocQA: manual scrolling and guesswork. With DocQA: plain questions and cited pages" width="100%"></p>

## Features

<p align="center"><img src="assets/features.svg" alt="Cited answers, hybrid search, designed not to guess, private accounts, five file formats, fallback when the model is down" width="100%"></p>

## How it works

<p align="center"><img src="assets/pipeline.svg" alt="Upload, split by heading, search by keywords and meaning, rank, answer with file and page" width="100%"></p>

## Under the hood

<p align="center"><img src="assets/architecture.svg" alt="Documents are split and stored per account; questions are searched by keyword and meaning, merged, ranked and answered with citations" width="100%"></p>

<details>
<summary><b>Why it is built this way</b></summary>
<br>

- **Two kinds of search:** keywords are good at names and numbers, embeddings at rewording.
- **Rank fusion:** merging by position avoids putting two unrelated scores on one scale.
- **Reranker off by default:** it was slower and did not improve the test results.

</details>

<details>
<summary><b>Security</b></summary>
<br>

- Passwords hashed with scrypt
- HttpOnly session cookies
- Rate limits on sign-in, upload and chat

</details>

## Results

<p align="center"><img src="assets/results.svg" alt="Right page in the top 3: keyword only 18 of 20, hybrid 20 of 20, hybrid with reranker 20 of 20" width="100%"></p>

The questions cover 5 fictional sample documents, were drafted by AI and reviewed by me. At first place the gap is one question (16/20 keyword, 17/20 hybrid). This is a small test of search, not of answer correctness.

## Built with

`TypeScript` `Node.js` `Express` `PostgreSQL / SQLite` `BM25` `bge-small embeddings` `Groq` `Vitest`

## Next steps

Password reset, backups, OCR for scanned pages, more languages and better follow-up questions.

---

<p align="center">© 2026 Adeena Ramzan. All rights reserved.</p>
