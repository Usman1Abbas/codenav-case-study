# 🧭 CodeNav — Case Study

> Final-year project. **Full source is private.** This is a sanitized architecture write-up.

CodeNav is a **code-understanding platform**: upload a repository and it parses the code across **19 languages**, builds a **knowledge graph**, generates persona-adaptive documentation, and lets you explore and ask questions about the codebase — all from one dashboard.

## The problem
Understanding an unfamiliar codebase is slow and gatekept by tribal knowledge. Existing docs go stale, and they're written for one audience. CodeNav makes a codebase explorable for developers *and* non-technical stakeholders alike.

## My role
Architect and engineer across parsing, graph modeling, the LLM layer, and the interactive frontend.

## Architecture
```
Repo upload
   │
   ├─ Multi-language parser (19 languages) ─▶ symbols, calls, imports, inheritance
   │
   ├─ Neo4j knowledge graph
   │     nodes: Module · Function · Class · Method
   │     edges: CONTAINS · CALLS · IMPORTS · INHERITS · IMPLEMENTS
   │
   ├─ Multi-level docs generator
   │     onboarding · module · directory · architecture (Mermaid) · changelog
   │
   └─ AI chatbot
         intent classification (regex + LLM fallback, 5 categories)
         natural language ─▶ Cypher graph queries
         SSE streaming · graph actions dispatched from chat
```

## Highlights
- **Knowledge graph, not just embeddings.** Code structure is modeled explicitly in **Neo4j**, enabling real queries — shortest path, neighbor expansion, **impact analysis** ("what breaks if I change this?") — rather than fuzzy similarity alone.
- **NL → Cypher.** The chatbot translates natural-language questions into graph queries, classifying intent across structural / behavioral / quality / impact / navigation categories.
- **Persona-adaptive docs.** The same codebase is explained differently for an onboarding dev vs. an architect vs. a non-technical stakeholder.
- **Semantic-zoom visualization.** Cytoscape.js graph with package → module → function zoom and multiple layouts (fcose, dagre/klay, concentric).

## Stack
Python backend · Neo4j · Cytoscape.js · LLM (intent classification + NL→Cypher) · SSE streaming · React frontend · Docker Compose

## Domains demonstrated
Knowledge graphs · agentic retrieval · NL→query translation · static analysis · full-stack + DevOps
