# ⚡ Kimi K2.6 Playground

> AI Coding Agent Swarm — Long-Horizon Task Orchestration powered by Kimi K2.6 (Moonshot AI)

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10+-green.svg)
![Agent Swarm](https://img.shields.io/badge/Agent-Swarm-purple.svg)

## 🎯 What is This?

**Kimi K2.6 Playground** is a browser-based demo showcasing the power of Kimi K2.6 — Moonshot AI's open-source SOTA model for long-horizon coding and multi-agent orchestration. It demonstrates how a swarm of specialized agents (Commander, Coder, Reviewer, Tester) collaborate to solve complex coding tasks.

## ✨ Features

- **🤖 Agent Swarm Architecture** — 4 specialized agents working in concert
- **💬 Interactive Chat** — Ask Kimi K2.6 anything about coding, architecture, debugging
- **📊 Real-time Metrics** — Token count, step tracking, and timing
- **🎨 Beautiful Dark UI** — Built for developers, by developers
- **🔓 100% Open Source** — MIT License, contributions welcome

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/KG19831120/kimi-k2-6-playground.git
cd kimi-k2-6-playground

# Open in browser
open index.html
```

No build step required — pure HTML/CSS/JS, runs anywhere.

## 🏗️ Architecture

```
┌──────────────────────────────────────────┐
│            Commander Agent                │
│   (Task Planning & Agent Orchestration)  │
└───────┬──────────┬──────────┬────────────┘
        │          │          │
   ┌────▼───┐ ┌───▼────┐ ┌──▼────┐
   │ Coder  │ │Reviewer│ │Tester │
   │  Agent │ │ Agent  │ │ Agent │
   └────────┘ └────────┘ └────────┘
```

### Agent Roles

| Agent | Role | Description |
|-------|------|-------------|
| 🤖 Commander | Orchestrator | Breaks down tasks, dispatches subtasks |
| ⌨️ Coder | Executor | Writes & refactors code in 50+ languages |
| 🔍 Reviewer | QA | Code quality, bug detection, best practices |
| 🧪 Tester | Validator | Runs tests, ensures assertions pass |

## 🧪 Kimi K2.6 Background

- **Model:** Kimi K2.6 (Moonshot AI)
- **Context Window:** 1M tokens
- **Strengths:** Long-horizon reasoning, Chinese language, agent collaboration
- **License:** Open Source (MIT)
- **Benchmark:** SOTA on SWE-Bench Pro, competitive with Claude Opus 4.7 & GPT-5.4

## 📁 Project Structure

```
kimi-k2-6-playground/
├── index.html     # Main application (self-contained)
├── README.md      # This file
└── LICENSE        # MIT License
```

## 🤝 Contributing

Contributions welcome! Please open an issue or PR.

## 📄 License

MIT License — free to use, modify, distribute.

---

Built with ❤️ by AI Incubator · Powered by Moonshot AI · 2026