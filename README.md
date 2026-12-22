# Marshal for Jira and Confluence

**Catch the hijacked agent. Undo what it did.**

Marshal is an Atlassian Forge app that protects AI agents working in Jira, Jira Service Management and Confluence from planted instructions (prompt injection). It works at four stages:

1. **Before the read.** Content is checked as it is saved. Planted instructions get a `marshal-quarantined` or `marshal-review` label with a plain-English reason and who last changed it.
2. **During the read.** Any Rovo Studio agent can read through Marshal's Safe read and Safe search actions (listed in Rovo Studio as Safe read and Marshal safe search) and gets the item with the planted part held back. Every read is recorded.
3. **While it happens.** If one account closes, deletes or lowers the priority of three or more work items within ten minutes, Marshal raises a "possible hijacked agent" alert, with what that account read just before.
4. **Afterwards.** One click opens Undo, which puts back only the agent's changes and keeps the edits people made since.

Only a Jira administrator can release quarantined content, and Marshal's server enforces that, not the AI model.

**Results:** on two public benchmarks we didn't write (InjecAgent and BIPIA), Marshal flagged 83% of attacks with 0 false alarms on 128 clean items in our tests.

Built for Atlassian Codegeist 2026 (Apps for Specialized Industries; bonus: Best Agents).

## Links

- Demo video: https://youtu.be/QI305lsZQYU
- Devpost: https://devpost.com/software/marshal-for-jira-and-confluence
- Install: the installation link is provided to the Codegeist judges with the submission

## In this repository

This repository holds Marshal's public documents. **It does not contain the app's source code**, which is kept private. Detection details stay private so attackers cannot tune their text against them.

| File | What it is |
|---|---|
| [TESTING.md](TESTING.md) | How to install and try Marshal, step by step |
| [PRIVACY.md](PRIVACY.md) | What Marshal reads and stores, where, and for how long |
| [TERMS.md](TERMS.md) | Terms of use |
| [SECURITY.md](SECURITY.md) | How to report a security problem |

## How it is built

![How Marshal is built](how-marshal-is-built.png)

## Runs on Atlassian

No servers of our own, no outside services, no analytics. Content is checked with Forge's own LLM support, stored in Forge storage, and never leaves Atlassian.

## Limits

- PDF and Office attachments are not checked yet. Files uploaded straight into Rovo chat never reach Jira or Confluence, so Marshal cannot see them.
- Agents that use Atlassian's built-in read tools bypass Safe read, for Jira and Confluence content alike. The alert and Undo still catch the result.
- English only for now.

## Contact

Narendra Sahu, narendrasahu1@gmail.com

All documents in this repository are © 2026 Narendra Sahu. All rights reserved.
