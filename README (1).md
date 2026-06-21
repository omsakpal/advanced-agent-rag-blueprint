# Advanced Agent System Blueprint — README

## What this is

`Advanced_Agent_System_Blueprint.pdf` is a 14-page architecture document that maps
an AI agent system end-to-end: from document upload through RAG indexing,
retrieval, memory, tool use, cost control, and into three production scenarios.

It is written as a **direct explanation of the uploaded reference workflow**,
`advanced_agent_rag_n8n.json` (a 28-step n8n workflow), not as abstract theory.
Every diagram, step count, and parameter in the PDF (chunk size, score
threshold, model routing logic, etc.) is pulled from that workflow.

## How to read the PDF

| Page(s) | Section | Maps to workflow steps |
|---|---|---|
| 1 | Cover | — |
| 2 | Table of Contents | — |
| 3 | Agent System Overview | All steps (1–28), shown as two pipelines |
| 4 | Why Agents Use Tools | Steps 19–22 |
| 5–6 | The RAG Pipeline Process | Steps 1–8 |
| 7–8 | Retrieval Flow Design | Steps 9–17 |
| 9 | File Handling Stages | Steps 1–7 |
| 10 | Memory Architecture | Steps 18, 26 |
| 11–12 | Cost Control Patterns | Steps 11–13, 16–17, 19–24, 27 |
| 13–14 | Production Use Cases | Support agent, research assistant, document analysis agent |

## Relationship to the source file

The source JSON (`advanced_agent_rag_n8n.json`) is the **executable** version
of this architecture — it can be imported directly into n8n. The PDF is the
**explained** version: it translates each numbered node into plain-language
reasoning about *why* the step exists and *what trade-off* it's solving for.

Where the workflow uses placeholder URLs (e.g. `YOUR-VECTOR-DB.example.com`,
`YOUR-CACHE-SERVICE.example.com`), the PDF calls this out explicitly as the
intended swap-in points for real services (Pinecone/Qdrant/Weaviate for
vector storage, Redis or a database for caching/memory, etc.).

## Key numbers referenced in the PDF (from the workflow)

- **Chunk size:** ~420 words, with 60-word overlap, 30-word minimum
- **Embedding model:** `text-embedding-3-small`
- **Retrieval limit:** 4 chunks (standard) / 6 chunks (summarization intent)
- **Similarity score threshold:** 0.72
- **Cache TTL:** 86,400 seconds (24 hours)
- **Model routing:** lighter model for `knowledge_answer` intent, stronger
  model for `support_lookup` and other complex intents
- **File limits:** PDF/DOCX/TXT only, 25 MB max

## Files in this delivery

- `Advanced_Agent_System_Blueprint.pdf` — the full blueprint document
- `README.md` — this file

## Suggested next steps if extending this assignment

1. Replace placeholder service URLs in the n8n workflow with real vector DB,
   cache, and memory store endpoints, then re-run the ingestion and chat
   webhooks against it to validate the architecture end-to-end.
2. Add a worked numeric example to the Cost Control section (e.g. actual
   token counts and $ cost for a cached vs. uncached request) if a more
   quantitative version of this blueprint is needed.
3. Add a fourth production use case if the assignment rubric calls for more
   than three (the architecture in the PDF generalizes to any RAG + tool-use
   agent, not just the three covered).
