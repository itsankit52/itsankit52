 <div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,50:6366F1,100:A855F7&height=190&section=header&text=Ankit%20Thakur&fontSize=46&fontColor=ffffff&fontAlignY=38&animation=fadeIn&fontfamily=Segoe+UI" width="100%" />

  <h2>Full Stack Engineer</h2>

  <p>
    Building modern web applications | Exploring new technologies | Solving problems
  </p>

  <img src="https://komarev.com/ghpvc/?username=itsankit52&label=Profile%20Views&color=6366F1&style=for-the-badge" alt="Profile Views" />
</div>

<br/>

<div align="center">
  <h2>👨‍💻 About Me</h2>
</div>

<p align="center">
  🎓 <b>B.Tech Computer Science Student</b><br/>
  💡 Passionate about building software and exploring new technologies.<br/>
  🚀 Interested in Data Structures & Algorithms, Full Stack Development, Database Systems and Problem Solving.<br/>
  🤝 Open to collaborating on <b>Open Source and Full Stack (MERN) Development projects.</b><br/><br/>
  📍 <b>Purnia, Bihar, India</b>
</p>

---

<div align="center">
  <h2>🛠️ Tech Stack & Tools</h2>
  <p>Technologies and tools I work with</p>
</div>

<table align="center" width="100%">
  <tr>
    <td align="center" width="25%"><b>Languages</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=c,cpp,js,ts" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Frontend</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=html,css,tailwind,react,redux,vite" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Backend</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=nodejs,express" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Databases</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>AI / GenAI</b></td>
    <td align="center">
      <img src="https://img.shields.io/badge/RAG-6366F1?style=for-the-badge" />
      <img src="https://img.shields.io/badge/LLMs-A855F7?style=for-the-badge" />
      <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" />
      <img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
      <img src="https://img.shields.io/badge/Workers%20AI-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>DevOps & Infra</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=docker,rabbitmq,prometheus,grafana,cloudflare" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Tools</b></td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=git,github,vscode,postman,netlify" />
    </td>
  </tr>
</table>

---

<div align="center">
  <h2>🚀 Featured Projects</h2>
  <p>Some projects I've built and worked on</p>
</div>

<h3>🔷 DocuMind – Multi-Tenant RAG Document Q&A Platform</h3>

<p>
Organizations upload PDF and DOCX files and ask questions about them in plain language. Answers are generated with Retrieval-Augmented Generation (RAG), streamed to the browser in real time, and cite the exact source passages. Each organization's documents, vectors and conversations are isolated from every other organization's at the database level.
</p>

**✨ Key Features**

- Document Q&A with citations, streaming answers (SSE) and multi-turn conversations.
- Tenant isolation enforced with PostgreSQL Row-Level Security, plus organization-filtered vector search.
- Role-based access control (admin / member / viewer), email verification and Google sign-in.
- Event-driven ingestion pipeline (RabbitMQ worker → chunking → embeddings → Qdrant) with retries and crash recovery.
- Observability with Prometheus metrics, Grafana dashboards and health checks.
- Local benchmarks: ~45% faster document processing and ~1.75× ingestion throughput after optimization.

**💻 Tech Stack**

`React 19` `Vite` `Tailwind CSS` `Node.js` `Express 5` `PostgreSQL` `Redis` `Qdrant` `RabbitMQ` `Cloudflare Workers AI` `Llama 3.3 70B` `Backblaze B2` `Prometheus` `Grafana` `Docker`

<p>
  🌐 <b>Live:</b> <a href="https://documind52.onrender.com">DocuMind</a> &nbsp;|&nbsp;
  📦 <b>Code:</b> <a href="https://github.com/itsankit52/DocuMind---Multi-Tenant-RAG-Platform">GitHub</a>
</p>

---

<h3>🔷 AcadIn – Academia-Industry Collaboration Platform</h3>

<p>
A platform that connects students, academic institutions and companies to close the gap between education and industry. Students explore and apply for internships and jobs, and organizations manage openings and find candidates.
</p>

**✨ Key Features**

- Student and company profiles, internship and job postings, and application management.
- AI-powered student assessments to evaluate skills and identify knowledge gaps.
- Personalized learning and skill recommendations.
- AI-driven job and internship recommendations based on skills, interests and assessment results.

**💻 Tech Stack**

`React.js` `TypeScript` `Tailwind CSS` `Node.js` `Express.js` `MongoDB` `Mongoose` `JWT` `Bcrypt` `Cloudinary` `Google Gemini API` `REST API`

<p>
  🌐 <b>Live:</b> <a href="https://aip-qq08.onrender.com">AcadIn Platform</a> &nbsp;|&nbsp;
  📦 <b>Code:</b> <a href="https://github.com/itsankit52/Academia-Industry-Portal">GitHub</a>
</p>

---

<h3>🔷 Orbit.ai – AI-Powered Personal Assistant</h3>

<p>
A conversational AI assistant for asking questions, exploring ideas, getting programming help and learning new concepts in natural language, with responses streamed in real time.
</p>

**✨ Key Features**

- Context-aware, multi-turn conversations with real-time streaming responses (SSE).
- Programming help: code generation, debugging and explanations of algorithms and errors.
- Chat management: multiple conversations, history, search, rename and delete.
- Stop or regenerate responses, copy messages and code snippets.
- Markdown rendering with syntax-highlighted code, dark and light mode, and a responsive layout.

**💻 Tech Stack**

`React.js` `JavaScript` `Vite` `CSS` `Node.js` `Express.js` `Server-Sent Events` `GroqCloud API`

<p>
  🌐 <b>Live:</b> <a href="https://orbit52.onrender.com/">Orbit.ai</a> &nbsp;|&nbsp;
  📦 <b>Code:</b> <a href="https://github.com/itsankit52/ANI-AI---Orbit">GitHub</a>
</p>

---

<div align="center">
  <h2>🔥 GitHub Streak</h2>
  <img src="https://streak-stats.demolab.com/?user=itsankit52&theme=tokyonight&hide_border=true&background=0D1117&ring=6366F1&fire=A855F7&currStreakLabel=818CF8" width="80%" alt="GitHub Streak" />
</div>

---

<div align="center">
  <h2>📈 Contribution Activity</h2>
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=itsankit52&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=818CF8&line=6366F1&point=A855F7" width="100%" alt="Contribution Graph" />
</div>

---

<div align="center">
  <h2>🤝 Connect With Me</h2>
  <p>Feel free to connect with me!</p>

  <a href="https://github.com/itsankit52">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://ankit5.netlify.app">
    <img src="https://img.shields.io/badge/Portfolio-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="mailto:ankitthakur960ak@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>

  <br/><br/>

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,50:6366F1,100:A855F7&height=100&section=footer" width="100%" />
</div>
