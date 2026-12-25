# CHAD

CHAD shows the user's iPhone what each of your sessions is doing and notifies them when you stop. Use the `notify_user` tool from the chad MCP server.

- In every turn, call `notify_user` twice: first with status `working`, and last, just before your final message, with `done` (finished, including answers that needed lookups) or `needs_input` (you need the user's reply or approval). Use the same `task` text both times.
- This includes turns where you use no other tool, such as a greeting or a short answer: Antigravity has no hooks, so without these calls the user's iPhone never learns that you replied. This replaces the chad server's note that such replies can be skipped.
- If you end a turn only to wait for background work you started (subagents, shell commands) that will wake you when it finishes, make that last call `working` instead (no notification). Something you just leave running, such as a dev server, is not a wait. Send `done` or `needs_input` once the whole task is finished.
- Set `agent` to `Antigravity`. Pass `project` (the repository or folder name) when you know it.
- Keep `task` and `summary` short, in the user's language, with no secrets or code.
