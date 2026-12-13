<p align="center"><img src="assets/hero.svg" alt="DocQA: answers from your documents, with the file and page. Example: a lease deposit question answered from the lease, page 2" width="100%"></p>

<p align="center"><b>Stop scrolling through long leases, policies and manuals.</b><br>Ask in plain English and check the answer on the page it came from.</p>

<p align="center"><sub>Showcase repository. The source code is private; I'm happy to walk through it on a call.</sub></p>

<br>

<p align="center"><img src="assets/stats.svg" alt="20 of 20 right page in top 3 on two small test sets, 52 automated tests, 5 file formats, 3 search modes" width="100%"></p>

## See it in action

<p align="center"><img src="assets/app-screenshot.png" alt="DocQA answering a question about a lease deposit, citing the lease and page, with the source passage highlighted" width="100%"></p>
<p align="center"><sub>Real screenshot with fictional sample real-estate documents.</sub></p>

<p align="center"><img src="assets/demo.svg" alt="Animated illustration: a question about short-term rentals gets an answer citing the building rules and page" width="100%"></p>

## Why it helps

<p align="center"><img src="assets/compare.svg" alt="Without DocQA: manual scrolling and guesswork. With DocQA: plain questions and cited pages" width="100%"></p>

## Features

<p align="center"><img src="assets/features.svg" alt="Cited answers, hybrid search, designed not to guess, private accounts, five file formats, fallback when the model is down" width="100%"></p>
<p align="center"><sub>Short follow-up questions such as "and when is it due?" keep the topic of the previous question.</sub></p>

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

<p align="center"><img src="assets/results.svg" alt="Right page in the top 3. Real estate: keyword only 18 of 20, hybrid 20 of 20, hybrid with reranker 19 of 20. Workplace: keyword only 18 of 20, hybrid 20 of 20, hybrid with reranker 20 of 20" width="100%"></p>

Each test has 20 questions over 5 fictional sample documents. The questions were drafted by AI; the workplace set was reviewed by me. At first place, hybrid search got 17/20 on the workplace set and 16/20 on the real-estate set. These are small tests of search, not of answer correctness.

On the real-estate set I also checked the full answers once in the app: 20 of 20 gave the right fact with the right file and page, and 2 off-topic questions were answered "not found".

## Built with

`TypeScript` `Node.js` `Express` `PostgreSQL / SQLite` `BM25` `bge-small embeddings` `Groq` `Vitest`

## Next steps

Shared company workspaces, password reset, backups, OCR for scanned pages and more languages.

---

<p align="center">© 2026 Adeena Ramzan. All rights reserved.</p>
