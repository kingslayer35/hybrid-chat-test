# 🗺️ Hybrid Travel Chat — GraphRAG Chatbot for Vietnam Tourism

A conversational AI travel assistant that combines **vector similarity search** (Pinecone) with **graph-based relational retrieval** (Neo4j) to answer natural language queries about Vietnam travel. This hybrid retrieval pattern — sometimes called GraphRAG — produces richer, more context-aware answers than plain RAG by surfacing both semantically similar nodes and their structured relationships.

---

## Architecture

```
User Query
    │
    ▼
[ OpenAI Embeddings ]
    │
    ├──► Pinecone (Vector DB) ──► Top-K semantically similar nodes
    │
    └──► Neo4j (Graph DB) ──► 1-hop neighborhood of matched nodes
              │
              ▼
     [ Merged context prompt ]
              │
              ▼
     [ GPT-4o-mini ] ──► Final Answer
```

The key insight: vector search finds *what's relevant*, graph traversal finds *how it's connected*. Together they enable answers like "Find street food near the Old Quarter that's good for vegetarians" — where relevance and relationships both matter.

---

## Project Structure

```
hybrid-chat-test/
├── config.py                   # API keys and config constants
├── hybrid_chat.py              # Core chatbot — retrieval + generation loop
├── load_to_neo4j.py            # ETL: loads JSON dataset into Neo4j graph
├── pinecone_upload.py          # ETL: embeds and uploads nodes to Pinecone
├── visualize_graph.py          # Exports graph data for browser visualization
├── neo4j_viz.html              # Interactive graph visualization (vis.js)
├── vietnam_travel_dataset.json # Knowledge base: cities, attractions, food, etc.
└── requirements.txt            # Python dependencies
```

---

## Setup

### Prerequisites

- Python 3.9+
- A [Pinecone](https://www.pinecone.io/) account (free tier works)
- A [Neo4j AuraDB](https://neo4j.com/cloud/aura/) instance or local Neo4j install
- An [OpenAI](https://platform.openai.com/) API key

### Install dependencies

```bash
pip install -r requirements.txt
```

### Configure credentials

Edit `config.py` with your keys:

```python
OPENAI_API_KEY     = "sk-..."
PINECONE_API_KEY   = "pcsk-..."
PINECONE_INDEX_NAME = "vietnam-travel"
PINECONE_VECTOR_DIM = 1536          # for text-embedding-3-small
NEO4J_URI          = "bolt://localhost:7687"
NEO4J_USER         = "neo4j"
NEO4J_PASSWORD     = "your-password"
```

---

## Usage

### Step 1 — Load data into Neo4j

```bash
python load_to_neo4j.py
```

This reads `vietnam_travel_dataset.json` and creates labelled entity nodes with typed relationships (e.g. `LOCATED_IN`, `NEAR_TO`, `SERVES`) in Neo4j.

### Step 2 — Upload embeddings to Pinecone

```bash
python pinecone_upload.py
```

Embeds each node's `semantic_text` (or `description`) using `text-embedding-3-small` and upserts them in batches of 32 to Pinecone.

### Step 3 — Start the chatbot

```bash
python hybrid_chat.py
```

```
Hybrid travel assistant. Type 'exit' to quit.

Enter your travel question: Where can I eat bánh mì in Hoi An?

=== Assistant Answer ===
Based on the context, here are some top options in Hoi An for bánh mì...
(node: food_banhmi_hoian_01, food_banhmi_hoian_02)
=== End ===
```

### Optional — Visualize the graph

```bash
python visualize_graph.py   # exports graph JSON
open neo4j_viz.html         # open in browser
```

---

## Known Issues & Planned Improvements

These are tracked improvements to be implemented:

### 🐛 Bug fixes
- [ ] **Pinecone cloud config mismatch** — `pinecone_upload.py` uses `cloud="gcp"` but `hybrid_chat.py` uses `cloud="aws"`. These need to be consistent (ideally both pulled from `config.py`).

### 🧹 Code quality
- [ ] **Remove debug print statements** — `hybrid_chat.py` has `print("DEBUG: ...")` calls inside core functions; replace with Python `logging` module
- [ ] **Add error handling** — Pinecone/OpenAI/Neo4j calls need try/except with graceful fallback messages
- [ ] **Close Neo4j driver properly** — `driver.close()` should be called on exit (use `try/finally` or a context manager)
- [ ] **Add `.gitignore`** — exclude `__pycache__/`, `.env`, `*.pyc`

### ✨ Feature improvements
- [ ] **Multi-turn conversation memory** — `interactive_chat()` currently resets context each query; maintain a rolling `messages` list to support follow-up questions
- [ ] **Configurable graph depth** — `fetch_graph_context()` hardcodes `neighborhood_depth=1`; expose this as a CLI argument
- [ ] **Score-based filtering** — filter out Pinecone matches below a confidence threshold before graph expansion
- [ ] **Richer dataset** — extend `vietnam_travel_dataset.json` with more cities, seasonal info, budget tiers

### 📁 Repository hygiene
- [ ] **Commit history** — break work into meaningful incremental commits
- [ ] **Add `VECTOR_DIM` comment fix** — `pinecone_upload.py` says `# 1536 for text-embedding-3-small` but the correct dimension for that model is `1536` ✓ — confirm this matches `config.py`

---

## Tech Stack

| Layer | Technology |
|---|---|
| LLM | GPT-4o-mini (OpenAI) |
| Embeddings | text-embedding-3-small (OpenAI) |
| Vector DB | Pinecone (Serverless) |
| Graph DB | Neo4j |
| Language | Python 3.9+ |
| Visualization | vis.js (browser) |

---

## Why GraphRAG?

Standard RAG retrieves chunks by cosine similarity — good for "what does X mean" but weak on relational questions like "what's near X" or "what connects X to Y". By augmenting vector retrieval with a graph traversal step, this system can surface connections that pure embedding search would miss — e.g., that a restaurant is located in a neighbourhood that is itself tagged as a budget-friendly area.

This architecture mirrors patterns used in production knowledge-graph-augmented systems at scale (see [Microsoft GraphRAG, 2024](https://arxiv.org/abs/2404.16130)).

---

## License

MIT