$SOP = @"

# 🏗️ VCM Infrastructure: Installation & Deployment SOP (v1.0)

**Project:** VCM (Vuita Capital Management) Private Intelligence Ecosystem
**Target Architecture:** Windows Host (Native) + WSL2 + Docker (Lean Mode)
**Primary AI Model:** DeepSeek-R1-32B (via Ollama)

---

## 📋 PHASE 1: Windows Subsystem for Linux (WSL2)

1. Buka PowerShell (Admin).
2. Jalankan: wsl --update
3. Jalankan: wsl --set-default-version 2

---

## ⚙️ PHASE 2: Resource Management (.wslconfig)

Simpan di %UserProfile%\.wslconfig:
[wsl2]
memory=20GB
processors=6
autoMemoryReclaim=dropcache
guiApplications=false
nestedVirtualization=true

---

## 🧠 PHASE 3: Intelligence Engine (Ollama Native)

1. Download: https://ollama.com/download/windows
2. Jalankan Terminal, ketik: ollama pull deepseek-r1:32b

---

## 🐳 PHASE 4: Docker Orchestration

1. Download: https://www.docker.com/products/docker-desktop/
2. Settings: Pastikan "Use the WSL 2 based engine" aktif.
3. Restart Laptop.

---

## 🚀 PHASE 5: Deployment (docker-compose.yaml)

Buat folder C:\VCM-Platform, isi dengan file docker-compose.yaml:

services:
db:
image: postgres:16-alpine
container_name: vcm-memory-sql
volumes: - ./data/postgres:/var/lib/postgresql/data
environment: - POSTGRES_PASSWORD=vcm_password

qdrant:
image: qdrant/qdrant
container_name: vcm-memory-vector
ports: - "6333:6333"
volumes: - ./data/qdrant:/qdrant/storage

n8n:
image: n8nio/n8n:latest
container_name: vcm-logic-gate
ports: - "5678:5678"
environment: - DB_TYPE=postgresdb - DB_POSTGRESDB_DATABASE=postgres - DB_POSTGRESDB_HOST=db - DB_POSTGRESDB_PASSWORD=vcm_password
volumes: - ./data/n8n:/home/node/.n8n
depends_on: - db

open-webui:
image: ghcr.io/open-webui/open-webui:main
container_name: vcm-control-panel
ports: - "3000:8080"
extra_hosts: - "host.docker.internal:host-gateway"
volumes: - ./data/open-webui:/app/backend/data

---

## 🎯 Final Access Points

- Web UI (Chat/Bazi): http://localhost:3000
- Automation (MT5 Bridge): http://localhost:5678
- Coding API (Anti-Gravity): http://localhost:11434
  "@; $SOP | Out-File -FilePath "$home\Desktop\VCM_Setup_SOP.md" -Encoding utf8
