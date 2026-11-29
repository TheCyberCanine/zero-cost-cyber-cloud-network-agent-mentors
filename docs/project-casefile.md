# Project Casefile

A local AI SOAR pipeline — security alerts in, triaged cases out, with a
human approving every response. This is a project on the roadmap, not a
finished build: Phase 1 isn't started yet, and Network+ comes first.

Based on Eliezer Fuentes' AI SOAR pipeline (Wazuh → n8n → Claude triage →
DFIR-IRIS → human-approved Active Response), rebuilt with local models so
it costs $0 to run.

## The pipeline

Wazuh → n8n → Ollama triage → DFIR-IRIS → human-approved Active Response

- **Wazuh** — the SIEM. Collects logs and fires alerts.
- **n8n** — the workflow glue. Moves alerts between tools.
- **Ollama (qwen3:8b)** — the triage analyst. Reads each alert and
  writes up what it means, locally — nothing leaves the PC.
- **DFIR-IRIS** — the case manager. Triaged alerts become cases.
- **Human-approved Active Response** — nothing responds on its own. A
  person approves every action.

Lab machines: Ubuntu + Windows + Kali + Atomic Red Team for generating
test alerts.

## Why Wazuh

- **Sentinel** — paid, about $4.30/GB ingested. Not $0.
- **Security Onion** — free, but network-first, heavy (32GB+ RAM), and a
  dedicated ISO. Too much for this box.
- **Wazuh** — free, runs on the hardware already here, and does the SIEM
  job the pipeline needs.

## Later upgrade: RAG

Phase 7 adds retrieval-augmented generation: before answering, the Ollama
triage step retrieves MITRE notes and past IRIS cases, so it answers from
the playbook instead of from memory. Local vector DB — Chroma or Qdrant,
not a cloud one. LangChain is optional glue for that step; FastAPI and
LangGraph are parked.

The RAG sources live in the Obsidian vault under `Casefile/RAG/` —
`MITRE`, `Past-Cases`, `Playbooks`, `Wazuh-Rules`. Obsidian holds the
source markdown; the vector DB index lives locally on the PC in Docker.
No secrets in Obsidian.
