# Technology Decision Matrix: Azure vs Open-Source

## RAG Grant Extraction System - Technology Evaluation

### Evaluation Criteria (Weighted)

| Criteria | Weight | Description |
|----------|--------|-------------|
| Cost | 25% | Total cost of ownership including licensing, compute, storage |
| Deployment Complexity | 20% | Ease of setup, maintenance, and operational overhead |
| Portability | 20% | Ability to migrate, avoid vendor lock-in, run locally |
| Integration | 15% | Compatibility with existing tools and workflows |
| Performance | 10% | Speed, scalability, throughput for ~500 grants |
| Data Privacy | 10% | Control over sensitive research data |

---

## Component-by-Component Comparison

### 1. LLM Backend

| Factor | Azure OpenAI (GPT-5) | Open-Source (Ollama/Local) | Score (Azure) | Score (OS) |
|--------|---------------------|---------------------------|---------------|------------|
| **Cost** | $0.015-0.06/1K tokens | Free (compute only) | 2/5 | 5/5 |
| **Deployment** | API key, managed | Local install, GPU needed | 5/5 | 3/5 |
| **Portability** | Vendor-locked | Fully portable | 2/5 | 5/5 |
| **Integration** | OpenAI SDK | REST API | 5/5 | 4/5 |
| **Performance** | Excellent | Good (GPU dependent) | 5/5 | 3/5 |
| **Privacy** | Data leaves premises | Fully local | 3/5 | 5/5 |
| **Weighted Score** | | | **3.35** | **4.25** |

### 2. Vector Database (Embeddings)

| Factor | Azure Cognitive Search | ChromaDB (Local) | Score (Azure) | Score (OS) |
|--------|----------------------|------------------|---------------|------------|
| **Cost** | $0.10/hr + storage | Free | 2/5 | 5/5 |
| **Deployment** | Managed service | pip install | 4/5 | 5/5 |
| **Portability** | Azure-only | Any platform | 1/5 | 5/5 |
| **Integration** | Azure SDK | Python native | 4/5 | 5/5 |
| **Performance** | Enterprise-scale | Excellent for <100K docs | 5/5 | 4/5 |
| **Privacy** | Cloud-hosted | Fully local | 3/5 | 5/5 |
| **Weighted Score** | | | **2.95** | **4.85** |

### 3. Embedding Model

| Factor | Azure OpenAI Embeddings | MLX Qwen3-8B (Local) | Score (Azure) | Score (OS) |
|--------|------------------------|---------------------|---------------|------------|
| **Cost** | $0.0001/1K tokens | Free | 3/5 | 5/5 |
| **Deployment** | API call | Local model load | 5/5 | 3/5 |
| **Portability** | Vendor-locked | Fully portable | 2/5 | 5/5 |
| **Integration** | OpenAI SDK | HuggingFace/MLX | 5/5 | 4/5 |
| **Performance** | 1536-dim, fast | 4096-dim, GPU | 4/5 | 4/5 |
| **Privacy** | Data sent to Azure | Fully local | 3/5 | 5/5 |
| **Weighted Score** | | | **3.55** | **4.35** |

### 4. Database (Structured Data)

| Factor | Azure SQL / Cosmos DB | SQLite + PostgreSQL | Score (Azure) | Score (OS) |
|--------|----------------------|---------------------|---------------|------------|
| **Cost** | $15-100/month | Free | 2/5 | 5/5 |
| **Deployment** | Managed | Local file / container | 5/5 | 4/5 |
| **Portability** | Azure ecosystem | Universal | 2/5 | 5/5 |
| **Integration** | ODBC/SDK | Native Python | 4/5 | 5/5 |
| **Performance** | Enterprise-scale | Excellent for <1M rows | 5/5 | 5/5 |
| **Privacy** | Cloud-hosted | Fully local | 3/5 | 5/5 |
| **Weighted Score** | | | **3.35** | **4.85** |

### 5. Knowledge Graph

