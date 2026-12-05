<div align="center">

<img src="./assets/banner.svg" alt="Vijayakumar S, AI / ML Engineer. Speech AI, LLMs, RAG and agents." width="100%"/>

<p>
<a href="mailto:vijay.aieng@gmail.com"><img src="https://img.shields.io/badge/Email-vijay.aieng@gmail.com-1D4ED8?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://linkedin.com/in/vijay-aieng"><img src="https://img.shields.io/badge/LinkedIn-vijay--aieng-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://www.vijayai.site"><img src="https://img.shields.io/badge/Portfolio-vijayai.site-0E7490?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
</p>

<p>
<img src="https://img.shields.io/badge/Voice_latency-under_500_ms-0E7490?style=for-the-badge" alt="Voice latency under 500 ms"/>
<img src="https://img.shields.io/badge/Infra_cost-30%25_lower-047857?style=for-the-badge" alt="Infrastructure cost 30 percent lower"/>
<img src="https://img.shields.io/badge/RAG_scale-1M%2B_documents-4338CA?style=for-the-badge" alt="RAG over 1M plus documents"/>
<img src="https://img.shields.io/badge/TTS-12_Indian_languages-1D4ED8?style=for-the-badge" alt="TTS for 12 languages"/>
<img src="https://img.shields.io/badge/Research-LIMMITS_2024_%26_2025-334155?style=for-the-badge" alt="Presented at LIMMITS 2024 and 2025"/>
</p>

</div>

<img src="./assets/h-about.svg" alt="About" width="100%"/>

I am an **AI / ML Engineer with 3.5+ years of experience**, based in Chennai, India. I build language, speech and retrieval systems and take them from idea to production.

My strongest area is **multilingual speech AI**: TTS, voice cloning, text normalization and diarization for Indian languages. I also build **LLM, RAG and agent systems** and care about the parts people skip: measuring before and after a change, testing failure paths, and keeping systems fast and cheap to run.

I currently work at **Tapaya Technologies LLP**.

<img src="./assets/h-focus.svg" alt="What I Am Focused On" width="100%"/>

| | Focus | What it means |
|---|---|---|
| 🎙️ | **Speech AI for Indian languages** | TTS, voice cloning, code-mixed text normalization (Tanglish, Manglish, Hinglish), speaker and language diarization |
| 🧠 | **LLM and RAG in production** | Low latency, measured quality, controlled cost, access control and audit logs |
| 🤖 | **Agents with clear limits** | Tool calling, memory, step limits and recovery when something fails |

<img src="./assets/h-experience.svg" alt="Work Experience" width="100%"/>

### AI / ML Engineer, Tapaya Technologies LLP
`Jul 2024 to Present` | `Remote, Kerala, India`

**Brahm Studio** (official company product): an AI website builder that generates React websites, similar in idea to Lovable and Onlook.

- Led the AI generation layer: a user describes a site in chat, and the system generates a complete **React (Vite, Tailwind CSS)** project, builds it and shows a live preview.
- Built multi-agent LLM pipelines and chat services in **FastAPI**: agent workflows, tool calling and RAG over project files, so generated code stays consistent across pages.
- Added conversation memory with **Supabase PostgreSQL and Qdrant**.
- Built pre-warmed **Docker** preview environments, live preview and project state sync. Redesigned canvas-to-code sync into an in-canvas code editor.
- The implementation is confidential, so I can only share this overview.

**Speech AI and research**

- Developed a complete multilingual **TTS system for Indian languages (12 languages)** by modifying and fine-tuning **Coqui TTS, YourTTS and XTTS-v2**. First-token latency under **200 ms**, and user satisfaction increased by **25%**.
- Built a **text normalization pipeline** for TTS and ASR data (Tanglish, Manglish, Hinglish).
- Built **speaker diarization and language diarization** for multilingual audio.
- Co-developed **Shabdh** (zero-shot voice cloning) and **EMOD** (emotion transfer for TTS). Presented at **LIMMITS 2024 and 2025**.

**Agents**

- Built multi-agent pipelines in **LangGraph and CrewAI** with tool calling and long-term memory, cutting manual workflow time by **60%**.

### Machine Learning Engineer Intern, Tapaya Technologies LLP
`Oct 2023 to Jun 2024`

- Fine-tuned ASR and TTS models on 50+ hours of multilingual data with LoRA and PEFT, reducing Word Error Rate by **18%**.

### Data Scientist Intern, Simplilearn
`Nov 2022 to Sep 2023`

- Built and evaluated 10+ supervised and deep learning models for classification, regression and NLP.

<img src="./assets/h-projects.svg" alt="Personal Projects" width="100%"/>

My own projects, built outside my job. Each repository has its own README.

