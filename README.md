# Awolola Victor (Graphic Heart)

## Full-stack developer and technical instructor in Ile-Ife, Nigeria

I build web platforms for nonprofits, schools and small businesses, mostly in **Node.js, PHP and React**. I also add AI features to them, and I test those features before I trust them. I teach programming and design to students at GHD Learn and Classic System Infotech.

[LinkedIn](https://www.linkedin.com/in/victor-awolola-46b323402) · [Email](mailto:victorawolola307@gmail.com) · [tngimpact.org](https://tngimpact.org/)

---

## Projects

### [ExamOS](https://github.com/mr2340/examos)
AI study tool for GHD Learn. Students upload their lecture notes, and it builds quizzes, a knowledge map and a study plan from **their notes**, not from the internet.
Node.js · Express · Prisma/MySQL · Redis/BullMQ · Pinecone · Gemini · React

### [TNG Impact](https://tngimpact.org/) (live)
Website and admin system for a Nigerian youth-development nonprofit. I'm the only developer: programme registration, Paystack donations, newsletter, staff admin panel, security and automatic deployment.
PHP · MySQL · JavaScript · GitHub Actions

### [TNGI Reliability Lab](https://github.com/mr2340/tngi-reliability-lab)
I tested the chatbot I built for TNG Impact against 24 real-style visitor questions. It could answer only 9. I also found a better search method (BM25: 96% vs 75%). This repo has the test and the results.
Node.js

### Catazet AI
Platform connecting companies with AI-training specialists, for a US-based company. I did the **UI/UX design and the React front end**.
Figma · React · TypeScript · Vite · Tailwind

### [DosePal](https://dosepal.com.ng) (live)
Medication-adherence platform that helps clinics track patients' medication schedules and send automatic reminders.

### [AttendEase Pro](https://github.com/mr2340/AttendEase-Pro) · QTrack Platinum
QR-based attendance systems for schools, to reduce attendance fraud and automate reports.
PHP · MySQL

### [FracerStore](https://github.com/mr2340/FracerStore)
Real-estate listing website for properties in Nigeria, with property search and filters.
PHP · Node.js · MySQL

### [Wakelit Studio](https://github.com/mr2340/Wakelit-Studio)
Local tool that automates AI video production: story breakdown, scene prompts, generation and editing.
Node.js · Playwright · FFmpeg

### Client systems
Hotel booking and admin system (Hillsprings) and a salon e-commerce admin API (Tiana Hairline).
Node.js · Express · MySQL · JWT

---

## How ExamOS works

```mermaid
flowchart LR
  A[Upload notes] --> B[Split into chunks]
  B --> C[Embed]
  C --> D[(MySQL)]
  C --> E[(Pinecone)]
  E --> F[Find relevant chunks]
  D -->|backup| F
  F --> G[Gemini]
  G --> H[Quizzes, knowledge map, study plan]
```

---

## Tools

**Code:** JavaScript, TypeScript, Node.js, Express, React, React Native, PHP, MySQL, MongoDB, Redis, Prisma, Git, GitHub Actions
**AI:** Gemini, OpenAI-compatible APIs, OpenRouter, embeddings, Pinecone, function calling
**Design:** Figma, Photoshop, CorelDRAW, After Effects, CapCut

<img src="https://github-readme-stats.vercel.app/api?username=mr2340&show_icons=true&hide_border=true&theme=default" height="150" alt="GitHub stats"/>
