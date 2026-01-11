# GraphRAG Code Structure

This document provides an overview of the code structure in the GraphRAG repository.

## Root Directory

```
graphrag_openhands_demo/
├── graphrag/                    # Main source code
├── tests/                       # Test suite
├── docs/                        # Documentation
├── examples_notebooks/          # Example Jupyter notebooks
├── unified-search-app/          # Unified search application
├── scripts/                     # Utility scripts
├── pyproject.toml               # Python project configuration
├── mkdocs.yaml                  # Documentation site configuration
├── README.md                    # Project readme
├── CHANGELOG.md                 # Version changelog
├── CONTRIBUTING.md              # Contribution guidelines
├── DEVELOPING.md                # Development guide
├── CODE_OF_CONDUCT.md           # Code of conduct
├── SECURITY.md                  # Security policy
├── SUPPORT.md                   # Support information
├── LICENSE                      # License file
├── RAI_TRANSPARENCY.md          # Responsible AI transparency
├── breaking-changes.md          # Breaking changes documentation
├── CODEOWNERS                   # Code ownership definitions
├── cspell.config.yaml           # Spell check configuration
├── dictionary.txt               # Custom dictionary
└── uv.lock                      # UV lock file
```

## Main Source Code (`graphrag/`)

```
graphrag/
├── __init__.py                  # Package initialization
├── __main__.py                  # Entry point for CLI
├── py.typed                     # PEP 561 marker file
│
├── api/                         # API layer
├── cache/                       # Caching mechanisms
├── callbacks/                   # Callback handlers
├── cli/                         # Command-line interface
├── config/                      # Configuration management
│   └── models/                  # Configuration models
├── data_model/                  # Data models/schemas
├── factory/                     # Factory patterns
│
├── index/                       # Indexing pipeline
│   ├── input/                   # Input data loaders
│   ├── operations/              # Index operations
│   │   ├── build_noun_graph/    # Noun graph building
│   │   │   └── np_extractors/   # Noun phrase extractors
│   │   ├── chunk_text/          # Text chunking
│   │   ├── embed_graph/         # Graph embedding
│   │   ├── embed_text/          # Text embedding
│   │   │   └── strategies/      # Embedding strategies
│   │   ├── extract_covariates/  # Covariate extraction
│   │   ├── extract_graph/       # Graph extraction
│   │   ├── layout_graph/        # Graph layout
│   │   ├── summarize_communities/  # Community summarization
│   │   │   ├── graph_context/   # Graph context
│   │   │   └── text_unit_context/  # Text unit context
│   │   └── summarize_descriptions/  # Description summarization
│   ├── run/                     # Pipeline execution
│   ├── text_splitting/          # Text splitting utilities
│   ├── typing/                  # Type definitions
│   ├── update/                  # Update operations
│   ├── utils/                   # Index utilities
│   └── workflows/               # Workflow definitions
│
├── language_model/              # Language model integration
│   ├── cache/                   # LLM caching
│   ├── events/                  # LLM events
│   ├── protocol/                # LLM protocols
│   ├── providers/               # LLM providers
│   │   ├── fnllm/               # FNLLM provider
│   │   └── litellm/             # LiteLLM provider
│   │       ├── request_wrappers/  # Request wrappers
│   │       └── services/        # LiteLLM services
│   │           ├── rate_limiter/  # Rate limiting
│   │           └── retry/       # Retry logic
│   └── response/                # LLM response handling
│
├── logger/                      # Logging utilities
│
├── prompt_tune/                 # Prompt tuning
│   ├── generator/               # Prompt generators
│   ├── loader/                  # Prompt loaders
│   ├── prompt/                  # Prompt definitions
│   └── template/                # Prompt templates
│
├── prompts/                     # Prompt templates
│   ├── index/                   # Indexing prompts
│   └── query/                   # Query prompts
│
├── query/                       # Query engine
│   ├── context_builder/         # Context building
│   ├── input/                   # Query input handling
│   │   ├── loaders/             # Data loaders
│   │   └── retrieval/           # Retrieval mechanisms
│   ├── llm/                     # Query LLM integration
│   ├── question_gen/            # Question generation
│   └── structured_search/       # Structured search
│       ├── basic_search/        # Basic search
│       ├── drift_search/        # DRIFT search
│       ├── global_search/       # Global search
│       └── local_search/        # Local search
│
├── storage/                     # Storage backends
├── tokenizer/                   # Tokenization utilities
├── utils/                       # General utilities
└── vector_stores/               # Vector store integrations
```

## Tests (`tests/`)

