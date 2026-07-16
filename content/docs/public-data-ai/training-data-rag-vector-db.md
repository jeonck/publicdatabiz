---
title: "Training Data, RAG, Vector DBs & Knowledge Graphs"
weight: 5
description: "Building and validating AI training datasets, and the retrieval, vector database, and knowledge graph architecture that grounds LLMs in real public data."
---

Most public-data AI products don't need a fine-tuned model — they need a model that can find and cite the right facts from a large, changing corpus. That's what retrieval-augmented generation (RAG) is for, and it has become the default architecture for grounding LLMs on public data in 2026, precisely because public datasets update on schedules a static fine-tune can't keep up with. This guide covers how to build and validate training/labeling datasets when you do need them, how to architect a RAG pipeline, how to choose a vector database, and when a knowledge graph adds grounding that plain vector retrieval can't.

## Why It Matters

Public data is a moving target: 공공데이터포털 datasets get revised, data.gov agencies republish corrected files, and statistical agencies issue methodology updates. Baking facts into model weights via fine-tuning means those facts go stale the moment the source updates, with no mechanism to know it happened. RAG solves this by keeping facts in an external, refreshable store and having the model retrieve rather than memorize — which also gives you something fine-tuning doesn't: the ability to cite the exact source document a claim came from, which is often a hard requirement for public-sector and civic-tech applications.

## Core Concepts

**Training data curation** (when you do need supervised fine-tuning or classical ML) requires labeling, validation, and bias auditing before use — for public data this specifically means checking whether labeled samples represent the actual population (e.g., a dataset skewed toward Seoul metro records will produce a model that underperforms on rural regions) and validating inter-annotator agreement on any human-labeled subset.

**RAG**(retrieval-augmented generation) architecture has three core stages: ingestion (chunking and embedding source documents), retrieval (finding the most relevant chunks for a query, typically via vector similarity, often combined with keyword/BM25 search as "hybrid search"), and generation (the LLM synthesizing an answer from retrieved chunks, ideally with citations back to source).

**Vector databases** store embeddings (dense numeric representations of text/data) and support approximate nearest-neighbor search to find semantically similar content quickly at scale — the choice between them is mostly a tradeoff between operational simplicity, hybrid-search quality, and cost at your expected vector count.

**Knowledge graphs** represent entities and their explicit relationships (e.g., "정책 A → applies to → 자치구 B → since → 2024") rather than unstructured chunks, which lets a system answer multi-hop questions and constrain generation to verified relationship paths instead of statistically-plausible-but-wrong text — this is the core idea behind GraphRAG, which combines graph structure with LLM summarization for corpus-level question answering.

## Current Landscape (2025-2026)

On RAG frameworks, **LangChain** (with **LangGraph** for stateful, agentic orchestration and **LangSmith** for tracing/evaluation) remains the broadest ecosystem, with 500+ integrations across models, vector stores, and tools, making it the fastest path to a working prototype. **LlamaIndex** has specialized deeper into the ingestion and indexing side — 160+ data connectors and sophisticated query engines for tables, PDFs, and structured public-data formats (like the CSV/XML/JSON exports common on 공공데이터포털) — and the pattern several production teams now converge on is LlamaIndex for ingestion/retrieval paired with LangChain/LangGraph for orchestration and agent logic. **Haystack** (deepset) remains the strongest choice when a wrong answer has real consequences — finance, healthcare, government — because its pipeline abstraction is more structured and auditable than the more flexible but looser LangChain approach, which matters for public-sector procurement contexts that require explainable, reproducible pipelines.

On vector databases, the 2026 picture is fairly settled by scale and operational preference rather than raw capability, since all major options perform adequately under roughly ten million vectors. **Pinecone** remains the easiest fully-managed option with sub-100ms latency and managed reranking, best for teams that want zero operational overhead. **Weaviate** differentiates on hybrid search (combining vector similarity with keyword/BM25 matching in one query) and multi-tenancy, which matters for products serving many separate public-data domains from one deployment. **Qdrant**, written in Rust, has the strongest raw latency among open-source options (p99 around 12ms at ten million vectors in independent benchmarks) and offers a generous free tier, making it a common self-hosted default. **Milvus** is built for billion-scale similarity search with multiple index types but is more operationally heavy. **pgvector** — a PostgreSQL extension — is the pragmatic choice for teams already running Postgres and under roughly 50-100 million vectors, since it avoids introducing a new database system entirely, and the pgvectorscale extension has closed much of the historical performance gap with dedicated vector databases at moderate scale.

On knowledge graphs, Microsoft's open-sourced **GraphRAG** (released 2024, now a widely adopted reference architecture) established the pattern of building a graph from unstructured text via LLM extraction, clustering entities into communities, and generating community summaries to support both narrow entity-level and broad corpus-level questions — reported production deployments (e.g., LinkedIn's internal use) have shown substantial accuracy gains and dramatic token-cost reductions versus naive chunk-based RAG on complex, relationship-heavy questions, which is exactly the shape of many public-policy questions ("which programs apply to which regions under which conditions").

