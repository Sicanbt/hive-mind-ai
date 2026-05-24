# HIVE MIND — Decentralized Multi-Agent Mesh

![HIVE MIND](https://img.shields.io/badge/HIVE%20MIND-Decentralized%20Agent%20Mesh-22c55e?style=for-the-badge)
![MiMo V2.5](https://img.shields.io/badge/Powered%20by-MiMo%20V2.5-4ade80?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

> **Collective Intelligence, Decentralized** — HIVE MIND is a peer-to-peer multi-agent mesh where Coordinator, Worker, and Critic agents self-organize to solve distributed problems at any scale.

---

## Overview

HIVE MIND eliminates the central bottleneck. Agents communicate peer-to-peer across a resilient mesh topology, powered by **MiMo V2.5** — enabling fault-tolerant, horizontally scalable AI workflows with built-in quality assurance through the Critic feedback loop.

---

## Agent Roles

| Agent | Role | Capability |
|-------|------|------------|
| 🧩 **Coordinator** | Mesh Coordination | Distributes tasks, balances load, resolves conflicts across the mesh |
| ⚙️ **Worker** | Parallel Execution | Spins up on demand, processes tasks in parallel, reports results |
| 🔬 **Critic** | Quality Assurance | Evaluates outputs, scores quality, feeds improvement signals back |

---

## Key Features

- **True Mesh Topology** — No central broker; pure peer-to-peer agent communication
- **Adaptive Load Balancing** — Coordinator redistributes tasks as Workers join/leave
- **Self-Healing Mesh** — Failed nodes detected automatically, tasks reassigned instantly
- **Horizontal Scaling** — Spin up hundreds of Workers on demand
- **Critic Feedback Loop** — Continuous quality evaluation drives iterative improvement
- **Encrypted P2P Channels** — End-to-end encrypted, zero-trust inter-agent communication

---

## Powered by MiMo V2.5

HIVE MIND runs every mesh node on **MiMo V2.5**, a state-of-the-art reasoning model built for distributed agentic workloads:

- Independent per-node reasoning with collective mesh coherence
- Minimal latency P2P inference
- Robust tool use and task decomposition
- Fault-tolerant execution under partial mesh failure

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/Sicanbt/hive-mind-ai.git
cd hive-mind-ai

# Install dependencies
npm install

# Configure your environment
cp .env.example .env
# Add your MiMo V2.5 API key and mesh config

# Start the mesh
npm run mesh:start

# Scale workers
npm run worker:spawn -- --count 10
```

---

## Architecture

```
        ┌─────────────────┐
        │   Coordinator   │
        └────────┬────────┘
       ╱         │         ╲
┌──────────┐     │     ┌──────────┐
│  Worker  │─────┼─────│  Worker  │
└──────────┘     │     └──────────┘
       ╲         │         ╱
        └────────┴────────┘
              Critic
         (evaluates all outputs)

     All nodes powered by MiMo V2.5
```

---

## License

MIT © 2026 Hive Mind AI
