# Zatency — Sovereign Data & AI Runtime Infrastructure

**Zero-Trust AI Gateways, Permission-Aware Graph RAG, Real-Time CDC Streams, and Deterministic Multi-Agent Orchestration for Regulated Enterprises.**

[![Website](https://img.shields.io/badge/Website-zatency.com-0F172A?style=flat-square&logo=googlechrome&logoColor=white)](https://zatency.com)
[![Program](https://img.shields.io/badge/NVIDIA-Inception_Member-76B900?style=flat-square&logo=nvidia&logoColor=white)](https://zatency.com)
[![License](https://img.shields.io/badge/License-Apache_2.0-22C55E?style=flat-square&logo=apache&logoColor=white)](https://www.apache.org/licenses/LICENSE-2.0)
[![Architecture](https://img.shields.io/badge/Architecture-v4.2_Blueprint-2563EB?style=flat-square&logo=databricks&logoColor=white)](https://zatency.com/architecture)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Zatency-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/zatency)
[![Contact](https://img.shields.io/badge/Contact-support%40zatency.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:support@zatency.com)

---

## Sections
- [About Zatency](#about-zatency)
- [How the 9 Systems Connect (End-to-End Runtime Topology)](#how-the-9-systems-connect-end-to-end-runtime-topology)
- [The Zatency Open-Core Ecosystem (9 Products)](#the-zatency-open-core-ecosystem-9-products)
- [Enterprise Deployment, SLAs & Regulated Verticals](#enterprise-deployment-slas--regulated-verticals)
- [Cloud, Data & AI Ecosystem Compatibility](#cloud-data--ai-ecosystem-compatibility)
- [Connect with Us](#connect-with-us)

---

## About Zatency

**Zatency Technology Solutions Private Limited** (incorporated Feb 2026, Pune, Maharashtra, India • **Official NVIDIA Inception Program Member**) is a foundational AI infrastructure software company building the **Zatency Platform**—a modular, open-core control plane and runtime product that enables enterprises to ingest live operational data, ground permission-aware knowledge graphs, govern model inference, and execute deterministic AI agents at **sub-45ms p99 control-plane latency**.

Engineered for **single-tenant private VPCs (AWS, Microsoft Azure, Google Cloud)**, **hybrid cloud**, and **air-gapped confidential enclaves**, the Zatency Platform eliminates vendor lock-in, prevents sensitive PII/PHI exposure, cuts LLM inference spend by up to **70%** via semantic caching and domain-tuned Small Language Models (SLMs), and replaces fragile, non-deterministic LLM loops with verifiable, production-hardened software systems.

---

## How the 9 Systems Connect (End-to-End Runtime Topology)

Every repository in the **Zatency Platform** is a decoupled microservice communicating over **OpenAI-compatible REST/JSON, HTTP/2, gRPC Protobuf, and Prometheus OpenMetrics**, allowing enterprises to adopt individual modules or deploy the full 9-service mesh together:

```text
  [1. INGESTION & KNOWLEDGE PLANE]
  Operational DBs & Lakehouses (MongoDB / PostgreSQL / Databricks / Kafka)
       │  (Change Streams / CDC Mutations)
       ▼
  ┌──────────────────┐   POST /v1/ingest    ┌──────────────────┐
  │  zatency-stream  │ ───────────────────► │  zatency-graph   │
  │  (Port 8083)     │   (Chunks + RBAC)    │  (Port 8081)     │
  └──────────────────┘                      └────────┬─────────┘
                                                     │ Grounded Citations (POST /v1/retrieve)
  [2. AGENTIC ORCHESTRATION PLANE]                   ▼
  ┌────────────────────────────────────────────────────────────┐
  │  zatency-flow (Port 8082) • Bounded FSM + HITL + Saga      │
  └──────────────────────────┬─────────────────────────────────┘
                             │ OpenAI-Compatible Inference (POST /v1/chat/completions)
  [3. SECURITY, CACHING & EDGE INFERENCE PLANE]                ▼
  ┌──────────────────┐   Cache Miss         ┌──────────────────┐   Upstream / Edge
  │  zatency-cache   │ ───────────────────► │  zatency-shield  │ ─────────┬──────────┐
  │  (Port 8084)     │   (<4ms HIT bypass)  │  (Port 8080)     │          │          │
  └──────────────────┘                      └────────┬─────────┘          ▼          ▼
                                                     │           ┌──────────────┐ ┌──────────────┐
                                                     │           │ zatency-edge │ │ zatency-forge│
                                                     │           │ (Port 8787)  │ │ (Port 8087)  │
                                                     │           │ Workers AI   │ │ QLoRA / vLLM │
                                                     │           └──────────────┘ └──────┬───────┘
  [4. GOVERNANCE, EVALS & AUDIT PLANE]               │                                   │
  ┌──────────────────┐   Seals Decision Traces       │           ┌──────────────┐        │
  │  zatency-ledger  │ ◄─────────────────────────────┘           │ zatency-eval │ ◄──────┘
  │  (Port 8085)     │   POST /v1/events (SHA-256 WORM)          │ (Port 8086)  │  CI/CD Gate
  └──────────────────┘                                           └──────────────┘
```

### Inter-Service Integration Contracts

1. **Live Data Synchronization (`zatency-stream` → `zatency-graph`):** `zatency-stream` captures `INSERT`, `UPDATE`, `DELETE`, and `ACL_SYNC` row mutations from MongoDB Change Streams, Debezium, Databricks Delta Lake, or Apache Kafka, enforces collection data contracts (routing malformed rows to `/v1/dlq`), and pushes incremental chunks and role updates into `zatency-graph` (`POST /v1/ingest`).
2. **Grounded Agent Execution (`zatency-flow` → `zatency-graph` + `zatency-cache`):** `zatency-flow` executes deterministic Finite State Machine (FSM) steps with `max_steps` cycle guards, Saga rollbacks, and zero-compute Human-in-the-Loop (HITL) approvals—querying `zatency-graph` (`POST /v1/retrieve`) for RBAC/ABAC-filtered context and routing LLM completions through `zatency-cache`.
3. **Sub-4ms Deduplication & Zero-Trust Firewall (`zatency-cache` → `zatency-shield`):** `zatency-cache` serves exact SHA-256 and semantic cosine matches in `<4ms`. Cache misses forward to `zatency-shield` (compiled Rust proxy), which scrubs PII/PHI, blocks NFKC Unicode prompt injections, and enforces department token budgets.
4. **Edge & Domain SLM Execution (`zatency-shield` → `zatency-edge` / `zatency-forge`):** `zatency-shield` routes low-latency global traffic to `zatency-edge` (**Cloudflare Workers AI** with circuit-breaker failover) or high-throughput domain tasks to quantized `7B–14B` SLMs compiled by `zatency-forge` (`QLoRA` + `FP8`/`AWQ` on `vLLM` / `TensorRT-LLM`).
5. **Continuous Release Gates & WORM Compliance (`zatency-eval` + `zatency-ledger`):** `zatency-eval` gates every model/prompt promotion (`STAGING` → `PRODUCTION`) against NLI groundedness and red-team thresholds, while `zatency-shield`, `zatency-flow`, and `zatency-graph` stream cryptographic decision receipts into `zatency-ledger` (`POST /v1/events`) for tamper-evident **SOC 2 Type II, HIPAA, GDPR, DPDP, PCI-DSS, RBI, and EU AI Act** audits.

---

> **Reference Architecture:** View our [System Architecture Blueprint](https://zatency.com/architecture) and [Agent Coordination Topologies](https://zatency.com/topologies).

---

## The Zatency Open-Core Ecosystem (9 Products)

All nine core products of the **Zatency Platform** are open-core under the **Apache License 2.0**, shipping with zero-dependency local sandboxes, constant-time Bearer/OIDC auth, Prometheus `/metrics`, and single-tenant enterprise VPC editions:

| # | Product & Repository | Default Port | Core Capabilities | Primary Stack |
| :---: | :--- | :---: | :--- | :--- |
| **1** | **[zatency-shield](https://github.com/zatency/zatency-shield)**<br>*Zero-Trust AI Gateway* | `:8080` | Compiled Rust LLM proxy scrubbing PII/PHI in `<4ms`, blocking NFKC Unicode prompt injections, and enforcing department token budgets. | `Rust` `Axum` `Tokio` `Prometheus` |
| **2** | **[zatency-graph](https://github.com/zatency/zatency-graph)**<br>*Permission-Aware Graph RAG* | `:8081` | Hybrid search combining **MongoDB Atlas Vector Search** / **Qdrant** / **pgvector**, **Voyage AI** embeddings, BM25, Reciprocal Rank Fusion, and multi-hop graph traversal with RBAC pre-filters. | `Python` `FastAPI` `MongoDB Atlas` `Qdrant` `Voyage AI` |
| **3** | **[zatency-flow](https://github.com/zatency/zatency-flow)**<br>*Agentic Workflow Engine* | `:8082` | Deterministic multi-agent Finite State Machine (FSM) runtime with `max_steps` cycle caps, idempotency keys, Saga rollbacks, and HITL checkpoints. | `Python` `FastAPI` `LangGraph` `Temporal` |
| **4** | **[zatency-stream](https://github.com/zatency/zatency-stream)**<br>*Real-Time CDC & Event Bus* | `:8083` | Zero-copy Change Data Capture pipeline syncing `INSERT`, `UPDATE`, `DELETE`, and `ACL_SYNC` mutations into vector indexes with DLQ protection. | `Python` `MongoDB Streams` `Kafka` `Databricks` |
| **5** | **[zatency-cache](https://github.com/zatency/zatency-cache)**<br>*Distributed Semantic Cache* | `:8084` | Sub-4ms tenant-isolated exact SHA-256 and semantic cosine similarity cache deduplicating repetitive prompts to cut LLM spend by up to 70%. | `Python` `FastAPI` `Redis` `Semantic Vector` |
| **6** | **[zatency-ledger](https://github.com/zatency/zatency-ledger)**<br>*WORM AI Compliance Vault* | `:8085` | Cryptographic SHA-256 hash-chained audit ledger recording tamper-evident decision traces for **SOC 2, HIPAA, GDPR, RBI, and EU AI Act** audits. | `Python` `SHA-256` `WORM` `SIEM` |
| **7** | **[zatency-eval](https://github.com/zatency/zatency-eval)**<br>*CI/CD Hallucination & Red-Team* | `:8086` | Automated pre-deployment release gate (`--exit-on-fail`) verifying groundedness overlap, inline `[doc_id]` citations, and jailbreak resilience. | `Python` `CLI` `GitHub Actions` |
| **8** | **[zatency-forge](https://github.com/zatency/zatency-forge)**<br>*SLM Fine-Tuning & Quantization* | `:8087` | Pre-training PII scrubber, SHA-256 dataset deduplicator, QLoRA manifest compiler, and `FP8` / `AWQ` / `GGUF` quantization sizing for 7B–14B SLMs. | `Python` `PyTorch` `QLoRA` `vLLM` |
| **9** | **[zatency-edge](https://github.com/zatency/zatency-edge)**<br>*Edge AI Inference Runtime* | `:8787` | Global TypeScript edge gateway running on **Cloudflare Workers AI** with dynamic SLM routing, circuit-breaker failover, and Edge Cache. | `TypeScript` `Cloudflare Workers AI` |

---

## Enterprise Deployment, SLAs & Regulated Verticals

The Zatency Platform powers sovereign AI runtime infrastructure across regulated industries where data residency, deterministic execution, and auditability are mandatory:

- **Financial Services & FinTech:** Real-time KYC/AML agent orchestration (`zatency-flow`), RBI/PCI-DSS PII redaction (`zatency-shield`), and immutable audit chains (`zatency-ledger`).
- **Healthcare & Life Sciences:** HIPAA-aligned clinical knowledge retrieval (`zatency-graph`) with strict role-based document isolation and zero external model retention.
- **Legal, Compliance & Public Sector:** Multi-hop contract analysis with verifiable page/clause citations (`zatency-graph`) and pre-deployment hallucination regression gates (`zatency-eval`).
- **Manufacturing, Telecom & Edge Operations:** Low-latency edge inference (`zatency-edge`) and real-time operational telemetry synchronization (`zatency-stream`).
- **Production SLAs:** Multi-AZ synchronous Raft consensus achieving **0s RPO**, **<30s RTO**, and **99.99% Enterprise SLA**.

---

## Cloud, Data & AI Ecosystem Compatibility

Zatency is built for seamless deployment and native interoperability across leading hyperscalers, vector databases, data lakehouses, and agent orchestration frameworks:

- **Hyperscaler Cloud Runtimes:** Amazon Web Services (**AWS EKS / Bedrock / Marketplace**), **Microsoft Azure (AKS / Azure OpenAI)**, and **Google Cloud (GKE / Vertex AI)**.
- **Data & Vector Infrastructure:** **MongoDB Atlas Vector Search**, **Voyage AI**, **Qdrant**, **PostgreSQL (`pgvector`)**, **Databricks (Delta Lake & Unity Catalog)**, and **Apache Kafka**.
- **Orchestration & Inference Frameworks:** **LangChain**, **LlamaIndex**, **LangGraph**, **NVIDIA NIM / TensorRT-LLM**, **vLLM**, and **Cloudflare Workers AI**.

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

---

## Connect with Us

> [!TIP]
> Evaluating **Zatency Platform** for single-tenant VPC deployment, custom SLM distillation, or enterprise SLAs? Reach out to our architecture team:

- **Official Website:** [www.zatency.com](https://zatency.com)
- **Contact Us:** [www.zatency.com/contact](https://zatency.com/contact)
- **Architecture & Topologies:** [System Architecture](https://zatency.com/architecture) • [Agent Topologies](https://zatency.com/topologies) • [Regulated Industries](https://zatency.com/industries)
- **LinkedIn:** [Zatency on LinkedIn](https://www.linkedin.com/company/zatency)
- **Enterprise & Security Inquiries:** [support@zatency.com](mailto:support@zatency.com) • [sales@zatency.com](mailto:sales@zatency.com)
- **Registered Entity:** **Zatency Technology Solutions Private Limited** • Pune, Maharashtra 411006, India (`CIN: U62011PN2026PTC252024` • `GSTIN: 27AACCZ9065F1ZY`)
