I work on AI system orchestration, evaluating tools and frameworks across multi-machine setups. Right now, I'm focused on coordinating agent runtimes across VMs, VPS instances, my MacBook, and a homelab server. The main problem I'm trying to solve is how agents can coordinate work without losing context or building knowledge silos, alongside managing shared resources (skills, secrets, MCP servers) and iterating on internal workflows.

I'm also building three connected projects: **incastro**, a catalogue for evaluating and benchmarking AI tooling to find what fits specific use cases best; **nesso**, a research pipeline for exploring AI software architecture designs before kicking off new projects; and **trama**, a system for tracking architectural changes along with the decisions and assumptions behind them.

### What I'm Building

*   **[repo-analysis-workbench](https://github.com/prmartinow/repo-analysis-workbench)**: Helping agents understand code faster and at a deeper level.
*   **[web-osint-platform](https://github.com/prmartinow/web-osint-platform)**: A platform to collect, index, label and analyze data captured around the internet.
*   **[chatbot-cli](https://github.com/prmartinow/chatbot-cli)**: A bridge that allows ur agent to interact with popular chatbot web uis.
*   **[wispr](https://github.com/prmartinow/wispr)**: OSS replacement for superwhisper or wispr flow and voice agent.
*   **incastro, nesso and trama**: more details are coming soon.

### Tech Stack & Tools

*   **Agent Harnesses:** OpenCode, Hermes, OpenClaw, ZCode, Claude Code, Codex
*   **Agent Memory:** MemPalace, Hindsight, CASS, Tantivity
*   **Skill System:** RuleSync
*   **Agent Browser Engines:** Playwright, Rebrowser, Browser Use
*   **Local Inference:**  PyTorch, ONNX, llama.cpp
*   **Databases & Ingestion:** ClickHouse, Qdrant, Redpanda/Kafka
*   **DevOps:** Docker, systemd, WireGuard, Prometheus/Grafana, Kubernetes, Infiscal
