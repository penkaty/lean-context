## Token & Context Hygiene (Antigravity)

- **CodeGraph first:** Query `codegraph_explore`/`codegraph_node` (or CLI `codegraph explore|node|callers|impact`) before slicing large files with `read_file`. Gitignore `.codegraph/` and run `codegraph sync` after major refactors or branch switches.
- **Sync commands & zero polling:** Use `WaitMsBeforeAsync: 10000` for fast tests, builds, and git commands so they finish synchronously without background wakeups. Never poll `manage_task` in a loop—wait reactively.
- **Batch independent tools:** Issue independent reads, searches, and edits in parallel tool calls per turn rather than serial single-tool turns.
- **Compaction & handoff discipline:** Suggest `/compact` (or start a fresh chat) at feature boundaries or ~120k–150k context—especially before commit/push wrap-ups. In Orchestrator sessions, avoid bouncing between Planner and Execution on tiny follow-ups (each handoff busts the KV cache).
- **Pointers (if present):** Check `PROJECT_MAP.md` to locate files in one step; read `STATUS.md` only when resuming multi-day work.
