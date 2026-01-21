# Autonomous SRE Agent: Semantic Log Compression & Self-Healing

### 🚧 Status: Active Development (WIP) 🚧

## 🎓 Project Motivation & Learning Goals

This architecture was designed as a **Capstone Project** to bridge the gap between Generative AI and Cloud Native Operations (SRE).

The technology stack was deliberately curated to master specific advanced patterns:
* **Kubernetes & Microservices:** To move beyond Docker Compose and understand orchestration primitives (Deployments, Services, Sidecars).
* **vLLM:** To explore the trade-offs of **Edge AI** and local inference vs. cloud APIs.
* **LangGraph & MCP:** To implement stateful, deterministic reasoning loops in contrast to standard linear chains.
* **n8n:** To practice **Hybrid Automation**, combining code-first logic with low-code operational workflows.

*Disclaimer: This is an educational Proof of Concept (PoC) intended to demonstrate architectural understanding rather than production-ready robustness.*

## 🚀 The Project

This project implements an **Edge AI Pattern**: a local, "Sovereign" Agent running inside the cluster that:
1.  **Compresses Logs Semantically:** Uses a local LLM (**vLLM**) to filter noise and deduplicate stack traces at zero marginal cost.
2.  **Autonomous Remediation:** Executes standard SRE fixes (Restart, Rollback, Scale) via **MCP**.
3.  **Human-in-the-loop:** Escalates only complex incidents via **n8n** workflows.

## 🏗 Architecture

The system follows a **Microservices Event-Driven Architecture**:

```mermaid
graph TD
    User((Prometheus/Alert))
    Slack[Slack / PagerDuty]
    
    subgraph "Kubernetes Cluster"
        
        subgraph "Reasoning Engine"
            Agent["LangGraph Agent<br>+ vLLM Service"]
        end
        
        subgraph "Self-Healing Operations"
            K8S_MCP[MCP Server: K8s Operator]
            App[Target Application]
            K8S_MCP -->|kubectl commands| App
        end

        subgraph "Hybrid Automation Layer"
            style N8N_MCP fill:#e1f5fe,stroke:#01579b
            style N8N fill:#fff9c4,stroke:#fbc02d
            
            N8N_MCP[MCP Server: n8n Bridge]
            N8N[n8n Instance]
            
            N8N_MCP == HTTP POST ==> N8N
            N8N -.->|Callback/Trigger| Agent
        end
        
        Agent -->|MCP Protocol| K8S_MCP
        Agent -->|MCP Protocol| N8N_MCP
    end

    User -->|Webhook| N8N
    N8N -->|Notification| Slack
```

## 🛠 Tech Stack

| Component | Technology | Role |
| --- | --- | --- |
| **Inference Engine** | **vLLM** (Mistral-Nemo/Llama-3) | High-throughput semantic log analysis (Sidecar pattern). |
| **Orchestrator** | **LangGraph** | Stateful reasoning loops & decision making. |
| **Tooling Standard** | **Model Context Protocol (MCP)** | Standardized interface for K8s & n8n operations. |
| **Infrastructure** | **Kubernetes (Minikube)** | Container orchestration & Service Discovery. |
| **Automation** | **n8n** | Event ingestion (Webhooks) & Notification routing. |

## 🧩 Modules

### 1. The Semantic Compressor (vLLM)
Leverages a local, quantized LLM to process high-throughput logs at the edge. Reduces API costs, minimizes latency, and sanitizes toxic/sensitive data locally by converting noisy raw text into, structured JSON signals.
**Input:** 500 lines of raw Java Stack Trace (High Volume).
* **Output:** JSON `{ "error": "NPE", "service": "payment", "root_cause": "DB_TIMEOUT" }`

### 2. The K8s Operator (MCP)

An MCP server that safely exposes `kubectl` commands as tools:

* `restart_deployment(name)`
* `rollback_deployment(name)`
* `scale_deployment(name, replicas)`

### 3. The Escalation Bridge (n8n + MCP)

If the Agent cannot fix the issue (e.g., "Database Corruption"), it calls the `escalate_incident` tool, which triggers an n8n workflow to alert the On-Call Engineer via Slack.

## 🔜 Roadmap

* [x] Architecture Design & MCP Interface definition.
* [ ] Deploy vLLM on Minikube with GPU passthrough.
* [ ] Implement LangGraph "Reflection" node for checking fix success.
* [ ] Stress-test log ingestion throughput.

