# PROJECT_MAP: where things are, and when to open them

Read this when you need to FIND something, not at every session start. Pointers only: what a file is for and when to
open it. Facts live in the files it points to. Rules are in `AGENTS.md`; current state in `STATUS.md`.
Missing rows: `python scripts/mapcheck.py`.

## How to read cheaply
- **CodeGraph first:** Query `codegraph_explore` / `codegraph_node` (or CLI `codegraph explore|node|callers|impact`) before slicing files with `read_file`.
- **Find before you read:** Grep a symbol or keyword in the file this map points to, then read only that line range.
- **Newest-first logs** (`docs/DECISIONS.md`, `docs/CHANGELOG.md`): Read the top ~60 lines or grep. Never read whole.
- **Header comments:** Start source files with a short header comment: read the header, then grep.
- **Never open:** `.codegraph/`, `build/`, `.cache/`, `node_modules/`, `backups/`, generated data.
- **Same-turn upkeep:** Added, moved, or removed a file? Fix its row here in the same turn.

## Top level
| path | what | open when |
|---|---|---|
| `AGENTS.md` | Rules: safety, git, KV-cache & tool hygiene | auto-loaded |
| `STATUS.md` | Current state, 40 lines max | start of a non-self-contained task or pre-`/compact` |
| `src/` | Application code (one row per subfolder below) | code changes |
| `docs/DECISIONS.md` | Decision log, newest first | before re-deciding anything |

## src/
| path | what | open when |
|---|---|---|
| `src/example/` | ... | ... |
