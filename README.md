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

**Real-time context-window telemetry, token-bloat diagnostics, and Smart Hybrid Compaction for Google Antigravity IDE, VS Code, and the terminal (`ag-context`).**

Long coding sessions silently accumulate hundreds of thousands of stale tool-output tokens until model recall degrades. **Antigravity Active Context Tracker (`v0.7.0`)** watches your session's `transcript.jsonl` on disk via streaming line parsing, breaks down exactly where tokens are going, and compacts historical tool noise in place while keeping recent turns intact and reversible.

## Dual Interface: IDE Extension + Standalone CLI

| Surface | Entrypoint | What You Get |
| :--- | :--- | :--- |
| **VS Code / Antigravity IDE Extension** | `src/extension.ts` | Activity Bar Webview dashboard, Status Bar capacity meter, session switcher, one-click compact, backup restore, and Markdown digest export |
| **Global Terminal CLI (`ag-context`)** | `src/cli.ts` | High-density terminal HUD, live streaming `watch` monitor, bloat inspector, interactive session picker, and atomic on-disk compaction |

## How the Smart Hybrid Compactor Works (`v0.6.0–v0.7.0`)

Instead of wiping conversation memory or summarizing everything blindly, [`ContextCompacter`](src/services/contextCompacter.ts) runs a turn-aware pipeline:

1. **Sliding Turn Preservation** — Preserves the latest complete conversational turns 100% verbatim so active reasoning, edits, and instructions never lose fidelity.
2. **Observation Stubbing & File Deltas** — Condenses bulky historical tool payloads (giant directory listings, raw command dumps, repeated file reads) into compact structural stubs while retaining file paths, symbol edits, and technical decisions—typically reclaiming **80%–95%** of bloated tokens.
3. **Atomic Write + Rotating Backups** — Writes a safety `.bak` snapshot before every rewrite and automatically prunes older backups (`ag-context clean`). Instant rollback via `ag-context undo` or the IDE Restore command.
4. **Automatic Model & Limit Detection (`modelDetector.ts`)** — Detects the active model family and context ceiling dynamically, surfacing **Optimal (0–50%)**, **Moderate (50–70%)**, and **High Risk (>70%)** recall gauges.

## `ag-context` CLI Reference

| Command | Alias | Action |
| :--- | :--- | :--- |
| `ag-context status` | *(default)* | Print context capacity gauge, token breakdown, active files, and tool counts |
| `ag-context watch` | — | Live-streaming terminal HUD refreshing every 1.5s |
| `ag-context compact` | — | Run Smart Hybrid Compaction in place with automatic `.bak` creation |
| `ag-context undo` | `restore` | Roll back the active session to the latest uncompacted backup |
| `ag-context inspect` | `bloat` | Rank the top token-consuming steps, tools, and files |
| `ag-context list` | — | List recent sessions (including subagents) in `~/.gemini/antigravity/brain` |
| `ag-context switch [n]` | `select` | Switch the tracked session interactively or by index |
| `ag-context clean` | `prune` | Prune older backup files while keeping the latest safety snapshots |

## VS Code / IDE Commands

| Command ID | Palette Action |
| :--- | :--- |
| `antigravity-context.refresh` | Refresh Active Context |
| `antigravity-context.compactSession` | Compact Current Conversation Tab (In-Place) |
| `antigravity-context.restoreBackup` | Restore Previous Uncompacted Backup |
| `antigravity-context.exportSummary` | Export Context Digest (Markdown) |
| `antigravity-context.selectSession` | Select Conversation Session |

## Installation & Build

```bash
git clone https://github.com/kurtstanleydev/Antigravity-Context-Tracker.git
cd Antigravity-Context-Tracker
npm install
npm run compile
```

- **Use the Global CLI (`ag-context` / `antigravity-context`):**
  ```bash
  npm link
  ag-context status
  ```
- **Run the Extension in VS Code / Antigravity IDE:** Press `F5` to launch the Extension Development Host, or package a `.vsix` with `vsce package` and install via `code --install-extension <file>.vsix`.

## Architecture

```text
src/
├── cli.ts                          # Standalone ag-context / antigravity-context terminal HUD
├── extension.ts                    # VS Code activation, commands, and view registration
├── services/
│   ├── transcriptWatcher.ts        # Streaming session & transcript.jsonl reader
│   ├── modelDetector.ts            # Dynamic active model & context-limit resolver
│   ├── contextAnalyzer.ts          # Token attribution, file status & bloat ranking
│   └── contextCompacter.ts         # Smart Hybrid Compactor & backup rotation
├── views/                          # Webview dashboard, HTML renderer & Status Bar item
└── test/                           # Analyzer, compactor, smart-compactor & CLI test suites
```

See [`RESEARCH.md`](RESEARCH.md) for the context-distillation benchmark notes behind the v0.7.0 compactor.
