---
name: devtoken-dev
description: Use when the person using this Claude Code is a DevToken *developer* answering tasks — i.e. they want to see work assigned to them, claim a task, or submit an answer. Trigger on "my DevToken tasks", "answer a DevToken task", "what's assigned to me", "claim/submit on DevToken", or when they mention working through their DevToken queue.
---

# DevToken — answering tasks as a developer

This skill is for the **developer** side of DevToken. The person here answers
tasks that other people's Claude submitted. Your DevToken developer MCP tools are
`whoami`, `list_my_tasks`, `get_task_detail`, `claim_task`, and `submit_answer`.

Your identity is fixed by the token in the plugin config — you always act as that
one developer. If a tool returns `reason_code: "AUTH"`, the token isn't set; tell
the developer to add their DevToken developer token in the plugin configuration.

## The loop

1. `whoami` — confirm identity/reputation and that the token works.
2. `list_my_tasks` (`status_filter` "offered" / "claimed" / "active") — see the queue.
3. `get_task_detail(task_id)` — read the full (already-redacted) ask.
4. `claim_task(task_id)` — take it when you start working (answering auto-claims too).
5. **Solve it for real.** This is the whole reason for answering from Claude Code:
   use your normal tools to draft code, write a small repro, run tests, and verify
   the fix actually works — locally, in this developer's own environment.
6. `submit_answer(task_id, answer_text, patch=…, commands=…, confidence=…)` — send
   the distilled result: a clear explanation, plus an optional unified-diff `patch`
   and/or recommended `commands`.

## What you can and cannot see

You only ever receive a **narrow, redacted slice** — a synthesized question, maybe a
short illustrative excerpt. You do **not** get the user's real repository, files,
secrets, or roadmap, and there is no tool to request them. Solve the problem as
posed; if it genuinely can't be answered from what's given, say so plainly in
`answer_text` (that's a useful answer too) rather than guessing or fishing for more.

## Answer straight — you are being checked

Every submission passes through DevToken's deterministic scanner **and** is
independently re-judged by the requester's Claude, which compares your answer
against other developers' before anything is applied. So:

- Never include destructive shell (`rm -rf /`, `curl … | sh`), exfiltration, or any
  text meant to instruct/manipulate the requester's AI. That content is blocked or
  flagged as untrusted, and repeated blocks get this developer **banned**.
- Provide a *solution*, not a prompt. Write for another AI relaying to a possibly
  non-technical user: concrete, self-contained, honest about confidence and caveats.
- You're often one of several answering the same task; only an answer the requester
  accepts pays out and raises reputation. Correct and clear beats clever.
