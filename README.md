<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E293B,100:312E81&height=190&section=header&text=Prakhar%20Pragyan%20Chaubey&fontSize=38&fontColor=F8FAFC&fontAlignY=38&desc=AI%2FML%20Engineer%20%E2%80%A2%20Agentic%20LLMs%20%26%20RAG%20%E2%80%A2%20Streaming%20ASR%20%26%20Edge%20ML&descSize=16&descAlignY=60&descColor=CBD5E1&animation=fadeIn" width="100%" alt="Prakhar Pragyan Chaubey Banner" />

<!-- Quick Action Badges -->
<p>
  <a href="./Prakhar_Pragyan_Chaubey_Resume.pdf">
    <img src="https://img.shields.io/badge/Resume-Download_PDF-4F46E5?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Download Resume" />
  </a>
  <a href="https://linkedin.com/in/prakhar-b045b91ab">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:prakharpragyan1000@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://piebytwo-maft.hf.space">
    <img src="https://img.shields.io/badge/Live_Demo-AlphaSense_AI-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000000" alt="AlphaSense AI Demo" />
  </a>
</p>

<p>
  <sub>Ghaziabad, India &nbsp;•&nbsp; IEEE Published Researcher &nbsp;•&nbsp; B.Tech CSE, July 2026 &nbsp;•&nbsp; Open to Full-Time AI/ML Roles</sub>
</p>

</div>

---

## About

I build **production AI systems** that balance **accuracy, latency, and cost** — from quantized on-device models running at `$0` cloud GPU cost to multi-agent LLM/RAG pipelines and low-latency streaming speech backends.

