**Generally,** I am working on AI system orchestration, testing different tools and frameworks to improve my setup. Lately I am focusing on solving coordination between different agent runtimes on vm's, vps, my macbook and homelab server. The question that bugs me most is how my agents can coordinate work between themselves without losing context or building knowledge silos. Providing access to shared resources (skills, secrets, mcp servers) and constantly improving internal workflows are two other areas of research for me right now.

Additionally, I am working on incastro, nesso and trama. incastro is a catalogue of tools and frameworks used to build AI systems. It's mainly used for evaluation and benchmarking to improve my own setup. The long term goal is to use incastro as a resource to decide which tooling is the best for a particular use case. nesso is my research pipeline into AI software architecture, whenever I work on a new AI related project I use nesso to research general architecture designs for a particular use case. And trama is keeping track of changes in software architecture and the decisions and assumptions that were involved to build a specific architecture.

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
