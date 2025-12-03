# Lab 3: AgentCore Gateway Semantic Search Optimization

**AI Dojo - Blue Belt (Weeks 6-7)**
**Repository**: `agentcore-gateway-semantic-optimization`
**Duration**: 3-4 days
**Stories**: 4

## Overview

Compare AgentCore Gateway's built-in semantic search against a custom implementation using Bedrock Embeddings + FAISS. This lab teaches when to use gateway features vs. custom solutions, optimization techniques, and performance benchmarking at scale (300 tools).

## Learning Objectives

- Deploy gateway with 300 tools at scale
- Implement custom vector search for comparison
- Measure precision, latency, and token reduction
- Understand tradeoffs: gateway semantic search vs. custom
- Optimize for production performance (60% token reduction, 35% latency reduction)

## Lab Architecture

```
Agent Query: "How much will pavers cost?"
  ↓
┌─────────────────────────┬─────────────────────────────┐
│ Gateway Semantic Search │ Custom FAISS Implementation │
├─────────────────────────┼─────────────────────────────┤
│ x_amz_bedrock_agentcore │ Bedrock Embeddings API      │
│ _search (built-in)      │ (manual call)               │
│         ↓               │         ↓                   │
│ Gateway indexes tools   │ FAISS vector index          │
│ automatically           │ (manually built)            │
│         ↓               │         ↓                   │
│ Returns top-5 tools     │ Returns top-5 tools         │
└─────────────────────────┴─────────────────────────────┘
                  ↓
Send ONLY 5 relevant tool schemas to LLM (2K tokens)
              vs.
Send all 300 tool schemas (50K tokens)
                  ↓
60% token reduction, 35% latency reduction
```

## What AgentCore Gateway Provides

- ✅ Built-in semantic search (automatic tool indexing)
- ✅ `x_amz_bedrock_agentcore_search` tool
- ✅ Bedrock embeddings integration
- ✅ No vector database management needed

## What You Must Build (For Comparison)

- ⚠️ Custom FAISS vector search implementation
- ⚠️ Manual embedding generation via Bedrock API
- ⚠️ 300-tool synthetic catalog
- ⚠️ 50-query test set with ground truth
- ⚠️ Performance benchmark (gateway vs. custom)
- ⚠️ Comparison report with recommendations

## Prerequisites

- Completed Lab 1 & Lab 2
- Understanding of vector embeddings
- Python 3.9+
- FAISS library

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Generate 300-Tool Catalog

```bash
python generate_tool_catalog.py
```

### 3. Deploy Gateway with 300 Tools

```bash
python deploy_gateway_300_tools.py
```

### 4. Build Custom Vector Search

```bash
python build_custom_search.py
```

### 5. Run Comparison Benchmark

```bash
python benchmark_comparison.py
```

## Repository Structure

```
agentcore-gateway-semantic-optimization/
├── README.md                          # This file
├── DOJO_MAPPING.md                    # Comprehensive lab documentation
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git ignore rules
├── LICENSE                            # MIT License
├── generate_tool_catalog.py           # Story 3.1: Generate 300 tools
├── deploy_gateway_300_tools.py        # Story 3.1: Deploy gateway
├── build_custom_search.py             # Story 3.2: Custom FAISS search
├── compare_approaches.py              # Story 3.3: Gateway vs. custom
├── benchmark_comparison.py            # Story 3.4: Performance tests
├── tools_catalog_300.json             # Generated tool catalog
├── test_queries_50.json               # Test set with ground truth
├── custom_search/                     # Custom implementation
│   ├── embeddings.py
│   ├── faiss_index.py
│   └── search_interface.py
├── tests/                             # Test suite
│   ├── test_gateway_search.py
│   ├── test_custom_search.py
│   ├── test_precision.py
│   └── test_pass_criteria.py
├── docs/                              # Documentation
│   ├── comparison_report.md
│   ├── when_to_use_gateway.md
│   └── optimization_guide.md
└── examples/                          # Example code
    ├── query_gateway_search.py
    └── query_custom_search.py
```

