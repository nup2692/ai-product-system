# Cost Architecture — Architecture Diagram

## High-Level Cost-Aware Pipeline

```mermaid
flowchart TD
    subgraph Input
        A[User Request] --> B[Request Classifier]
    end

    subgraph Routing
        B --> C{Complexity?}
        C -->|Simple| D[Cache Check]
        C -->|Medium| E[Small Model]
        C -->|Complex| F[Large Model]
    end

    subgraph Caching
        D --> G{Cache Hit?}
        G -->|Yes| H[Return Cached]
        G -->|No| E
    end

    subgraph Processing
        E --> I[Generate Response]
        F --> I
        I --> J[Quality Check]
        J --> K{Quality OK?}
        K -->|Yes| L[Return Response]
        K -->|No| M{Upgrade Model?}
        M -->|Yes, budget allows| F
        M -->|No, budget exhausted| N[Return with Disclaimer]
    end

    subgraph Logging
        L --> O[Cost Logger]
        N --> O
        H --> O
        O --> P[Cost Attribution DB]
    end
```

## Model Routing Architecture

```mermaid
flowchart LR
    subgraph Request Analysis
        A[Input] --> B[Token Counter]
        A --> C[Intent Classifier]
        A --> D[Complexity Scorer]
    end

    subgraph Routing Decision
        B --> E[Router]
        C --> E
        D --> E
        F[User Tier] --> E
        G[Budget Remaining] --> E
    end

    subgraph Model Selection
        E --> H{Route}
        H -->|Tier 1: Trivial| I[gpt-4o-mini / Haiku]
        H -->|Tier 2: Standard| J[gpt-4o-mini / Sonnet]
        H -->|Tier 3: Complex| K[gpt-4o / Opus]
        H -->|Tier 4: Specialized| L[Domain Fine-tuned]
    end
```

## Complexity Scoring

```mermaid
flowchart TD
    A[Input Query] --> B[Feature Extraction]
    
    B --> C[Token Count]
    B --> D[Question Type]
    B --> E[Domain Detection]
    B --> F[Historical Accuracy]
    
    C --> G[Complexity Score 0-1]
    D --> G
    E --> G
    F --> G
    
    G --> H{Score Ranges}
    H -->|0-0.3| I[Simple: Greeting, FAQ, lookup]
    H -->|0.3-0.6| J[Medium: Explanation, comparison]
    H -->|0.6-0.8| K[Complex: Analysis, reasoning]
    H -->|0.8-1.0| L[Expert: Multi-step, ambiguous]
```

### Complexity Indicators

| Indicator | Simple | Medium | Complex |
|-----------|--------|--------|---------|
| Token count | <50 | 50–200 | >200 |
| Question type | Factual | Explanatory | Analytical |
| Domain | General | Domain-specific | Cross-domain |
| Prior accuracy | >90% hit | 70–90% | <70% |
| Retrieval needed | No | 1–3 chunks | 5+ chunks |

## Semantic Caching Architecture

```mermaid
flowchart TD
    subgraph Cache Layer
        A[Query] --> B[Embed Query]
        B --> C[Vector Search Cache]
        C --> D{Similarity > 0.95?}
        D -->|Yes| E[Return Cached Response]
        D -->|No| F[Continue to Model]
    end

    subgraph Response Path
        F --> G[Model Generates]
        G --> H[Quality Score]
        H --> I{Score > 0.8?}
        I -->|Yes| J[Add to Cache]
        I -->|No| K[Don't Cache]
        J --> L[Return Response]
        K --> L
    end

    subgraph Cache Maintenance
        M[Cache Eviction] --> N{Policy}
        N -->|LRU| O[Remove Oldest Accessed]
        N -->|Quality| P[Remove Lowest Scoring]
        N -->|TTL| Q[Remove Expired]
    end
```

### Cache Tiers

| Tier | Match Type | TTL | Use Case |
|------|------------|-----|----------|
| **Exact** | Hash match | 24h | Identical queries |
| **Semantic** | Embedding similarity >0.95 | 4h | Paraphrased queries |
| **Template** | Pattern + slot match | 1h | "What is the price of [X]?" |
| **Negative** | Known unanswerable | 1h | Don't retry what can't be answered |

## RAG Cost Optimization

```mermaid
flowchart TD
    subgraph Retrieval
        A[Query] --> B[Embed Query]
        B --> C[Vector Search]
        C --> D[Top-K Chunks]
    end

    subgraph Chunk Selection
        D --> E[Relevance Filter]
        E --> F[Deduplication]
        F --> G[Token Budget Fit]
        G --> H{Chunks fit budget?}
        H -->|Yes| I[Include All]
        H -->|No| J[Rank and Truncate]
    end

    subgraph Context Assembly
        I --> K[Assemble Context]
        J --> K
        K --> L[Compress if Needed]
        L --> M[Final Prompt]
    end
```

### Retrieval Cost Factors

