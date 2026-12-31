<div align="center">
  <img src="https://github.com/user-attachments/assets/0a9b02b1-8dd7-430d-a7d2-ea51b32c4507" alt="Shubham Kumar, AI Engineer" width="100%" />

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=700&height=40&lines=LLM+%26+RAG+Systems+with+Evaluation;Multi-Agent+LangGraph+Pipelines;Role-Based+Access+Control+for+RAG;Computer+Vision+with+YOLO11+on+CPU" alt="LLM and RAG systems, LangGraph pipelines, access control, computer vision" />

  <p><b>B.Tech CSE (AI &amp; ML) · Class of 2026</b><br/>
  Open to entry-level AI / GenAI Engineer roles · Delhi NCR or relocation</p>

  <a href="https://www.linkedin.com/in/shubhamkumar-aiml/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:shubhamjhanjhot333k@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B0F19,50:0EA5E9,100:0B0F19&height=3" width="100%" alt="" />

I build LLM applications and test how they behave: RAG systems with query-time access control, multi-agent pipelines and real-time computer vision tools.

## About Me
 
I’m an AI engineer who builds LLM applications and then tests how they behave. My work covers RAG with query-time access control, LangGraph agent pipelines and computer vision that runs on a CPU.
 
- **What I check:** whether answers cite the right source, whether a role can reach restricted data, and where the time goes in a pipeline
- **One example:** I traced a slow agent pipeline to repeated LLM client setup and cut its run time from about 70s to 9s
- **Looking for:** an entry-level AI / GenAI Engineer role where I can build and evaluate these systems


## Featured Projects

### 🔐 [Enterprise RAG Chatbot](https://github.com/shubham333k/Enterprise_RAG_Chatbot)
Multi-document RAG with role-based access enforced at vector query time, plus PII masking.

**Result:** 0 restricted chunks retrieved in 10 cross-role queries (10/10 would have leaked without the filter) · 43 Pytest tests<br/>
<sub><b>Stack:</b> FastAPI · LangChain · ChromaDB · Multi-LLM</sub>

### 🩺 [MedNavigator AI](https://github.com/shubham333k/MedNavigator-AI)
Educational clinical RAG project with a LangGraph diagnostic agent, RBAC and HIPAA-aligned controls. Not for medical use.

**Result:** 12/12 test answers cited the expected source (12 questions, 5 documents) · 2.3s median latency · 14 Pytest tests<br/>
<sub><b>Stack:</b> LangGraph · ChromaDB · Gemini · FastAPI · Next.js</sub>

### 🎙️ [ActionScribe](https://github.com/shubham333k/ActionScribe)
4-agent LangGraph pipeline: meeting audio → prioritized action items → Notion and Slack.

**Result:** 12/12 action items with correct owners and 9/9 explicit deadlines on 5 test transcripts · ~9s median end to end (n=4) · 15 Pytest tests<br/>
**Fix:** cut run time from about 70s to 9s by sharing one LLM client across agents<br/>
[**Live demo**](https://actionscribe-gkhtcwmcsqnzyqykchfzc9.streamlit.app/)<br/>
<sub><b>Stack:</b> LangGraph · Groq Whisper · FastAPI · Streamlit</sub>

### 🚦 [UrbanFlow](https://github.com/shubham333k/UrbanFlow)
CPU-only traffic analysis: vehicle counting, adaptive signals and lane violation detection.

**Result:** 13.6 FPS median frame processing, 8.4 FPS end to end (768x432 clip, 4-core Intel CPU)<br/>
[**Live demo**](https://urbanflow-nrymomj4g9edgwhexv9jer.streamlit.app/)<br/>
<sub><b>Stack:</b> YOLO11n · OpenCV · Streamlit</sub>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B0F19,50:0EA5E9,100:0B0F19&height=3" width="100%" alt="" />

## Tech Stack

**GenAI & Agents**<br/>
<img src="https://img.shields.io/badge/LangGraph-0B0F19?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/LangChain-0B0F19?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/RAG%20%26%20ChromaDB-0B0F19?style=flat-square" alt="RAG &amp; ChromaDB" />
<img src="https://img.shields.io/badge/Gemini-0B0F19?style=flat-square&logo=googlegemini&logoColor=38BDF8" alt="Gemini" />
<img src="https://img.shields.io/badge/Groq-0B0F19?style=flat-square" alt="Groq" />
<img src="https://img.shields.io/badge/OpenAI-0B0F19?style=flat-square" alt="OpenAI" />
<img src="https://img.shields.io/badge/Whisper-0B0F19?style=flat-square" alt="Whisper" />
<img src="https://img.shields.io/badge/LLM%20Evaluation-0B0F19?style=flat-square" alt="LLM Evaluation" />

**Computer Vision**<br/>
<img src="https://img.shields.io/badge/YOLO11-0B0F19?style=flat-square" alt="YOLO11" />
<img src="https://img.shields.io/badge/OpenCV-0B0F19?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
<img src="https://img.shields.io/badge/Object%20Detection%20%26%20Tracking-0B0F19?style=flat-square" alt="Object Detection &amp; Tracking" />

**Backend & DevOps**<br/>
<img src="https://img.shields.io/badge/FastAPI-0B0F19?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" />
<img src="https://img.shields.io/badge/JWT%20%26%20RBAC-0B0F19?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT &amp; RBAC" />
<img src="https://img.shields.io/badge/Docker-0B0F19?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
<img src="https://img.shields.io/badge/GitHub%20Actions-0B0F19?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Streamlit-0B0F19?style=flat-square&logo=streamlit&logoColor=FF4B4B" alt="Streamlit" />
<img src="https://img.shields.io/badge/Next.js-0B0F19?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />

**Languages & Data**<br/>
<img src="https://img.shields.io/badge/Python-0B0F19?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
<img src="https://img.shields.io/badge/SQL-0B0F19?style=flat-square" alt="SQL" />
<img src="https://img.shields.io/badge/Pandas-0B0F19?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
<img src="https://img.shields.io/badge/NumPy-0B0F19?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
<img src="https://img.shields.io/badge/Scikit--learn-0B0F19?style=flat-square&logo=scikitlearn&logoColor=F7931E" alt="Scikit-learn" />

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B0F19,50:0EA5E9,100:0B0F19&height=3" width="100%" alt="" />

## Experience & Achievements

- 🏆 **Smart India Hackathon 2025:** internal round finalist with SatyaCheck, an AI fact-checker for Instagram Reels
- 💼 **Nexdew Technologies:** Full Stack Developer Intern (Jul – Aug 2025), live web application projects
- 💼 **CodSoft:** Python Programming Intern (Apr – May 2024), built 3 Python applications

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,100:6366F1&height=100&section=footer" width="100%" alt="" />