| Factor | Azure Cosmos Gremlin | Neo4j (Local/Docker) | Score (Azure) | Score (OS) |
|--------|---------------------|---------------------|---------------|------------|
| **Cost** | $25+/month | Free (Community) | 2/5 | 5/5 |
| **Deployment** | Managed | Docker compose | 4/5 | 4/5 |
| **Portability** | Gremlin API | Cypher (standard) | 3/5 | 5/5 |
| **Integration** | Azure SDK | Python driver | 4/5 | 5/5 |
| **Performance** | Auto-scale | Excellent for <1M nodes | 5/5 | 4/5 |
| **Privacy** | Cloud-hosted | Fully local | 3/5 | 5/5 |
| **Weighted Score** | | | **3.35** | **4.65** |

---

## Summary Scores

| Component | Azure Score | Open-Source Score | Winner |
|-----------|-------------|-------------------|--------|
| LLM Backend | 3.35 | 4.25 | **Open-Source** |
| Vector Database | 2.95 | 4.85 | **Open-Source** |
| Embedding Model | 3.55 | 4.35 | **Open-Source** |
| Structured Database | 3.35 | 4.85 | **Open-Source** |
| Knowledge Graph | 3.35 | 4.65 | **Open-Source** |
| **Overall Average** | **3.31** | **4.59** | **Open-Source** |

---

## Cost Analysis (Annual)

### Azure Full Stack
| Component | Monthly Cost | Annual Cost |
|-----------|-------------|-------------|
| Azure OpenAI (GPT-5) | $50-200 | $600-2,400 |
| Azure Cognitive Search | $73+ | $876+ |
| Azure SQL Database | $15-100 | $180-1,200 |
| Azure Cosmos DB (Graph) | $25-100 | $300-1,200 |
| Azure Blob Storage | $5-20 | $60-240 |
| **Total** | **$168-520** | **$2,016-6,240** |

### Open-Source Stack
| Component | Monthly Cost | Annual Cost |
|-----------|-------------|-------------|
| Local LLM (Ollama) | $0 (electricity) | ~$50 |
| ChromaDB | $0 | $0 |
| MLX Embeddings | $0 | $0 |
| SQLite/PostgreSQL | $0 | $0 |
| Neo4j Community | $0 | $0 |
| **Total** | **~$5** | **~$50** |

**Annual Savings: $1,966 - $6,190**

---

## Hybrid Recommendation

For the CRF Grant Extraction project (~500 grants, research data):

### Selected Stack

| Component | Choice | Rationale |
|-----------|--------|-----------|
| **LLM** | Azure GPT-5 (optional fallback to Ollama) | Best extraction quality, pay-per-use acceptable |
| **Embeddings** | MLX Qwen3-8B (4096-dim) | Local, high-quality, no cost |
| **Vector DB** | ChromaDB | Simple, portable, sufficient scale |
| **Structured DB** | SQLite → PostgreSQL | Start simple, migrate if needed |
| **Knowledge Graph** | Neo4j Community | Standard Cypher, Docker deployment |

### Decision Rationale

1. **Cost**: Few hundred grants don't justify $2K+/year Azure costs
2. **Portability**: Research project may move institutions; avoid lock-in
3. **Privacy**: Grant applications contain sensitive research data
4. **Complexity**: Small team shouldn't maintain Azure infrastructure
5. **Exception**: Azure GPT-5 for extraction quality (pay-per-use is manageable)

---

## Migration Path

```
Phase 1 (Current): Full Open-Source
├── SQLite + ChromaDB + MLX + Ollama
└── Cost: ~$0/month

Phase 2 (If needed): Hybrid
├── Add Azure GPT-5 for extraction
├── Keep local embeddings + vector DB
└── Cost: ~$50-100/month

Phase 3 (Scale): Enterprise
├── PostgreSQL + pgvector
├── Neo4j Enterprise
├── Azure OpenAI
└── Cost: ~$200-500/month
```

---

*Decision Matrix Created: 2024*
*Last Updated: Based on code review findings*
