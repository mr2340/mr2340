<img src="assets/hero.svg?v=3" width="100%" alt="Awolola Victor: full-stack developer, applied AI, technical instructor"/>

<p>
  <a href="https://www.linkedin.com/in/victor-awolola-46b323402"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:victorawolola307@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://tngimpact.org/"><img src="https://img.shields.io/badge/Live-tngimpact.org-16a34a?style=flat-square" alt="Live work"/></a>
</p>

<img src="assets/stats.svg?v=3" width="100%" alt="400+ commits on a live platform · 63 data models in ExamOS · 24 benchmark questions · sole developer since 2024"/>

## Featured work

<table>
  <tr>
    <td width="50%"><a href="https://github.com/mr2340/examos"><img src="assets/cards/examos.svg?v=3" width="100%" alt="ExamOS"/></a></td>
    <td width="50%"><a href="https://tngimpact.org/"><img src="assets/cards/tng.svg?v=3" width="100%" alt="TNG Impact"/></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/mr2340/tngi-reliability-lab"><img src="assets/cards/lab.svg?v=3" width="100%" alt="TNGI Reliability Lab"/></a></td>
    <td><img src="assets/cards/catazet.svg?v=3" width="100%" alt="Catazet AI"/></td>
  </tr>
  <tr>
    <td><a href="https://dosepal.com.ng"><img src="assets/cards/dosepal.svg?v=3" width="100%" alt="DosePal"/></a></td>
    <td><a href="https://github.com/mr2340/AttendEase-Pro"><img src="assets/cards/attendease.svg?v=3" width="100%" alt="AttendEase Pro"/></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/mr2340/FracerStore"><img src="assets/cards/fracerstore.svg?v=3" width="100%" alt="FracerStore"/></a></td>
    <td><a href="https://github.com/mr2340/Wakelit-Studio"><img src="assets/cards/wakelit.svg?v=3" width="100%" alt="Wakelit Studio"/></a></td>
  </tr>
</table>

Also: hotel booking and admin system (Hillsprings) and a salon e-commerce admin API (Tiana Hairline), both Node.js, Express and MySQL.

## How ExamOS works

```mermaid
flowchart LR
  A[Upload PDF / DOCX / image] --> B[BullMQ job]
  B --> C[Chunk 1,500 / 200]
  C --> D[Embed]
  D --> E[(MySQL)]
  D --> F[(Pinecone)]
  F -->|topK 3, per workspace| G[Retrieve]
  E -->|fallback| G
  G --> H[Gemini + key rotation & backoff]
  H --> I[Knowledge map · quizzes · plan]
```

## Toolbox

<img src="https://skillicons.dev/icons?i=js,ts,nodejs,express,react,php,mysql,mongodb,redis,prisma,git,githubactions,figma,ps,ae&perline=8" width="100%" alt="Skills"/>

**AI:** Gemini · OpenAI-compatible APIs · OpenRouter · embeddings · Pinecone · function calling · retrieval evaluation

## Activity

<img height="150" src="https://github-readme-stats.vercel.app/api?username=mr2340&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats"/>
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mr2340&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
