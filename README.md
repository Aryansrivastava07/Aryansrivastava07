<!-- =========================================================================
     ARYAN SRIVASTAVA — GITHUB PROFILE README
     Matches portfolio theme: Warm Paper (#F7F6F2) / Charcoal (#111110) / Vermilion (#D9381E)
     Adapts automatically to GitHub Light & Dark modes via <picture>
========================================================================= -->

<div align="center">

# Aryan Srivastava

**Full-Stack & AI Developer · Noida, India · B.Tech Computer Science '26**

<!-- Animated Monospace Positioning Subhead -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2600&pause=1100&color=EB5438&center=true&vCenter=true&width=700&lines=Building+React+%26+Node.js+apps%2C+AI+tools+%26+Chrome+extensions;Full-Stack+Developer+Intern+%40+Cloud+Analogy+%C2%B7+Previously+AventIQ;Adobe+Hackathon+2nd+Runner-Up+%C2%B7+SAP+Top+10+%C2%B7+GDSC+Top+20;300%2B+LeetCode+Solved+%C2%B7+1703+Peak+Rating" />
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2600&pause=1100&color=D9381E&center=true&vCenter=true&width=700&lines=Building+React+%26+Node.js+apps%2C+AI+tools+%26+Chrome+extensions;Full-Stack+Developer+Intern+%40+Cloud+Analogy+%C2%B7+Previously+AventIQ;Adobe+Hackathon+2nd+Runner-Up+%C2%B7+SAP+Top+10+%C2%B7+GDSC+Top+20;300%2B+LeetCode+Solved+%C2%B7+1703+Peak+Rating" />
  <img alt="Typing Animation" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2600&pause=1100&color=EB5438&center=true&vCenter=true&width=700&lines=Building+React+%26+Node.js+apps%2C+AI+tools+%26+Chrome+extensions;Full-Stack+Developer+Intern+%40+Cloud+Analogy+%C2%B7+Previously+AventIQ;Adobe+Hackathon+2nd+Runner-Up+%C2%B7+SAP+Top+10+%C2%B7+GDSC+Top+20;300%2B+LeetCode+Solved+%C2%B7+1703+Peak+Rating" />
</picture>

I build full-stack web apps with **React** and **Node.js**, from payment workflows to AI tools that turn everyday questions into database queries.

<br/>

<!-- Primary Action Bar -->
<a href="https://aryansrivastava.pages.dev/"><img src="https://img.shields.io/badge/Portfolio-aryansrivastava.pages.dev-D9381E?style=for-the-badge" alt="Portfolio" /></a>
<a href="https://aryansrivastava07.github.io/Portfolio/resume/Full%20stack%20Resume%20new.pdf"><img src="https://img.shields.io/badge/Resume-PDF-141413?style=for-the-badge" alt="Resume" /></a>
<a href="[https://linkedin.com/in/aryan-srivastava-4a9l6259](https://www.linkedin.com/in/aryan-srivastava-4a1916259/)"><img src="https://img.shields.io/badge/LinkedIn-Connect-141413?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:sriaryans99@gmail.com"><img src="https://img.shields.io/badge/Email-sriaryans99%40gmail.com-141413?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<img src="https://komarev.com/ghpvc/?username=Aryansrivastava07&label=Views&color=141413&style=for-the-badge" alt="Profile Views" />

</div>

---

### Work History & Recognition

<table>
<tr>
<td width="52%" valign="top">

#### Experience

- **Cloud Analogy** — *Full-Stack Developer Intern* (`Feb 2026 — Present`)
  Built an automated Stripe retry workflow for failed subscription payments — scheduling retries, recording each attempt, and sending customer notifications.
- **AventIQ** — *Full-Stack Developer Intern* (`Dec 2025 — Jan 2026`)
  Built app state management with Redux and AsyncThunk, created Node.js APIs, and managed containerized local & staging workflows with Docker and Redis.
- **B.Tech Computer Science** — *GL Bajaj Institute of Technology and Management* (`2022 — 2026`)

</td>
<td width="48%" valign="top">

#### Hackathons & Competitive Coding

| Event | Outcome |
| :--- | :--- |
| **Adobe National Hackathon (IIT Delhi)** | **2nd Runner-Up** · NL-to-SQL |
| **SAP National Hackathon** | **Top 10 Finalist** · SmartSeal |
| **GDSC Nationwide Hackathon** | **Top 20 Finalist** · QuizzCraft |
| **LeetCode (C++)** | **Peak Rating 1703** · 300+ Solved |

</td>
</tr>
</table>

---

### Selected Projects

<table>
<tr>
<td width="50%" valign="top">

<h4>01 · QuizzCraft <a href="https://quizzcraft.app"><code>Live Demo ↗</code></a> <a href="https://github.com/Aryansrivastava07/Quizzcraft-next-nest"><code>Source ↗</code></a></h4>

AI platform turning PDFs, videos, images, and web pages into grounded quizzes, then running them as live timed arenas with anti-cheat tracking and leaderboards.

`90%+ Question Relevance` · `GDSC Top 20 Finalist`

<code>Next.js 15</code> <code>NestJS 11</code> <code>MongoDB</code> <code>Redis</code> <code>Gemini</code> <code>WebSockets</code>

<details>
<summary><strong>How It Works · System Architecture</strong></summary>
<ul>
<li><strong>Pipeline:</strong> Global <code>JwtAuthGuard</code> → <code>ValidationPipe</code> → 12 modular NestJS services + raw <code>ws</code> cohort gateway.</li>
<li><strong>AI Grounding:</strong> Uploads media to Gemini File API, enforces structured JSON schema with a 3-model fallback chain, and maps answers back to source pages/frames.</li>
<li><strong>Lifecycle:</strong> Per-minute cron moves quizzes from <code>DRAFT → SCHEDULED → LIVE → ENDED</code> with server-authoritative scoring.</li>
</ul>
</details>

</td>
<td width="50%" valign="top">

<h4>02 · Refill <a href="https://refill-gamma.vercel.app"><code>Live Demo ↗</code></a> <a href="https://github.com/Aryansrivastava07/Refill"><code>Source ↗</code></a></h4>

Job application workspace turning saved hiring posts and ATS boards into a 1-click morning action queue, paired with encrypted BYOK keys and a Chrome autofill extension.

`1-Click Morning Queue` · `AES-256-GCM Keys` · `MV3 Extension`

<code>React</code> <code>TypeScript</code> <code>Express</code> <code>Prisma</code> <code>PostgreSQL</code> <code>Chrome MV3</code>

<details>
<summary><strong>How It Works · System Architecture</strong></summary>
<ul>
<li><strong>Security:</strong> Stores user Gemini keys encrypted with AES-256-GCM (<code>iv:tag:ciphertext</code>), revocable 7-day httpOnly DB sessions, and hashed extension tokens.</li>
<li><strong>Automation:</strong> GitHub Actions cron triggers nightly discovery crawls and 9 AM IST Telegram digests via <code>X-Cron-Secret</code>.</li>
<li><strong>Autofill:</strong> MV3 content script pulls <code>CandidateProfile</code> to fill Greenhouse, Lever, and Ashby forms in one click.</li>
</ul>
</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h4>03 · NL-to-SQL Engine <a href="https://github.com/Aryansrivastava07/adobe"><code>Flask Demo ↗</code></a> <a href="https://github.com/Aryansrivastava07/NL_to_SQL"><code>Source ↗</code></a></h4>

AI query compiler converting plain-English questions into executable SQL using vector retrieval over solved examples and automatic error repair.

`+70% Prompt Relevance` · `60% Faster Queries` · `Adobe 2nd Runner-Up`

<code>Python</code> <code>FAISS</code> <code>SentenceTransformers</code> <code>GROQ API</code> <code>Flask</code>

<details>
<summary><strong>How It Works · System Architecture</strong></summary>
<ul>
<li><strong>Retrieval:</strong> Encodes incoming natural-language questions with SentenceTransformers and searches FAISS for the closest solved SQL pairs.</li>
<li><strong>Generation & Repair:</strong> Few-shot prompts steer GROQ LLMs to generate SQL; syntax/runtime failures feed back into a repair loop before returning results.</li>
</ul>
</details>

</td>
<td width="50%" valign="top">

<h4>04 · InstaClip <a href="https://github.com/Aryansrivastava07/insta-clip"><code>Source ↗</code></a></h4>

Searchable AI knowledge base for saved Instagram Reels — extracts speech transcripts, on-screen OCR notes, summaries, and embeddings for plain-English search.

`Hybrid Vector + Keyword Search` · `Speech & OCR` · `Docker`

<code>FastAPI</code> <code>Python</code> <code>PostgreSQL</code> <code>Prisma</code> <code>Gemini</code> <code>Playwright</code>

<details>
<summary><strong>How It Works · System Architecture</strong></summary>
<ul>
<li><strong>Ingestion:</strong> Syncs Reels from a dedicated dummy account; FastAPI background workers run <code>yt-dlp</code>, <code>ffmpeg</code>, Whisper, OCR, and Gemini 2.5 Flash.</li>
<li><strong>Search:</strong> Persists metadata and vector embeddings in PostgreSQL via Prisma (<code>(user_id, reel_id)</code> unique) and blends cosine similarity with keyword matching.</li>
</ul>
</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h4>05 · GlassTab <a href="https://glasstab-try.glasstab.workers.dev/"><code>Live Demo ↗</code></a> <a href="https://github.com/Aryansrivastava07/GlassTab"><code>Source ↗</code></a></h4>

Offline-first Chrome MV3 New Tab productivity cockpit with 0ms wallpapers, draggable widgets, Speed Dial folders, Firebase sync, and an edge-proxied AI assistant.

`Chrome MV3 Extension` · `0ms Tab Render` · `Cloudflare Worker`

<code>React 18</code> <code>Tailwind CSS</code> <code>Chrome MV3</code> <code>Cloudflare Workers</code> <code>Firebase</code>

<details>
<summary><strong>How It Works · System Architecture</strong></summary>
<ul>
<li><strong>Offline-First:</strong> Reads widget layout, notes, and wallpapers from local storage immediately at 0ms, then syncs asynchronously to Firestore.</li>
<li><strong>Edge Proxy:</strong> Dual Vite build (extension + guest web app) sends Firebase ID tokens to a Cloudflare Worker that verifies JWT claims before calling Gemini 3.8 Flash.</li>
</ul>
</details>

</td>
<td width="50%" valign="top">

<h4>06 · X-pens <a href="https://github.com/Aryansrivastava07/X-pens"><code>Source ↗</code></a></h4>

Smart daily expense tracker supporting WhatsApp-style natural-language entry, Android bank SMS webhooks, multi-currency bill splits, and Recharts analytics.

`Gemini + Offline NLP` · `Bank SMS Webhook` · `Multi-Currency Splits`

<code>React</code> <code>TypeScript</code> <code>Express</code> <code>Prisma</code> <code>SQLite</code> <code>Recharts</code>

<details>
<summary><strong>How It Works · System Architecture</strong></summary>
<ul>
<li><strong>Dual Parsing:</strong> Extracts amount, merchant, currency, bill splits, and payment method via Gemini AI or a zero-key offline heuristic NLP fallback.</li>
<li><strong>Automation:</strong> <code>POST /api/webhook/sms</code> lets MacroDroid/Tasker forward Android bank debit alerts straight into normalized Prisma <code>Expense</code> &amp; <code>Tag</code> tables.</li>
</ul>
</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h4>07 · NGRS Complaint Router <a href="https://github.com/Aryansrivastava07/NGRS"><code>Source ↗</code></a></h4>

Automated complaint assistant that interviews users conversationally, logs structured tickets, and semantically routes them to the best-matched bank officer.

`90% Accuracy` · `70% Less Manual Sorting` · `1,000+ Simulated Tickets`

<code>OpenAI</code> <code>LangChain</code> <code>ChromaDB</code> <code>Django</code> <code>Express</code> <code>MongoDB</code>

<details>
<summary><strong>How It Works · System Architecture</strong></summary>
<ul>
<li><strong>Pipeline:</strong> LangChain agent conducts structured intake, extracts grievance categories, and matches officer embeddings stored in ChromaDB.</li>
</ul>
</details>

</td>
<td width="50%" valign="top">

<h4>08 · Realtime Chat <a href="https://github.com/Aryansrivastava07/chat_app"><code>Source ↗</code></a></h4>

Low-latency messaging app with Firestore persistence, silent-refresh httpOnly JWT cookie sessions, and a WebSocket push channel wired into Redux middleware.

`40% Faster Message Delivery` · `Persistent Sessions`

<code>Next.js 16</code> <code>React 19</code> <code>Redux Toolkit</code> <code>WebSockets</code> <code>Firebase</code>

<details>
<summary><strong>How It Works · System Architecture</strong></summary>
<ul>
<li><strong>Persist-Then-Push:</strong> REST handlers write to Firestore with deterministic DM IDs and refresh JWTs silently; Redux socket middleware fans out <code>NEW_MESSAGE</code> frames across tabs.</li>
</ul>
</details>

</td>
</tr>
</table>

---

### Tools & Technologies

<table>
<tr>
<td width="33%" valign="top">

**Frontend & Extensions**

![React](https://img.shields.io/badge/React.js-141413?style=flat-square&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-141413?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-141413?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-141413?style=flat-square&logo=javascript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-141413?style=flat-square&logo=tailwindcss&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_/_AsyncThunk-141413?style=flat-square&logo=redux&logoColor=white)
![Chrome MV3](https://img.shields.io/badge/Chrome_Extensions_(MV3)-141413?style=flat-square&logo=googlechrome&logoColor=white)

</td>
<td width="34%" valign="top">

**Backend & Databases**

![Node.js](https://img.shields.io/badge/Node.js-141413?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-141413?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-141413?style=flat-square&logo=fastapi&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_ORM-141413?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-141413?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-141413?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-141413?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-141413?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-141413?style=flat-square&logo=docker&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-141413?style=flat-square&logo=cloudflareworkers&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-141413?style=flat-square&logo=socketdotio&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-141413?style=flat-square&logo=firebase&logoColor=white)

</td>
<td width="33%" valign="top">

**AI & Search**

![Python](https://img.shields.io/badge/Python-141413?style=flat-square&logo=python&logoColor=white)
![LLMs & RAG](https://img.shields.io/badge/LLMs_&_RAG_Pipelines-D9381E?style=flat-square)
![Gemini](https://img.shields.io/badge/Google_Gemini-141413?style=flat-square&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_&_GROQ-141413?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS_Vector_Search-141413?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-141413?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-141413?style=flat-square&logo=langchain&logoColor=white)
![SentenceTransformers](https://img.shields.io/badge/SentenceTransformers-141413?style=flat-square)

</td>
</tr>
</table>

---

### GitHub Activity

<div align="center">

<table>
<tr>
<td width="55%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Aryansrivastava07&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Aryansrivastava07&theme=default" />
  <img alt="GitHub Profile Details" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Aryansrivastava07&theme=github_dark" width="100%" />
</picture>
</td>
<td width="45%" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Aryansrivastava07&hide_border=false&background=111110&border=2A2926&stroke=2A2926&ring=EB5438&fire=EB5438&currStreakNum=F2F0EA&sideNums=F2F0EA&currStreakLabel=EB5438&sideLabels=9B988F&dates=9B988F" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=Aryansrivastava07&hide_border=false&background=F7F6F2&border=E2E0D8&stroke=E2E0D8&ring=D9381E&fire=D9381E&currStreakNum=141413&sideNums=141413&currStreakLabel=D9381E&sideLabels=5C5B57&dates=5C5B57" />
  <img alt="GitHub Streak Stats" src="https://streak-stats.demolab.com?user=Aryansrivastava07&hide_border=false&background=111110&border=2A2926&stroke=2A2926&ring=EB5438&fire=EB5438&currStreakNum=F2F0EA&sideNums=F2F0EA&currStreakLabel=EB5438&sideLabels=9B988F&dates=9B988F" width="100%" />
</picture>
</td>
</tr>
</table>

<br/>

<img src="https://ghchart.rshah.org/D9381E/Aryansrivastava07" alt="Aryan Srivastava's GitHub Contribution Chart" width="100%" />

</div>

---

<div align="center">

**[aryansrivastava.pages.dev](https://aryansrivastava.pages.dev/)** · **[sriaryans99@gmail.com](mailto:sriaryans99@gmail.com)** · **+91 9616505987**

</div>
