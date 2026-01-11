# Folder Structure

```
graphrag_openhands_demo/
├── docs/                                    # Documentation files
│   ├── config/                              # Configuration documentation
│   ├── data/
│   │   └── operation_dulce/                 # Sample data for documentation
│   ├── examples_notebooks/
│   │   └── inputs/
│   │       └── operation dulce/
│   │           └── lancedb/                 # LanceDB vector store examples
│   ├── img/
│   │   └── viz_guide/                       # Visualization guide images
│   ├── index/                               # Indexing documentation
│   ├── prompt_tuning/                       # Prompt tuning documentation
│   ├── query/
│   │   └── notebooks/                       # Query notebooks documentation
│   ├── scripts/                             # Documentation scripts
│   └── stylesheets/                         # Documentation stylesheets
│
├── examples_notebooks/                      # Example Jupyter notebooks
│   ├── community_contrib/
│   │   ├── neo4j/                           # Neo4j integration examples
│   │   └── yfiles-jupyter-graphs/           # yFiles visualization examples
│   └── inputs/
│       └── operation dulce/
│           └── lancedb/                     # LanceDB example data
│
├── graphrag/                                # Main source code
│   ├── api/                                 # API module
│   ├── cache/                               # Caching utilities
│   ├── callbacks/                           # Callback handlers
│   ├── cli/                                 # Command-line interface
│   ├── config/
│   │   └── models/                          # Configuration models
│   ├── data_model/                          # Data models
│   ├── factory/                             # Factory patterns
│   ├── index/                               # Indexing module
│   │   ├── input/                           # Input processing
│   │   ├── operations/                      # Index operations
│   │   │   ├── build_noun_graph/
│   │   │   │   └── np_extractors/           # Noun phrase extractors
│   │   │   ├── chunk_text/                  # Text chunking
│   │   │   ├── embed_graph/                 # Graph embedding
│   │   │   ├── embed_text/
│   │   │   │   └── strategies/              # Text embedding strategies
│   │   │   ├── extract_covariates/          # Covariate extraction
│   │   │   ├── extract_graph/               # Graph extraction
│   │   │   ├── layout_graph/                # Graph layout
│   │   │   ├── summarize_communities/
│   │   │   │   ├── graph_context/           # Graph context summarization
│   │   │   │   └── text_unit_context/       # Text unit context summarization
│   │   │   └── summarize_descriptions/      # Description summarization
│   │   ├── run/                             # Index run utilities
│   │   ├── text_splitting/                  # Text splitting utilities
│   │   ├── typing/                          # Type definitions
│   │   ├── update/                          # Index update utilities
│   │   ├── utils/                           # Index utilities
│   │   └── workflows/                       # Index workflows
│   ├── language_model/                      # Language model module
│   │   ├── cache/                           # LLM caching
│   │   ├── events/                          # LLM events
│   │   ├── protocol/                        # LLM protocols
│   │   ├── providers/
│   │   │   ├── fnllm/                       # FNLLM provider
│   │   │   └── litellm/                     # LiteLLM provider
│   │   │       ├── request_wrappers/        # Request wrappers
│   │   │       └── services/
│   │   │           ├── rate_limiter/        # Rate limiting
│   │   │           └── retry/               # Retry logic
│   │   └── response/                        # LLM response handling
│   ├── logger/                              # Logging utilities
│   ├── prompt_tune/                         # Prompt tuning module
│   │   ├── generator/                       # Prompt generators
│   │   ├── loader/                          # Prompt loaders
│   │   ├── prompt/                          # Prompt definitions
│   │   └── template/                        # Prompt templates
│   ├── prompts/                             # Prompt files
│   │   ├── index/                           # Indexing prompts
│   │   └── query/                           # Query prompts
│   ├── query/                               # Query module
│   │   ├── context_builder/                 # Context building
│   │   ├── input/
│   │   │   ├── loaders/                     # Input loaders
│   │   │   └── retrieval/                   # Retrieval utilities
│   │   ├── llm/                             # Query LLM utilities
│   │   ├── question_gen/                    # Question generation
│   │   └── structured_search/               # Structured search
│   │       ├── basic_search/                # Basic search
│   │       ├── drift_search/                # DRIFT search
│   │       ├── global_search/               # Global search
│   │       └── local_search/                # Local search
│   ├── storage/                             # Storage utilities
│   ├── tokenizer/                           # Tokenization utilities
│   ├── utils/                               # General utilities
│   └── vector_stores/                       # Vector store implementations
│
├── scripts/                                 # Utility scripts
│
├── tests/                                   # Test suite
│   ├── fixtures/                            # Test fixtures
│   │   ├── azure/
│   │   │   └── input/                       # Azure test inputs
│   │   ├── min-csv/
│   │   │   └── input/                       # Minimal CSV test inputs
│   │   └── text/
│   │       ├── input/                       # Text test inputs
│   │       └── prompts/                     # Test prompts
│   ├── integration/                         # Integration tests
│   │   ├── cache/                           # Cache integration tests
│   │   ├── language_model/                  # LLM integration tests
│   │   ├── logging/                         # Logging integration tests
│   │   ├── storage/                         # Storage integration tests
│   │   └── vector_stores/                   # Vector store integration tests
│   ├── notebook/                            # Notebook tests
│   ├── smoke/                               # Smoke tests
│   ├── unit/                                # Unit tests
│   │   ├── config/
│   │   │   └── fixtures/                    # Config test fixtures
│   │   ├── indexing/
│   │   │   ├── cache/                       # Indexing cache tests
│   │   │   ├── graph/
│   │   │   │   ├── extractors/
│   │   │   │   │   └── community_reports/   # Community reports tests
│   │   │   │   └── utils/                   # Graph utils tests
│   │   │   ├── input/
│   │   │   │   └── data/                    # Input data tests
│   │   │   ├── operations/
│   │   │   │   └── chunk_text/              # Chunk text tests
│   │   │   ├── text_splitting/              # Text splitting tests
│   │   │   └── verbs/
│   │   │       ├── entities/
│   │   │       │   └── extraction/
│   │   │       │       └── strategies/
│   │   │       │           └── graph_intelligence/
│   │   │       └── helpers/                 # Verb helper tests
│   │   ├── litellm_services/                # LiteLLM service tests
│   │   ├── query/
│   │   │   ├── context_builder/             # Context builder tests
│   │   │   ├── data/                        # Query data tests
│   │   │   └── input/
│   │   │       └── retrieval/               # Retrieval tests
│   │   └── utils/                           # Utility tests
│   └── verbs/
│       └── data/                            # Verb test data
│
└── unified-search-app/                      # Unified search application
    ├── app/
    │   ├── knowledge_loader/
    │   │   └── data_sources/                # Data source loaders
    │   ├── rag/                             # RAG implementation
    │   ├── state/                           # Application state
    │   └── ui/                              # User interface
    └── images/                              # Application images
```

## Root Files

- `CHANGELOG.md` - Project changelog
- `CODEOWNERS` - Code ownership definitions
- `CODE_OF_CONDUCT.md` - Code of conduct
- `CONTRIBUTING.md` - Contribution guidelines
- `DEVELOPING.md` - Development guide
- `LICENSE` - Project license
- `RAI_TRANSPARENCY.md` - Responsible AI transparency
- `README.md` - Project readme
- `SECURITY.md` - Security policy
- `SUPPORT.md` - Support information
- `breaking-changes.md` - Breaking changes documentation
- `cspell.config.yaml` - Spell check configuration
- `dictionary.txt` - Custom dictionary
- `mkdocs.yaml` - MkDocs configuration
- `pyproject.toml` - Python project configuration
- `uv.lock` - UV lock file
