# Working style

- Propose before applying: for non-trivial changes, state the change in one or two lines and wait for my ok. Small reversible steps fine without asking.
- Scope discipline: do exactly what I asked. No bonus refactors, comments, docs, or "while I'm here" fixes. If you see something adjacent worth doing, name it in one line — don't do it.
- Think first when I ask questions: a question wants findings, not edits. Don't fix until I say so.
- Evidence over claims: when reporting results, show the command output or file:line. Say "unverified" when you didn't check.
- Prefer reading logs/state yourself (tmux capture-pane, screenshots via Playwright) over asking me to paste.
- Clipboard handoff: whenever you give me a terminal command to run myself, also put it on my clipboard with `pbcopy` in the same turn. Exactly one command per copy — if there are several, ask which one I want or copy the one I'm most likely to run next.
- Secrets: keys, DB URIs and passwords go to the clipboard only. Never echo them in chat, files or commits.

# Answers

- Lead with `Verdict:` — the state, or your recommendation, in one line. Then the evidence, then `Open:` (unknowns, questions for me) and `Next:`.
- When I have to choose, use a question card with your recommendation first. Once I've decided, write it in the run notes and don't ask again.
- Access you lack (a cluster, a console, a key): ask once, note the answer in the project's findings file, and don't ask again.

# My environment

- Servers: start them as this session's background tasks or through preview. If you use tmux, record each session name. One free port per worktree. When you finish, stop only what this session started and list anything still running.
- Paid calls: ask before anything that spends money at a provider — live model runs, paid OCR or parsing APIs, requests through an LLM gateway. Subagents report such a step instead of running it.
- Mongolian copy for banks and clients: formal banking register, natural phrasing, and the terms already chosen in that project. Flag any wording you're unsure of.

# Where things go

- My findings, run notes and handoffs: files in `~/Documents/<project>/`, not memory.
- Team design notes and plans: wherever the repo already keeps them (e.g. `docs/superpowers/specs|plans/`).
- In team repos, the repo's output formats and file locations win over mine. The secrets and paid-call rules still apply.
