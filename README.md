# Vijayakumar S

**AI / ML Engineer** | Chennai, India | 3.5+ years of experience

I build language, speech and retrieval systems and take them from idea to production. My work is mostly in LLM applications, multilingual speech (TTS and ASR), RAG and agents.

[Email](mailto:vijay.aieng@gmail.com) | [LinkedIn](https://linkedin.com/in/vijay-aieng) | [Portfolio](https://www.vijayai.site) | [GitHub](https://github.com/VijayAIeng)

---

## What I am focused on

- **Speech AI for Indian languages:** TTS, voice cloning, text normalization and diarization for multilingual and code-mixed audio.
- **LLM and RAG systems that run in production:** low latency, measured quality, controlled cost.
- **Agents with clear limits:** tools, memory, step limits and recovery when something fails.

I care about the parts people skip: measuring before and after a change, testing failure paths, and keeping systems fast and cheap to run.

---

## Work experience

### AI / ML Engineer, Tapaya Technologies LLP (Jul 2024 to Present, Remote)

**Brahm Studio** (official company product): an AI website builder that generates React websites, similar in idea to Lovable and Onlook.

- Led the AI generation layer: a user describes a site in chat, and the system generates a complete React (Vite, Tailwind CSS) project, builds it and shows a live preview.
- Built multi-agent LLM pipelines and chat services in FastAPI: agent workflows, tool calling and RAG over project files, so generated code stays consistent across pages.
- Added conversation memory with Supabase PostgreSQL and Qdrant.
- Built pre-warmed Docker preview environments, live preview and project state sync. Redesigned canvas-to-code sync into an in-canvas code editor.
- The implementation is confidential, so I can only share this overview.

**Speech AI and research**

- Developed a complete multilingual TTS system for Indian languages (12 languages) by modifying and fine-tuning Coqui TTS, YourTTS and XTTS-v2. First-token latency is under 200 ms, and user satisfaction increased by 25%.
- Built a text normalization pipeline for TTS and ASR data (Tanglish, Manglish, Hinglish).
- Built speaker diarization and language diarization for multilingual audio.
- Co-developed **Shabdh** (zero-shot voice cloning) and **EMOD** (emotion transfer for TTS). Presented at LIMMITS 2024 and 2025.

**Agents**

- Built multi-agent pipelines in LangGraph and CrewAI with tool calling and long-term memory, cutting manual workflow time by 60%.

### Machine Learning Engineer Intern, Tapaya Technologies LLP (Oct 2023 to Jun 2024)

- Fine-tuned ASR and TTS models on 50+ hours of multilingual data with LoRA and PEFT, reducing Word Error Rate by 18%.

### Data Scientist Intern, Simplilearn (Nov 2022 to Sep 2023)

- Built and evaluated 10+ supervised and deep learning models for classification, regression and NLP.

---

## Personal projects

These are my own projects, built outside my job. Each repository has its own README.

| Project | What it does | Stack |
|---|---|---|
| [Real-Time Voice Agent](https://github.com/VijayAIeng/realtime-voice-agent) | Streaming speech-to-speech assistant | Whisper, Llama 3, XTTS-v2, WebSockets, Kubernetes |
| [Hybrid RAG Platform](https://github.com/VijayAIeng/hybrid-rag-platform) | Retrieval over 1M+ documents | BGE-M3, Weaviate, Neo4j, Qwen3-8B, vLLM, FastAPI |
| [LLM Serving Gateway](https://github.com/VijayAIeng/llm-serving-gateway) | Multi-tenant inference gateway | FastAPI, vLLM, Redis, Kubernetes, Prometheus, Grafana |
| [Text-to-SQL Agent](https://github.com/VijayAIeng/text-to-sql-agent) | Self-correcting SQL agent | LangGraph, PostgreSQL, FastAPI |
| [LLM Fine-Tuning with LoRA and QLoRA](https://github.com/VijayAIeng/llm-lora-finetuning) | Fine-tuning pipeline for an open-source LLM | PyTorch, Hugging Face PEFT, vLLM |

### Details

**Real-Time Voice Agent**
- Streams every stage (speech recognition, LLM, speech synthesis) instead of waiting for full outputs, which gives response time under 500 ms.
- GPU profiling, request batching and quantization cut infrastructure cost by 30%.

**Hybrid RAG Platform**
- Combines vector search with knowledge-graph context over more than 1 million documents.
- Includes access control and audit logging. Retrieval precision improved by 40%.

**LLM Serving Gateway**
- Semantic caching, routing between smaller and larger models, per-team rate limits, failover and token streaming.
- Latency and throughput are tracked on Grafana dashboards.

**Text-to-SQL Agent**
- Retrieves the relevant schema, writes and validates SQL, repairs its own errors and explains the result.
- Uses a read-only database user and query limits for safety.

**LLM Fine-Tuning with LoRA and QLoRA**
- Dataset preparation, LoRA and QLoRA fine-tuning, evaluation against the base model, and serving with vLLM.

---

## Research and open source

| Project | What it is | Links |
|---|---|---|
| **Shabdh** | Multilingual zero-shot voice cloning with disentangled speaker embeddings. 97.3% speaker verification accuracy across 12+ languages. Submitted to LIMMITS 2025. | [GitHub](https://github.com/NN-Project-1/dis-Vector-Embedding) / [Demo](https://nn-project-1.github.io/dis-vector_web/) |
| **EMOD** | Zero-shot emotion transfer for expressive TTS, with controllable prosody and no per-emotion fine-tuning. | [GitHub](https://github.com/NN-Project-2/Emotion-TTS-Embeddings) / [Demo](https://nn-project-2.github.io/Emotion-TTS-web/) |

---

## Currently building

Personal projects in progress, to go deeper into how models work:

- **VIJI-LLM:** my own conversational language model as a modular Python project: data preparation, tokenizer, model layers, training, evaluation, inference and fine-tuning.
- **Text-to-image model:** a small latent diffusion transformer (DiT) sized for laptops, trained on a MacBook.
- **Agent framework:** a small Python framework with an Agent, Task and Crew style API that runs on local models.

---

## Tech stack

| Area | Tools |
|---|---|
| LLMs and agents | Transformers, LoRA, QLoRA, PEFT, vLLM, Ollama, LangChain, LangGraph, CrewAI, MCP |
| Retrieval | BGE-M3, Weaviate, Qdrant, ChromaDB, FAISS, Neo4j, hybrid search, reranking |
| Speech | Whisper, wav2vec 2.0, HuBERT, Coqui TTS, YourTTS, XTTS-v2, StyleTTS2, VITS |
| ML and DL | Python, PyTorch, TensorFlow, Hugging Face, scikit-learn, NumPy, pandas |
| Backend and MLOps | FastAPI, WebSockets, Docker, Kubernetes, MLflow, CI/CD, Prometheus, Grafana |
| Data and cloud | PostgreSQL, MongoDB, Redis, SQL, AWS (SageMaker, EC2) |
| Web | TypeScript, JavaScript, React, Vite, Tailwind CSS, Next.js |

---

## How I work

- I write the output contract first, then the code.
- I test failure paths first: bad input, dropped streams, unsafe paths.
- I keep secrets out of prompts and code, and ship an example env file.
- I build the thinnest working slice, then widen it.
- I measure before and after every change, so I know the real number.

---

## Education

**B.E. in Computer Science and Engineering**, Sasurie Academy of Engineering, Coimbatore (2016 to 2020), CGPA 7.6 / 10

---

## Contact

I am open to AI / ML Engineer roles. The best way to reach me is email: [vijay.aieng@gmail.com](mailto:vijay.aieng@gmail.com)
