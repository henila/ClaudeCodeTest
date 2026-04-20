# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git workflow

**After every piece of work — no exceptions — commit and push to GitHub.** This ensures no progress is ever lost and the remote always reflects the current state of the project.

```bash
export PATH="$PATH:/c/Program Files/GitHub CLI"
git add <files>
git commit -m "short imperative subject

Optional longer description if the change needs context."
git push
```

Rules for commit messages:
- Subject line: imperative mood, ≤72 chars (e.g. `Add restart button`, `Fix win detection for diagonal`)
- Do not use vague messages like `update`, `fix`, or `changes`
- If multiple logical changes were made, make multiple commits — one per concern

Git identity is already configured locally (`henila / heni07@gmail.com`). Remote: `https://github.com/henila/ClaudeCodeTest`.

## Project structure

Single-file browser app — no build step, no dependencies, no package manager.

- `tictactoe.html` — the entire game (HTML + CSS + JS in one file)

Open directly in a browser to run. No server required.

## Architecture

All game logic lives in `tictactoe.html`:

- **State**: `board` (9-element array), `current` (active player), `gameOver`, `scores`
- **Win detection**: `WINS` constant holds all 8 winning index combinations; `checkWin()` scans them after each move
- **Rendering**: `render()` rebuilds the board DOM from scratch on every state change
- **Entry point**: `init()` resets state and is called on page load and on "New Game"
