# GraphRAG Repository Structure

This document provides an overview of the main structure of the GraphRAG repository.

## Root Directory

| File/Directory | Description |
|----------------|-------------|
| `README.md` | Main project documentation |
| `CHANGELOG.md` | Version history and changes |
| `CONTRIBUTING.md` | Guidelines for contributors |
| `DEVELOPING.md` | Development setup instructions |
| `LICENSE` | MIT License |
| `SECURITY.md` | Security policies |
| `CODE_OF_CONDUCT.md` | Community guidelines |
| `pyproject.toml` | Python project configuration and dependencies |
| `mkdocs.yaml` | Documentation site configuration |

## Main Directories

### `graphrag/` - Core Library

The main Python package containing all GraphRAG functionality:

| Subdirectory | Description |
|--------------|-------------|
| `api/` | High-level API for indexing, querying, and prompt tuning |
| `cache/` | Caching implementations (JSON, memory, noop) |
| `callbacks/` | Callback handlers for workflows and queries |
| `cli/` | Command-line interface implementation |
| `config/` | Configuration management and defaults |
| `data_model/` | Core data structures (Entity, Relationship, Community, Document, etc.) |
| `factory/` | Factory patterns for object creation |
| `index/` | Indexing pipeline (input processing, operations, workflows) |
| `language_model/` | LLM integrations and providers |
| `logger/` | Logging utilities |
| `prompt_tune/` | Prompt tuning and optimization |
| `prompts/` | System prompts for indexing and querying |
| `query/` | Query engines (global search, local search, DRIFT search) |
| `storage/` | Storage backends (file, blob, CosmosDB) |
| `tokenizer/` | Tokenization utilities (tiktoken, litellm) |
| `utils/` | Shared utility functions |
| `vector_stores/` | Vector database integrations (LanceDB, Azure AI Search, CosmosDB) |

### `docs/` - Documentation

Documentation source files for the MkDocs site:

- `index.md` - Documentation home
- `get_started.md` - Getting started guide
- `cli.md` - CLI reference
- `config/` - Configuration documentation
- `query/` - Query documentation
- `index/` - Indexing documentation
- `prompt_tuning/` - Prompt tuning guides
- `examples_notebooks/` - Example notebooks documentation

### `tests/` - Test Suite

Comprehensive test coverage:

| Subdirectory | Description |
|--------------|-------------|
| `unit/` | Unit tests |
| `integration/` | Integration tests |
| `smoke/` | Smoke tests |
| `notebook/` | Notebook tests |
| `verbs/` | Verb/operation tests |
| `fixtures/` | Test fixtures and data |

### `examples_notebooks/` - Example Notebooks

Jupyter notebooks demonstrating GraphRAG usage:

- `community_contrib/` - Community-contributed examples
- `inputs/` - Sample input data for examples

### `unified-search-app/` - Demo Application

A Streamlit-based demo application for GraphRAG:

- `app/` - Application source code
- `Dockerfile` - Container configuration
- `README.md` - Application documentation

### `scripts/` - Utility Scripts

Helper scripts for development:

- `semver-check.sh` - Semantic versioning checks
- `spellcheck.sh` - Spell checking
- `start-azurite.sh` - Azure storage emulator startup

## Key Components

### Query System (`graphrag/query/`)

The query system supports multiple search strategies:

- **Global Search** - Community-based summarization for broad questions
- **Local Search** - Entity-focused search for specific queries
- **DRIFT Search** - Dynamic reasoning for complex queries
- **Dynamic Community Selection** - Intelligent community filtering (`context_builder/dynamic_community_selection.py`)

### Indexing Pipeline (`graphrag/index/`)

The indexing pipeline processes documents through:

- Text splitting and chunking
- Entity and relationship extraction
- Community detection
- Embedding generation
- Graph construction

### Language Model Integration (`graphrag/language_model/`)

Supports multiple LLM providers through a unified interface with:

- Caching support
- Event handling
- Response parsing