## Playbook

{{% steps %}}

### Step 1: Decide if you need fine-tuning, RAG, or both
Default to RAG for anything involving facts that change (regulations, statistics, program eligibility). Reserve fine-tuning for teaching a model a style, format, or narrow skill that doesn't depend on facts going stale — the two are complementary, not competing choices.

### Step 2: If building a training/labeling dataset, validate before you trust it
Check label distribution against known population statistics, measure inter-annotator agreement on a sampled subset, and explicitly document known coverage gaps (geographic, demographic, temporal) rather than letting them surface later as model bias.

### Step 3: Chunk and embed source documents deliberately
Chunk size and overlap materially affect retrieval quality — start around 300-500 tokens with 10-20% overlap for prose-heavy public documents, and preserve document metadata (source agency, publication date, license) as retrievable fields, not just embedded text.

### Step 4: Choose a vector database by scale and search needs, not brand recognition
```
< 1M vectors, already on Postgres      -> pgvector
< 10M vectors, need hybrid search       -> Weaviate
< 10M vectors, latency-critical         -> Qdrant
Zero ops tolerance, managed             -> Pinecone
> 100M vectors, billion-scale roadmap   -> Milvus
```

### Step 5: Build hybrid retrieval, not vector-only
Combine dense vector similarity with keyword/BM25 search — public data is full of exact codes, agency names, and numeric identifiers that pure semantic search under-retrieves. Most vector databases now support this natively (Weaviate, Qdrant) rather than requiring a separate search layer.

### Step 6: Add a knowledge graph layer for multi-hop, relationship-heavy domains
If your questions require chaining relationships ("which districts are eligible for program X given they also received grant Y"), evaluate GraphRAG or a dedicated graph store (Neo4j) rather than trying to force multi-hop reasoning out of flat chunk retrieval.

### Step 7: Ground every generated answer with citations, and evaluate faithfulness
Require the generation step to cite the specific retrieved chunk(s) an answer draws from, and run a faithfulness evaluator (comparing generated claims against retrieved source text) before shipping any answer that presents itself as fact.

{{% /steps %}}

```mermaid
flowchart LR
    A[Public data sources] --> B[Ingestion & chunking]
    B --> C[Embedding model]
    C --> D[(Vector DB)]
    A --> E[Entity/relationship extraction]
    E --> F[(Knowledge graph)]
    G[User query] --> H[Hybrid retrieval]
    D --> H
    F --> H
    H --> I[LLM generation with citations]
    I --> J[Faithfulness evaluation]
```

## Common Pitfalls

- Fine-tuning to "teach the model facts" about public data that changes regularly, guaranteeing staleness the moment the source updates.
- Using vector-only retrieval on data full of exact codes and identifiers, where keyword/hybrid search would have caught what semantic similarity missed.
- Chunking documents without preserving source metadata, making citation and licensing attribution impossible after the fact.
- Skipping bias/coverage validation on training or fine-tuning data, silently baking geographic or demographic underrepresentation into the model.
- Reaching for a knowledge graph on a corpus that doesn't actually have multi-hop relationship questions — added complexity with no retrieval benefit.
- No faithfulness evaluation before launch, shipping a system that can hallucinate a statistic while citing a real-looking source.

## Tools & Frameworks

| Category | Tools | Notes |
|---|---|---|
| RAG orchestration | LangChain / LangGraph, LlamaIndex, Haystack | LlamaIndex for ingestion, LangGraph for agentic orchestration, Haystack for regulated domains |
| Vector databases | Pinecone, Weaviate, Qdrant, Milvus, pgvector | Choose by scale, hybrid-search need, and ops tolerance |
| Knowledge graphs | Microsoft GraphRAG, Neo4j | GraphRAG for LLM-extracted graphs; Neo4j for hand-modeled graphs |
| Evaluation / faithfulness | DeepEval, TruLens, Ragas | Score retrieval relevance and generation faithfulness separately |
| Data labeling | Label Studio, Argilla | Open-source labeling with inter-annotator agreement tracking |

## References

- [LangChain documentation](https://python.langchain.com/docs/introduction/)
- [LlamaIndex documentation](https://docs.llamaindex.ai/)
- [Haystack documentation (deepset)](https://docs.haystack.deepset.ai/)
- [Pinecone documentation](https://docs.pinecone.io/)
- [Weaviate documentation](https://weaviate.io/developers/weaviate)
- [Qdrant documentation](https://qdrant.tech/documentation/)
- [pgvector (GitHub)](https://github.com/pgvector/pgvector)
- [Microsoft GraphRAG (GitHub)](https://github.com/microsoft/graphrag)
