# jCodeMunch MCP Skill

## Description
Set up and use jcodemunch-mcp to explore codebases with 95%+ token savings. This skill configures the MCP server and provides the recommended workflow for indexed code exploration.

## Setup

### Add as MCP Server (one-liner)
```bash
claude mcp add jcodemunch -- uvx jcodemunch-mcp
```

### Or configure manually in Claude Code settings
Add to your MCP server configuration:
```json
{
  "mcpServers": {
    "jcodemunch": {
      "command": "uvx",
      "args": ["jcodemunch-mcp"],
      "env": {
        "GITHUB_TOKEN": "ghp_...",
        "ANTHROPIC_API_KEY": "sk-ant-..."
      }
    }
  }
}
```

### Local development install
```bash
pip install -e ".[all]"
```

## Workflow

### 1. Index First
Before exploring any codebase, index it:

**Local folder:**
```
index_folder(path="/path/to/project")
```

**GitHub repo:**
```
index_repo(url="owner/repo")
```

### 2. Discover Structure
Get an overview before diving in:
```
suggest_queries(repo="project-name")    # Best starting point for unfamiliar repos
get_repo_outline(repo="project-name")   # High-level structure
get_file_tree(repo="project-name")      # Full directory tree
```

### 3. Search Precisely
Find what you need without reading entire files:
```
search_symbols(repo="project-name", query="authenticate", kind="function")
search_text(repo="project-name", query="TODO|FIXME", is_regex=true)
```

### 4. Retrieve Exactly
Get only the code you need:
```
get_symbol(repo="project-name", symbol_id="src/auth.py::UserService.authenticate#method")
get_symbols(repo="project-name", symbol_ids=["id1", "id2"])  # Batch retrieval
get_file_outline(repo="project-name", file_path="src/auth.py")  # All symbols in a file
get_context_bundle(repo="project-name", symbol_id="...", include_callers=true)
```

### 5. Analyze Impact
Understand relationships before making changes:
```
get_blast_radius(repo="project-name", symbol="calculateScore")
find_importers(repo="project-name", file_path="src/utils.py")
find_references(repo="project-name", identifier="UserService")
get_dependency_graph(repo="project-name", file="src/server.py", direction="both")
get_class_hierarchy(repo="project-name", class_name="BaseHandler")
check_references(repo="project-name", identifier="oldFunction")  # Dead code detection
```

### 6. After Edits
Re-index individual files after changes:
```
index_file(path="/absolute/path/to/changed_file.py")
```

## Tool Reference (27 tools)

### Indexing
| Tool | Purpose |
|------|---------|
| `index_repo` | Index a GitHub repository |
| `index_folder` | Index a local folder |
| `index_file` | Re-index a single file (fast surgical update) |
| `list_repos` | List all indexed repositories |
| `invalidate_cache` | Delete index for a repository |

### Discovery
| Tool | Purpose |
|------|---------|
| `suggest_queries` | Get suggested queries and entry points |
| `get_repo_outline` | High-level repo overview |
| `get_file_tree` | Directory tree view |
| `get_file_outline` | All symbols in a file (batch supported) |

### Retrieval
| Tool | Purpose |
|------|---------|
| `get_symbol` | Get full source of a symbol by ID |
| `get_symbols` | Batch retrieve multiple symbols |
| `get_file_content` | Get raw file content (with optional line range) |
| `get_context_bundle` | Symbol source + imports + callers |

### Search
| Tool | Purpose |
|------|---------|
| `search_symbols` | BM25-ranked symbol search (name, signature, summary) |
| `search_text` | Full-text content search (supports regex) |
| `search_columns` | Search column metadata (dbt/SQL) |

### Analysis
| Tool | Purpose |
|------|---------|
| `find_importers` | Files that import a given file |
| `find_references` | Files that reference an identifier |
| `check_references` | Quick dead-code detection |
| `get_dependency_graph` | File-level import graph (up to 3 hops) |
| `get_blast_radius` | Impact analysis for a symbol change |
| `get_class_hierarchy` | Inheritance chain traversal |
| `get_related_symbols` | Find co-located/related symbols |
| `get_symbol_diff` | Compare symbols across two snapshots |

### Utilities
| Tool | Purpose |
|------|---------|
| `get_session_stats` | Token savings for current session |

## Tips
- Use `detail_level="compact"` in `search_symbols` for broad discovery (15 tokens/result)
- Use `detail_level="full"` to get source inline without a second `get_symbol` call
- Use `token_budget` in `search_symbols` to cap response size
- Batch operations (`file_paths`, `symbol_ids`, `identifiers`) reduce round-trips
- After editing files, use `index_file` instead of re-indexing the whole folder
- Set `JCODEMUNCH_USE_AI_SUMMARIES=false` to skip AI summary generation

## Supported Languages (40+)
Python, JavaScript, TypeScript, TSX, Go, Rust, Java, C, C++, PHP, Dart, C#, Swift, Ruby, Perl, Kotlin, Scala, Haskell, Julia, R, Lua, Bash, CSS, SQL, TOML, Elixir, Erlang, Fortran, Gleam, Nix, Vue, EJS, Verse, Groovy, Objective-C, Protocol Buffers, HCL, GraphQL, AutoHotKey, Assembly, XML, OpenAPI, AL, GDScript, Blade