| Project | What it does | Stack |
|---|---|---|
| [**Real-Time Voice Agent**](https://github.com/VijayAIeng/realtime-voice-agent) | Streaming speech-to-speech assistant | Whisper, Llama 3, XTTS-v2, WebSockets, Kubernetes |
| [**Hybrid RAG Platform**](https://github.com/VijayAIeng/hybrid-rag-platform) | Retrieval over 1M+ documents | BGE-M3, Weaviate, Neo4j, Qwen3-8B, vLLM, FastAPI |
| [**LLM Serving Gateway**](https://github.com/VijayAIeng/llm-serving-gateway) | Multi-tenant inference gateway | FastAPI, vLLM, Redis, Kubernetes, Prometheus, Grafana |
| [**Text-to-SQL Agent**](https://github.com/VijayAIeng/text-to-sql-agent) | Self-correcting SQL agent | LangGraph, PostgreSQL, FastAPI |
| [**LLM Fine-Tuning with LoRA and QLoRA**](https://github.com/VijayAIeng/llm-lora-finetuning) | Fine-tuning pipeline for an open-source LLM | PyTorch, Hugging Face PEFT, vLLM |

### 1. Real-Time Voice Agent

<img src="./assets/flow-voice.svg" alt="Voice agent pipeline: browser, VAD, Whisper, Llama 3, XTTS-v2, audio out" width="100%"/>

- Streams every stage (speech recognition, LLM, speech synthesis) instead of waiting for full outputs, which gives response time **under 500 ms**.
- GPU profiling, request batching and quantization cut infrastructure cost by **30%**.
- [View repository](https://github.com/VijayAIeng/realtime-voice-agent)

### 2. Hybrid RAG Platform

<img src="./assets/flow-rag.svg" alt="RAG pipeline: documents, BGE-M3, Weaviate and Neo4j, hybrid search, access check, Qwen3-8B" width="100%"/>

- Combines vector search with knowledge-graph context over **1M+ documents**.
- Includes access control and audit logging. Retrieval precision improved by **40%**.
- [View repository](https://github.com/VijayAIeng/hybrid-rag-platform)

### 3. LLM Serving Gateway

- Semantic caching, routing between smaller and larger models, per-team rate limits, failover and token streaming.
- Latency and throughput are tracked on Grafana dashboards.
- [View repository](https://github.com/VijayAIeng/llm-serving-gateway)

### 4. Text-to-SQL Agent

- Retrieves the relevant schema, writes and validates SQL, repairs its own errors and explains the result.
- Uses a read-only database user and query limits for safety.
- [View repository](https://github.com/VijayAIeng/text-to-sql-agent)

### 5. LLM Fine-Tuning with LoRA and QLoRA

- Dataset preparation, LoRA and QLoRA fine-tuning, evaluation against the base model, and serving with vLLM.
- [View repository](https://github.com/VijayAIeng/llm-lora-finetuning)

<img src="./assets/h-research.svg" alt="Research and Open Source" width="100%"/>

| Project | What it is | Links |
|---|---|---|
| **Shabdh** | Multilingual zero-shot voice cloning with disentangled speaker embeddings. **97.3%** speaker verification accuracy across 12+ languages. Submitted to LIMMITS 2025. | [GitHub](https://github.com/NN-Project-1/dis-Vector-Embedding) / [Demo](https://nn-project-1.github.io/dis-vector_web/) |
| **EMOD** | Zero-shot emotion transfer for expressive TTS, with controllable prosody and no per-emotion fine-tuning. | [GitHub](https://github.com/NN-Project-2/Emotion-TTS-Embeddings) / [Demo](https://nn-project-2.github.io/Emotion-TTS-web/) |

<img src="./assets/h-building.svg" alt="Currently Building" width="100%"/>

Personal projects in progress, to go deeper into how models work:

- **VIJI-LLM:** my own conversational language model as a modular Python project: data preparation, tokenizer, model layers, training, evaluation, inference and fine-tuning.
- **Text-to-image model:** a small latent diffusion transformer (DiT) sized for laptops, trained on a MacBook.
- **Agent framework:** a small Python framework with an Agent, Task and Crew style API that runs on local models.

<img src="./assets/h-stack.svg" alt="Tech Stack" width="100%"/>

<p align="center">
<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,fastapi,docker,kubernetes,aws,postgres,redis,mongodb,neo4j,grafana,prometheus,react,vite,tailwind,ts,js,git&perline=10" alt="Tech stack icons"/>
</p>

| Area | Tools |
|---|---|
| **LLMs and agents** | Transformers, LoRA, QLoRA, PEFT, vLLM, Ollama, LangChain, LangGraph, CrewAI, MCP |
| **Retrieval** | BGE-M3, Weaviate, Qdrant, ChromaDB, FAISS, Neo4j, hybrid search, reranking |
| **Speech** | Whisper, wav2vec 2.0, HuBERT, Coqui TTS, YourTTS, XTTS-v2, StyleTTS2, VITS |
| **ML and DL** | Python, PyTorch, TensorFlow, Hugging Face, scikit-learn, NumPy, pandas |
| **Backend and MLOps** | FastAPI, WebSockets, Docker, Kubernetes, MLflow, CI/CD, Prometheus, Grafana |
| **Data and cloud** | PostgreSQL, MongoDB, Redis, SQL, AWS (SageMaker, EC2) |
| **Web** | TypeScript, JavaScript, React, Vite, Tailwind CSS, Next.js |

<img src="./assets/h-stats.svg" alt="GitHub Activity" width="100%"/>

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=VijayAIeng&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=VijayAIeng&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</p>

<img src="./assets/h-how.svg" alt="How I Work" width="100%"/>

- I write the output contract first, then the code.
- I test failure paths first: bad input, dropped streams, unsafe paths.
- I keep secrets out of prompts and code, and ship an example env file.
- I build the thinnest working slice, then widen it.
- I measure before and after every change, so I know the real number.

<img src="./assets/h-education.svg" alt="Education" width="100%"/>

**B.E. in Computer Science and Engineering**
Sasurie Academy of Engineering, Coimbatore | 2016 to 2020 | CGPA 7.6 / 10

<img src="./assets/h-contact.svg" alt="Contact" width="100%"/>

<div align="center">

I am open to **AI / ML Engineer** roles. The best way to reach me is email.

<p>
<a href="mailto:vijay.aieng@gmail.com"><img src="https://img.shields.io/badge/Email_me-vijay.aieng@gmail.com-1D4ED8?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me"/></a>
<a href="https://linkedin.com/in/vijay-aieng"><img src="https://img.shields.io/badge/Connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"/></a>
</p>

</div>
