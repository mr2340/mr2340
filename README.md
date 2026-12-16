<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,100:2563eb&height=170&section=header&text=Awolola%20Victor&fontSize=42&fontColor=ffffff&desc=Graphic%20Heart%20%C2%B7%20GHDcodes&descAlignY=72&descSize=16" width="100%" alt="Awolola Victor"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&pause=1200&color=8B5CF6&center=true&vCenter=true&width=640&lines=Full-stack+developer+%C2%B7+Node.js+%C2%B7+PHP+%C2%B7+React;Applied+AI+I+can+measure%2C+not+just+demo;Building+for+Nigerian+nonprofits+and+schools;Teaching+the+next+wave+of+developers" alt="Typing intro"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/victor-awolola-46b323402"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:victorawolola307@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://tngimpact.org/"><img src="https://img.shields.io/badge/Live%20work-tngimpact.org-16a34a?style=for-the-badge" alt="Live work"/></a>
  <img src="https://img.shields.io/badge/Based%20in-Ile--Ife%2C%20Nigeria-7c3aed?style=for-the-badge" alt="Location"/>
</p>

---

### 👋 About me

I'm a full-stack developer and technical instructor in Ile-Ife, Nigeria. I build the systems that mission-driven organisations run on, and I've learned to **measure my AI work before I trust it**.

<table>
  <tr>
    <td align="center"><h3>400+</h3>commits on a live<br/>nonprofit platform</td>
    <td align="center"><h3>63</h3>data models in<br/>ExamOS</td>
    <td align="center"><h3>24</h3>-question benchmark<br/>of my own chatbot</td>
    <td align="center"><h3>Since 2024</h3>sole developer<br/>at TNG Impact</td>
  </tr>
</table>

---

### 🚀 Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧠 <a href="https://github.com/mr2340/examos">ExamOS</a></h4>
      Grounded AI study pipeline for GHD Learn: turns a student's own handouts into knowledge maps, quizzes and study plans.<br/><br/>
      <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white"/> <img src="https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white"/> <img src="https://img.shields.io/badge/Pinecone-000000"/> <img src="https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white"/> <img src="https://img.shields.io/badge/BullMQ-DC382D?logo=redis&logoColor=white"/>
    </td>
    <td width="50%" valign="top">
      <h4>🌍 <a href="https://tngimpact.org/">TNG Impact</a> (live)</h4>
      Full platform for a Nigerian youth-development nonprofit: registration, Paystack donations, newsletter, admin panel with an LLM assistant, security layer, CI deployment.<br/><br/>
      <img src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📏 <a href="https://github.com/mr2340/tngi-reliability-lab">TNGI Reliability Lab</a></h4>
      I benchmarked the chatbot I built. It could answer only <b>9 of 24</b> typical questions, and BM25 beat my keyword retrieval (<b>96% vs 75%</b> hit@3). Honest numbers, reproducible in under a second.
    </td>
    <td width="50%" valign="top">
      <h4>🩺 <a href="https://dosepal.com.ng">DosePal</a> (live) · 🎓 QTrack Platinum</h4>
      A medication-adherence platform that helps clinics track schedules and automate reminders, and QR-powered attendance verification that cuts fraud in schools.
    </td>
  </tr>
</table>

---

### ⚙️ How ExamOS works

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

---

### 🛠 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,ts,nodejs,express,react,php,mysql,mongodb,redis,prisma,html,css,bootstrap,git,githubactions,figma,ps,ae&perline=9" alt="Skills"/>
</p>

<p align="center"><b>AI:</b> Gemini · OpenAI-compatible APIs · OpenRouter · embeddings · Pinecone · function calling · retrieval evaluation</p>

---

### 📈 Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=mr2340&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mr2340&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=mr2340&theme=tokyonight&hide_border=true" alt="Streak"/>
</p>

<p align="center"><i>"Building practical systems that create real-world impact through technology and education."</i></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:7c3aed&height=100&section=footer" width="100%" alt=""/>
