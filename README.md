```text
 Antigravity Context v0.7.0   Chat: "Refactor Auth Pipeline" (90a7cb81 · 14:22:09)
 ─────────────────────────────────────────────────────────────────────────
  Chat    Refactor Auth Pipeline (90a7cb81)
  Model   Gemini 3.8 Pro (Gemini · 1.0M max)
  Usage   412,840 / 1.0M tokens  (41%)   ● Optimal Recall
  [███████████████░░░░░░░░░░░░░░░░░░░░░] 41%

  Memory Breakdown
    ● System  18.4k  (4%)    ● Prompts  12.9k  (3%)
    ● Model   84.2k  (20%)   ● Tools    297.3k (72%)

  Active Workspace Files
    MOD authService.ts       (6)     NEW tokenGuard.test.ts  (2)
    REF sessionStore.ts      (4)     MOD routes.ts           (3)

  Tools   view_file (14) · run_command (9) · replace_file_content (6)
 ─────────────────────────────────────────────────────────────────────────
```

# Antigravity Active Context Tracker

**A flight recorder, bloat inspector, and non-destructive context compactor for Google Antigravity IDE, VS Code, and the terminal (`ag-context`).**

Long agent sessions don't fail suddenly — they quietly drown in 300k+ tokens of stale directory trees, old stack traces, and repeated file dumps until the model starts forgetting your actual instructions. **Antigravity Active Context Tracker (`v0.7.0`)** streams `transcript.jsonl` off disk in real time, flags the exact steps eating your window, and compacts old tool noise in place while keeping your latest turns untouched.

## What One `ag-context compact` Does

```text
  BEFORE  [████████████████████████████░░░░░░░░]  78%  (780.4k / 1.0M)  ● High Risk
                                     │
                           $ ag-context compact
                    (backup -> stub old tool dumps -> keep last 3 turns intact)
                                     ▼
  AFTER   [███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]   7%  ( 68.1k / 1.0M)  ● Optimal Recall
                                     │
                           $ ag-context undo   (instant .bak rollback anytime)
```

## Recall Zones & Smart Hybrid Compactor (`v0.6.0–v0.7.0`)

- **0–50% · Optimal Recall** — Sharp attention density across files and constraints.
- **50–70% · Moderate Dilution** — Historical tool outputs begin competing with recent directives.
- **>70% · High Risk** — Context saturation; run `ag-context inspect` to see the worst offenders, then `ag-context compact`.

Inside [`ContextCompacter`](src/services/contextCompacter.ts):
1. **Turn-Aware Sliding Window** — Preserves the latest complete conversational turns 100% verbatim.
2. **Observation Stubbing & File Deltas** — Replaces massive historical command/file dumps with compact structural stubs while keeping file paths, decisions, and edit history intact (~80–95% reduction).
3. **Atomic Rewrite + Backup Rotation** — Writes a safety `.bak` snapshot before touching disk and prunes stale backups via `ag-context clean`.
4. **Dynamic Model Detection (`modelDetector.ts`)** — Automatically detects the active model family and context ceiling.

## Dual Cockpit: Terminal CLI + IDE Sidebar

### `ag-context` CLI Reference

| Command | Alias | Purpose |
| :--- | :--- | :--- |
| `ag-context status` | *(default)* | Print capacity bar, token breakdown, active workspace files, and tool counts |
| `ag-context watch` | — | Live-streaming HUD refreshing every 1.5 seconds |
| `ag-context compact` | — | Apply Smart Hybrid Compaction in place with automatic `.bak` snapshot |
| `ag-context undo` | `restore` | Roll back to the latest uncompacted backup |
| `ag-context inspect` | `bloat` | Rank the top token-consuming steps, tools, and files |
| `ag-context list` | — | List recent sessions (including subagents) in `~/.gemini/antigravity/brain` |
| `ag-context switch [n]` | `select` | Switch tracked session interactively or by index |
| `ag-context clean` | `prune` | Remove older backup files while retaining active safety snapshots |

### VS Code / Antigravity IDE Commands

| Command ID | Action |
| :--- | :--- |
| `antigravity-context.refresh` | Refresh Active Context |
| `antigravity-context.compactSession` | Compact Current Conversation Tab (In-Place) |
| `antigravity-context.restoreBackup` | Restore Previous Uncompacted Backup |
| `antigravity-context.exportSummary` | Export Context Digest (Markdown) |
| `antigravity-context.selectSession` | Select Conversation Session |

## Install & Run

```bash
git clone https://github.com/kurtstanleydev/Antigravity-Context-Tracker.git
cd Antigravity-Context-Tracker
npm install
npm run compile
```

- **Install the global terminal CLI:** `npm link` then run `ag-context status` or `ag-context watch`.
- **Launch the IDE extension:** Press `F5` in VS Code to open an Extension Development Host, or package a `.vsix` with `vsce package`.

Background research and compaction benchmarks live in [`RESEARCH.md`](RESEARCH.md).
