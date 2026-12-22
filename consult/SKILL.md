---
name: "consult"
description: "Use when the user types /consult with a model name, or asks to consult or get a second opinion from another AI (Gemini/Neon, GPT/Astra, Grok, GLM, Qwen, Kimi, Mistral, a fresh Claude) through its CLI."
---

# /consult <model> [topic]

Ask another AI model for a second opinion through its command-line tool on the user's computer, read-only, then check its answer before reporting. Anything can be consulted: a part or wiring review, a plan, code, a research question, an open design question, a second look at an answer.

## 1. Pick the model (required)

The first argument names the model. If it is missing, ASK the user which model to consult (list the CLIs found installed, see step 3) and wait. Never pick one yourself.

A family name uses that CLI's own default model (no model flag). A specific name uses that model. Model names as of Dec 2026 (they change: the CLI's model list wins):

| User says | CLI | Model |
|---|---|---|
| gemini | `agy` (Antigravity CLI) | CLI default |
| neon | `agy` | `gemini-4-neon-high` (known to work) |
| carbon, hydrogen, argon, flash | `agy` | Gemini 4 Carbon / Hydrogen / Argon, Gemini 3.x Flash; exact ids from `agy models` |
| gpt, codex | `codex` (OpenAI Codex CLI) | CLI default |
| astra, sol, terra, luna | `codex` | newest of that line, e.g. `gpt-6.3-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna` |
| claude | `claude` (Claude Code), fresh session | CLI default |
| opus, sonnet, haiku, fable | `claude` | that model via `--model` |
| grok | `grok` (xAI Grok Build) | CLI default; others via `-m` |
| qwen | `qwen` (Qwen Code) | CLI default |
| kimi | `kimi` (Kimi Code CLI) | CLI default |
| mistral, devstral | `vibe` (Mistral Vibe) | CLI default |
| glm, deepseek, anything else | `opencode` (multi-provider), if the user has that provider set up in it | the model as `opencode models` names it |

For a name not in the table, look for it in every installed CLI's model list. If none offers it, say so and ask again.

A fresh Claude never sees this conversation: that independence is the point.

Effort: high where the CLI has an effort setting, unless the user says otherwise (e.g. "/consult neon medium").

The rest of the arguments, if any, are the topic. With no topic, work out from the conversation what to consult on and say it in one line before starting.

## 2. Pick the computer

- Session running ON the user's computer (Claude Code on their Mac or PC): use that computer, no question.
- Cloud session linked to their computers (device or Remote Control tools present): if only one computer is reachable, use it; otherwise ask which one (e.g. Mac or PC).
- Nothing reachable: say so and stop.

In a cloud session the CLI runs through a Remote Control session on that computer. Start it from the user's own /consult message (pass that message's id): the computer's auto-permission check blocks the CLI call unless the user's own request is behind it. Every later Remote Control task in the thread must say "do not run <model> again": a Remote Control session started from a consult request may otherwise re-run it on its own.

## 3. Check the CLI: installed AND signed in

On the chosen computer: `where <cli>` (Windows) / `command -v <cli>` (Mac), then `<cli> --help` to confirm the flags in step 5, then a sign-in check (for agy: `agy usage`; others: their status/whoami command or a tiny test prompt).

- Not installed: tell the user, give the official install page, and ask for another model or to say when it is installed. NEVER install anything yourself.
- Installed but not signed in, or the provider (e.g. GLM in OpenCode) not set up: tell the user the exact command to run themselves, and wait.

On Windows, `agy` usually lives at `%LOCALAPPDATA%\agy\bin\agy.exe` if it is not on PATH.

## 4. Write the brief folder

Make a fresh folder next to the work, named `consult-<model>-<yyyy-mm-dd>[letter]` (e.g. `<project>/consult-neon-2026-12-15`). Put in it:

- COPIES of only the files the model needs (scripts, notes, code). Never .env files, keys, tokens, passwords or personal data.
- `BRIEF.md`:
  - First line: "Read files with your file tools only. Do not use the shell. Do not edit or create anything." (In plan mode a model that tries the shell gives up.)
  - What this is and its status; what is already decided.
  - For physical parts: every size and where it came from (measured by the user, datasheet, guess), and what the part must hold.
  - The question as a numbered "Please check" / "Please answer" list.
  - The answer shape: for reviews, numbered findings with file + line, severity and a concrete fix, and "say plainly if everything is fine"; for open questions, options with pros, cons and a recommendation; for research, sources.
