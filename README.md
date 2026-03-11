# oracle-ai-agent-learning
## Oracle AI Agent + OCI + RAG Architecture

```mermaid
flowchart TD

A[User Application<br>Web / Chat / API]

B[Oracle AI Agent<br>Task Planning<br>Tool Selection<br>Workflow Orchestration]

C[RAG Pipeline<br>Query Embedding<br>Semantic Search]

D[OCI Generative AI<br>LLM Inference]

E[Vector Database<br>Embeddings + Similarity Search]

F[Enterprise Data Sources<br>Docs / APIs / DBs]

A --> B
B --> C
B --> D
C --> E
E --> F
D --> B
```