- **Currently:** Machine Learning Engineer at **Mayonix Innovation** (Remote, Feb 2026 – Present) — shipping 5 AI apps spanning 200+ modules across 11 languages with quantized TFLite/NNAPI pipelines (`59.4–97.4%` smaller, `≤50 ms` latency budget).
- **Focus Areas:** Agentic LLM workflows (`LangChain`, `LangGraph`, `FAISS`), streaming ASR (`FastAPI` WebSockets, `faster-whisper`, Deepgram), 4-bit LoRA SLM fine-tuning, and computer vision.
- **Research:** Published at **IEEE WAMS 2025** and **INCSTIC 2025 (Accepted)**.

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 AlphaSense AI</h3>
      <p><b>Agentic RAG &amp; Multi-Modal Forecasting</b></p>
      <p>Multi-agent system built with LangChain, LangGraph, Gemini API, and FAISS dense-embedding RAG over FastAPI microservices with SHAP, MLflow, Prefect, and Docker/K8s. Includes a 4.5M-param TFT + BiMamba + GAT model.</p>
      <p><b>Impact:</b> <code>67.1%</code> directional accuracy • <code>85.2%</code> return • <code>0.98</code> Sharpe • <code>1.36</code> Sortino • <code>−10.9%</code> max DD (142 walk-forward trades)</p>
      <p>
        <a href="https://piebytwo-maft.hf.space"><img src="https://img.shields.io/badge/Live_Demo-HF_Spaces-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Live Demo" /></a>
      </p>
      <sub>Python • LangChain • LangGraph • FAISS • FastAPI • PyTorch</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🎙️ InvestKode Voice ASR</h3>
      <p><b>Low-Latency Indian Financial Streaming ASR</b></p>
      <p>FastAPI WebSocket streaming pipeline supporting Deepgram Nova-3, Sarvam Saaras v4, and a zero-key local <code>faster-whisper</code> (<code>int8</code> + adaptive RMS VAD) fallback with LocalAgreement-2 stabilization and a <code>1.16 ms P50</code> deterministic normalizer.</p>
      <p><b>Impact:</b> FTA <code>54.5% → 97.7%</code> (43/44) • WER <code>37.6% → 2.4%</code> • <code>465.8 ms P50</code> lag • <code>0</code> false edits on negative-control prose</p>
      <p>
        <a href="https://github.com/pieby2/Finance"><img src="https://img.shields.io/badge/GitHub-pieby2%2FFinance-181717?style=flat-square&logo=github" alt="Repo" /></a>
      </p>
      <sub>Python • FastAPI • WebSockets • Deepgram • faster-whisper</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏥 Medical LLM</h3>
      <p><b>Cost-Efficient 4-Bit SLM Fine-Tuning</b></p>
      <p>End-to-end instruction fine-tuning of <b>Llama 3.2-1B-Instruct</b> with 4-bit quantization, Unsloth, LoRA (<code>r=16, α=16</code>), TRL <code>SFTTrainer</code>, and 8-bit AdamW across 4,428 train / 492 test JSONL samples with confusion-matrix diagnostics.</p>
      <p><b>Impact:</b> Training loss <code>3.197 → 0.067</code> in <code>~4 min</code> (300 steps)</p>
      <p>
        <a href="https://github.com/pieby2/medical-llm"><img src="https://img.shields.io/badge/GitHub-pieby2%2Fmedical--llm-181717?style=flat-square&logo=github" alt="Repo" /></a>
      </p>
      <sub>PyTorch • Hugging Face • Unsloth • LoRA • TRL • PEFT</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Talent Market Scout</h3>
      <p><b>Human-in-the-Loop LangGraph Agent</b></p>
      <p>Turns hiring briefs into evidence-backed market reports covering demand, disclosed compensation (median &amp; IQR), canonicalized skills, and full audit trails—cleanly splitting LLM reasoning from deterministic Python computation.</p>
      <p>
        <a href="https://github.com/pieby2/cio"><img src="https://img.shields.io/badge/GitHub-pieby2%2Fcio-181717?style=flat-square&logo=github" alt="Repo" /></a>
      </p>
      <sub>Python • LangGraph • LangChain • Pydantic • Structured Output</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ LogicBoard</h3>
      <p><b>Browser-Based Embedded AI Workbench</b></p>
      <p>Visual node-based Finite State Machine editor for designing, simulating, and generating firmware (C++, Python, Rust, Verilog) for MCUs and FPGAs via a multi-agent AI pair-programming architecture.</p>
      <p>
        <a href="https://logic-board.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel" alt="Live Demo" /></a>
        <a href="https://github.com/pieby2/LogicBoard"><img src="https://img.shields.io/badge/GitHub-pieby2%2FLogicBoard-181717?style=flat-square&logo=github" alt="Repo" /></a>
      </p>
      <sub>TypeScript • Multi-Agent AI • FSM • Embedded Codegen</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🔬 Vision-Mamba CT-MRI Fusion</h3>
      <p><b>Unsupervised Medical Image Fusion (INCSTIC 2025)</b></p>
      <p>Multi-scale, dual-encoder architecture using Vision-Mamba (state-space model) encoders for artifact-free CT-MRI reconstruction. Companion research accepted at <b>INCSTIC 2025</b>.</p>
      <p>
        <a href="https://github.com/pieby2/Image_Fusion"><img src="https://img.shields.io/badge/GitHub-pieby2%2FImage__Fusion-181717?style=flat-square&logo=github" alt="Repo" /></a>
      </p>
      <sub>PyTorch • Vision-Mamba • Log-Gabor • Wavelets</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>More Selected Builds</b> (Memora, ProofDrift, F1 Race Predictor)</summary>
<br />

