# 07 — Knowledge Graph Construction and Indexing

Constructing and indexing the multi-entity archaeological graph (sites, strata, artifacts, claims, evidence links, and sources).

## Scope & Responsibilities
- Representing heterogeneous relationships (`CONTAINS`, `STRATIFIED_ABOVE`, `EVIDENCED_BY`, `GROUNDED_IN`, `CITES`, `CONTRADICTS`) across a unified DAG / hypergraph.
- Supporting fast topological traversal, centrality scoring, isolated claim discovery, and heap-allocated iterative DFS cycle checks that cannot overflow the stack on large matrices.
- Interoperating with external graph standards (e.g., Extended Matrix `s3dgraphy JSON`, Graphviz DOT).

## Current State & Gaps
- **Built (`desktop/`):** `NativeStorage` relational graph store and `graph_engine.hpp` (centrality, shortest evidence chains, Tarjan SCC cycle detection).
- **Built (`experimental/`):** `DirectedStratigraphicGraph` in `structural_contradiction_engine.hpp` (heap-allocated iterative DFS verified on a 10,000-node cycle in 4.23 ms).
- **Pending:** Freezing the C++20 core behind a C-ABI (`episteme_c_api.h`) so MCP/Python tooling can construct and query the graph directly.
