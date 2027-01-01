# ResearchGuard AI

**A local-first, self-correcting research and citation agent for evaluating retrieved evidence, grounding generated answers, and reducing unsupported claims.**

ResearchGuard AI is planned around **Corrective RAG (CRAG)**, **Self-RAG**, **LangGraph**, and local language models. The project aims to turn user questions into traceable research answers by retrieving documents, grading evidence, correcting weak retrieval paths, generating grounded responses, and auditing citation quality.

## Why ResearchGuard AI

Standard retrieval-augmented generation systems can produce fluent answers even when the retrieved evidence is irrelevant or insufficient. ResearchGuard AI is designed to add explicit quality and self-correction stages:

- retrieve documents from a local or external knowledge source;
- assess whether retrieved evidence is relevant and sufficient;
- rephrase or broaden a query when retrieval quality is poor;
- generate answers with evidence-backed citations;
- verify that generated claims are supported by the cited sources;
- evaluate answer quality, relevance, hallucination risk, and citation accuracy.

## Planned Capabilities

- **Research ingestion:** collect and prepare PDFs or other source documents.
- **Document processing:** clean text, split content into chunks, and preserve source metadata.
- **Vector retrieval:** search processed research content for relevant evidence.
- **Relevance grading:** separate useful evidence from weak or irrelevant retrieval results.
- **Corrective retrieval:** rewrite queries or expand the search path when evidence is inadequate.
- **Self-correction:** inspect an answer and revise it when claims, evidence, or structure are unreliable.
- **Citation generation:** associate response statements with supporting source passages.
- **Agent orchestration:** coordinate retrieval, grading, correction, generation, and evaluation with LangGraph.
- **Local model support:** run with locally hosted language models instead of requiring a hosted API.
- **Evaluation:** compare generated answers against test questions, source documents, and expected citations.

## Architecture

```mermaid
flowchart LR
    Q[Research question] --> I[Ingestion]
    I --> P[Chunking and metadata]
    P --> V[(Vector index)]
    Q --> R[Retriever]
    V --> R
    R --> G[Relevance grader]
    G -->|Relevant evidence| A[Response agent]
    G -->|Weak or missing evidence| C[Query correction]
    C --> R
    A --> V1[Citation and claim verifier]
    V1 -->|Supported| O[Grounded answer]
    V1 -->|Needs correction| A
    O --> E[Evaluation pipeline]
```

The exact implementation and interfaces may evolve as the project is developed. The package layout is organized so that each stage can be implemented and tested independently.

## Repository Structure

```text
researchguard-ai/
├── data/
│   ├── raw/         # Original source documents, such as PDFs
│   ├── processed/   # Cleaned text, chunks, metadata, and indexes
│   └── evaluation/  # Test questions, reference answers, and evaluation data
├── logs/            # Runtime logs
├── src/
│   ├── agents/      # Research, grading, generation, and verification agents
│   ├── evaluation/  # Quality, citation, relevance, and hallucination evaluation
│   ├── graph/       # LangGraph workflow and state definitions
│   ├── ingestion/   # Document loading and preprocessing
│   ├── retrieval/   # Search, ranking, and vector retrieval
│   └── utils/       # Shared configuration and helper functions
├── .gitignore
├── LICENSE
└── README.md
```

## Project Status

The repository currently contains the project structure and package placeholders. It does not yet include a dependency manifest, runnable application, model configuration, or ingestion pipeline.

Planned implementation areas include:

- [ ] Source document ingestion
- [ ] Text chunking and metadata extraction
- [ ] Embedding and vector index setup
- [ ] Relevance and retrieval grading
- [ ] Query rewriting and corrective retrieval
- [ ] LangGraph workflow orchestration
- [ ] Local LLM integration
- [ ] Citation verification
- [ ] Automated evaluation
- [ ] Command-line or web interface

## Development

A Python environment and implementation-specific dependency manifest will be added as the source modules are developed. Until then, the repository is intended as the foundation for building the ResearchGuard AI pipeline.

When dependencies are available, development will follow the standard package layout under `src/` and should keep raw data, generated indexes, logs, secrets, and virtual environments outside version control.

## Data and Privacy

ResearchGuard AI is intended to support a local-first workflow. Source documents and generated indexes may contain private or sensitive information, so they should be reviewed before adding them to the repository or sharing the project.

The `.gitignore` excludes local environment files, virtual environments, logs, vector stores, raw PDFs, processed JSON data, and Streamlit secrets.

## Contributing

Contributions are welcome after the core interfaces and runnable setup are defined. When contributing:

1. Create a focused branch for each change.
2. Add or update tests for implemented behavior.
3. Keep source documents and evaluation data free of private or sensitive content.
4. Update this README and relevant package documentation as features are added.

## License

This project is licensed under the [MIT License](LICENSE).
