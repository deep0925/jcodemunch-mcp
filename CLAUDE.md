# jcodemunch-mcp

Token-efficient MCP server for source code exploration via tree-sitter AST parsing.

## Project Structure
- `src/jcodemunch_mcp/` - Main package
  - `server.py` - MCP server entry point (27 tools)
  - `parser/` - Tree-sitter AST extraction, language specs, import graph
  - `storage/` - SQLite WAL backend, code index, token tracker
  - `tools/` - Individual tool implementations
  - `summarizer/` - AI-powered symbol summarization
  - `security.py` - Path traversal, symlink, secret filtering
  - `watcher.py` - File watch + incremental re-indexing
- `cli/cli.py` - CLI wrapper
- `tests/` - pytest test suite
- `benchmarks/` - A/B test framework

## Dev Commands
```bash
# Install with all extras
pip install -e ".[all]"

# Run tests
pytest

# Run MCP server
jcodemunch-mcp

# Run with watch mode
JCODEMUNCH_WATCH=true jcodemunch-mcp
```

## Key Conventions
- Python 3.10+, async where needed (MCP handlers)
- SQLite WAL mode for concurrent access
- All tool responses include `_meta` envelope with timing and token savings
- Symbol IDs follow pattern: `file/path.py::QualifiedName#kind`
- Tree-sitter for parsing, BM25 for search ranking
