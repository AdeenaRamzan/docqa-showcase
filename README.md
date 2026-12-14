<p align="center"><img src="assets/hero.svg" alt="DocQA: answers from your documents, with the file and page. Example: a lease deposit question answered from the lease, page 2" width="100%"></p>

<p align="center">
  <a href="https://rag-chatbot-nine-taupe.vercel.app"><img src="https://img.shields.io/badge/live_demo-open-facc15?style=for-the-badge&labelColor=000000" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/tests-90_passing-facc15?style=for-the-badge&labelColor=000000" alt="90 tests passing">
  <img src="https://img.shields.io/badge/right_page_in_top_3-20%2F20-facc15?style=for-the-badge&labelColor=000000" alt="Right page in top 3: 20 of 20">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript&logoColor=facc15" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-000000?style=flat-square&logo=react&logoColor=facc15" alt="React">
  <img src="https://img.shields.io/badge/Tailwind-000000?style=flat-square&logo=tailwindcss&logoColor=facc15" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=facc15" alt="Express">
  <img src="https://img.shields.io/badge/PostgreSQL-000000?style=flat-square&logo=postgresql&logoColor=facc15" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Groq-000000?style=flat-square" alt="Groq">
  <img src="https://img.shields.io/badge/Tesseract_OCR-000000?style=flat-square" alt="Tesseract OCR">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=facc15" alt="Vercel">
</p>

<p align="center"><b>Stop scrolling through long leases, policies and manuals.</b><br>Ask in plain English. Get the answer, the file, the page, and the exact words highlighted.</p>

<p align="center"><sub>Independent build by Adeena Ramzan, not client work. The source code is private; I'm happy to walk through it on a call.</sub></p>

<br>

<p align="center"><img src="assets/stats.svg" alt="20 of 20 right page in top 3 on two small test sets, 90 automated tests, 5 file formats, 3 search modes" width="100%"></p>

## 👀 See it in action

<p align="center"><img src="assets/ui/chat.png" alt="DocQA answering a question about a lease deposit and pets. Each fact has a yellow number; the Sources panel shows the lease, page 2, with the matching words highlighted" width="100%"></p>
<p align="center"><sub>Real screenshot with fictional sample real-estate documents. Click a yellow number and the passage opens on the right.</sub></p>

<table>
  <tr>
    <td width="68%"><img src="assets/ui/landing.png" alt="DocQA landing page in yellow and black: Ask your documents. See exactly where the answer came from." width="100%"></td>
    <td width="32%"><img src="assets/ui/phone.png" alt="DocQA on a phone, showing the same cited answer" width="100%"></td>
  </tr>
</table>

## ⚡ Why it's different

- **Proof, not trust.** Every fact carries a numbered citation that opens the exact passage, file and page.
- **Says "not found".** Questions the documents don't cover are refused instead of guessed.
- **Built for a team, not a demo.** Company spaces, invites, limits and backups: the dull parts a business needs.

<p align="center"><img src="assets/compare.svg" alt="Without DocQA: manual scrolling and guesswork. With DocQA: plain questions and cited pages" width="100%"></p>

## 🧠 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#facc15','primaryTextColor':'#000000','primaryBorderColor':'#a16207','lineColor':'#facc15','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart LR
  A["📄 Upload<br/>PDF, scan, DOCX,<br/>HTML, TXT, MD"] --> B["🔎 Read text<br/>OCR for scanned pages"]
  B --> C["✂️ Split<br/>by heading, page kept"]
  Q["❓ Question"] --> D["BM25<br/>keywords"]
  Q --> E["Embeddings<br/>meaning"]
  C --> D
  C --> E
  D --> F["⚖️ Rank fusion<br/>RRF"]
  E --> F
  F --> G["🤖 LLM answer<br/>with file and page"]
```

<details>
<summary><b>Why it is built this way</b></summary>
<br>

- **Two kinds of search:** keywords are good at names and numbers, embeddings at rewording.
- **Rank fusion:** merging by position avoids putting two unrelated scores on one scale.
- **Reranker off by default:** it was slower and did not improve the top-3 results.

</details>

## 📊 Results

| Right page in the top 3 | Keyword only | **Hybrid (default)** | Hybrid + reranker |
|---|:---:|:---:|:---:|
| Real estate: lease, building rules, disclosure, listing, tenant FAQ | 18/20 | **20/20** | 19/20 |
| Workplace: handbook, policies, product manuals | 18/20 | **20/20** | 20/20 |

Each set is 20 questions over 5 fictional documents, drafted by AI and reviewed manually by me. At first place, hybrid got 16/20 (real estate) and 17/20 (workplace). These are small tests of search, not of answer correctness.

I also checked full answers once in the app on the real-estate set: 20 of 20 gave the right fact with the right file and page, and 2 off-topic questions were answered "not found".

## ✨ Features

<p align="center"><img src="assets/features.svg" alt="Cited answers, hybrid search, designed not to guess, team spaces, reads scanned PDFs, fallback when the model is down" width="100%"></p>

| | |
|---|---|
| 🏢 **Company spaces** | Owner and agent roles, one-time invite links, private chats per person |
| 🖨️ **Scanned PDFs** | Pages without text are read with Tesseract OCR |
| 🔑 **Accounts** | Password reset by email, account deletion, scrypt hashing, HttpOnly cookies |
| 📦 **Limits** | 50 documents and 25 MB per company space by default, usage shown to the owner |
| 💾 **Backups** | Nightly encrypted database backup job on GitHub Actions |
| 🎤 **Voice** | Ask by voice (Groq Whisper speech to text), and listen to answers read aloud |
| 🛟 **Fallback** | Shows the closest passages if the language model can't be reached |
| 🚦 **Rate limits** | On sign-in, upload and chat |
| 💬 **Follow-ups** | "and when is it due?" keeps the topic of the previous question |

## 🛠️ Built with

**Backend:** TypeScript · Node.js · Express · PostgreSQL (Neon) / SQLite · BM25 · bge-small embeddings · Groq · Tesseract OCR<br>
**Frontend:** React · Tailwind CSS · Vite<br>
**Quality and hosting:** Vitest (90 tests) · Vercel · GitHub Actions

## 🚀 Try it in 60 seconds

1. Open the **[live demo](https://rag-chatbot-nine-taupe.vercel.app)** and click **Get started**.
2. Create an account and name your company.
3. Upload a PDF, for example a lease or a policy.
4. Ask a question in plain English.
5. Click a yellow number to see the exact passage and page.

## 📬 Contact

Want something like this for your documents, or a walkthrough of the code? Reach me through my [GitHub profile](https://github.com/AdeenaRamzan).

---

<p align="center">© 2026 Adeena Ramzan. All rights reserved.</p>