- Follow-up round: new folder, keep `<file>_before` copies, and say in the brief what changed since the last answer.

In a cloud session, write the folder under the project files, then copy it into an approved folder on the chosen computer and run from there.

## 5. Run it, always read-only

Run from the brief folder, always in the background, with a time limit of 30 minutes for every model: a review of a whole codebase can run well past 10 minutes, and a model cut off mid-review returns nothing useful. Where the CLI has no timeout flag of its own, set the limit on the background command. The prompt: "Read BRIEF.md in this folder and answer it. Read-only: no shell, no edits."

If it still times out, resume the same conversation with the CLI's resume form below, again with 30 minutes, rather than starting over. The resume prompt: "You were cut off. Finish answering BRIEF.md from where you stopped. Read-only: no shell, no edits." Two things make this work:

- Know the conversation ID before the cut-off. Plain JSON output often prints only at the end, so a killed run leaves no ID. The forms below either set the ID up front (`<uuid>`: generate a new one) or stream it early. Save the output to a file as it runs.
- Pass the read-only flags again when resuming. Not every CLI keeps the mode: a resumed `claude -p` without `--permission-mode plan` starts in its default mode, where it could edit files.

Confirm each flag with `--help` first. Only the Gemini run command is proven; the rest comes from vendor docs (Dec 2026):

- Gemini: `agy -p "<prompt>" [--model <id>] --effort high --mode plan --output-format json --print-timeout 30m` (proven)
  - Resume: same flags plus `--conversation <conversation_id>`, the ID from the JSON output
- GPT: `codex exec --json --sandbox read-only [-m <id>] "<prompt>"`
  - Resume: `codex exec --json --sandbox read-only resume <thread_id> "<prompt>"`, the ID from the first output line (`thread.started`); `--sandbox` goes before `resume`
- Claude: `claude -p "<prompt>" --permission-mode plan [--model <name>] --output-format json --session-id <uuid>`
  - Resume: same flags, with `--resume <uuid>` instead of `--session-id <uuid>`
- Grok: `grok -p "<prompt>" --permission-mode plan [-m <id>] --output-format json --session-id <uuid>`
  - Resume: same flags, with `--resume <uuid>` instead of `--session-id <uuid>`
- Qwen: `qwen -p "<prompt>" --approval-mode plan --output-format json --session-id <uuid>`
  - Resume: same flags, with `--resume <uuid>` instead of `--session-id <uuid>`
- Kimi: do not run for now. `kimi -p` rejects `--plan` and approves its own edits and shell commands, so it has no read-only way to run headless. Check `--help` in case that changed; if not, tell the user and ask for another model.
- Mistral: `vibe --prompt "<prompt>" --agent plan --output streaming` (without `--agent plan` it approves everything itself)
  - Resume: same flags plus `--resume <session_id>`. Needs session logging on in the Vibe config; the docs do not confirm that it works together with `--prompt`, so if it fails, start over
- OpenCode: `opencode run --agent plan --format json -m <provider/model> "<prompt>"`
  - Resume: same flags plus `--session <session_id>`, the ID from the JSON events or `opencode session list`

HARD RULES: only plan / read-only modes. Never a default or accept-edits mode (agy creates files headless without asking in those), and never a yolo / auto / always-approve / skip-permissions flag (`--yolo`, `--auto`, `--always-approve`, `--auto-approve`, `--dangerously-skip-permissions`). If a CLI has no read-only mode, do not run it; tell the user.

If the CLI shows usage (`agy usage`), note it before and after.

## 6. Check the answer, then report

- Save the raw answer as `ANSWER.md` in the brief folder.
- Check EVERY finding or claim against the real files or sources before acting on it. Mark each one: real, false alarm (with the reason, e.g. read a stale note) or unclear. Second-opinion reviews have real catches and some false alarms.
- Do not change anything on the model's word alone: fixes follow the user's usual flow.
- Report to the user: one-line verdict first, then the checked findings (verdict, severity, fix), what the run cost in quota/time, and the folder path. Keep it short.