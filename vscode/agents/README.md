# Quota-efficient agent set (solo: Python, JavaScript, Linux scripts, Raspberry Pi 4B GPIO)

Not loaded automatically. Copy the `*.agent.md` files to the VS Code user prompts or agents directory to use them; names collide with the originals, so use one set at a time.

## Agents

| Agent | Role |
|---|---|
| `controller` | Only user-facing agent. Routes, runs safe checks, relays questions, runs tests on request. |
| `flash-worker` | Cheap read-only research for multi-file lookups. |
| `architect` | Plan for risky changes only. |
| `coder` | Production code. Never writes or runs tests. |
| `code-reviewer` | One review pass for Behavior and Risky changes. |
| `test-writer` | Used only on "write tests". Audits code, asks about doubts, then writes tests. |

## Routing

| Class | Route |
|---|---|
| Info/Small | Controller only |
| Behavior | `coder`, then `code-reviewer` |
| Risky (system/network/SSH/GPIO/deletion/contract) | `architect`, `coder`, `code-reviewer` |

Budget: 0 / 2 / 4 subagent calls respectively; the `test-writer` call is extra and only on request.

## Tests

- Written and run only when asked. Nothing is suggested or created automatically.
- "write tests": `test-writer` audits the code under test for obvious mistakes and contract doubts. Result is `NEEDS_DECISION` (no files written; the controller asks you, with proposed defaults) or `TESTS_WRITTEN`.
- Placement: existing repo convention first; otherwise `tests/test_<module>.py` (pytest), `tests/<module>.test.js` (existing runner or `node:test`), `tests/test_<script>.sh` (bats or plain Bash).
- Hardware tests are marked `hardware` and skipped by default; default tests use GPIO mocks and temporary directories.
- "run tests": the controller runs the narrowest command, without the `hardware` marker, and reports only failures.

## Safety

Read-only inspection and syntax/lint checks run without asking. Anything that changes the system or hardware (`sudo`, installs, service restarts, `/etc`, `/boot`, network, SSH, deletions, real GPIO) requires confirmation; configs are backed up first.

## Models

- `controller`, `architect`, `code-reviewer`: `Copilot Fusion (copilot)`.
- `flash-worker`, `coder`, `test-writer`: local `qwen3:8b` (Ollama extension, BYOK) with `Copilot Fusion (copilot)` as fallback when Ollama is unavailable.
- `coder` has no `execute`; the controller runs syntax/lint checks after it returns.
- Local models need tool support (`@capability:tools` in the Language Models editor) and, in Copilot harness sessions, `chat.agentHost.byokModels.enabled`. Whether a BYOK model is accepted in a custom agent's `model:` field is unverified; if not, replace it with the Fusion entry.
- RTX 3070 8 GB: set the Ollama context to 16k (`OLLAMA_CONTEXT_LENGTH=16384`), preferably with `OLLAMA_FLASH_ATTENTION=1` and `OLLAMA_KV_CACHE_TYPE=q8_0`, and keep `maxInputTokens + maxOutputTokens` in VS Code within that window.

## Environment

The controller checks the OS and shell first. If `bash`, `shellcheck`, or similar tools are unavailable (e.g. editor on Windows without Remote-SSH/WSL), it skips those checks and reports it once.
