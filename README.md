<div align="center">

# Hey, I'm Calonsky 👋

**Systems developer · AI enthusiast · Building things that shouldn't work on consumer hardware**

[![GitHub followers](https://img.shields.io/github/followers/Calonsky?style=for-the-badge&color=0d1117&labelColor=161b22&logo=github)](https://github.com/Calonsky)
[![](https://img.shields.io/badge/Project-Pulsar-blueviolet?style=for-the-badge&logo=atom&logoColor=white)](https://github.com/Calonsky/pulsar)

</div>

---

<img align="right" width="380" src="https://github-readme-stats.vercel.app/api?username=Calonsky&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=c792ea&icon_color=82aaff&text_color=cdd6f4" />

### 🧠 Who I am

- 🛠 I build **tools at the intersection of systems programming and AI**
- ⚡ I care about **performance, accessibility, and running things locally**
- 🔭 Currently focused on **local AI inference** — no cloud, no subscriptions
- 🎯 My philosophy: powerful tech should run **on your machine**, not someone else's
- 🌍 I like turning complex research into **software people can actually use**

<br clear="right"/>

---

### 🛠 Tech Stack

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

## 🚀 Featured Project — Pulsar

> *Run 36B parameter AI models on a moderate PC. No cloud. No subscriptions. Just your hardware.*

```
┌─────────────────────────────────────────────────────────────────┐
│                        PULSAR ARCHITECTURE                      │
├──────────────┬──────────────────────────────────────────────────┤
│  Interface   │  TUI (Textual)  ·  CLI  ·  Desktop App (Tauri)   │
├──────────────┼──────────────────────────────────────────────────┤
│  Integrations│  Telegram Bot  ·  RAG (ChromaDB)  ·  OpenAI API  │
├──────────────┼──────────────────────────────────────────────────┤
│  Core Engine │  CUDA  ·  Vulkan  ·  CPU  (C / GGUF)             │
├──────────────┼──────────────────────────────────────────────────┤
│  Storage     │  GPU VRAM (hot)  ·  RAM (warm)  ·  NVMe (cold)   │
└──────────────┴──────────────────────────────────────────────────┘
```

**Key idea:** Mixture-of-Experts models only activate ~15% of parameters per token. Pulsar keeps hot experts on GPU, warm ones in RAM, cold ones on NVMe — making 36B models fit where they couldn't before.

[![View Pulsar](https://img.shields.io/badge/→_Explore_Pulsar-blueviolet?style=for-the-badge&logo=atom)](https://github.com/Calonsky/pulsar)
[![Star](https://img.shields.io/github/stars/Calonsky/pulsar?style=for-the-badge&color=yellow&logo=github)](https://github.com/Calonsky/pulsar/stargazers)

---

<div align="center">

*"The best AI is the one that runs on your machine."*

</div>
