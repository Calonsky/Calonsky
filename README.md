<div align="center">

```
██████╗ ██╗   ██╗██╗      ███████╗ █████╗ ██████╗
██╔══██╗██║   ██║██║      ██╔════╝██╔══██╗██╔══██╗
██████╔╝██║   ██║██║      ███████╗███████║██████╔╝
██╔═══╝ ██║   ██║██║      ╚════██║██╔══██║██╔══██╗
██║     ╚██████╔╝███████╗ ███████║██║  ██║██║  ██║
╚═╝      ╚═════╝ ╚══════╝ ╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝
```

### **Making 36B parameter AI models run on your laptop.**

[![GitHub followers](https://img.shields.io/github/followers/Calonsky?style=for-the-badge&color=0d1117&labelColor=161b22&logo=github)](https://github.com/Calonsky)
[![](https://img.shields.io/badge/Project-Pulsar-blueviolet?style=for-the-badge&logo=atom&logoColor=white)](https://github.com/Calonsky/pulsar)

</div>

---

<img align="right" width="380" src="https://github-readme-stats.vercel.app/api?username=Calonsky&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=c792ea&icon_color=82aaff&text_color=cdd6f4" />

### 🧠 About me

- 🔭 Building **[Pulsar](https://github.com/Calonsky/pulsar)** — local AI inference engine
- ⚡ Obsessed with running **massive models on consumer hardware**
- 🛠 Working at the intersection of **systems programming** and **AI**
- 🎯 Goal: 36B parameter MoE models at **real-time speeds** on a mid-range PC
- 🌍 Turning AI from a cloud luxury into a **local utility**

<br clear="right"/>

---

## 🚀 Pulsar — Flagship Project

<div align="center">

> *A local AI inference engine built for people without data-center budgets.*

</div>

```
┌─────────────────────────────────────────────────────────────────┐
│                        PULSAR ARCHITECTURE                      │
├──────────────┬──────────────────────────────────────────────────┤
│  Interface   │  TUI (Textual)  ·  CLI  ·  Desktop App (Tauri)   │
├──────────────┼──────────────────────────────────────────────────┤
│  Integrations│  Telegram Bot  ·  RAG (ChromaDB)  ·  OpenAI API  │
├──────────────┼──────────────────────────────────────────────────┤
│  Launcher    │  HW Scanner  ·  Model Downloader  ·  Config Mgr  │
├──────────────┼──────────────────────────────────────────────────┤
│  Core Engine │  CUDA  ·  Vulkan  ·  CPU  (C / GGUF)             │
├──────────────┼──────────────────────────────────────────────────┤
│  Storage     │  GPU VRAM (hot)  ·  RAM (warm)  ·  NVMe (cold)   │
└──────────────┴──────────────────────────────────────────────────┘
```

**How it works:** Pulsar uses *expert offloading* — in Mixture-of-Experts models only ~15% of parameters activate per token. Hot experts live on the GPU, warm ones in RAM, cold ones stream from NVMe. A 36B model fits where it previously couldn't.

| Model | Type | Size | Min RAM | Speed (est.) |
|-------|------|------|---------|--------------|
| Qwen3-30B-A3B | MoE | 15.2 GB | 16 GB | ~8 tok/s |
| DeepSeek-V3-Flash | MoE | 12 GB | 16 GB | ~6 tok/s |
| OLMoE-7B | MoE | 4 GB | 6 GB | ~25 tok/s |
| Qwen3-14B | Dense | 8.5 GB | 12 GB | ~12 tok/s |
| Qwen3-8B | Dense | 5 GB | 8 GB | ~20 tok/s |

[![View Pulsar](https://img.shields.io/badge/→_View_Pulsar-blueviolet?style=for-the-badge&logo=atom)](https://github.com/Calonsky/pulsar)
[![Star](https://img.shields.io/github/stars/Calonsky/pulsar?style=for-the-badge&color=yellow&logo=github)](https://github.com/Calonsky/pulsar/stargazers)

---

## 🛠 Tech Stack

<div align="center">

**Systems & AI Core**

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Vulkan](https://img.shields.io/badge/Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)

**Application Layer**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=for-the-badge&logo=tauri&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

**AI / ML**

![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=for-the-badge&logoColor=white)
![GGUF](https://img.shields.io/badge/GGUF-int4%2Fint8-brightgreen?style=for-the-badge)

</div>

---

<div align="center">

**"The best AI is the one that runs on your machine."**

[![github](https://img.shields.io/badge/Follow_@Calonsky-181717?style=for-the-badge&logo=github)](https://github.com/Calonsky)

</div>
