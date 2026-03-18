# 🏗️ VCM "Immortal Brain" Platform: FSD & TSD

**Project Name:** VCM (Vuita Capital Management) Private Intelligence Ecosystem  
**Architect:** Senior Solutions Architect  
**Date:** March 2026

---

## 1. Functional Specification Document (FSD)

### 1.1 Core Objectives

- **Zero-Loss Knowledge:** Mengeliminasi masalah "lupa konteks" melalui sistem RAG (Retrieval-Augmented Generation) lokal.
- **Multi-Domain Intelligence:** Satu otak AI (DeepSeek-R1) untuk Algorithmic Trading (XAU/USD), Coding (Anti-Gravity), dan Metafisika (Bazi).
- **Infrastructure Independence:** Sistem bersifat "Portable" (Docker-based) agar mudah migrasi antar laptop.

### 1.2 Key Features

- **Trading Engine:** Analisa Gold real-time berbasis teknikal + lunar cycle via n8n & MT5.
- **Coding Assistant:** API lokal yang mendukung Anti-Gravity/Claude Code tanpa biaya token eksternal.
- **Classical Metaphysics Library:** Database permanen (Vector) untuk menyimpan seluruh riset Bazi.

---

## 2. Technical Specification Document (TSD)

### 2.1 System Stack (The "VCM-OS")

| Layer          | Service           | Tech Stack               | Port  |
| :------------- | :---------------- | :----------------------- | :---- |
| **Inference**  | vcm-ai-engine     | Ollama (DeepSeek-R1 32B) | 11434 |
| **Automation** | vcm-logic-gate    | n8n                      | 5678  |
| **Vector DB**  | vcm-memory-vector | Qdrant                   | 6333  |
| **SQL DB**     | vcm-memory-sql    | PostgreSQL 16            | 5432  |
| **Web UI**     | vcm-control-panel | Open WebUI               | 3000  |

### 2.2 Infrastructure Mapping (Persistence)

Data dipetakan ke folder lokal `./data/` untuk menjamin keamanan saat migrasi laptop:

- `./data/ollama`: Model Weights.
- `./data/qdrant`: Vector Embeddings (Bazi Knowledge).
- `./data/n8n`: Trading Workflows & Credentials.
- `./data/postgres`: Chat History & Metadata.

### 2.3 Deployment Logic

Sistem dijalankan melalui satu perintah: `docker-compose up -d`. Hal ini memastikan seluruh microservices terhubung secara otomatis dalam jaringan internal Docker.

---

## 3. Maintenance & Scalability

- **Model Update:** Update model cukup via `ollama pull`.
- **Hardware Migration:** Copy folder `/VCM-Platform` ke laptop baru (misal: Mac Mini M4 Pro), install Docker, dan jalankan kembali.