| Factor | Cost Driver | Optimization |
|--------|-------------|--------------|
| Embedding calls | $0.02 per 1M tokens | Batch embeddings; cache query embeddings |
| Vector DB queries | ~$0.0001 per query | Limit top-K; filter before search |
| Chunk count | More chunks = more context tokens | Smart truncation; relevance threshold |
| Re-ranking | Additional LLM call | Only rerank when retrieval confidence low |

## Token Budget Management

```mermaid
flowchart LR
    subgraph Budget Allocation
        A[Total Budget: 4000 tokens]
        A --> B[System Prompt: 500]
        A --> C[RAG Context: 2000]
        A --> D[Conversation: 1000]
        A --> E[Output Buffer: 500]
    end

    subgraph Dynamic Adjustment
        F[Long Conversation?]
        F -->|Yes| G[Reduce RAG to 1500]
        F -->|No| H[Keep RAG at 2000]
        
        I[Complex Query?]
        I -->|Yes| J[Increase Output to 800]
        I -->|No| K[Keep Output at 500]
    end
```

### Token Budget Template

```yaml
budget:
  total: 4000  # Or 8000/16000 for larger models
  
  fixed:
    system_prompt: 500
    tool_definitions: 300
    
  variable:
    rag_context:
      default: 2000
      min: 500
      max: 3000
    conversation_history:
      default: 1000
      min: 200
      max: 2000
    output_buffer:
      default: 500
      min: 200
      max: 1000

  priority_order:
    - system_prompt  # Never reduce
    - tool_definitions  # Never reduce
    - output_buffer  # Rarely reduce
    - rag_context  # Reduce second
    - conversation_history  # Reduce first (summarize)
```

## Cost Attribution Flow

```mermaid
flowchart TD
    subgraph Per-Request Tracking
        A[Request] --> B[Generate Request ID]
        B --> C[Track Start Time]
        C --> D[Execute Pipeline]
        D --> E[Collect Costs]
    end

    subgraph Cost Components
        E --> F[Embedding Cost]
        E --> G[Retrieval Cost]
        E --> H[LLM Cost]
        E --> I[Tool Call Cost]
        E --> J[Judge Cost]
    end

    subgraph Attribution
        F --> K[Cost Record]
        G --> K
        H --> K
        I --> K
        J --> K
        
        K --> L[By User]
        K --> M[By Feature]
        K --> N[By Chatbot]
        K --> O[By Message Type]
    end

    subgraph Aggregation
        L --> P[User Cost Dashboard]
        M --> Q[Feature P&L]
        N --> R[Chatbot Economics]
        O --> S[Optimization Targets]
    end
```

### Cost Record Schema

```json
{
  "request_id": "req_abc123",
  "timestamp": "2024-03-15T10:30:00Z",
  "user_id": "user_xyz",
  "chatbot_id": "bot_123",
  "costs": {
    "embedding": {
      "tokens": 150,
      "cost_usd": 0.000003
    },
    "retrieval": {
      "chunks_fetched": 5,
      "cost_usd": 0.00001
    },
    "llm": {
      "model": "gpt-4o-mini",
      "input_tokens": 2500,
      "output_tokens": 300,
      "cost_usd": 0.00056
    },
    "judge": {
      "model": "gpt-4o-mini",
      "tokens": 800,
      "cost_usd": 0.00012
    },
    "total_usd": 0.00068
  },
  "metadata": {
    "cache_hit": false,
    "model_upgrade": false,
    "retry_count": 0
  }
}
```

## Quality-Cost Tradeoff Visualization

```mermaid
quadrantChart
    title Quality vs Cost Tradeoff
    x-axis Low Cost --> High Cost
    y-axis Low Quality --> High Quality
    quadrant-1 "Premium (viable for high-value)"
    quadrant-2 "Sweet Spot (target)"
    quadrant-3 "Cheap but Broken (avoid)"
    quadrant-4 "Overbuilt (waste)"
    "Cached responses": [0.1, 0.75]
    "Small model simple queries": [0.2, 0.8]
    "Small model complex queries": [0.25, 0.4]
    "Large model all queries": [0.9, 0.85]
    "Hybrid routing": [0.4, 0.82]
    "No RAG": [0.15, 0.3]
    "Excessive RAG": [0.7, 0.78]
```

## End-to-End Cost-Optimized Pipeline

```mermaid
flowchart TD
    A[User Message] --> B[Quick Intent Check]
    B --> C{Cacheable?}
    
    C -->|Yes| D[Semantic Cache Lookup]
    D --> E{Hit?}
    E -->|Yes| F[Return Cached - $0.0001]
    E -->|No| G[Continue]
    
    C -->|No| G
    
    G --> H[Complexity Score]
    H --> I{Score}
    
    I -->|Simple| J[Small Model - $0.0003]
    I -->|Medium| K[Small Model + RAG - $0.001]
    I -->|Complex| L[Large Model + RAG - $0.01]
    
    J --> M[Quality Gate]
    K --> M
    L --> M
    
    M --> N{Quality OK?}
    N -->|Yes| O[Response]
    N -->|No, budget allows| P[Upgrade Model]
    N -->|No, budget exhausted| Q[Response + Disclaimer]
    
    P --> L
    
    O --> R[Cache if Quality > 0.8]
    R --> S[Log Costs]
```
