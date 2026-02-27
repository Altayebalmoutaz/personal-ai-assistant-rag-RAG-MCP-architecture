Altayeb, [2/27/2026 4:14 AM]
# 🧠 Personal AI Assistant — Chat + Notion + Pinecone RAG

> A personal AI second brain that reads your Notion workspace, retrieves long-term memory from Pinecone, and takes action — creating tasks, updating databases, and answering questions with full context awareness.

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![n8n](https://img.shields.io/badge/Built%20with-n8n-EA4B71?logo=n8n&logoColor=white)
![RAG](https://img.shields.io/badge/Architecture-RAG-blueviolet)
![Pinecone](https://img.shields.io/badge/Vector%20DB-Pinecone-0CF2A0)
![Notion](https://img.shields.io/badge/Knowledge%20Base-Notion-000000?logo=notion)
![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-orange)

-----

## 🧩 What This Does

Most AI assistants have no memory and no context about your life or work. This one does.

This workflow builds a context-aware personal AI assistant that:

1. Accepts natural language chat input
1. Simultaneously pulls your Notion Tasks and Notion Projects in real time
1. Merges and normalizes both data sources into a unified context
1. Retrieves relevant long-term memory from Pinecone (RAG architecture)
1. Passes everything to an AI Agent for intelligent reasoning
1. Takes action — uploading files, creating new Notion pages, updating database rows
1. Maintains conversation memory across the session

-----

## 🗺️ Workflow Architecture
Chat Input
    │
    ├──► Notion Tasks (getAll)    ──┐
    │                               ├──► Merge Database ──► Normalize Fields
    └──► Notion Projects (getAll) ──┘
                                            │
                                            ▼
                                    ┌─── AI Agent ────────────────────────┐
                                    │   OpenRouter Chat Model             │
                                    │   Conversation Memory (session)     │
                                    │   Get Context Snippets (Pinecone)   │
                                    └──────────────────┬──────────────────┘
                                                       │
                              ┌────────────────────────┼────────────────────────┐
                              ▼                        ▼                        ▼
                         Edit Fields            Upload File              AI Agent 2
                                                                        (chat: text)
                                                                              │
                                                              ┌───────────────┴──────────────┐
                                                              ▼                              ▼
                                                    Update To-Do DB                   Update row(s)
                                                    (create: page)

-----

## 🛠️ Tech Stack

|Component      |Tool                    |Purpose                 |
|---------------|------------------------|------------------------|
|Workflow Engine|n8n (self-hosted)       |Orchestration           |
|LLM            |OpenRouter Chat Model   |Reasoning & response    |
|Vector Database|Pinecone (via MCP)      |Long-term RAG memory    |
|Knowledge Base |Notion API              |Tasks & Projects context|
|Session Memory |Conversation Memory node|Short-term chat history |
|Database       |Notion                  |Task creation & updates |

-----

## 🔑 Core Architecture: Three-Layer Memory

This assistant implements a three-layer memory system — the same architecture used in production AI agents:
Layer 1: Session Memory     → Conversation Memory node (current chat context)
Layer 2: Working Memory     → Live Notion Tasks + Projects (real-time workspace)
Layer 3: Long-Term Memory   → Pinecone vector store (RAG — persistent knowledge)

Most personal assistants only have Layer 1. This has all three.

-----

## 💡 What You Can Ask It

- *“What tasks do I have due this week?”* → Pulls from Notion Tasks in real time
- *“Summarize my active projects”* → Reads Notion Projects

Altayeb, [2/27/2026 4:14 AM]
- *“Create a new task: Follow up with Dr. Ahmed tomorrow”* → Creates Notion page
- *“What did we discuss last time about the billing workflow?”* → Retrieves from Pinecone
- *“Upload this file and summarize it”* → File upload + AI analysis

-----

## 🔭 Roadmap

- [ ] Google Calendar integration for scheduling context
- [ ] Email digest summarization
- [ ] Voice input support
- [ ] Mobile-accessible chat interface
- [ ] Domain-specific knowledge base for RCM/healthcare

-----

## 👨‍⚕️ Built By

Dr. Altayeb Almoutaz — MD turned AI Automation Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?logo=linkedin)](https://linkedin.com/in/altayeb-almoutaz-1161b9237)
[![GitHub](https://img.shields.io/badge/GitHub-Altayebalmoutaz-181717?logo=github)](https://github.com/Altayebalmoutaz)
