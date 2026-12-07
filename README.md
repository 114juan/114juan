<p align="center">
  <img src="./assets/header.svg" alt="Juan David Quijano — Forward Deployed AI Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://bentho.ai"><strong>bentho.ai</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/juan-david-quijano-bustos-b8bb45297">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:juandavidquijanobustos@gmail.com">juandavidquijanobustos@gmail.com</a> &nbsp;·&nbsp;
  <a href="https://github.com/114juan/quijano-dev">Portfolio Source (<code>quijano.dev</code>)</a> &nbsp;·&nbsp;
  <code>Colombia · Remote (EST)</code>
</p>

---

Forward Deployed AI Engineer and co-founder at [**Bentho**](https://bentho.ai) (`Jun 2026 – Present`), and **Data & AI Engineering** student at Universidad Santo Tomás Tunja (`Jan 2025 – Nov 2028`, 4.792/5.0 GPA, 100% scholarship, Premio Excelencia Tomasina 2025).

I specialize in extracting, centralizing, and analyzing public social and open-web data and turning messy operational bottlenecks into zero-friction AI products — from multi-tenant RAG pipelines, WhatsApp/Kommo CRM salesbots, and adaptive agentic UIs to on-prem GPU orchestration (local inference, quantization, and fine-tuning), Windows/CLI tooling, and edge/signal AI systems. End users should never be handed raw Excel dumps they cannot act on; every system is built for immediate operational use. Years of speedcubing — from 3×3 to Megaminx — shaped how I work: inspect the state, isolate repeating structure, and execute clean modular transitions.

---

### `01 / MODULAR ARCHITECTURE`

| Index | Domain | Focus |
| :--- | :--- | :--- |
| `S1` | **AI Agents & RAG** | Multi-tenant RAG, citation-verified extraction, evidence-grounded fact-checking, eval harnesses, MCP servers, context engineering, prompt caching & agent loop optimization |
| `S2` | **Forward Deployed Engineering** | Zero-friction operational products at [**Bentho**](https://bentho.ai) (`Jun 2026 – Present`), adaptive RSI agentic UIs, client delivery |
| `S3` | **Data & ML Pipelines** | Public social & open-web extraction pipelines (**MindTrack** & **Bentho**), sales-optimization ML & LightGBM (**Proyecto Everwood**, 16-student team lead), invoice OCR |
| `S4` | **Edge & Signal AI** | Wi-Fi CSI 3D tomography on 4× ESP32-S3 + Raspberry Pi (**Proyecto Tri**), YOLOv8/DeepFace PTZ, FFT vibration telemetry |
| `S5` | **GPU Infra, Local LLMs & DevTools** | Self-hosted multi-GPU inference, `GGUF`/`FP16`/`int8` quantization & fine-tuning (**Bentho** & **Hospital San Rafael × Living Labs**), autonomous RAG-to-video synthesis, hybrid local-GPU/API routing, offline Gemma 4 (**SEEDIA**), ONNX STT, `headroom-windows-c` |
| `S6` | **Research & Leadership** | Summer Research Fellow @ **Tecnológico de Monterrey (Programa Delfín)**, Research Leader @ **SYNTHESIS**, Researcher @ **SEEDIA** |

---

### `02 / FEATURED SYSTEMS`

| Repository | Index | Summary | Stack |
| :--- | :---: | :--- | :--- |
| [**`headroom-windows-c`**](https://github.com/114juan/headroom-windows-c) | `S5` | Native Windows port (`msvcrt.locking`, Keyring, `install.ps1`) and expanded fork of `headroom`: zero-token capacity tracker, spend-velocity dashboard, and conversation-preserving rotator for Claude, Codex, Grok & Antigravity CLIs | `Python` `Windows` `CLI` `AI DevTools` |
| [**`cite-lens`**](https://github.com/114juan/cite-lens) | `S1` | Zero-dependency citation verification, `[start-end s]` Whisper/Parakeet timestamp alignment, and strict zero-hallucination JSON extraction for LLM/RAG pipelines | `Python` `RAG` `Evals` `NLP` |
| [**`factcheck-lens`**](https://github.com/114juan/factcheck-lens) | `S1` | Evidence-grounded news & claim verification engine with entity-conflict deduplication, live URL redirect validation, two-stage geographic + LLM stance verification, bilingual (`EN`/`ES`) verdicts, and fallacy analysis | `Python` `FastAPI` `RAG` `NLP` |
| [**`voxcube-stt`**](https://github.com/114juan/voxcube-stt) | `S5` | PyTorch-free speech-to-text microservice combining ONNX Parakeet, Silero VAD anti-hallucination gating, in-memory `ffmpeg` normalization, and FastAPI | `Python` `ONNX` `FastAPI` `Docker` |
| [**`tri-captura-csi`**](https://github.com/triceraptor-Usta/tri-captura-csi) & [**`tri-localizacion-2d`**](https://github.com/triceraptor-Usta/tri-localizacion-2d) | `S4` | **Proyecto Tri (SYNTHESIS)**: Non-invasive Wi-Fi CSI 3D volumetric sensing across 4× ESP32-S3 nodes, a Raspberry Pi edge hub, and CavityVoxel-Former | `Python` `ESP32-S3` `Signal AI` |
| [**`Mosasaurus-FaceRec`**](https://github.com/114juan/Mosasaurus-FaceRec) | `S4` | **MOS**: Real-time facial recognition and automated ESP32 pan/tilt tracking across 10 containerized microservices | `YOLOv8` `DeepFace` `Docker` `Redis` `MQTT` |
| [**`Bill-Analyst`**](https://github.com/114juan/Bill-Analyst) | `S3` | Automated financial document pipeline for structured field extraction from PDF and image invoices | `Python` `OCR` `Document AI` |
| [**`Fisicosaurus-IoT`**](https://github.com/114juan/Fisicosaurus-IoT) | `S4` | Structural bridge vibration monitoring using ESP32, MPU6050, FFT spectral analysis, and ThingSpeak telemetry | `C++` `ESP32` `MATLAB` `Python` |
| [**`quijano-dev`**](https://github.com/114juan/quijano-dev) | `S2` | Bilingual (`EN` / `ES`) static engineering portfolio built for zero-dependency Cloudflare Pages deployment | `HTML5` `CSS3` `JavaScript` |

---

### `03 / PRODUCTION, RESEARCH & LEADERSHIP`

- [**Bentho**](https://bentho.ai) **— Co-founder & Forward Deployed AI Engineer** (`Jun 2026 – Present`): Leading engineering delivery across multi-tenant RAG platforms, WhatsApp/Kommo CRM salesbots, eval suites, MCP servers, and on-prem GPU inference/quantization infrastructure. Combines public social and open-web data extraction & centralization (drawing on techniques from the **Tec de Monterrey `MindTrack`** pipeline and **`factcheck-lens`**) with **agentic analysis**, **self-configurable / adaptive (RSI) interfaces**, and **interactive agentic UIs** — turning operational bottlenecks into zero-friction tools instead of raw spreadsheets or Excel dumps. Built an **autonomous RAG-to-video agentic pipeline** (image, video, and voice synthesis directly from RAG knowledge bases on self-hosted GPUs to eliminate external API dependency), plus **cache-hit optimization**, **context engineering**, **agent loop optimization**, and **hybrid local-GPU vs. frontier-API routing** to reduce token spend and API credit consumption.
- **Programa Delfín — 31st Research Summer, Tecnológico de Monterrey** (`Jun – Jul 2026`): Part of an international 6-person research team (Tecnológico de Monterrey, Universidad de Colima, USTA Colombia, a Data Science PhD candidate, project lead, and faculty advisor) on hospital-authorized, patient-consented mental-health pattern detection (**`MindTrack Data Pipeline`**). Co-engineered large-scale multi-platform **TikTok, Instagram, and Facebook** data extraction pipelines to assemble the ML training dataset.
- **Proyecto Everwood via Living Labs — Technical Lead** (`Apr – Sep 2026`): Led a **16-student engineering team** covering data cleaning and ML modeling for sales optimization; personally built and delivered the final **Microsoft LightGBM** optimal messaging-window model.
- **Hospital San Rafael × Living Labs — AI Hardware & GPU Infrastructure** (`Apr – Sep 2026`): Built and managed multi-GPU synchronization workflows for local LLM inference, model quantization (`GGUF`/`FP16`/`int8`), and fine-tuning workloads in healthcare.
- **SYNTHESIS (Research Leader) & SEEDIA (Researcher)**: Directing **Proyecto Tri** (Wi-Fi CSI 3D tomography on 4× ESP32-S3 + Raspberry Pi + CavityVoxel-Former) and developing an offline quantized **Gemma 4** tutoring app for rural schools.
- **Distinctions & Community**: **Premio Excelencia Tomasina 2025** (4.792/5.0 GPA, 100% scholarship), **2nd Place** Data Cleaning Hackathon, **6th Place** Programming Hackathon, **PlatziConf Bogotá** (`Aug 2026`), and AI Safety university speaker (`Nov 2026`).

---

### `04 / TECHNICAL STACK`

- **AI, ML & LLMs**: `Python` · `PyTorch` · `LightGBM` · `ONNX Runtime` · `RAG / Evals` · `Context Engineering` · `Prompt Caching` · `MCP` · `Quantization (GGUF/int8)` · `Fine-Tuning`
- **Backend & GPU Infra**: `FastAPI` · `Docker` · `GPU Orchestration` · `Hybrid Local/API Routing` · `Redis` · `PostgreSQL` · `Cloudflare Pages` · `Windows CLI`
- **Edge & Signal**: `ESP32 / ESP32-S3` · `Raspberry Pi` · `MQTT` · `MATLAB` · `FFT / Wi-Fi CSI`
- **Languages**: `Python` · `SQL` · `Java` · `C++` · `JavaScript` · `PowerShell`

---

### `05 / CONTACT`

- **Forward Deployed / Applied AI Engineering roles (Remote / EST)**: Reach out on [LinkedIn](https://www.linkedin.com/in/juan-david-quijano-bustos-b8bb45297) or at [`juandavidquijanobustos@gmail.com`](mailto:juandavidquijanobustos@gmail.com).
- **Scoped AI Automation, RAG, or WhatsApp CRM Sprints**: Send your workflow bottleneck and target timeline via [email](mailto:juandavidquijanobustos@gmail.com).