```
tests/
├── __init__.py
├── conftest.py                  # Pytest configuration
├── mock_provider.py             # Mock providers for testing
│
├── fixtures/                    # Test fixtures
│   ├── azure/                   # Azure-specific fixtures
│   │   └── input/
│   ├── min-csv/                 # Minimal CSV fixtures
│   │   └── input/
│   └── text/                    # Text fixtures
│       ├── input/
│       └── prompts/
│
├── integration/                 # Integration tests
│   ├── cache/                   # Cache integration tests
│   ├── language_model/          # LLM integration tests
│   ├── logging/                 # Logging integration tests
│   ├── storage/                 # Storage integration tests
│   └── vector_stores/           # Vector store integration tests
│
├── notebook/                    # Notebook tests
│
├── smoke/                       # Smoke tests
│
├── unit/                        # Unit tests
│   ├── config/                  # Configuration tests
│   │   └── fixtures/            # Config test fixtures
│   ├── indexing/                # Indexing tests
│   │   ├── cache/               # Cache tests
│   │   ├── graph/               # Graph tests
│   │   │   ├── extractors/      # Extractor tests
│   │   │   │   └── community_reports/
│   │   │   └── utils/           # Graph utility tests
│   │   ├── input/               # Input tests
│   │   │   └── data/            # Test data
│   │   ├── operations/          # Operation tests
│   │   │   └── chunk_text/      # Chunk text tests
│   │   ├── text_splitting/      # Text splitting tests
│   │   └── verbs/               # Verb tests
│   │       └── entities/        # Entity tests
│   │           └── extraction/  # Extraction tests
│   │               └── strategies/
│   │                   └── graph_intelligence/
│   ├── litellm_services/        # LiteLLM service tests
│   ├── query/                   # Query tests
│   │   ├── context_builder/     # Context builder tests
│   │   ├── data/                # Query test data
│   │   └── input/               # Input tests
│   │       └── retrieval/       # Retrieval tests
│   └── utils/                   # Utility tests
│
└── verbs/                       # Verb tests
    └── data/                    # Verb test data
```

## Documentation (`docs/`)

```
docs/
├── index.md                     # Documentation home
├── get_started.md               # Getting started guide
├── cli.md                       # CLI documentation
├── developing.md                # Development guide
├── blog_posts.md                # Related blog posts
├── visualization_guide.md       # Visualization guide
│
├── config/                      # Configuration documentation
├── data/                        # Data documentation
│   └── operation_dulce/         # Example data
├── examples_notebooks/          # Example notebooks
│   └── inputs/                  # Notebook inputs
├── img/                         # Documentation images
│   └── viz_guide/               # Visualization guide images
├── index/                       # Indexing documentation
├── prompt_tuning/               # Prompt tuning documentation
├── query/                       # Query documentation
│   └── notebooks/               # Query notebooks
├── scripts/                     # Documentation scripts
└── stylesheets/                 # Custom stylesheets
```

## Unified Search App (`unified-search-app/`)

```
unified-search-app/
├── Dockerfile                   # Docker configuration
├── README.md                    # App readme
├── pyproject.toml               # Python project config
├── uv.lock                      # UV lock file
│
├── app/                         # Application code
│   ├── knowledge_loader/        # Knowledge loading
│   │   └── data_sources/        # Data source handlers
│   ├── rag/                     # RAG implementation
│   ├── state/                   # State management
│   └── ui/                      # User interface
│
└── images/                      # App images
```

## Scripts (`scripts/`)

```
scripts/
├── semver-check.sh              # Semantic versioning check
├── spellcheck.sh                # Spell check script
└── start-azurite.sh             # Azure emulator startup
```

## Example Notebooks (`examples_notebooks/`)

```
examples_notebooks/
├── community_contrib/           # Community contributions
│   ├── neo4j/                   # Neo4j integration examples
│   └── yfiles-jupyter-graphs/   # yFiles visualization examples
└── inputs/                      # Example input data
    └── operation dulce/         # Sample dataset
        └── lancedb/             # LanceDB vector store
```

## Key Components

### Indexing Pipeline
The indexing pipeline (`graphrag/index/`) processes documents through:
1. **Input loading** - Reading documents from various sources
2. **Text chunking** - Splitting documents into manageable chunks
3. **Graph extraction** - Extracting entities and relationships
4. **Community detection** - Identifying clusters in the graph
5. **Summarization** - Generating summaries for communities
6. **Embedding** - Creating vector embeddings for search

### Query Engine
The query engine (`graphrag/query/`) supports multiple search strategies:
- **Local Search** - Entity-centric search
- **Global Search** - Community-based search
- **DRIFT Search** - Dynamic reasoning search
- **Basic Search** - Simple retrieval

### Language Model Integration
The language model layer (`graphrag/language_model/`) provides:
- Multiple provider support (LiteLLM, FNLLM)
- Rate limiting and retry logic
- Response caching
- Event handling

### Storage & Vector Stores
- **Storage** (`graphrag/storage/`) - File, blob, and database storage
- **Vector Stores** (`graphrag/vector_stores/`) - Vector database integrations
