<!--
  Premium GitHub Profile README for Prajwal S (prajwalxai)
  Design language: Linear / Vercel / Raycast dark-minimal aesthetic (#0A0A0B · #27272A · #60A5FA)
  Patterns drawn from awesome-github-profile-readme:
    • Light/Dark aware custom SVG header (<picture>)
    • Restrained single-line typing subtitle (readme-typing-svg)
    • Code Mode engineering snapshot (YAML)
    • Collapsible <details> case studies for clean above-the-fold scannability
    • Color-matched dynamic GitHub Stats, Top Languages, Streak & Activity Graph
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Prajwal S — AI/ML Engineer" src="./assets/header-dark.svg" width="100%" />
</picture>

<br />

<div align="left">
  <a href="https://portfolio-prajwalxai.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-portfolio--prajwalxai.vercel.app-151619?style=flat-square&logo=vercel&logoColor=F5F5F5&labelColor=0A0A0B" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/prajwal-s-a59850207/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-151619?style=flat-square&logo=linkedin&logoColor=60A5FA&labelColor=0A0A0B" alt="LinkedIn" />
  </a>
  <a href="mailto:prajwal.s2002@gmail.com">
    <img src="https://img.shields.io/badge/Email-prajwal.s2002%40gmail.com-151619?style=flat-square&logo=gmail&logoColor=F5F5F5&labelColor=0A0A0B" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Focus-GenAI%20%7C%20RAG%20%7C%20AI%20Safety-151619?style=flat-square&labelColor=0A0A0B&color=1D4ED8" alt="Focus" />
</div>

<br />

<a href="https://portfolio-prajwalxai.vercel.app/">
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=400&size=14&duration=3200&pause=1400&color=60A5FA&vCenter=true&width=720&height=28&lines=Hybrid+RAG+%26+Retrieval+(BM25+%2B+Milvus+%2B+Re-ranking);LLM+Safety%2C+Red+Teaming+%26+OWASP+LLM+Top+10+Evaluation;Stateful+Agentic+Workflows+(LangGraph+%2B+Airflow+%2B+FastAPI);Shipping+production+AI+systems+beyond+prototypes"
    alt="Specialties typing animation"
  />
</a>

---

### `whoami.yml`

```yaml
name: Prajwal S
role: AI/ML Engineer
company: NetAnalytiks Technologies
location: Bengaluru, Karnataka, India

focus:
  - Production Generative AI & Hybrid RAG Architectures
  - LLM Evaluation, Adversarial Red Teaming & AI Safety (OWASP / NIST AI RMF)
  - Scalable FastAPI Microservices, Async Queues & Agentic Workflows

highlights:
  retrieval_precision: "+35% via hybrid dense-sparse RAG & RLHF feedback loops"
  hallucination_rate: "-40% across 3 production evaluation cycles"
  llm_safety_score: "92%+ post-remediation (DeepEval & RAGAS)"
  injection_defense: "95%+ blocked in real time (LLM Guard)"
  attack_surface: "-45% across 5+ evaluated LLMs & 30+ mapped vectors"
```

---

### Selected Production Systems

<details open>
<summary><b>01 · LLM Governance &amp; AI Safety Platform</b> — <i>Adversarial Red Teaming · DeepEval · LLM Guard</i></summary>
<br />

Engineered a comprehensive adversarial testing and evaluation framework for a US cybersecurity client, systematically stress-testing production LLMs against prompt injection, jailbreaks, data exfiltration, and role hijacking.

```text
Adversarial Suite (200+ cases) → Target LLMs (GPT-4 · Claude · LLaMA 3) → LLM Guard → DeepEval & RAGAS → MongoDB Audit Log (1,000+ runs)
```

- **92%+** safety scores post-remediation across 6+ DeepEval & RAGAS metrics
- **45%** reduction in vulnerability surface across 30+ unique attack vectors
- **95%+** of detected prompt injection & toxic content events blocked in real time
- Aligned with **OWASP LLM Top 10** and **NIST AI RMF** compliance guidelines

</details>

<details>
<summary><b>02 · Hybrid RAG Document QA System</b> — <i>LangChain · Milvus · BM25 · GPT-4</i></summary>
<br />

Production PDF question-answering architecture combining dense-sparse retrieval, semantic re-ranking, and RLHF-style feedback loops to ground enterprise answers and minimize hallucinations.

```text
PDF Ingestion → Structured Chunking → Hybrid Search (BM25 + Dense) → Milvus (10k+ chunks) → GPT-4 Synthesis → Feedback Loop
```

- **+35%** retrieval precision & **−40%** hallucination rates across 3 evaluation cycles
- **0.91** faithfulness · **0.88** contextual precision · **<500ms** retrieval latency

</details>

<details>
<summary><b>03 · AI Recruiting Assistant</b> — <i>LangChain · FastAPI · MongoDB</i></summary>
<br />

Full-stack Generative AI platform automating candidate screening, interview scheduling, and structured interviewer feedback using few-shot LLM prompting behind async FastAPI services.

```text
Resume Ingestion (500+/mo) → FastAPI Microservices → LangChain Scoring → Scheduling Automation → MongoDB
```

- **40%+** reduction in manual recruiter effort · **35%** faster time-to-hire

</details>

<details>
<summary><b>04 · AI-Powered ITSM Chatbot &amp; Agentic Workflows</b> — <i>LangGraph · Apache Airflow · FastAPI</i></summary>
<br />

Conversational IT/HR support assistant (`1,000+` monthly queries) with intelligent ticket triaging, paired with 3+ agentic AI orchestration PoCs and a reusable open-source LLM benchmarking framework.

```text
Employee Query / DAG Trigger → LangGraph Agents → CoT LLM Engine → RabbitMQ Async Queue → MLflow Telemetry
```

- Ticket resolution cut from **48 hours → under 6 hours** (`85%+` self-service rate)
- **60%** fewer manual pipeline steps across PoCs · **99.5%+** uptime across 4+ FastAPI microservices

</details>

---

### Technical Stack

<table>
  <tr>
    <td width="22%"><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-151619?style=flat-square&logo=python&logoColor=60A5FA" alt="Python" />
      <img src="https://img.shields.io/badge/SQL-151619?style=flat-square&logo=postgresql&logoColor=A1A1AA" alt="SQL" />
      <img src="https://img.shields.io/badge/Bash-151619?style=flat-square&logo=gnubash&logoColor=A1A1AA" alt="Bash" />
      <img src="https://img.shields.io/badge/JavaScript-151619?style=flat-square&logo=javascript&logoColor=F5F5F5" alt="JavaScript" />
    </td>
  </tr>
  <tr>
    <td><b>AI / GenAI</b></td>
    <td>
      <img src="https://img.shields.io/badge/LangChain-151619?style=flat-square&logo=langchain&logoColor=60A5FA" alt="LangChain" />
      <img src="https://img.shields.io/badge/LangGraph-151619?style=flat-square&logoColor=60A5FA" alt="LangGraph" />
      <img src="https://img.shields.io/badge/Milvus-151619?style=flat-square&logoColor=60A5FA" alt="Milvus" />
      <img src="https://img.shields.io/badge/Qdrant-151619?style=flat-square&logoColor=A1A1AA" alt="Qdrant" />
      <img src="https://img.shields.io/badge/Hugging_Face-151619?style=flat-square&logo=huggingface&logoColor=F5F5F5" alt="Hugging Face" />
      <img src="https://img.shields.io/badge/PyTorch-151619?style=flat-square&logo=pytorch&logoColor=A1A1AA" alt="PyTorch" />
    </td>
  </tr>
  <tr>
    <td><b>AI Safety &amp; Eval</b></td>
    <td>
      <img src="https://img.shields.io/badge/DeepEval-151619?style=flat-square&logoColor=60A5FA" alt="DeepEval" />
      <img src="https://img.shields.io/badge/RAGAS-151619?style=flat-square&logoColor=60A5FA" alt="RAGAS" />
      <img src="https://img.shields.io/badge/LLM_Guard-151619?style=flat-square&logoColor=F5F5F5" alt="LLM Guard" />
      <img src="https://img.shields.io/badge/OWASP_LLM_Top_10-151619?style=flat-square&logo=owasp&logoColor=A1A1AA" alt="OWASP LLM Top 10" />
      <img src="https://img.shields.io/badge/NIST_AI_RMF-151619?style=flat-square&logoColor=A1A1AA" alt="NIST AI RMF" />
    </td>
  </tr>
  <tr>
    <td><b>Backend &amp; MLOps</b></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-151619?style=flat-square&logo=fastapi&logoColor=60A5FA" alt="FastAPI" />
      <img src="https://img.shields.io/badge/MongoDB-151619?style=flat-square&logo=mongodb&logoColor=A1A1AA" alt="MongoDB" />
      <img src="https://img.shields.io/badge/RabbitMQ-151619?style=flat-square&logo=rabbitmq&logoColor=A1A1AA" alt="RabbitMQ" />
      <img src="https://img.shields.io/badge/Docker-151619?style=flat-square&logo=docker&logoColor=60A5FA" alt="Docker" />
      <img src="https://img.shields.io/badge/MLflow-151619?style=flat-square&logo=mlflow&logoColor=A1A1AA" alt="MLflow" />
      <img src="https://img.shields.io/badge/Apache_Airflow-151619?style=flat-square&logo=apacheairflow&logoColor=A1A1AA" alt="Apache Airflow" />
    </td>
  </tr>
</table>

---

### Experience & Education

| Period | Role | Organization |
| :--- | :--- | :--- |
| `Oct 2024 – Present` | **AI/ML Engineer** | NetAnalytiks Technologies · Bengaluru |
| `Dec 2024 – Sep 2025` | **AI/ML Engineer — AI Security & Eval** | US Cybersecurity Client (via NetAnalytiks) · Remote |
| `Aug 2024 – Oct 2024` | **Software Trainee** | NetAnalytiks Technologies · Bengaluru |
| `2020 – 2024` | **B.E., Information Science & Engineering** | RNS Institute of Technology · **9.12 / 10 CGPA (Top 5%)** |

---

### Live Activity

<div align="left">
  <img
    height="160"
    src="https://github-readme-stats.vercel.app/api?username=prajwalxai&show_icons=true&bg_color=0A0A0B&border_color=27272A&title_color=F5F5F5&text_color=A1A1AA&icon_color=60A5FA&ring_color=3B82F6&border_radius=10"
    alt="Prajwal S GitHub Stats"
  />
  <img
    height="160"
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=prajwalxai&layout=compact&bg_color=0A0A0B&border_color=27272A&title_color=F5F5F5&text_color=A1A1AA&langs_count=6&border_radius=10"
    alt="Top Languages"
  />
</div>

<br />

<div align="left">
  <img
    src="https://streak-stats.demolab.com/?user=prajwalxai&background=0A0A0B&border=27272A&stroke=27272A&ring=3B82F6&fire=60A5FA&currStreakNum=F5F5F5&currStreakLabel=60A5FA&sideNums=F5F5F5&sideLabels=A1A1AA&dates=71717A&border_radius=10"
    alt="Prajwal S Contribution Streak"
  />
</div>

<br />

<div align="left">
  <img
    width="100%"
    src="https://github-readme-activity-graph.vercel.app/graph?username=prajwalxai&bg_color=0A0A0B&color=A1A1AA&line=3B82F6&point=60A5FA&area=true&area_color=1D4ED8&hide_border=false&custom_title=Contribution%20Activity"
    alt="Prajwal S Contribution Activity Graph"
  />
</div>

---

<div align="left">
  <sub>Open to impactful AI/ML engineering roles, Generative AI collaborations, and LLM safety work · <a href="https://portfolio-prajwalxai.vercel.app/">portfolio-prajwalxai.vercel.app</a></sub>
</div>
