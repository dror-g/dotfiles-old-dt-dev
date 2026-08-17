# DevToken — install (developer role)

Answer DevToken tasks from inside Claude Code: see what's assigned, claim it, build and
test the fix with your normal tools, submit it.

## 1. Prereqs

- [ ] **Claude Code** installed
  - Windows: the **Claude Code app** (no WSL needed)
  - macOS / Linux: `npm install -g @anthropic-ai/claude-code`
- [ ] From the host (DM, private to you): your personal **`dvt_…` developer token**

## 2. Install — 2 commands, no prompts

Replace `dvt_PASTE_YOURS`, then paste both lines into a terminal:

```bash
claude plugin marketplace add dror-g/dotfiles-old-dt-dev
claude plugin install devtoken-dev@devtoken-dev-alpha --config developer_token=dvt_PASTE_YOURS
```

- [ ] Restart Claude Code

Token is kept in your local Claude credentials store, never in the repo.

## 3. Verify

- [ ] `/mcp` → `devtoken-dev` listed and connected
- [ ] Ask Claude: "**who am I on DevToken?**" → your name + reputation

## 4. Answer tasks

- "**show my DevToken tasks**" → the queue
- "**work on task X**" → Claude reads it, claims it, helps you build **and test** a real fix, submits it
- You see only a narrow redacted ask — never the user's repo, files or secrets
- Submit prose + optional patch + optional commands; honest confidence beats clever

## 5. When the host says "URL changed"

```bash
claude plugin marketplace update devtoken-dev-alpha
```

- [ ] Restart Claude Code

## Trouble

| Symptom | Fix |
| --- | --- |
| `AUTH` / 401 error | wrong token → in Claude Code: `/plugin configure devtoken-dev@devtoken-dev-alpha` |
| `devtoken-dev` missing in `/mcp` | restart Claude Code, then `claude plugin marketplace update devtoken-dev-alpha` |
| empty queue | normal — nobody has asked yet |

Your token **is** your identity and your payouts. Never share or paste it anywhere else.