| Project | What it does | Stack | Links |
| :--- | :--- | :--- | :--- |
| **Memora (`CM`)** | AI PDF-to-flashcard engine with OCR fallback, spaced repetition, and analytics | FastAPI, React, PostgreSQL, Redis, Groq | [Live Demo](https://memora-pied.vercel.app) · [GitHub](https://github.com/pieby2/CM) |
| **ProofDrift (`gates`)** | Verifies Jira ticket history to prevent stale QA sign-offs after reopened tasks | TypeScript, Workflow Guardrails | [GitHub](https://github.com/pieby2/gates) |
| **F1 Race Predictor** | Gradient boosting ensembles over `170+` features with walk-forward CV & EKS deploy | FastAPI, scikit-learn, FastF1, Docker, AWS | [GitHub](https://github.com/pieby2/F1) |

</details>

---

## Experience

**Machine Learning Engineer — Mayonix Innovation** *(Remote · Feb 2026 – Present)*
- Engineered on-device pipelines (MediaPipe 3D, quantized TFLite/NNAPI MoveNet & SSD MobileNet V2), cutting model footprints by **59.4–97.4%** and holding a **50 ms latency budget (20+ FPS)** at **\$0 cloud GPU cost**.
- Built modular Python services and structured JSON/REST APIs for evaluation, telemetry, and content workflows — reducing pre-inference image payloads by **93.75%** with `0.5`-IoU NMS and a `32×32` spatial grid.
- Shipped AI apps (*Math Tutor, Magic Pencil, MagicFill*) spanning **200+ modules across 11 languages**, pairing an offline Hinglish/en-IN voice assistant (44 classes) with a 4-level adaptive engine.
- Maintained reliability across **5 shipped AI apps** with automated testing, SQLite latency telemetry, Firebase Crashlytics, and GitHub Actions CI/CD.

**Computer Vision Engineer — Independent / Freelance** *(Remote · Sep 2025 – Jan 2026)*
- Built a cattle biometric verification system (`ResNet`, `ArcFace`, `YOLO`, `GrabCut`) achieving **100% closed-set accuracy** at **0.5% false positive rate**.
- Delivered a multimodal student verification pipeline (face + speech) and an AWS-deployed visual pattern search engine for top-5 similarity recommendations.

---

## Technical Stack

<p>
  <b>Languages:</b><br />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
</p>

<p>
  <b>GenAI, Agents &amp; Fine-Tuning:</b><br />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-0F172A?style=flat-square" />
  <img src="https://img.shields.io/badge/FAISS-4F46E5?style=flat-square" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=000" />
  <img src="https://img.shields.io/badge/LoRA%20%2F%20PEFT%20%2F%20TRL-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/Unsloth-334155?style=flat-square" />
  <img src="https://img.shields.io/badge/LlamaIndex-1E293B?style=flat-square" />
</p>

<p>
  <b>ML, Speech, Vision &amp; Backend:</b><br />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow_Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square" />
  <img src="https://img.shields.io/badge/faster--whisper-0F172A?style=flat-square" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/WebSockets-1E293B?style=flat-square" />
</p>

<p>
  <b>Cloud, Data &amp; MLOps:</b><br />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Prefect-070E10?style=flat-square" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
</p>

---

## Publications

- **R. K. Arya, P. P. Chaubey, et al. (2025).** *Machine Learning-Ready Computer-Aided Butler Matrix Designer.* **IEEE Workshop on Antenna and Microwave Systems (WAMS)**, Chennai, India.
- **P. P. Chaubey, et al. (2025).** *Log-Gabor and Wavelet-Based Transform for Enhanced CT-MRI Image Fusion.* **INCSTIC 2025** *(Accepted)*.

---

## Education

- **B.Tech in Computer Science & Engineering** — *ABES Engineering College, Ghaziabad* · **July 2026**
- **Higher Secondary Certificate (Class XII)** — *Army Public School, Lucknow* · **2022**

---

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=pieby2&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0F172A&title_color=818CF8&icon_color=6366F1&text_color=E2E8F0" height="165" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=pieby2&layout=compact&theme=tokyonight&hide_border=true&bg_color=0F172A&title_color=818CF8&text_color=E2E8F0" height="165" alt="Top Languages" />

<br /><br />
<sub>📄 <a href="./Prakhar_Pragyan_Chaubey_Resume.pdf"><b>View full Resume (PDF)</b></a> &nbsp;•&nbsp; Always happy to chat about applied AI, ML systems, and interesting engineering problems.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:312E81,50:1E293B,100:0F172A&height=100&section=footer" width="100%" alt="Footer" />

</div>