## User Stories (4 Total)

### Story 3.1: Generate 300-Tool Catalog and Index with Gateway
Generate synthetic 300-tool catalog, deploy gateway with semantic search enabled.

### Story 3.2: Build Custom Vector Search for Comparison
Implement custom semantic search using Bedrock Embeddings + FAISS.

### Story 3.3: Compare Gateway vs. Custom Semantic Search
Build 50-query test set, measure Precision@5 and MRR for both approaches.

### Story 3.4: Benchmark Performance and Validate Pass Criteria
Run before/after benchmark proving 35% latency and 60% token reduction.

## Pass Criteria

**Correctness**:
- 300 tools indexed in both approaches
- Precision@5 ≥0.9 (90% relevant in top 5)
- MRR ≥0.85 (Mean Reciprocal Rank)
- P95 retrieval latency <500ms

**Performance**:
- Latency reduction ≥35% vs. naive (send all 300 tools)
- Token reduction ≥60% vs. naive
- Cache hit rate ≥40% after 100 queries

**Comparison**:
- Side-by-side metrics documented
- Tradeoff analysis complete
- Recommendations for when to use each approach

## Tool Categories (300 Total)

- Weather (20 tools)
- Pricing (30 tools)
- Scheduling (40 tools)
- Equipment (25 tools)
- Materials (30 tools)
- Permits (15 tools)
- Routing (20 tools)
- Analytics (30 tools)
- Reporting (25 tools)
- Integrations (65 tools)

## Performance Metrics

### Naive Approach (Baseline)
- **Tokens**: 50,000 (all 300 tool schemas)
- **Latency**: ~8-10s
- **Accuracy**: High (agent sees all options)

### Gateway Semantic Search
- **Tokens**: ~2,000 (top 5 tools)
- **Latency**: ~4s (54% reduction)
- **Accuracy**: High (≥95% correct tool selection)
- **Ease**: Very easy (built-in)

### Custom FAISS Search
- **Tokens**: ~2,000 (top 5 tools)
- **Latency**: ~4.1s (50% reduction)
- **Accuracy**: High (≥95% correct tool selection)
- **Ease**: Medium (requires maintenance)

## When to Use Gateway vs. Custom

### Use Gateway Semantic Search When:
- ✅ Tools change frequently (automatic re-indexing)
- ✅ Team prefers managed services
- ✅ Cost of maintenance > service cost
- ✅ Integration speed is priority

### Use Custom FAISS Search When:
- ✅ Need fine-grained control over embeddings
- ✅ Complex similarity algorithms required
- ✅ Offline/on-premises deployment needed
- ✅ Custom ranking logic required

## Troubleshooting

### Gateway search returns no results
- Verify semantic search enabled during gateway creation
- Check tool descriptions are descriptive (not just names)
- Wait 5-10 minutes for initial indexing

### Custom search precision low
- Improve tool descriptions (50-100 words)
- Use correct embedding model (Titan Embeddings v2)
- Verify FAISS index built correctly
- Check cosine similarity threshold (≥0.7)

### Performance benchmark fails
- Ensure baseline measured correctly (all 300 tools)
- Verify semantic approaches use same queries
- Check token counting methodology
- Review latency measurement (P95, not average)

## Resources

- [AWS AgentCore Gateway Semantic Search](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-features.html)
- [FAISS Documentation](https://github.com/facebookresearch/faiss)
- [Bedrock Embeddings](https://docs.aws.amazon.com/bedrock/latest/userguide/embeddings.html)
- [Blue Belt User Stories](../BLUE_BELT_USER_STORIES.md)

## License

MIT License - SuperiorCS Group

---

**AI Dojo Blue Belt - Lab 3**
**Version**: 1.0
**Last Updated**: December 2, 2025
