---
name: codebase
description: Explore, index, and understand codebases using knowledge graph tools. Use when onboarding to a new project, finding code patterns, tracing call paths, or assessing architecture.
---

# Codebase Explorer

Navigate and understand any codebase quickly using graph-augmented search and architecture analysis.

## When to Use

- Onboarding to an unfamiliar project
- Finding where a function is defined or called
- Understanding data flow through the system
- Assessing architecture and finding coupling issues
- Locating all callers of an API before refactoring

## Prerequisites

This skill requires the `codebase-memory` MCP server. Ensure it is running and the project is indexed before starting.

## Workflow

### 1. Check Index Status

Before exploring, verify the project is indexed:

```
codebase-memory_index_status(project="<project-name>")
```

If not indexed or stale, run:

```
codebase-memory_index_repository(repo_path="<repo-path>", mode="moderate")
```

### 2. Get Architecture Overview

Start with the high-level structure:

```
codebase-memory_get_architecture(project="<project-name>")
```

This returns packages, dependencies, and community-detected clusters (de-facto modules). Use clusters to understand the real architectural seams — they often cut across folder layout.

### 3. Search for Code

Use `search_graph` for definitions and implementations:

```
codebase-memory_search_graph(project="<project-name>", query="user authentication")
```

Use `search_code` for text patterns with structural ranking:

```
codebase-memory_search_code(project="<project-name>", pattern="def handle_request")
```

### 4. Trace Paths

Follow call chains, data flow, or cross-service hops:

```
codebase-memory_trace_path(
    project="<project-name>",
    function_name="process_order",
    mode="calls",
    direction="both"
)
```

For data flow through parameters:

```
codebase-memory_trace_path(
    project="<project-name>",
    function_name="handle_checkout",
    mode="data_flow",
    parameter_name="user_id"
)
```

### 5. Read Source Code

After finding a symbol via `search_graph`, read its implementation:

```
codebase-memory_get_code_snippet(
    project="<project-name>",
    qualified_name="src/services/order.py:create_order"
)
```

### 6. Find Hot Paths

Query for complexity hotspots:

```
codebase-memory_query_graph(
    project="<project-name>",
    query="MATCH (f:Function) WHERE f.transitive_loop_depth >= 3 OR f.linear_scan_in_loop >= 1 RETURN f.qualified_name, f.transitive_loop_depth, f.linear_scan_in_loop ORDER BY f.transitive_loop_depth DESC"
)
```

### 7. Detect Changes

After making modifications, assess impact:

```
codebase-memory_detect_changes(
    project="<project-name>",
    since="HEAD~5"
)
```

## Key Principles

- **Index first, explore second.** A stale index produces wrong answers.
- **Use clusters over folders.** Community detection reveals real module boundaries.
- **Trace before grep.** Graph traversal finds callers and data flow that text search misses.
- **Read source after search.** Use `search_graph` to find the exact qualified name, then `get_code_snippet` to read it.

## Anti-Patterns

- Searching by folder path instead of using `search_graph`
- Assuming code location from naming conventions
- Refactoring without tracing all callers first
- Trusting memory over fresh verification
