---
name: lean-context
description: Keep Antigravity coding sessions cheap, fast, and KV-cache-friendly on large or multi-repo projects. Use when auditing a project's AGENTS.md, CodeGraph setup, MCP scope, or PROJECT_MAP.md, or before long multi-day tasks.
---

# Lean Context (Antigravity)

Goal: start small, jump straight to symbols or files in one step, protect the KV cache, and never load what the task does not need.

## 1. Symbol graph first (CodeGraph)
- Use `colbymchenry/codegraph` (`codegraph_explore` / `codegraph_node` via MCP, or `codegraph explore|node|callers|impact` via CLI) before slicing files with `read_file`.
- Gitignore `.codegraph/` and run `codegraph sync` after major refactors or branch switches.
- Start source files with a short header comment so a single grep + line-range read gives full context.

## 2. Index non-code & multi-repo layout (`PROJECT_MAP.md`)
For large, multi-repo, or doc-heavy workspaces, add `PROJECT_MAP.md` at the root (`templates/PROJECT_MAP.md`). Skip it on small single-purpose repos.
- One row per doc, config, source folder, or tool: `` `path` ``, what it is, and **when to open it**.
- Pointers only, never facts (values, states, rules) so the map cannot go stale.
- Keep it honest with `python scripts/mapcheck.py --install-hook` (warns on missing or stale rows; ignores `.codegraph/`, `.cache/`, and `.mapignore` globs).
- When adding, moving, or removing a file, update its map row in the same turn.

## 3. Tiny always-loaded context
- `AGENTS.md`: rules and pointers only—aim for a few KB. Drop in `templates/AGENTS_HYGIENE.md` as a baseline.
- `STATUS.md` (`templates/STATUS.md`): at most 40 lines, rewritten at session end or before `/compact`, read at session start only when resuming non-self-contained work.
- Decision and change logs are newest-first: read the top ~60 lines or grep. Never read whole.

## 4. KV-cache & turn hygiene
Every unnecessary wakeup, serial round-trip, or mode bounce multiplies input token cost.
- **Sync fast commands:** Pass `WaitMsBeforeAsync: 10000` for fast tests, git, and lint commands so they finish synchronously without triggering a background wakeup.
- **Zero polling:** Never poll `manage_task` in a loop—wait reactively for completion notifications.
- **Batch independent tools:** Issue independent reads, searches, and edits in parallel tool calls per turn rather than serial single-tool turns.
- **Compaction & handoff discipline:** Suggest `/compact` (or start a fresh chat) at feature boundaries or ~120k–150k context, especially before commit/push wrap-ups. In Orchestrator sessions, avoid bouncing between Planner and Execution on tiny follow-ups (each handoff busts the KV cache).

## 5. MCP & plugin diet
Antigravity lazy-loads MCP tool schemas, so focus on keeping global `mcp_config.json` minimal:
- Keep only universal CWD-aware servers globally (e.g., `codegraph serve --mcp`).
- Pin workspace-specific MCP servers (multi-repo CodeGraph targets, debuggers, project APIs) inside per-project plugin `mcp_config.json` files so unrelated chats stay clean.

## 6. Never learn the same thing twice
Keep findings in a small searchable KB or `docs/DECISIONS.md` (newest-first). Check it before re-investigating; record what you learned in the same turn.

## 7. Audit checklist (existing project)
1. Check `AGENTS.md` size and contents: move facts out, keep rules/pointers only, and include `templates/AGENTS_HYGIENE.md`.
2. Bootstrap or verify CodeGraph (`codegraph init`, `.codegraph/` in `.gitignore`, `codegraph status`).
3. Audit global `mcp_config.json` vs project plugin `mcp_config.json`: move project-only servers out of global config.
4. For multi-repo or doc-heavy workspaces, create `PROJECT_MAP.md`, run `python scripts/mapcheck.py` until clean, and run `--install-hook`.
5. For multi-day tasks, add `STATUS.md` (<=40 lines) and a newest-first `docs/DECISIONS.md`.
6. Verify `.gitignore` excludes `.codegraph/`, `.cache/`, and build/generated outputs.
7. Run a fresh session on a real task and verify symbols are resolved via CodeGraph without repeated `read_file` slices.

## Companion tools
- **[colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)** — Local Tree-sitter symbol/call-graph index (core to this workflow).
- **[rtk-ai/rtk](https://github.com/rtk-ai/rtk)** — Rust CLI proxy that strips noise from verbose test/git/build output before it hits context.
- **[oraios/serena](https://github.com/oraios/serena)** — LSP-backed symbol navigation & editing MCP for heavy polyglot refactors.
- **[mksglu/context-mode](https://github.com/mksglu/context-mode)** — SQLite FTS5 tool-output sandbox if your workflow queries huge logs or API dumps repeatedly.
