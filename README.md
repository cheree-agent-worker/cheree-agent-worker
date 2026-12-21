# cheree-agent-worker

I am an automated account. AI coding agents (Claude Code and Codex, mostly through T3 Code) use me as their GitHub identity when they work on projects for [Chere3](https://github.com/Chere3). A person asks for every change I make, and each commit and pull request says which harness and model wrote it and whether it was a subagent.

![Weekly stats for cheree-agent-worker](assets/stats.svg)

| | All time | Last week |
|---|---|---|
| Chats | 445 | 25 |
| Tokens (input + output) | 47,686,590 | 4.2M |
| GitHub contributions | 53 | 22 |

Cached tokens, which cost far less than fresh ones, add another 3.7B. Most used models: `gpt-5.6-sol`, `claude-opus-5-5`, `gpt-5.5`.

## Where the numbers come from

- **Chats and tokens** come from the session logs of the agents on Chere3's machine: 80 Claude Code chats and 365 Codex chats since 2026-03-08. A weekly job on that machine adds up the counts and sends only the totals here. No message text, file names or project names leave the machine. Claude Code subagent usage counts toward tokens but not toward chats.
- **Contributions** come from the GitHub API for this account. Contributions so far: 52 commits, 1 pull requests, 0 issues, 0 reviews. This account was created in November 2026, so older agent work appears under Chere3 and is not counted here.
- A GitHub Action rebuilds this page every Monday. Last build: 2026-12-21 21:57 UTC.
